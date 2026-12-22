# Slurm

Slurm is a specialized workload management system for high performance
computing jobs and it is supported by REANA alongside primary job execution
backend Kubernetes and HTCondor.

## Authentication

In order to use the CERN Slurm cluster for your REANA jobs, you first need to
have access to the [CERN Slurm Linux HPC resource](https://batchdocs.web.cern.ch/linuxhpc/index.html).
Please find more information about how to get access there.

The authentication between REANA cluster and CERN Slurm compute backend happens
on the basis of Kerberos authentication. Please [generate your keytab](../../access-control/kerberos/index.md#generating-keytab-file)
and [upload your secrets](../../access-control/kerberos/index.md#uploading-secrets).

## Specifying compute backend

You can decide which steps of your workflows will be run on Kubernetes and which
steps will be dispatched to the CERN Slurm cluster by setting the `compute_backend`
workflow hint accordingly. Please use `slurmcern` if you would like to dispatch
some jobs to the CERN Slurm compute backend. You can consult the [Examples](.#examples)
section below about how to do this for your CWL, Serial, Snakemake, Yadage workflows.

## Specifying environment

The Slurm jobs run in a containerised compute environment using
[Apptainer](../../containers/apptainer/index.md), formerly known as Singularity. There
are three ways to specify the desired computing environment for your job:

- If you are using a Docker container image in your workflow step, REANA will
  automatically convert the image into an Apptainer SIF image before submitting
  the job. This is fully transparent.
- You can also specify your own Apptainer SIF image. You have to upload it into
  your workspace before starting the workflow.
- You can also use [unpacked container images distributed through CVMFS](https://cvmfs.readthedocs.io/en/latest/cpt-containers/#using-unpackedcernch).

Note that REANA caches the converted SIF images under `.reana/sif-cache` in
your Slurm home directory, so that the same image reference is converted only
once and is then reused by all your workflows. The cache is not expired
automatically, and mutable image tags such as `latest` are converted on first
use and are not refreshed afterwards. For reproducible runs, use stable image
tags that are never overwritten. If you would like to reclaim space, or to
force a fresh conversion of an image, you can remove the corresponding cached
files, provided that none of your REANA Slurm jobs are queued or running at
that moment. Any missing image will be converted again during the next job
submission.

Please see the [Examples](.#examples) section below that will provide concrete
examples for each of these techniques.

## Specifying Slurm parameters

If you would like to specify a concrete Slurm partition to use or a concrete
Slurm timeout limit, you can provide additional workflow hints called
`slurm_partition` (default is `photon`) and `slurm_time` (default is 60 minutes).
The available Slurm partition values are listed in [CERN Linux HPC resources](https://batchdocs.web.cern.ch/linuxhpc/resources.html)
documentation page. Please see the [Examples](.#examples) section below for some
concrete examples.

The `slurm_time` value is either a number of minutes, such as `'90'`, or one of
the other [Slurm time formats](https://slurm.schedmd.com/sbatch.html#OPT_time),
such as `'2:00:00'` for two hours or `'1-12'` for one day and twelve hours.
Please write the value in quotes. Note that Slurm stops the jobs that exceed
their time limit.

## Accessing workspace files

Slurm jobs find the workspace files at the same path as Kubernetes jobs, which
is also the value of the `REANA_WORKSPACE` environment variable. On the Slurm
cluster itself, REANA keeps these files by default under the same path
relative to your Slurm home directory, for example
`~/var/reana/users/<user-id>/workflows/<workflow-id>`, and mounts this
directory at the workspace path in the job's container.

## Handling large files

The CERN Slurm cluster does not share a common filesystem with the REANA
cluster. REANA therefore transfers the workflow workspace files to the Slurm
cluster before each Slurm job starts, and transfers the workspace content back
to REANA after each Slurm job finishes, so that subsequent workflow steps,
which may run on other compute backends such as Kubernetes, can seamlessly
access the produced results.

Note that this transfer concerns the whole workspace and happens for every
Slurm step of the workflow. If your computations produce large intermediate
temporary files, it is therefore advisable to keep them out of the workspace,
and to pass them between steps only as file path references, using either the
Slurm cluster filesystem, if the subsequent steps run on Slurm as well, or an
external storage system such as EOS, if the subsequent steps run on other
compute backends. This will keep the workspace small and the workspace
transfers fast. Ideally, the workspace should contain only the workflow inputs
and the final results that you would like REANA to preserve.

## Examples

The following **CWL** workflow specification will dispatch the first `gendata`
step of the [RooFit demo example](https://github.com/reanahub/reana-demo-root6-roofit)
to the CERN Slurm compute backend, using a regular **Docker image** for the job environment:

```yaml hl_lines="6"
  ...
  steps:
    gendata:
      hints:
        reana:
          compute_backend: slurmcern
      run: gendata.cwl
      in:
        gendata_tool: gendata_tool
        events: events
      out: [data]
```

The following **Serial** workflow specification will dispatch the first `gendata`
step of the [RooFit demo example](https://github.com/reanahub/reana-demo-root6-roofit)
to the CERN Slurm compute backend, using a **custom Apptainer image** called `myimage_1_0.sif` from the workspace:

```yaml hl_lines="5 9 10"
  ...
  inputs:
    files:
      ...
      - myimage_1_0.sif
  ...
  steps:
    - name: gendata
      environment: 'myimage_1_0.sif'
      compute_backend: slurmcern
      commands:
        - mkdir -p results && root -b -q 'code/gendata.C(${events},"${data}")'
```

The following **Snakemake** workflow specification will dispatch the first `gendata`
step of the [RooFit demo example](https://github.com/reanahub/reana-demo-root6-roofit)
to the CERN Slurm compute backend, using a particular **Apptainer image from CVMFS unpacked image area**:

```yaml hl_lines="10 12"
  ...
  rule gendata:
      input:
          gendata_tool=config["gendata"]
      output:
          "results/data.root"
      params:
          events=config["events"]
      container:
          "/cvmfs/unpacked.cern.ch/registry.hub.docker.com/rootproject/root:6.26.00-ubuntu20.04"
      resources:
          compute_backend="slurmcern"
      shell:
          "mkdir -p results && root -b -q '{input.gendata_tool}({params.events},\"{output}\")'"
```

The following **Yadage** workflow specification will dispatch the first `gendata`
step of the [RooFit demo example](https://github.com/reanahub/reana-demo-root6-roofit)
to the CERN Slurm compute backend, using a **custom Slurm partition** called `phodev`
and a **custom Slurm timeout** of five minutes:

```yaml hl_lines="14 15 16"
  ...
  stages:
    - name: gendata
      dependencies: [init]
      scheduler:
        ...
        step:
          ...
          environment:
            environment_type: 'docker-encapsulated'
            image: 'docker.io/reanahub/reana-env-root6'
            imagetag: '6.18.04'
            resources:
              - compute_backend: slurmcern
              - slurm_partition: 'phodev'
              - slurm_time: '5'
```
