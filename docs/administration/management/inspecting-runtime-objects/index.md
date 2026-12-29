# Inspecting runtime objects

REANA labels the Kubernetes objects that it creates to run workflows, so that
administrators can find all objects of a workflow, of a user or of a REANA
instance.

## Labels

| Label                        | Value                                                      | Objects                               |
| ---------------------------- | ---------------------------------------------------------- | ------------------------------------- |
| `reana.io/workflow-uuid`     | UUID of the workflow                                       | batch, job, session, Dask             |
| `reana.io/user-uuid`         | UUID of the owner of the workflow                          | batch, job, session, Dask             |
| `reana.io/job-uuid`          | UUID of the REANA job                                      | job                                   |
| `reana.io/runtime`           | `batch`, `job`, `session`, `dask` or `validation`          | batch, job, session, Dask, validation |
| `app.kubernetes.io/instance` | component prefix of the REANA instance, by default `reana` | batch, job, session, Dask, validation |

The values of `reana.io/runtime` denote:

- `batch`: the Kubernetes Job and pod of the workflow engine and job controller
  of a workflow;
- `job`: the Kubernetes Jobs and pods of the user jobs of a workflow;
- `session`: the Deployment, pod, Service, Ingress and Secret of an interactive
  session;
- `dask`: the DaskCluster, DaskAutoscaler, dashboard Ingress and Middleware and
  NetworkPolicy of a Dask cluster, as well as the DaskWorkerGroups,
  Deployments, pods and Services that the Dask operator creates for it;
- `validation`: the Kubernetes Jobs and pods that validate workflow
  specifications, and their NetworkPolicy.

The `user-list` command shows the UUIDs of users:

```console
$ kubectl exec deployment/reana-server -- flask reana-admin user-list \
    --email john.doe@example.org
```

## Examples

Run the commands below in the namespace of the REANA runtime pods.

List all runtime objects of a workflow:

```console
$ kubectl get jobs,pods,deployments,services,ingresses,secrets,networkpolicies,daskclusters,daskworkergroups,daskautoscalers,middlewares \
    -l reana.io/workflow-uuid=<workflow-uuid>
```

The `daskclusters`, `daskworkergroups` and `daskautoscalers` resources exist
only when Dask is enabled, and `middlewares` only when Traefik is enabled;
leave out the others.

List the pods of all user jobs of a user:

```console
$ kubectl get pods -l reana.io/runtime=job,reana.io/user-uuid=<user-uuid>
```

Show the logs of a REANA job:

```console
$ kubectl logs -l reana.io/job-uuid=<job-uuid>
```

List the interactive sessions of one REANA instance when several instances share
a cluster:

```console
$ kubectl get pods -l reana.io/runtime=session,app.kubernetes.io/instance=reana
```
