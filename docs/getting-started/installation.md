# Installation

To run RNA Zoo you install Nextflow, make sure a container engine is available and download the
pipeline. The models are not installed. Each one is downloaded as a container image the first
time you run it. The images are large, so check the disk space below before you start.

## Requirements

- **A machine with an x86-64 processor (Intel or AMD).** Every image is built for `linux/amd64`
  and for no other platform, and RNA Zoo is developed and tested on Linux. On a Mac with Apple
  silicon, Docker has to emulate an x86-64 processor to run the images, which has not been
  tested.
- **[Nextflow](https://docs.seqera.io/nextflow/install) 23.04.0 or later.** Release 1.0.4 was
  tested with Nextflow 26.04 and 26.10. Nextflow 26.04 needs Java 17 or later, and its
  installation page says how to get it.
- **Docker, or Singularity or Apptainer.** On a shared cluster you will usually have Singularity
  or Apptainer and no Docker. In that case read [Run on a cluster](cluster.md) after this page.
- **Disk space for the images you will use.** A CPU image is a download of 0.6 to 3.1 GB, and a
  GPU image of 2.7 to 8.6 GB. ERNIE-RNA has a single image of 5.7 GB.
  [Container images](#container-images) lists every size.
- **For GPU runs, an NVIDIA GPU.** With Docker you also need the
  [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html),
  because the `gpu` profile starts containers with `--runtime=nvidia`, and the toolkit provides
  that runtime. With Singularity, the `gpu` profile passes `--nv` instead.

Orthrus, HydraRNA and DRfold2 run only on a GPU. The other 20 models also run on the CPU.

## Install Nextflow

```bash
curl -s https://get.nextflow.io | bash
sudo mv nextflow /usr/local/bin/
```

Without root, for example on a cluster, move `nextflow` to any folder on your `PATH` in place of
`/usr/local/bin/`. Or install it with conda:

```bash
conda install -c bioconda nextflow
```

## Get the pipeline

```bash
git clone https://github.com/ericmalekos/RNA-Zoo.git
cd RNA-Zoo
```

The clone holds the pipeline and the small test inputs in `tests/data/`. The commands on this
site are run from inside it. A clone follows the `main` branch. To run one release and its exact
images instead, see [Running a fixed release](#running-a-fixed-release).

## Check the installation

Run the test profile that fits your machine. Each one runs a set of models on the test inputs
in `tests/data/`:

```bash
# With an NVIDIA GPU: 21 models
nextflow run main.nf -profile test_gpu,docker,gpu

# Without one: 19 models on the CPU images
nextflow run main.nf -profile test,docker,cpu

# With Singularity or Apptainer: five models
nextflow run main.nf -profile test_singularity,singularity,cpu
```

The first run downloads the image of every model it tests, and that is most of the wait: about
30 GB for `test`, about 84 GB for `test_gpu` and about 7 GB for `test_singularity`. If that is
more than you want for a first check, run one model as the [Quick start](quickstart.md) does.
Its image is 0.6 GB.

Every process should finish with a check mark: 21 for `test` (the 19 models, and the fine-tuning
of RiboNN and of UTR-LM), 23 for `test_gpu` and five for `test_singularity`. `test` then ends
with a summary whose last line is `Succeeded   : 21`. When the output goes to a file, as in a
batch job, Nextflow writes the list of processes again at every update, so read the last copy,
or the exit status of the command. The outputs land in `results_test/`, in the
folder you ran the command from. With the images already on the machine, `test` took 7 minutes
on 8 CPU cores when release 1.0.4 was checked.

A passing test shows that each model's image starts on your machine, reads its input and writes
its output files. It does not compare the values in those files with expected ones.

RhoFold+ is left out of `test` because it is slow on the CPU, and HydraRNA and DRfold2 are in
no test profile. `test_singularity` covers five models, but Singularity is not limited to them.
`-profile test,singularity,cpu` runs the 19-model test with it.

If a process fails, [Troubleshooting](../troubleshooting.md#if-a-run-stops) shows where to look
and lists known failures.

## Profiles

A profile is a named set of settings that you choose with `-profile`. An RNA Zoo command
combines two or three of them, separated by commas and with no spaces: one for the container
engine, one for the device, and optionally a test profile in front, for example
`-profile test,docker,cpu`.

| Profile | Effect |
|---------|--------|
| `docker` | Run the images with Docker |
| `singularity` | Run the images with Singularity or Apptainer |
| `gpu` | GPU images, with the GPU passed to the containers |
| `cpu` | CPU images; GPU-only models are skipped with a warning |
| `test` | Test inputs from `tests/data/` for 19 models (all but Orthrus, HydraRNA, RhoFold+ and DRfold2), and RiboNN and UTR-LM fine-tuning |
| `test_gpu` | `test` plus RhoFold+ and Orthrus |
| `test_singularity` | Test inputs for five models (RiboNN, RNA-FM, SpliceBERT, MultiRM, UTR-LM) |
| `test_finetune`, `test_finetune_from_emb`, `test_finetune_classify` | Fine-tuning tests; see [Fine-tuning](../finetuning.md#test-profiles) |

Always give `gpu` or `cpu`. With neither, the pipeline uses the GPU images but passes no GPU to
them.

## Container images

The images are on GitHub Container Registry as `ghcr.io/ericmalekos/rnazoo-<name>`. Nextflow
pulls the images of the models you run when it first needs them, so pulling ahead is optional.
With Singularity, Nextflow also converts each image to a file on first use. Set
`NXF_SINGULARITY_CACHEDIR` to a directory with space to keep the converted images for later
runs. [Run on a cluster](cluster.md#get-the-images) has the details.

The `gpu` profile uses the CUDA images, `rnazoo-<name>`. The `cpu` profile uses the smaller
`rnazoo-<name>-cpu`. The exceptions:

- RiboTIE's images are `rnazoo-tristan` and `rnazoo-tristan-cpu`, named after TRISTAN, the
  repository RiboTIE is installed from.
- ERNIE-RNA has one image, `rnazoo-ernierna`, for both profiles.
- Orthrus, HydraRNA and DRfold2 have only a GPU image.
- TranslationAI runs `rnazoo-translationai-cpu` under both profiles, because its command-line
  tool hides the GPU. The registry also has `rnazoo-translationai`, which no profile uses.
- [Fine-tuning on saved embeddings](../finetuning.md#train-on-saved-embeddings) runs in the
  CPU-only `rnazoo-finetune-head`.

??? note "Name and size of every image"
    Names leave out the prefix `ghcr.io/ericmalekos/rnazoo-`. Sizes are in GB, compressed, as
    the registry reports them for release 1.0.4. This is the size of the download.

    | Model | Image of the `cpu` profile | GB | Image of the `gpu` profile | GB |
    |-------|----------------------------|---:|----------------------------|---:|
    | RiboNN | `ribonn-cpu` | 1.2 | `ribonn` | 3.8 |
    | Riboformer | `riboformer-cpu` | 2.5 | `riboformer` | 4.0 |
    | RiboTIE | `tristan-cpu` | 1.4 | `tristan` | 3.9 |
    | TranslationAI | `translationai-cpu` | 0.6 | `translationai-cpu` (the same image) | 0.6 |
    | Saluki | `saluki-cpu` | 1.4 | `saluki` | 4.2 |
    | CodonTransformer | `codontransformer-cpu` | 1.5 | `codontransformer` | 4.0 |
    | RNA-FM | `rnafm-cpu` | 1.7 | `rnafm` | 4.3 |
    | RiNALMo | `rinalmo-cpu` | 3.1 | `rinalmo` | 5.6 |
    | ERNIE-RNA | `ernierna` | 5.7 | `ernierna` (the same image) | 5.7 |
    | Orthrus | none | | `orthrus` | 7.9 |
    | HydraRNA | none | | `hydrarna` | 8.6 |
    | RNAErnie | `rnaernie-cpu` | 1.0 | `rnaernie` | 3.5 |
    | PlantRNA-FM | `plantrnafm-cpu` | 0.8 | `plantrnafm` | 3.3 |
    | CaLM | `calm-cpu` | 1.1 | `calm` | 3.6 |
    | mRNABERT | `mrnabert-cpu` | 1.1 | `mrnabert` | 3.6 |
    | RhoFold+ | `rhofold-cpu` | 1.8 | `rhofold` | 4.3 |
    | SPOT-RNA | `spotrna-cpu` | 0.6 | `spotrna` | 2.7 |
    | DRfold2 | none | | `drfold2` | 4.7 |
    | MultiRM | `multirm-cpu` | 1.1 | `multirm` | 3.6 |
    | Pangolin | `pangolin-cpu` | 1.4 | `pangolin` | 3.9 |
    | SpliceAI | `spliceai-cpu` | 0.8 | `spliceai` | 3.3 |
    | SpliceBERT | `splicebert-cpu` | 0.6 | `splicebert` | 3.3 |
    | UTR-LM | `utrlm-cpu` | 2.4 | `utrlm` | 4.9 |
    | Heads on saved embeddings | `finetune-head` | 0.9 | `finetune-head` (the same image) | 0.9 |

### Pulling images ahead of time

Pull ahead if the machine will have no internet access when it runs the models, or to keep the
download out of your first run. The 23 images of the `gpu` profile add up to about 98 GB
compressed, the 20 of the `cpu` profile to about 32 GB. Layers that images share are downloaded
once. To pull a whole set, or only some of it if you shorten the list:

```bash
# Images of the gpu profile
for img in ribonn riboformer tristan translationai-cpu saluki codontransformer \
           rnafm rinalmo ernierna orthrus hydrarna rnaernie plantrnafm calm mrnabert \
           rhofold spotrna drfold2 multirm pangolin spliceai splicebert utrlm; do
  docker pull ghcr.io/ericmalekos/rnazoo-${img}:latest
done
```

```bash
# Images of the cpu profile
for img in ribonn-cpu riboformer-cpu tristan-cpu translationai-cpu saluki-cpu \
           codontransformer-cpu rnafm-cpu rinalmo-cpu ernierna rnaernie-cpu plantrnafm-cpu \
           calm-cpu mrnabert-cpu rhofold-cpu spotrna-cpu multirm-cpu pangolin-cpu \
           spliceai-cpu splicebert-cpu utrlm-cpu; do
  docker pull ghcr.io/ericmalekos/rnazoo-${img}:latest
done
```

Neither list holds `rnazoo-finetune-head`, which training heads on saved embeddings
(`--<model>_finetune_embeddings`) needs under either profile:

```bash
docker pull ghcr.io/ericmalekos/rnazoo-finetune-head:latest
```

With Singularity or Apptainer there is no `docker pull`.
[Run on a cluster](cluster.md#get-the-images) shows how to fetch the images with `singularity pull`.

### Running a fixed release

A `:latest` tag moves whenever its image is rebuilt, so the same command can run a different
image next month. To run the exact images of release 1.0.4 with that release's code, fetch the
file that pins each image to its digest and pass it to Nextflow:

```bash
curl -fsSLO https://raw.githubusercontent.com/ericmalekos/RNA-Zoo/main/conf/containers_v1.0.4.config
nextflow -c containers_v1.0.4.config run ericmalekos/RNA-Zoo -r v1.0.4 \
    -profile docker,cpu --rnafm_input input.fa
```

This works from any folder and needs no clone, because Nextflow downloads the pipeline at the
tag `v1.0.4`. `-c` takes a path on your machine, which is why the file is fetched first. Either
device works in the profile, and so does `singularity`.

To run the installation check on the fixed release, use the test profile in the same command:

```bash
nextflow -c containers_v1.0.4.config run ericmalekos/RNA-Zoo -r v1.0.4 -profile test,docker,cpu
```

About the pinned file:

- It is on the `main` branch, not in the tag. The digests exist only once the images of a
  release have been built, so the file was added in the commit after `v1.0.4`, and a checkout
  of the tag does not contain it. Its digests are those of the image tag `v1.0.4`, which every
  image on the registry carries next to `latest`.
- It fixes the images, not the code. Inside a clone,
  `nextflow -c conf/containers_v1.0.4.config run main.nf` runs the pinned images with whatever
  code the clone holds. Use the form above when the code must be the release's too. Nextflow
  keeps the code it downloads under `~/.nextflow/assets` and writes `work/` and the results in
  the folder you run from.
- A pinned run prints two messages that can be ignored
  ([Troubleshooting](../troubleshooting.md#messages-you-can-ignore)).

To run the images without Nextflow, see [Run without Nextflow](../direct-docker.md).
