# reana-client CLI API

To install the client, see [installation](../../getting-started/installation/).
Authenticate with `reana-client login` as described in
[authentication in REANA 0.95](#authentication-in-reana-095) below, which also
covers the server connection management commands. For a REANA 0.9 server,
authenticate with `REANA_ACCESS_TOKEN` instead, as shown in the REANA 0.9 note
of the [first-example guide](../../getting-started/first-example/).

<!-- BEGIN generated command reference -->

The complete `reana-client` CLI API reference guide is available here:

- [https://reana-client.readthedocs.io/en/latest/#cli-api](https://reana-client.readthedocs.io/en/latest/#cli-api)

```console
Usage:  [OPTIONS] COMMAND [ARGS]...

  REANA client for interacting with REANA server.

Options:
  -l, --loglevel [DEBUG|INFO|WARNING]
                                  Sets log level
  --help                          Show this message and exit.

Quota commands:
  quota-show  Show user quota.

Configuration commands:
  info     List cluster general information.
  ping     Check connection to REANA server.
  version  Show version.

Workflow management commands:
  create  Create a new workflow.
  delete  Delete a workflow.
  diff    Show diff between two workflows.
  list    List all workflows and sessions.

Workflow execution commands:
  logs      Get workflow logs.
  restart   Restart previously run workflow.
  run       Shortcut to create, upload, start a new workflow.
  start     Start previously created workflow.
  status    Get status of a workflow.
  stop      Stop a running workflow.
  validate  Validate workflow specification file.

Workflow sharing commands:
  share-add     Share a workflow with other users (read-only).
  share-remove  Unshare a workflow.
  share-status  Show with whom a workflow is shared.

Workspace interactive commands:
  close  Close an interactive session.
  open   Open an interactive session inside the workspace.

Workspace file management commands:
  download  Download workspace files.
  du        Get workspace disk usage.
  ls        List workspace files.
  mv        Move files within workspace.
  prune     Prune workspace files.
  rm        Delete files from workspace.
  upload    Upload files and directories to workspace.

Workspace file retention commands:
  retention-rules-list  List the retention rules for a workflow.

Secret management commands:
  secrets-add     Add secrets from literal string or from file.
  secrets-delete  Delete user secrets by name.
  secrets-list    List user secrets.

Workflow run test commands:
  test  Test workflow execution, based on a given Gherkin file.
```

## Quota commands

### quota-show

Show user quota.

The ``quota-show`` command displays quota usage for the user.

Examples:

     $ reana-client quota-show --resource disk --report limit

     $ reana-client quota-show --resource disk --report usage

     $ reana-client quota-show --resource disk

     $ reana-client quota-show --resources

## Configuration commands

### ping

Check connection to REANA server.

The ``ping`` command allows to test connection to REANA server.

Examples:

     $ reana-client ping

### version

Show version.

The ``version`` command shows REANA client version.

Examples:

     $ reana-client version

### info

List cluster general information.

The ``info`` command lists general information about the cluster.

Lists all the available workspaces. It also returns the default workspace
defined by the admin.

Examples:

     $ reana-client info

## Workflow management commands

### list

List all workflows and sessions.

The ``list`` command lists workflows and sessions. By default, the list of
workflows is returned. If you would like to see the list of your open
interactive sessions, you need to pass the ``--sessions`` command-line
option. If you would like to see the list of all workflows, including those
shared with you, you need to pass the ``--shared`` command-line option.

Along with specific user emails, you can pass the following special values
to the ``--shared-by`` and ``--shared-with`` command-line options:

     - ``--shared-by anybody``: list workflows shared with you by anybody.

     - ``--shared-with anybody``: list your shared workflows exclusively.

     - ``--shared-with nobody``: list your unshared workflows exclusively.

     - ``--shared-with bob@cern.ch``: list workflows shared with bob@cern.ch

Examples:

     $ reana-client list --all

     $ reana-client list --sessions

     $ reana-client list --verbose --bytes

     $ reana-client list --shared

     $ reana-client list --shared-by bob@cern.ch

     $ reana-client list --shared-with anybody

### create

Create a new workflow.

The ``create`` command allows to create a new workflow from reana.yaml
specifications file. The file is expected to be located in the current
working directory, or supplied via command-line -f option, see examples
below.

Examples:

     $ reana-client create

     $ reana-client create -w myanalysis

     $ reana-client create -w myanalysis -f myreana.yaml

### delete

Delete a workflow.

The ``delete`` command removes workflow run(s) from the database.
Note that it also closes any open session attached to the workflow and
removes its workspace once no other run uses it, even when
``--include-workspace`` is not specified.
Note also that you can remove all past runs of a workflow by specifying ``--include-all-runs`` flag.
Deleting a deleted workflow again completes its cleanup, if it was
interrupted.

Example:

     $ reana-client delete -w myanalysis.42

     $ reana-client delete -w myanalysis.42 --include-all-runs

### diff

Show diff between two workflows.

The ``diff`` command compares two workflow runs, workflow_a and workflow_b,
given as arguments. The output shows the differences in their REANA
specifications, including the input parameters given when starting them,
and in the files of their workspaces.
As ``diff`` does, the command exits with 0 when the workflows do not differ,
with 1 when they differ, and with 2 on errors. It also exits with 2 when the
workspaces cannot be compared completely, after showing the differences
found and the reasons as warnings.

Examples:

     $ reana-client diff myanalysis.42 myotheranalysis.43

     $ reana-client diff myanalysis.42 myotheranalysis.43 --brief

## Workflow execution commands

### start

Start previously created workflow.

The ``start`` command allows to start previously created workflow. The
workflow execution can be further influenced by passing input prameters
using ``-p`` or ``--parameters`` flag and by setting additional operational
options using ``-o`` or ``--options``.  The input parameters and operational
options can be repetitive. For example, to disable caching for the Serial
workflow engine, you can set ``-o CACHE=off``.

Examples:

     $ reana-client start -w myanalysis.42 -p sleeptime=10 -p myparam=4

     $ reana-client start -w myanalysis.42 -p myparam1=myvalue1 -o CACHE=off

### restart

Restart previously run workflow.

The ``restart`` command allows to restart a previous workflow on the same
workspace. It reloads and validates the current workspace workflow sources
and parameter files. Upload changed files before restarting; an unchanged
reana.yaml does not need to be resubmitted.

Note that workflow restarting can be used in a combination with operational
options ``FROM`` and ``TARGET``. You can also pass a modified workflow
specification with ``-f`` or ``--file`` flag.

Changing ``workflow.type`` or ``workflow.file`` requires ``-f``, even after
uploading a changed reana.yaml. Workspaces missing raw YAML also need ``-f``
to restore source reloading; self-contained Serial workflows can reuse their
stored steps with a warning.

The ``-f``/``--file`` flag replaces only the *specification* (input
parameters, operational options, and workflow type/definition metadata).
The workflow **source files** (Snakefiles, CWL files, rules, ...) are reused
from the existing workspace: a restart does not re-upload them. If the
replacement specification references new or changed workflow source, upload
those files to the workspace first; otherwise validation fails naming the
missing file.

Explicit input parameters (``-p``/``--parameter``) and operational options
(``-o``/``--option``) override values loaded from the workspace. These flags
can be repeated and apply only to this run. Unknown parameter names are
rejected by the server. Parameter-file values are overlaid by inline
``inputs.parameters``, then by ``-p`` values.

Examples:

     $ reana-client restart -w myanalysis.42 -p sleeptime=10 -p myparam=4

     $ reana-client restart -w myanalysis.42 -p myparam=myvalue

     $ reana-client restart -w myanalysis.42 -o TARGET=gendata

     $ reana-client restart -w myanalysis.42 -o FROM=fitdata

### status

Get status of a workflow.

The ``status`` command allow to retrieve status of a workflow. The status can
be created, queued, running, failed, etc. You can increase verbosity or
filter retrieved information by passing appropriate command-line options.

Examples:

     $ reana-client status -w myanalysis.42

     $ reana-client status -w myanalysis.42 -v --json

### logs

Get workflow logs.

The ``logs`` command allows to retrieve logs of a running workflow.

Examples:

     $ reana-client logs -w myanalysis.42

     $ reana-client logs -w myanalysis.42 --json

     $ reana-client logs -w myanalysis.42 --filter status=running

     $ reana-client logs -w myanalysis.42 --filter step=myfit --follow

### validate

Validate workflow specification file.

The ``validate`` command allows to check syntax and validate the reana.yaml
workflow specification file.

Examples:

     $ reana-client validate -f reana.yaml

### stop

Stop a running workflow.

The ``stop`` command allows to hard-stop the running workflow process. Note
that soft-stopping of the workflow is currently not supported. This command
should be therefore used with care, only if you are absolutely sure that
there is no point in continuing the running the workflow.

Example:

     $ reana-client stop -w myanalysis.42 --force

### run

Shortcut to create, upload, start a new workflow.

The ``run`` command allows to create a new workflow, upload its input files
and start it in one command.

Examples:

     $ reana-client run -w myanalysis-test-small -p myparam=mysmallvalue

     $ reana-client run -w myanalysis-test-big -p myparam=mybigvalue

## Workflow sharing commands

### share-add

Share a workflow with other users (read-only).

The `share-add` command allows sharing a workflow with other users. The
users will be able to view the workflow but not modify it.

Examples:

     $ reana-client share-add -w myanalysis.42 --user bob@example.org

     $ reana-client share-add -w myanalysis.42 --user bob@example.org --user cecile@example.org --message "Please review my analysis" --valid-until 2025-12-31

### share-remove

Unshare a workflow.

The `share-remove` command allows for unsharing a workflow. The workflow
will no longer be visible to the users with whom it was shared.

Example:

    $ reana-client share-remove -w myanalysis.42 --user bob@example.org

### share-status

Show with whom a workflow is shared.

The `share-status` command allows for checking with whom a workflow is
shared.

Example:

    $ reana-client share-status -w myanalysis.42

## Workspace interactive commands

### open

Open an interactive session inside the workspace.

The ``open`` command allows to open interactive session processes on top of
the workflow workspace, such as Jupyter notebooks. This is useful to
quickly inspect and analyse the produced files while the workflow is still
running.

Examples:

     $ reana-client open -w myanalysis.42 jupyter

### close

Close an interactive session.

The ``close`` command allows to shut down any interactive sessions that you
may have running. You would typically use this command after you finished
exploring data in the Jupyter notebook and after you have transferred any
code created in your interactive session.

Examples:

     $ reana-client close -w myanalysis.42

## Workspace file management commands

### ls

List workspace files.

The ``ls`` command lists workspace files of a workflow specified by the
environment variable REANA_WORKON or provided as a command-line flag
``--workflow`` or ``-w``. The SOURCE argument is optional and specifies a
pattern matching files and directories.

Examples:

     $ reana-client ls --workflow myanalysis.42

     $ reana-client ls --workflow myanalysis.42 --human-readable

     $ reana-client ls --workflow myanalysis.42 'data/*root*'

     $ reana-client ls --workflow myanalysis.42 --filter name=hello

### download

Download workspace files.

The ``download`` command allows to download workspace files and directories.
By default, the files specified in the workflow specification as outputs
are downloaded. You can also specify the individual files you would like
to download, see examples below.

Examples:

     $ reana-client download # download all output files

     $ reana-client download mydata.tmp outputs/myplot.png

     $ reana-client download -o - data.txt # write data.txt to stdout

### upload

Upload files and directories to workspace.

The ``upload`` command allows to upload workflow input files and
directories. The SOURCES argument can be repeated and specifies which files
and directories are to be uploaded, see examples below. The default
behaviour is to upload all input files and directories specified in the
reana.yaml file.

Examples:

     $ reana-client upload -w myanalysis.42

     $ reana-client upload -w myanalysis.42 code/mycode.py

### rm

Delete files from workspace.

The ``rm`` command allow to delete files and directories from workspace.
Note that you can use glob to remove similar files.

Examples:

     $ reana-client rm -w myanalysis.42 data/mydata.csv

     $ reana-client rm -w myanalysis.42 'data/*root*'

### mv

Move files within workspace.

The ``mv`` command allows to move files within a workspace. Note that the
workflow might fail if files are moved during its execution.

Examples:

     $ reana-client mv data/input.txt input/input.txt

### prune

Prune workspace files.

The ``prune`` command deletes all the intermediate files of a given workflow that are not present
in the input or output section of the workflow specification.

Examples:

     $ reana-client prune -w myanalysis.42

     $ reana-client prune -w myanalysis.42 --include-inputs

### du

Get workspace disk usage.

The ``du`` command allows to check the disk usage of given workspace.

Examples:

     $ reana-client du -w myanalysis.42 -s

     $ reana-client du -w myanalysis.42 -s --human-readable

     $ reana-client du -w myanalysis.42 --filter name=data/

## Workspace file retention commands

### retention-rules-list

List the retention rules for a workflow.

Example:

     $ reana-client retention-rules-list -w myanalysis.42

## Secret management commands

### secrets-add

Add secrets from literal string or from file.

Examples:

     $ reana-client secrets-add --env RUCIO_USERNAME=ruciouser

     $ reana-client secrets-add --file userkey.pem

     $ reana-client secrets-add --env VOMSPROXY_FILE=x509up_u1000

                                --file /tmp/x509up_u1000

### secrets-delete

Delete user secrets by name.

Examples:

    $ reana-client secrets-delete RUCIO_USERNAME

### secrets-list

List user secrets.

Examples:

     $ reana-client secrets-list

## Workflow run test commands

### test

Test workflow execution, based on a given Gherkin file.

Gherkin files can be specified in the reana specification file (reana.yaml),
or by using the ``-n`` option.

The ``test`` command allows for testing of a workflow execution,
by assessing whether it meets certain properties specified in a
chosen gherkin file.

Example:
    $ reana-client test -w myanalysis -n test_analysis.feature
    $ reana-client test -w myanalysis
    $ reana-client test -w myanalysis -n test1.feature -n test2.feature

<!-- END generated command reference -->

## Authentication in REANA 0.95

As of REANA 0.95 release series, use `reana-client login --server URL` with
matching OIDC-enabled server and client versions. For REANA 0.9 deployments,
use the access token instructions in the REANA 0.9 note of the
[first-example guide](../../getting-started/first-example/).

<!-- BEGIN generated login command -->

### login

Authenticate against REANA server using OIDC.

By default the browser-based loopback flow (authorization code with PKCE)
is used. On headless machines pass ``--headless`` to use the device flow.

The browser-based flow receives the login result on a local callback
port. ``--callback-port`` applies to this login only and is not saved.

TLS certificate verification is enabled by default. An explicit TLS flag
applies during login and is saved only after success. Later logins inherit
the saved setting. REANA_SERVER_CA_CERTS supplies a trusted CA bundle and
takes precedence. Identity providers on other HTTPS origins stay verified.

<!-- END generated login command -->

Authenticate through your browser and save the server and credentials:

```{ .console .copy-to-clipboard }
$ unset REANA_SERVER_URL REANA_SERVER_TLS_VERIFY REANA_ACCESS_TOKEN
$ reana-client login --server https://reana.example.org
$ reana-client ping
```

Use the URL supplied by your administrator. On machines without a local
browser, add `--headless`. Subsequent commands use the saved server;
`login` without `--server` authenticates with the current selection.

The browser login receives its result on a local callback port. By default,
the client uses the port advertised by the REANA server, if any, or else a
free port selected by the operating system. Use `--callback-port PORT` to
choose the port for one login, for example to forward the callback through
SSH; `--callback-port 0` forces a free port. The choice is not saved, the
identity provider must accept the resulting redirect URI, and the option
cannot be combined with `--headless`. Clients no longer use
`REANA_CLIENT_LOGIN_LOOPBACK_PORT` to select the callback port. Browser
login stops with an error while the variable is set. Unset the variable, and
use `--callback-port` to choose a port.

TLS verification is enabled by default. For local self-signed HTTPS, use
`login --server URL --no-tls-verify`. The choice is saved for that server;
re-login without a TLS flag keeps it, and `--tls-verify` re-enables verification.
The bypass applies only to the REANA server's HTTPS hostname and port;
identity providers on other origins remain verified. A trusted PEM bundle
can still be supplied with `REANA_SERVER_CA_CERTS`. It takes precedence over
a saved bypass and cannot be combined with an explicit `--no-tls-verify`.

!!! note "Migrating from REANA 0.9"
    As of REANA 0.95 release series, clients no longer read `REANA_SERVER_URL`
    or `REANA_SERVER_TLS_VERIFY`. Ordinary commands reject non-empty exports
    with an error stating that they "are no longer client inputs". The four
    `server-*` commands still work and ignore these exports, so you can inspect
    and manage saved connections. Unset the exports, then use `login --server URL`
    with `--no-tls-verify` for local self-signed HTTPS when needed. Old REANA 0.9
    access tokens do not work with OIDC;
    unset `REANA_ACCESS_TOKEN` so it does not override saved credentials.
    Explicit issuer-issued JWTs remain supported for automation.

Credentials are stored in `~/.config/reana/reana-client.json`;
`REANA_CLIENT_CONFIG` selects an alternative file. Keep this file private.
For automation, preserve refreshed credentials between runs: restoring an
old copy may restore a refresh token that the identity provider has invalidated.

<!-- BEGIN generated logout command -->

### logout

Logout from the active REANA server.

<!-- END generated logout command -->

`reana-client logout` revokes the current server's refresh token when possible
and clears local credentials, retaining its saved connection settings.

<!-- BEGIN generated token command -->

### token

Print the access token for the active REANA server.

The ``token`` command prints the access token that the other commands use.
A saved token that is about to expire is refreshed first. To call the REANA
REST API directly, send the token in the ``Authorization: Bearer`` header.

Keep the token private. Anyone who has it can act on your behalf until it
expires.

Examples:

     $ reana-client token

<!-- END generated token command -->

For example, show who you are logged in as:

```{ .console .copy-to-clipboard }
$ curl -H "Authorization: Bearer $(reana-client token)" https://reana.example.org/api/you
```

Access tokens are short-lived. Run `reana-client token` again for each request,
as in the example above, instead of storing its output.

## Server connection management commands

As of REANA 0.95 release series, both Python and Go clients can manage saved
connections. Use `reana-client-go` instead of `reana-client` for the Go client.

```console
Server connection management commands:
  server-add     Save a server without authenticating or selecting it.
  server-list    List saved server connections.
  server-remove  Revoke credentials and remove a saved server.
  server-use     Select a saved server without authenticating.
```

For example, configure a server first and authenticate after selecting it:

```{ .console .copy-to-clipboard }
$ reana-client server-add https://reana.example.org
$ reana-client server-list
$ reana-client server-use https://reana.example.org
$ reana-client login
```

`login --server URL` also saves and selects a server directly, so `server-add`
is optional. `server-add` reports an error if the server is already saved;
it accepts `--tls-verify` or `--no-tls-verify` for a new connection.

`server-remove URL` revokes any saved refresh token at the identity provider
before removing the local connection and credentials. If revocation fails,
the saved record is retained. Use `--local-only` to remove it without
revocation. The REANA deployment itself is unaffected.

<!-- BEGIN generated server command descriptions -->

### server-add

Save a server without authenticating or selecting it.

Verification is enabled by default. Existing records are not overwritten;
use login --server URL to authenticate and update their TLS settings.

### server-list

List saved server connections.

Show the current selection and effective TLS verification. This command
does not contact servers or refresh credentials.

### server-use

Select a saved server without authenticating.

Credentials and TLS settings are retained. The next command refreshes
credentials or asks for login when necessary.

### server-remove

Revoke credentials and remove a saved server.

Revocation failure preserves the record. Use --local-only to forget an
unreachable server without revoking its tokens. Removing the selected
server leaves no selection; no other server is selected automatically.

<!-- END generated server command descriptions -->
