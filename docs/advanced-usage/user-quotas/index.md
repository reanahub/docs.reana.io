# User quotas

Since
[REANA 0.8.0](https://blog.reana.io/posts/2021/release-0.8.0/#cpu-and-disk-quota-accounting),
the cluster administrators have a possibility to set user quotas to limit the
amount of disk space and CPU time available to execute workflows. This page
explains how to inspect your limits and manage their use.

## Check quota limits and usage

User quotas are optional features of REANA which may or may not be enabled in
your cluster. You can check which resources are available in your cluster:

```console
$ reana-client quota-show --resources
cpu
disk
```

You can check the limits imposed by the cluster administrator as follows:

```console
$ reana-client quota-show --resource disk --report limit -h
500 GiB
$ reana-client quota-show --resource cpu --report limit -h
10000h
```

As you can see, this particular REANA example instance imposes a limit of 500
GiB on your disk usage, while the total runtime for all your workflows is
limited to 10000 hours.

!!! note
    It might also happen that no limits are enforced on a given resource.
    In this case, `reana-client` will report `No limit` when showing the quota
    limit.

You can also inspect your current usage of the resources as follows:

```console
$ reana-client quota-show --resource disk -h
180 GiB out of 500 GiB used (36%)
$ reana-client quota-show --resource cpu -h
120h out of 10000h used (1%)
```

The usage of the resources is also displayed on the profile page of the web UI,
which you can access by clicking on the person-shaped icon in the top-right
corner of the web interface:

!["Your quota" section of the profile page](/images/ui-profile-your-quota.png)

!!! note
    If the _"Your quota"_ section is not present on your profile page, it
    means that the cluster administrators did not enable the user quotas feature on
    this REANA instance.

## Renewable CPU quotas

As of REANA 0.95 release series, some deployments track CPU usage inside
recurring quota periods, for example every three months, instead of over the
whole lifetime of your account. This renewable-quota mechanism currently
applies only to CPU quotas.

When renewable CPU quotas are enabled, the profile page shows the current
CPU quota period together with your CPU usage. The start of each period is
derived from your account creation time and from the period length chosen
by the administrators.

!["CPU quota period on the profile page"](/images/ui-profile-cpu-quota-period.png){.screenshot-browser-mockup}

If the administrators change your CPU quota period, the new period start is
stored immediately. However, the displayed CPU usage is recalculated only during
the next quota usage update cycle. Until then, the usage number may still
reflect the previous period.

## What to do when quotas are exceeded

If you exceed your user quota of one of the resources, you will not be able to
execute any new workflow until the resource usage will be back under the allowed
limit. In particular, if you have exceeded your CPU quota, there is nothing you
can do except asking the administrators of your REANA instance to increase your
CPU quota limit. However, if you have consumed all the available disk space, you
can prune the workspaces of your past workflows, or remove their largest files,
to get your disk space usage under quota limits.

### Find workflows consuming the most disk space

Using the command line, you can make the `reana-client list` command also
include the disk usage numbers for each workflow run by means of the
`--include-workspace-size` option, and have the list sorted by the most
disk-space-consuming workflows first:

```console
$ reana-client list --include-workspace-size --sort size
NAME                      RUN_NUMBER   CREATED               STARTED               ENDED                 STATUS     SIZE
reana-demo-root6-roofit   2            2022-05-30T12:50:46   2022-05-30T12:50:58   2022-05-30T12:51:13   finished   180224
reana-demo-helloworld     1            2022-05-30T11:59:48   2022-05-30T12:00:00   2022-05-30T12:00:15   finished   12288
reana-demo-helloworld     2            2022-05-30T13:10:02   2022-05-30T13:10:14   2022-05-30T13:10:29   finished   -
```

A dash means that the disk usage of the workflow is not known yet. Depending on
the configuration of your REANA instance, disk usage may be measured only
periodically, for example once a day, so recent workflows may show a dash until
the next measurement. In the JSON output of
`reana-client list --include-workspace-size --json`, unknown disk usage is
`null`.

Using the web interface, you can go to REANA's homepage and select the _"Highest
disk usage"_ option in the _"Sort by"_ dropdown menu:

![Sort workflows by "Highest disk usage"](/images/ui-sort-by-most-disk-quota-used.png)

Workflows will then appear in decreasing order of disk usage: the heaviest
workflows will be at the top of the list.

### Prune the workspace

The best way to free disk space is the `reana-client prune` command. This
command deletes all the files from the workspace of the specified workflow that
are not declared in your `reana.yaml` as either input or output files. The
workflow keeps its status and its logs, as well as its declared inputs and
outputs, such as the final plots. Most of the other files can be recreated by
running the workflow again.

!!! warning

    Pruning permanently deletes files from the workspace shared by the
    selected run and its restarts. Before pruning, please check the inputs
    and outputs declared in the specification of the selected run, and
    download any other files you want to keep.

For example, with the following content:

```console
$ cat reana.yaml
...
outputs:
  files:
    - statanalysis/fitresults/limit.png
```

running the `prune` command:

```console
$ reana-client prune -w reana-demo-root6-roofit
The workspace has been correctly pruned.
```

would delete all files except for the declared inputs and
`statanalysis/fitresults/limit.png`.

Note that you can use the command-line options `--include-inputs` and
`--include-outputs` to instruct REANA to optionally remove your declared inputs
and outputs as well.

Using the web interface, find the workflow you want to prune, click on the
three dots on the right to open the dropdown menu, and select _"Prune
workspace"_.

### Find and delete large files

Once you have identified the heaviest workflows, you can also find which are the
largest files in their workspaces.

Using the command line, you can use `reana-client` together with `sort`:

```console
$ reana-client ls -w reana-demo-root6-roofit.2 | sort -n -r -k 2
results/data.root   154453   2022-05-30T12:50:59
results/plot.png    15450    2022-05-30T12:51:06
code/gendata.C      1937     2022-05-30T12:50:46
code/fitdata.C      1648     2022-05-30T12:50:46
NAME                SIZE     LAST-MODIFIED
```

If some of the files are not important anymore, they can be deleted:

```console
$ reana-client rm results/data.root -w reana-demo-root6-roofit.2
File results/data.root was successfully deleted.
154453 bytes freed up.
```

Using the web interface, open the details page of the workflow, move to the
_"Workspace"_ tab and click on _"Size"_ to sort the files in ascending or
descending order of size:

![Sort the files in the workspace by decreasing "Size"](/images/ui-workspace-sort-by-size.png)

You can then proceed to deleting discovered large unnecessary files using the
command-line client as above.

### Delete workflows

If a workflow was a mistake and you do not want to see it again, you can delete
it. Please do so sparingly: pruning keeps your workflow with its status, logs,
inputs and outputs, while deleting removes all its files and hides it from the
list of your workflows. Restarted runs of a workflow share the same workspace,
whose files are removed once the last of these runs is deleted:

```console
$ reana-client delete -w reana-demo-root6-roofit.2
reana-demo-root6-roofit.2 has been deleted
```

Using the web interface, find the workflow you want to delete, click on the
three dots on the right to open the dropdown menu, and select _"Delete
workflow"_:

!["Delete workflow" menu option](/images/ui-delete-workflow.png)

Please download any files you want to keep before confirming the deletion.
