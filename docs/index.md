# RNA Zoo

RNA Zoo runs 23 RNA deep learning models from one command line. You give it sequences, variants
or ribosome profiling data, and it returns each model's predictions, for example translation
efficiency, 3D structure or the effect of a variant on splicing.

You do not install the models. Each one comes as a container image that holds its code and its
trained weights, and a Nextflow pipeline starts the image, hands it your file and collects the
results. You need Nextflow and either Docker or Singularity. The images are built for x86-64
processors (Intel or AMD), and RNA Zoo is tested on Linux.
[Installation](getting-started/installation.md) lists the requirements and the disk space the
images take.

These pages describe release 1.0.4, and the
[file of pinned images](getting-started/installation.md#running-a-fixed-release) that the `main`
branch adds to it.

## Start from what you have

[Choosing a model](models/overview.md#choosing-a-model) has a table that starts from the data
you have, whether sequences, variants or ribosome profiling data. It names the model for each
case and says what to check before you run it. For embeddings,
[Which foundation model](models/overview.md#which-foundation-model) helps you choose among the
ten foundation models.

## What's included

The 23 models fall into six tracks: 13 task-specific models and 10 foundation models (the nine
in the RNA foundation models track, and SpliceBERT). The [model overview](models/overview.md)
lists what each model predicts, its input, the device it runs on and its license.

| Track | Models |
|-------|--------|
| Translation | [RiboNN](models/RiboNN.md), [Riboformer](models/Riboformer.md), [RiboTIE](models/RiboTIE.md), [TranslationAI](models/TranslationAI.md), [Saluki](models/Saluki.md), [CodonTransformer](models/CodonTransformer.md) |
| RNA foundation models | [RNA-FM](models/RNAFM.md), [RiNALMo](models/RiNALMo.md), [ERNIE-RNA](models/ERNIERNA.md), [Orthrus](models/Orthrus.md), [HydraRNA](models/HydraRNA.md), [RNAErnie](models/RNAErnie.md), [PlantRNA-FM](models/PlantRNAFM.md), [CaLM](models/CaLM.md), [mRNABERT](models/mRNABERT.md) |
| RNA structure | [RhoFold+](models/RhoFold.md), [SPOT-RNA](models/SPOTRNA.md), [DRfold2](models/DRfold2.md) |
| RNA modification | [MultiRM](models/MultiRM.md) |
| Splicing | [Pangolin](models/Pangolin.md), [SpliceAI](models/SpliceAI.md), [SpliceBERT](models/SpliceBERT.md) |
| mRNA design | [UTR-LM](models/UTRLM.md) |

A foundation model returns an [embedding](embeddings.md) of each sequence instead of a
prediction: one vector per sequence, and with `--<model>_per_token` one per token. All but
SpliceBERT can also train a predictor on your own labels ([Fine-tuning](finetuning.md)).

## How it runs

- You choose models by giving them input. A model runs only when its input parameter is set,
  for example `--rnafm_input my_sequences.fa`. One command can run one model, or several in
  parallel.
- Each model has its own image, `ghcr.io/ericmalekos/rnazoo-<name>`. The weights are inside it,
  so once the image has been pulled nothing more is downloaded at run time.
- Every command names an engine and a device in `-profile`: `docker` or `singularity`, and
  `gpu` or `cpu`. Most models have a GPU image and a smaller CPU image. Orthrus, HydraRNA and
  DRfold2 need a GPU, and under `cpu` they are skipped.

## Quick start

From the cloned repository, with Nextflow and Docker installed
([Installation](getting-started/installation.md)):

```bash
# Test run: 19 models on the test inputs in tests/data/
nextflow run main.nf -profile test,docker,cpu

# One model on your own FASTA
nextflow run main.nf -profile docker,cpu --rnafm_input my_sequences.fa
```

The test run downloads the CPU images of all 19 models, about 30 GB. The second command
downloads one image. If the machine has an NVIDIA GPU, change `cpu` to `gpu` in the profile.

Where to go next:

- [Quick start](getting-started/quickstart.md) walks through a first run with one small model:
  the command, what it prints and where the result is.
- [Run on a cluster](getting-started/cluster.md) is for Singularity or Apptainer and a job
  scheduler.
- [Run without Nextflow](direct-docker.md) starts an image with a plain `docker run`.
- [Troubleshooting](troubleshooting.md) says how to read a failed run and lists known failures
  by the message they print.

## License

The RNA Zoo pipeline code is released under the MIT License. Each model keeps its own terms for
its code, weights and container image, listed in the [model overview](models/overview.md#licenses)
and on its page: some forbid commercial use, and for some the weights carry no license
statement, which leaves their use unclear. Please cite RNA Zoo
([CITATION.cff](https://github.com/ericmalekos/RNA-Zoo/blob/main/CITATION.cff)) and the paper of
every model you run.

## Citing and getting help

`CITATION.cff` has no DOI, and the repository has version tags but no archived release, so state
the version you ran when you cite RNA Zoo. The paper of each model is linked in the last column
of the [license table](models/overview.md#licenses).

To report a problem or ask a question, open an issue in the
[issue tracker](https://github.com/ericmalekos/RNA-Zoo/issues). The
[changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md) lists what each
release changed, including changes to a model's output that make older results worth
recomputing.
