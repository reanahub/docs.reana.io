# Configuring user access

As of REANA 0.95 release series, REANA authenticates users with OpenID Connect
(OIDC). The identity provider owns passwords, access-token issuance and user
entitlements; REANA validates the provider's signed JWT access tokens and
creates the corresponding local user record on first login.

The instructions below apply to OIDC-enabled 0.95 releases and development
builds. REANA 0.9 releases and early 0.95 alpha builds that use legacy access
tokens require the corresponding older authentication configuration.

JWT validation happens at the `reana-server` API boundary only, not
independently in every internal service -- those trust `reana-server`
because they are not reachable from outside the cluster. The browser does
not hold a JWT itself: it authenticates through the BFF, an HTTP-only REANA
session backed by OIDC refresh credentials, described below. REANA also does
not yet have a groups or role-based authorization model beyond the single
`requiredRole` gate configured below -- access is granted per user, not per
group.

## Configure an external OIDC provider

Register two clients at the provider:

- a public client for `reana-client`, with Authorization Code and device
  authorization enabled. Browser-based CLI login uses Authorization Code with
  PKCE and a loopback redirect URI; and
- a confidential web client for the browser login, with the callback URL
  `https://reana.example.org/api/oauth/callback`.

Configure the provider and the accepted access-token audience in Helm values:

```{ .yaml .copy-to-clipboard }
keycloak:
  enabled: false

auth:
  issuer: https://identity.example.org/realms/reana
  audience: reana-cli,reana-server
  clientId: reana-cli
  webClientId: reana-server
  rolesClaim: reana_roles
  requiredRole: "reana:user"
  bffEnabled: true

secrets:
  auth:
    REANA_AUTH_WEB_CLIENT_SECRET: replace-me
```

REANA normally discovers the authorization, token, UserInfo and JWKS endpoints
from the issuer's OpenID configuration. The `auth.*Url` values can override
individual endpoints when discovery is not suitable. Production issuers must
use HTTPS; use `auth.caBundle` for a private certificate authority.

REANA caches both the discovery document and the JWKS signing keys
in-process, refreshing on a fixed TTL. If a refresh fails while the issuer is
briefly unreachable, the previous, still-cached copy keeps being served for a
bounded grace period rather than failing every request outright -- and,
symmetrically, a signing key removed from a *reachable* issuer (e.g. because
it was compromised) stops being trusted once that grace period elapses, even
though token expiry alone would not otherwise bound it: whoever holds the
removed key's private half can still mint tokens with any `exp` they like.
Tune or disable this fallback on `reana-server`:

```{ .yaml .copy-to-clipboard }
components:
  reana_server:
    environment:
      REANA_AUTH_JWKS_STALE_GRACE: 3600      # seconds, default; 0 disables it
      REANA_AUTH_DISCOVERY_STALE_GRACE: 3600 # seconds, default; 0 disables it
```

The configured `audience` is mandatory and may contain a comma-separated list
when the public and web clients receive differently audienced tokens. The
configured `rolesClaim` must be a top-level array in the access token, and
`requiredRole` must match one of its values. Removing that role at the identity
provider prevents newly issued tokens from accessing REANA.

## Browser and command-line login

The browser uses an HTTP-only REANA session backed by OIDC refresh credentials.
The command-line client authenticates with a local browser-based login by
default and stores its credentials locally; pass `--headless` to use the
device flow instead on machines without a browser (e.g. over SSH):

```{ .console .copy-to-clipboard }
$ reana-client login --server https://reana.example.org
$ reana-client ping
$ reana-client logout
```

