# RiboTIE (TRISTAN)

Detect translated ORFs from ribosome profiling reads with a transformer model.

- **Paper:** [Nature Communications 2025](https://www.nature.com/articles/s41467-025-56543-0)
- **Source:** https://github.com/TRISTAN-ORF/TRISTAN (v1.1.1)
- **License:** MIT (code and weights)
- **Device:** CPU or GPU (images `rnazoo-tristan-cpu` and `rnazoo-tristan`).

## What it does

RiboTIE reads your ribosome profiling data and tells you which open reading frames are being
translated in each sample. It scores every position of every transcript as a translation
initiation site (TIS), then reports the ORFs those sites define as a table and a GTF file, with a
score, a type such as annotated CDS or a uORF in the 5' UTR, and the read counts behind it.

Use it when you have ribosome profiling reads already mapped to the transcriptome, one BAM or SAM
file per sample. It is the one model in RNA Zoo that learns from your own data in every run:
before predicting, it fine-tunes on each sample. The authors' documentation asks for a GPU for
that step. If you have no ribosome profiling data and want start sites from the sequence alone,
use [TranslationAI](TranslationAI.md).

The model is a Performer transformer of 211,940 parameters, which reads one transcript at
single-nucleotide resolution. RNA Zoo ships the authors' two human models, pretrained on eight
ribosome profiling datasets. The two split the chromosomes between them, so every transcript is
predicted by the model that was not trained on its chromosome.

## Input

Collect in one directory the genome FASTA, a GTF annotation and, for each sample, a BAM or SAM
file of reads mapped to the transcriptome, not to the genome. Give that directory as
`--ribotie_input` and a YAML config as `--ribotie_config`. The config names your files:

| Key | What it points at |
|-----|-------------------|
| `gtf_path` | The GTF annotation |
| `fa_path` | The genome FASTA |
| `ribo_paths` | One line per sample, `<sample id> : <path to its BAM or SAM>` |

RNA Zoo copies the input directory into the task as `data/`, so every path in the config starts
with `data/`. It then edits two more things in the config:

- It sets `h5_path`, the database RiboTIE builds from your files, and `out_prefix`, where the
  outputs go. Both are set whether or not the config already names them.
- It removes a line `data : true`, which would otherwise stop RiboTIE once the database was
  built, before any prediction.

A transcript longer than 30,000 nt is left out, which is the authors' default. When RiboTIE
fine-tunes on a sample it also uses only the transcripts with more than six reads in it, apart
from a 5% sample of the rest that the authors' loader lets through, while predictions still
cover every transcript in the database.

Example (`tests/data/ribotie_config.yml`, shortened):

```yaml
gtf_path : data/GRCh38v110_snippet.gtf
fa_path  : data/GRCh38v110_snippet.fa
h5_path  : ribotie_out/dbs/ribotie.h5
out_prefix : ribotie_out/out/ribotie
ribo_paths :
  SRR000001 : data/SRR000001.bam
  SRR000002 : data/SRR000002.bam
```

## Output

In `out/`, for each sample:

- `ribotie_<sample>.csv` and `.gtf`: the called ORFs, one row or one set of GTF features each,
  with the score, the ORF type, the coordinates and the supporting read counts
- `ribotie_<sample>.novel.csv` and `.novel.gtf`: the subset that is not an annotated CDS
- `ribotie_<sample>.redundant.csv` and `.redundant.gtf`: the calls before the authors' CDS
  variant filter, which keeps one ORF per genomic start site
- `ribotie_<sample>.npy`: the score of every position of every transcript
- `ribotie_<sample>_f0.rt.ckpt`, `_f1.rt.ckpt` and `_params.rt.yml`: the models fine-tuned on
  this sample, and the file that records which chromosomes each of them covers

`ribotie_out/dbs/ribotie.h5` holds the parsed inputs. Start from the plain `.csv`, which is the
filtered list, and read the `.redundant.csv` only when you want to see what the filter removed.

Example (`ribotie_SRR000001.csv` from the test profile, first columns):

```
ribotie_score,ribotie_rank,seqname,ORF_id,ORF_len,transcript_id,transcript_len,start_codon,stop_codon,strand,ORF_type,...
0.6596,1,1,ENST00000673477_121,1944,ENST00000673477,4098,ATG,TAG,+,annotated CDS,...
```

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu \
  --ribotie_input /path/to/data \
  --ribotie_config /path/to/config.yml
```

Use `-profile docker,gpu` for the GPU image. Results go to `results/ribotie/ribotie_out/`.

From a clone of the repository, this command runs RiboTIE on the example above, with the one
epoch and the patience of one that the test profile uses to keep it short:

```bash
nextflow run main.nf -profile docker,cpu \
  --ribotie_input tests/data/ribotie \
  --ribotie_config tests/data/ribotie_config.yml \
  --ribotie_max_epochs 1 \
  --ribotie_patience 1
```

## Run with Docker

From a directory holding `config.yml` and the inputs in `data/`:

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v "$PWD":/work -w /work \
  ghcr.io/ericmalekos/rnazoo-tristan-cpu:latest \
  bash -c "mkdir -p ribotie_out/dbs ribotie_out/out && ribotie config.yml --accelerator cpu --overwrite_data"
```

For the GPU image, use `rnazoo-tristan:latest`, add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`
and pass `--accelerator gpu`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--ribotie_input` | `null` | Directory with the FASTA, GTF and read files |
| `--ribotie_config` | `null` | YAML config (required with `--ribotie_input`) |
| `--ribotie_max_epochs` | `null` | Maximum fine-tuning epochs; unset keeps the authors' default |
| `--ribotie_patience` | `null` | Early-stopping patience; unset keeps the authors' default |
| `--ribotie_checkpoint` | `null` | Fine-tuned `.rt.ckpt` written into the config's `transfer_checkpoint` lines |

## Limitations

- **Known issue.** `--ribotie_checkpoint` writes one path into every `transfer_checkpoint` line
  the config already has, with a two-space indent, and adds none. The authors' own way of reusing
  fine-tuned models is a `trained_model` block, which nests that key deeper and names one
  checkpoint per fold: rewriting such a config leaves invalid YAML, and the run stops with
  `yaml.scanner.ScannerError: mapping values are not allowed here`. Check the rewritten
  `config.yml` in the task's directory under `work/` before you trust such a run. The checkpoint
  itself is not copied into the task, so it must be at a path the container can see.
- The two models are human. RiboTIE will run on another species' annotation, and nothing checks
  that the chromosome names of your GTF match the ones the models were split by.
