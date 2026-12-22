# Run on a cluster

A shared cluster usually has Singularity or Apptainer in place of Docker, and a job scheduler
such as SLURM. RNA Zoo runs there with two changes to the commands on the other pages. Write
`singularity` where they say `docker`, and tell the scheduler what each job may use, because
RNA Zoo itself asks only for CPUs.

You need Nextflow and a clone of the repository ([Installation](installation.md)), and you run
the commands from inside the clone.

## A first run with Singularity

Choose a directory with room for the images, on a filesystem that the compute nodes can read,
and run one small model:

```bash
export NXF_SINGULARITY_CACHEDIR=/path/to/rnazoo_images
nextflow run main.nf -profile singularity,cpu --multirm_input tests/data/multirm_test.fa
```

Nextflow downloads the MultiRM image (1.1 GB), converts it to a file in that directory and runs
MultiRM on a 94-nt test sequence. The run has worked when the line for `RNAZOO:MULTIRM` ends in
a check mark and `results/multirm/multirm_out/predicted_sites.tsv` exists. It lists four
predicted modification sites.

This command runs the model on the machine where you typed it. That is fine for a test of a few
seconds on a login node. For real data, see [Use the scheduler](#use-the-scheduler).

The `singularity` profile mounts the folders of your input files and the task's directory, so
you write no bind options. It also keeps Python from loading packages out of your home folder
(`PYTHONNOUSERSITE=1`), sends the caches of the model libraries to `/tmp` in the container, and
with `gpu` passes `--nv`.

Release 1.0.4 was tested with Singularity (singularity-ce 3.10.3).

## Get the images

Nextflow pulls an image and converts it to a file the first time a model needs it. It does
this on the machine where the `nextflow` command runs, before it starts the task. The tasks
themselves download nothing, because the weights are inside the image. So the compute nodes
need no internet access, as long as they can read the directory with the image files.

Set `NXF_SINGULARITY_CACHEDIR` once, for example in your shell profile, and every run reuses
the same files. Without it, Nextflow keeps the images in `work/singularity/` of the folder you
run from, where they are lost when you delete `work/`.

On the cluster where release 1.0.4 was tested, pulling and converting took 2 to 7 minutes for a
`-cpu` image and 6 to 16 minutes for a GPU image or ERNIE-RNA's. The 19 images of the `test`
profile took 72 minutes, one after another. They are 28 GB as image files, against a download
of about 30 GB, because a converted file is about as large as the compressed image or somewhat
smaller. To have the images in place before the first run, or when Nextflow itself will run
where there is no internet access, fetch them by hand:

```bash
export NXF_SINGULARITY_CACHEDIR=/path/to/rnazoo_images
mkdir -p "$NXF_SINGULARITY_CACHEDIR"
for img in multirm-cpu rnafm-cpu; do
  singularity pull --name "$NXF_SINGULARITY_CACHEDIR/ghcr.io-ericmalekos-rnazoo-${img}-latest.img" \
      "docker://ghcr.io/ericmalekos/rnazoo-${img}:latest"
done
```

Put the images you need in the list. [Installation](installation.md#container-images) names the
image of every model for the `cpu` and the `gpu` profile.

- Nextflow looks for a file named after the image address, with every `/` and `:` replaced by
  `-` and `.img` at the end, as in the loop above. If the name differs, Nextflow does not find
  the file and pulls the image again.
- The sizes on the Installation page apply to the image files too: about 32 GB for the 20
  images of the `cpu` profile and 98 GB for the 23 of the `gpu` profile. While it pulls,
  Singularity also fills its own cache
  (`~/.singularity/cache` unless you set `SINGULARITY_CACHEDIR`) and a temporary directory
  (`/tmp` unless you set `SINGULARITY_TMPDIR`). One pull left 1.7 GB in that cache for an image
  file of 0.9 GB. Point both at a disk with room if your home folder has a quota. Apptainer
  calls them `APPTAINER_CACHEDIR` and `APPTAINER_TMPDIR`.
- [Training heads on saved embeddings](../finetuning.md#train-on-saved-embeddings) runs in
  `rnazoo-finetune-head`, under either device. Add `finetune-head` to the list if you will use
  it.

`NXF_SINGULARITY_LIBRARYDIR` names a second directory of image files. Nextflow looks there
first and never writes to it, which suits a folder of images that a whole group shares.
`NXF_OFFLINE=true` keeps Nextflow from trying to reach the network for anything else.

With the pinned file of a [fixed release](installation.md#running-a-fixed-release), each image
address ends in a digest, so Nextflow looks for another file name,
`ghcr.io-ericmalekos-rnazoo-<name>@sha256-<digest>.img`, with the digest written out in full.
You can pull an image to that name by hand, but it is less error-prone to start the pinned run
once where there is internet access and let Nextflow pull the images it names.

## Use the scheduler

RNA Zoo's own configuration asks for `--task_cpus` CPUs per task (4 unless you change it) and
for nothing else. It names no scheduler, no memory and no time limit. So unless you add those,
every task runs on the node where you started Nextflow. There are two ways to hand the work to
the scheduler.

### One job per task

Give Nextflow a small configuration file, and it submits each model as its own job and waits
for it. This file and command ran release 1.0.4 on a SLURM cluster:

```groovy
// slurm.config
process {
    executor = 'slurm'
    queue    = 'short'
    memory   = '8 GB'
    time     = '30m'
}
```

```bash
nextflow -c slurm.config run main.nf -profile singularity,cpu \
    --rnafm_input tests/data/rnafm_test.fa --outdir results
```

Nextflow submitted RNA-FM as one SLURM job with 4 CPUs, 8 GB of memory, a limit of 30 minutes
and the partition `short`. The job finished in 19 seconds and the embeddings were in
`results/rnafm/rnafm_out/`. For your own runs, change these settings:

- `queue` is the name of a partition on your cluster.
- `memory` and `time` are the request of every task. The values above suit the two test
  sequences and little more. If you leave them out, each job gets your cluster's defaults. On
  the test cluster those were 4 GB per CPU and 10 minutes, and a task that needs more than
  either is killed. Set both.
- `--task_cpus` on the command line sets the CPUs that each job requests.

A task that needs more memory than its job was given is killed by the scheduler. Nextflow then
reports
[exit status 137](../troubleshooting.md#exit-status-137-and-the-error-output-ends-in-killed)
and does not say "memory", but the scheduler's record of the job does (with SLURM, the state
`OUT_OF_MEMORY` in `sacct`). Raise `memory` and run the command again with `-resume`.

To give one model more than the others, use Nextflow's `withName:` selector with the name of
the process. That is the model's name in capitals, as the screen shows it after `RNAZOO:`, for
example `RHOFOLD`. The fine-tuning processes are named `<MODEL>_FINETUNE` and
`<MODEL>_FINETUNE_FROM_EMB`. The
[Nextflow documentation](https://docs.seqera.io/nextflow/executor) describes the settings of
SLURM and of the other schedulers it supports.

Nextflow keeps running on the node where you started it until the last job has ended. Start it
so that it survives a closed terminal, in `tmux` or `screen`, or with `-bg`.

### One job that runs everything

The other way is to put the `nextflow run` command in a job script of your own and submit that.
Every task then runs inside this one job, so its request must cover the CPUs, memory and time of
all the models in the command, and the GPU if you use `-profile singularity,gpu`. This suits a
single model, or a cluster where jobs may not submit jobs.

Inside a job, tell Nextflow how much it may use. It plans with the CPUs and memory it detects
on the node, which is not always what the job was given. A configuration like this one,
passed with `-c`, was used for the tests of release 1.0.4:

```groovy
// local.config: the size of the job
executor {
    cpus   = 8
    memory = '48 GB'
}
```

With `--task_cpus 4` and 8 CPUs, Nextflow then runs two models at a time.

In a job's log Nextflow writes the list of processes again at every update, and each line ends
in a check mark once its task is done. The exit status of the `nextflow` command says whether
the run passed. With `-ansi-log false` the log is shorter: one `Submitted process` line per task
and no check marks.

### How large a request

RNA Zoo runs one task per model, and the whole input file goes to that task, so the time limit
has to cover the whole file. To spread one model over several jobs, split the input file
yourself and run each part with its own `--outdir`.

Memory and time depend on the model, the length of the sequences and their number, and only a
few model pages give measured values ([RhoFold+](../models/RhoFold.md) and
[DRfold2](../models/DRfold2.md) do). So before you submit a large run, run a small part of your
data with `-with-trace trace.txt` added to the command, and read the columns `realtime` and
`peak_rss` of `trace.txt`, which hold each task's run time and its peak memory.

Leave `-with-trace` off when you train heads on saved embeddings, because that task then stops
([Troubleshooting](../troubleshooting.md#command-ps-required-by-nextflow-to-collect-task-metrics-cannot-be-found)).

## GPUs

`-profile singularity,gpu` selects the GPU images and passes `--nv` to Singularity. The request
for a GPU must come from you, because RNA Zoo does not ask the scheduler for one. If you run
everything in one job, request the GPU in the job script. If Nextflow submits the jobs, set a
GPU partition as `queue` and pass your cluster's option for requesting a GPU through Nextflow's
`clusterOptions` setting. Set both for the whole run, in the `process` block. A selector on RNA
Zoo's process labels would miss most models, because only Orthrus and HydraRNA carry a GPU
label.

Release 1.0.4 has not been run on a GPU through a scheduler configuration, so no file is shown
here.

A `cpu` run that lands on a node with GPUs uses the CPU images and the CPU. Releases before
1.0.3 failed there for RhoFold+.

## Disk and where to launch

Nextflow writes `work/` and `.nextflow/` into the folder you launch from, and RNA Zoo copies the
results from `work/` to `--outdir`. Each job runs in its own directory under `work/`, so:

- Launch from a folder on a filesystem that every compute node can see. Scratch space that
  exists on one node only does not work. The same holds for your input files, the image
  directory and `--outdir`. `-w /shared/path/work` puts `work/` somewhere else.
- Expect `work/` to hold a second copy of every output. Inputs are linked, not copied.
  Riboformer and RiboTIE are the exceptions, and copy their input folder into the task's
  directory. When a run has finished and you will not resume it, you can delete `work/`.
- After a failed or killed job, add `-resume` from the same folder. Nextflow reuses the tasks
  that had finished and submits no job for them
  ([If a run stops](../troubleshooting.md#if-a-run-stops)).

## Check the setup

The Singularity test profile of
[Check the installation](installation.md#check-the-installation) runs five models:

```bash
nextflow run main.nf -profile test_singularity,singularity,cpu
```

With the images in place, the five models took about two minutes on 8 CPU cores when release
1.0.4 was checked. `-profile test,singularity,cpu` runs the 19-model test with Singularity.

Both commands run the models on the machine where you start them, so on a cluster run them
inside a job, or add `-c slurm.config` after `nextflow`, as above. The five-model test passed
that way with the file above. For the 19-model test, raise `memory` in that file first. On the
test data the peaks were about 10 GB for RiboTIE, 7 to 8 GB for the fine-tuning of RiboNN, 5 GB
for RiNALMo and at most 2.3 GB for every other task.

Two harmless things you may notice are described under
[Troubleshooting](../troubleshooting.md): a `SINGULARITYENV_HOME` warning at the top of every
task log, and last-digit differences between CPU types, for example between a login node and a
compute node.