The client saves the server and credentials for subsequent commands. See the
[REANA 0.95 client instructions](../../../reference/reana-client-cli-api/#authentication-in-reana-095)
for migration from old exports, TLS choices and switching saved connections.

Do not provision or distribute REANA-owned bearer tokens. Administrators can
pre-create or explicitly link local user rows with the `flask reana-admin`
commands described in [Managing users](../../management/managing-users/).

## Link accounts when upgrading

Accounts created before OIDC authentication do not have an immutable issuer
and subject attached. Link them explicitly before their owners sign in:

```{ .console .copy-to-clipboard }
$ kubectl exec deployment/reana-server -- flask reana-admin link-user-identity \
    --email jane.doe@example.org \
    --idp-issuer https://identity.example.org/realms/reana \
    --idp-subject 01234567-89ab-cdef-0123-456789abcdef
```

For a controlled institutional issuer, matching existing accounts can instead
be linked automatically by verified email. Configure the narrowest applicable
issuer and domain allowlists on REANA Server:

```{ .yaml .copy-to-clipboard }
components:
  reana_server:
    environment:
      REANA_AUTH_EMAIL_LINKING_ENABLED: "true"
      REANA_AUTH_EMAIL_LINKING_ISSUER_ALLOWLIST: https://identity.example.org/realms/reana
      REANA_AUTH_EMAIL_LINKING_DOMAIN_ALLOWLIST: example.org
```

Some institutional issuers omit the standard `email_verified` claim while
verifying addresses out-of-band. Only for such an issuer, add its exact URL to
`REANA_AUTH_EMAIL_LINKING_ASSUME_VERIFIED_ISSUERS`. This is an administrator
attestation for an *absent* claim: a present value must be the boolean `true`;
`false`, `null`, strings and numbers are never accepted for account linking.
Automatic linking is one-shot and will not move an already-linked account to a
different identity.

The browser-based login binds a temporary local callback server on an
OS-assigned, ephemeral port, following RFC 8252's guidance for native
apps; a well-behaved identity provider is expected to match the complete
redirect URI, including its path, and to let only the port vary for
loopback redirects. Not every provider supports that, though: INDIGO IAM,
for example, requires the redirect URI to match the registered one
exactly, port included.

If yours requires an exact-match redirect URI, register
`http://127.0.0.1:<port>/callback` with the provider once and set the
same port in the Helm values:

```yaml
auth:
  cliLoopbackPort: 8899
```

REANA then advertises the port to `reana-client` and `reana-client-go`,
which use it automatically, so users do not have to configure anything.
Choose a port of 1024 or above. The trade-off: login then fails outright
if something else on the user's machine is already using the port,
instead of the ephemeral default always finding a free one. Users who hit
this can free the port or, if the provider and the CLI client
registration support the device-code grant, log in with `--headless`.

Users can override the callback port for one login with the
`--callback-port` option of `reana-client login` and `reana-client-go
login`, for example to forward the callback through SSH. The option takes
precedence over the advertised port, and `--callback-port 0` forces an
OS-assigned port. The override changes only the port: the provider must
still accept the resulting redirect URI, so a strict provider refuses any
port that is not registered.

Client versions older than this feature ignore the advertised port. If
they support the `REANA_CLIENT_LOGIN_LOOPBACK_PORT` environment variable,
they still need it when the provider is strict. Current clients no longer
use this variable to select the callback port. Browser login stops with an
error while the variable is set. Unset the variable, and use
`--callback-port` to choose a port.

## Bundled Keycloak

The chart's bundled Keycloak is intended for development and small test
deployments.

For local development against a `reana` chart checkout (e.g. a `kind`
cluster), the development values profile enables it with deliberately
non-production credentials:

```{ .console .copy-to-clipboard }
$ helm upgrade --install reana ./helm/reana \
    --values helm/configurations/values-dev.yaml
```

This profile is tailored to that local setup specifically (a `localhost`
frontend URL, a plaintext Keycloak backchannel, `:latest`-tagged images) and
requires the `reana` chart repository checked out locally for the relative
`--values` path to resolve -- it is not meant as a general-purpose small
deployment starting point.

For a small test deployment that only needs the published chart (no local
checkout), the essential values for the `0.95.0-alpha.7` chart are:

```{ .yaml .copy-to-clipboard }
reana_hostname: reana.example.org

keycloak:
  enabled: true
  frontend_url: https://reana.example.org/keycloak
  backchannel_allow_http: true
  admin_user: reana-keycloak-admin
  admin_password: replace-with-a-strong-secret
  database:
    mode: bundled

secrets:
  database:
    user: reana
    password: replace-with-a-strong-secret
  reana:
    REANA_SECRET_KEY: replace-with-a-strong-secret
  message_broker:
    user: reana
    password: replace-with-a-strong-secret
  cache:
    user: reana
    password: replace-with-a-strong-secret
  auth:
    REANA_AUTH_WEB_CLIENT_SECRET: replace-with-a-strong-secret
  keycloak:
    database_password: replace-with-a-strong-secret
```

Save these values in a private file outside version control, for example
`values-private.yaml`, and replace each placeholder with a separate strong
secret of your own, for example one generated by `openssl rand -hex 32`.

`reana_hostname` sets the host name of the Ingress, of the self-signed
certificate and of the redirect URIs in the Keycloak realm, so that browser
login works at `https://reana.example.org`. The host name must resolve to an
endpoint that forwards HTTPS to the bundled Traefik. The `0.95.0-alpha.7` chart
needs `keycloak.frontend_url` as well; later charts derive it from
`reana_hostname`, `reana_hostport` and `keycloak.relative_path`. If REANA is
not exposed on port 443, for example when you use the node port of the bundled
Traefik directly, set the port in both places: add `reana_hostport` at the top
level and update `frontend_url` in the existing `keycloak` section:

```{ .yaml .copy-to-clipboard }
reana_hostport: 30443
keycloak:
  frontend_url: https://reana.example.org:30443/keycloak
```

The bundled Keycloak serves plain HTTP inside the cluster, so the chart asks
for `keycloak.backchannel_allow_http: true` as an explicit opt-in for REANA to
reach it over HTTP. Alternatively, remove this value and set
`keycloak.backchannel_url` to an existing HTTPS endpoint of the same Keycloak
realm. Neither setting enables TLS on the bundled Keycloak service itself.

`helm install reana reanahub/reana` installs the latest stable chart, which
does not include the bundled Keycloak yet, so ask for the version explicitly:

```{ .console .copy-to-clipboard }
$ helm repo add reanahub https://reanahub.github.io/reana
$ helm repo update
$ helm install reana reanahub/reana --version 0.95.0-alpha.7 \
    --namespace reana --create-namespace -f values-private.yaml --wait
```

The `keycloak.admin_user` account administers Keycloak itself and cannot sign
in to REANA. To sign in, you need a user with the `reana:user` role in the
`reana` realm of the bundled Keycloak. The `create-admin-user.sh` script
initialises the REANA database, creates such a user with the given email
address and password, and links it to a REANA administrator account. Use your
own email address, and type a separate strong password at the silent prompt
of `read`, so that it stays out of your shell history:

```{ .console .copy-to-clipboard }
$ wget https://raw.githubusercontent.com/reanahub/reana/0.95.0-alpha.7/scripts/create-admin-user.sh
$ read -rs REANA_ADMIN_PASSWORD && \
    bash create-admin-user.sh reana reana john.doe@example.org "$REANA_ADMIN_PASSWORD"
```

`database.mode: bundled` creates a separate Keycloak database and role in the
chart-managed PostgreSQL service. Use `external` with a pre-provisioned
PostgreSQL service for independently operated storage. The explicit
`ephemeral` mode is development-only and loses users, sessions and signing keys
when its pod is replaced. Production installations should use a separately
operated identity provider rather than the bundled development service.
