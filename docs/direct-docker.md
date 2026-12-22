# Run without Nextflow

Each image holds one model, its weights and a script that reads the input, runs the model and
writes the outputs. The script is named after the model, for example `rnafm_predict.py`. A
single `docker run` is therefore enough for a quick test or a bug report, and it needs neither
Nextflow nor a clone of the repository. For larger runs, Nextflow adds parallel tasks, resuming
and file staging (see the [Quick start](getting-started/quickstart.md)).

## Common recipe

```bash
mkdir -p /path/to/output    # otherwise Docker creates it, owned by root
docker run --rm \
    -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    -v /path/to/input.fa:/data/input.fa \
    -v /path/to/output:/out \
    ghcr.io/ericmalekos/rnazoo-rnafm-cpu:latest \
    rnafm_predict.py -i /data/input.fa -o /out
```

For another model, change the image and the command ([table below](#per-model-commands)). For a
GPU, drop `-cpu` from the image name and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`,
or `--gpus all`; both need the NVIDIA Container Toolkit.

## Things to know

- **The options of the recipe.** `-u $(id -u):$(id -g)` makes the output files yours instead of
  root's. It needs `-e HOME=/tmp -e USER=$(whoami)` too, because PyTorch can fail at import when
  your user ID has no entry in the container's `/etc/passwd`. If the log appears only at the end
  when the output is piped or redirected, add `-e PYTHONUNBUFFERED=1`.
  [Troubleshooting](troubleshooting.md#running-an-image-directly) lists these by what you see.
- **The model uses every core of the machine.** The pipeline caps each task's threads at
  `--task_cpus` with environment variables such as `OMP_NUM_THREADS` (the full list is in
  `nextflow.config`). A bare `docker run` sets none, so PyTorch, TensorFlow and BLAS may start a
  thread per core. On a shared machine add, for example, `-e OMP_NUM_THREADS=4`.
- **The TensorFlow models take the whole GPU.** Started this way, the GPU images of Riboformer,
  Saluki and SpliceAI reserved about 23 GB of a 24 GB card, whatever the input. The pipeline
  sets `TF_FORCE_GPU_ALLOW_GROWTH=true`, under which they held 0.3 to 1.6 GB. Add
  `-e TF_FORCE_GPU_ALLOW_GROWTH=true` when the card is shared.

## With Singularity or Apptainer

The same scripts run with `singularity exec`. Pull the image to a file once, then bind the
input and the output folder where the recipe mounts them:

```bash
singularity pull rnafm-cpu.sif docker://ghcr.io/ericmalekos/rnazoo-rnafm-cpu:latest
mkdir -p /path/to/output
singularity exec --env PYTHONNOUSERSITE=1 \
    -B /path/to/input.fa:/data/input.fa \
    -B /path/to/output:/out \
    rnafm-cpu.sif \
    rnafm_predict.py -i /data/input.fa -o /out
```

For a GPU, pull the image without `-cpu` in its name and add `--nv`. The `-u`, `HOME` and `USER`
options of the Docker recipe are not needed, because Singularity runs the container as you.
Where it differs from Docker:

- **A Python package is missing, or the wrong version loads.** Singularity mounts your home
  folder in the container, so Python can load packages from `~/.local` in place of the image's.
  RiNALMo then stops with `No module named 'six'`. `--env PYTHONNOUSERSITE=1`, as in the
  command above, prevents it.
- **Riboformer stops with `can't open file '//data_processing.py'`.** `singularity exec` does
  not use the image's working directory, so Riboformer also needs
  `--pwd /opt/Riboformer/Riboformer`. For RiboTIE, write `--pwd /work` where the Docker
  command has `-w /work`.

## Per-model commands

These commands use the mounts of the common recipe. Image names leave out the prefix
`ghcr.io/ericmalekos/rnazoo-` and the tag `:latest`.

For 13 models the command is the recipe with another name. The CPU image is `<name>-cpu`, the
GPU image is `<name>`, and the command is:

```
<name>_predict.py -i /data/input.fa -o /out
```

| Model | `<name>` | Images |
|-------|----------|--------|
| [RNA-FM](models/RNAFM.md) | `rnafm` | CPU and GPU |
| [RiNALMo](models/RiNALMo.md) | `rinalmo` | CPU and GPU |
| [ERNIE-RNA](models/ERNIERNA.md) | `ernierna` | One image, `ernierna`, for both |
| [Orthrus](models/Orthrus.md) | `orthrus` | GPU only |
| [HydraRNA](models/HydraRNA.md) | `hydrarna` | GPU only |
| [RNAErnie](models/RNAErnie.md) | `rnaernie` | CPU and GPU |
| [PlantRNA-FM](models/PlantRNAFM.md) | `plantrnafm` | CPU and GPU |
| [CaLM](models/CaLM.md) | `calm` | CPU and GPU |
| [mRNABERT](models/mRNABERT.md) | `mrnabert` | CPU and GPU |
| [SpliceBERT](models/SpliceBERT.md) | `splicebert` | CPU and GPU |
| [RhoFold+](models/RhoFold.md) | `rhofold` | CPU and GPU |
| [DRfold2](models/DRfold2.md) | `drfold2` | GPU only |
| [MultiRM](models/MultiRM.md) | `multirm` | CPU and GPU |

The foundation models, which are the first ten rows, also take `--per-token`. Orthrus, HydraRNA
and DRfold2 have no CPU image. Run them with the GPU options.

Five models have a command of their own:

| Model | CPU image | GPU image | Command |
|-------|-----------|-----------|---------|
| [SPOT-RNA](models/SPOTRNA.md) | `spotrna-cpu` | `spotrna` | `spotrna_predict.py -i /data/input.fa -o /out --cpu 4`. On the GPU image, `--gpu 0` instead of `--cpu 4` |
| [UTR-LM](models/UTRLM.md) | `utrlm-cpu` | `utrlm` | `utrlm_predict.py -i /data/input.fa -o /out --task mrl --model-dir /opt/utrlm/Model` |
| [CodonTransformer](models/CodonTransformer.md) | `codontransformer-cpu` | `codontransformer` | `codon_transformer_predict.py -i /data/input.fa -o /out/optimized_codons.fa --organism "Homo sapiens"` |
| [Saluki](models/Saluki.md) | `saluki-cpu` | `saluki` | `saluki_predict.py -i /data/input.fa -o /out`. To set the splice bits, mount an exon-length TSV and add `--exons /data/exons.tsv` |
| [TranslationAI](models/TranslationAI.md) | `translationai-cpu` | Use `translationai-cpu`. The registry also has `translationai`, which no profile uses and which runs on the CPU too (the tool hides the GPU) | `bash -c "cp /data/input.fa /tmp/input.fa && translationai -I /tmp/input.fa -t 0.5,0.5 && cp /tmp/input_pred*.txt /out/"` |

### Models with other inputs

**RiboNN** reads a TSV and must run from `/app`:

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    -v /path/to/input.tsv:/data/input.tsv \
    -v /path/to/output:/out \
    ghcr.io/ericmalekos/rnazoo-ribonn-cpu:latest \
    bash -c "cd /app && python3 /opt/bin/ribonn_predict.py -i /data/input.tsv -o /out --species human"
```

**SpliceAI** and **Pangolin** read several files. Put them in one directory, mounted as `/work`:

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    -v /path/to/inputs:/work \
    ghcr.io/ericmalekos/rnazoo-spliceai-cpu:latest \
    spliceai_predict.py -i /work/variants.vcf -o /work/variants.spliceai.vcf \
        -r /work/genome.fa -a grch38
```

For Pangolin, use the image `rnazoo-pangolin-cpu` and the command
`pangolin_predict.py -i /work/variants.vcf -r /work/genome.fa -a /work/annotation.db -o /work/variants.pangolin`.
[Its page](models/Pangolin.md) shows how to build `annotation.db` from a GTF.

**RiboTIE** runs in a directory that holds `config.yml` and the input files
([config layout](models/RiboTIE.md)). On the GPU image `rnazoo-tristan`, pass `--accelerator gpu`.

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    -v "$PWD":/work -w /work \
    ghcr.io/ericmalekos/rnazoo-tristan-cpu:latest \
    bash -c "mkdir -p ribotie_out/dbs ribotie_out/out && ribotie config.yml --accelerator cpu --overwrite_data"
```

**Riboformer** reads a dataset directory mounted under `/opt/Riboformer/datasets/` and writes
its outputs, `model_prediction.txt` among them, into that directory. With a copy of the test data
from the repository:

```bash
cp -r tests/data/riboformer my_data
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    -v "$PWD/my_data":/opt/Riboformer/datasets/my_data \
    ghcr.io/ericmalekos/rnazoo-riboformer-cpu:latest \
    bash -c "python data_processing.py -d my_data -r GSM3358138_filter_Cm_ctrl -t GSM3358140_freeze_Mg_ctrl && python transfer.py -i my_data -m bacteria_cm_mg"
```

## Help and debugging

Each script inside an image lists its options with `--help`:

```bash
docker run --rm ghcr.io/ericmalekos/rnazoo-rnafm-cpu:latest rnafm_predict.py --help
```

To look around inside an image, start a shell:

```bash
docker run --rm -it -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
    ghcr.io/ericmalekos/rnazoo-rnafm-cpu:latest bash
```

The scripts are in `/opt/bin` (ERNIE-RNA's in `/opt/ernie-rna`). Most of the authors' code is
under `/opt`, and RiboNN's is under `/app`.
