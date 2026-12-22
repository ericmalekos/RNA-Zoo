# Orthrus

Turn mature mRNAs into embeddings with a model trained on splice isoforms and orthologs.

- **Paper:** [Nature Methods 2026](https://www.nature.com/articles/s41592-026-03064-3)
- **Source:** https://github.com/bowang-lab/Orthrus
- **License:** MIT (code and weights)
- **Device:** GPU only (image `rnazoo-orthrus`, with all seven checkpoints); skipped with a
  warning under `-profile cpu`.

## What it does

Orthrus returns one [embedding](../embeddings.md) per mature mRNA: a vector of 512 numbers with
the default settings, the mean of the model's output over the nucleotides. With
`--orthrus_per_token` it also writes one vector per nucleotide.

Orthrus was trained on complete mature mRNAs, so give it whole transcripts and not fragments.
It reads a transcript of any length, and it needs an NVIDIA GPU. [HydraRNA](HydraRNA.md) also
reads whole transcripts on a GPU. [mRNABERT](mRNABERT.md) needs no GPU, but it reads only the
first 1,022 tokens of an mRNA.

The model is a Mamba state-space encoder. Its authors trained it by contrastive learning, which
teaches a model to give similar embeddings to related sequences. The related sequences were
splice isoforms from ten metazoans and orthologous transcripts from over 400 mammals. The image
holds seven sets of trained weights (checkpoints). The default, `large-4track`, has 6 layers of
width 512 and 10.2 million parameters.

## Variants

Choose a checkpoint with `--orthrus_variant`.

| Variant | Hugging Face repo | Width | Notes |
|---------|-------------------|-------|-------|
| `large-4track` (default) | `quietflamingo/orthrus-large-4-track` | 512 | |
| `4track` | `antichronology/orthrus-4-track` | 512 | Far below `large-4track` in the RNA Zoo paper's tests: ortholog recall at rank 1 0.066 against 0.947, coding against lncRNA AUROC 0.687 against 0.977 |
| `base-4track` | `quietflamingo/orthrus-base-4-track` | 256 | |
| `6track` | `antichronology/orthrus-6-track` | 512 | |
| `small-6track` | `antichronology/orthrus-small-6-track` | 256 | |
| `mlm-6track` | `antichronology/orthrus-mlm-6-track` | 512 | Contrastive plus masked language modeling |
| `large-6track` | `quietflamingo/orthrus-large-6-track` | 512 | |

Take the default, `large-4track`, unless you have a reason to pick another. It needs only the
FASTA, and it is the checkpoint that RNA Zoo's fine-tuning embeds with.

The checkpoints differ in what they read. Orthrus calls an input channel a track, which gives
the checkpoints their names:

- **4-track checkpoints** read the sequence alone, as four channels that mark A, C, G and T
  (one-hot). They need only the FASTA.
- **6-track checkpoints** read two more channels. The codon channel has a 1 at the first
  nucleotide of each CDS codon. The splice channel has a 1 at the last nucleotide of every exon
  but the last. Neither can be read from the sequence, so these checkpoints also need
  [annotation](#annotation-input-for-6-track-variants).

## Input

Give Orthrus a FASTA file of complete mature mRNAs, each with its 5' UTR, CDS and 3' UTR. The
file can be plain or `.gz`, and T or U both work. There is no length limit, and no sequence is
cut.

A sequence shorter than `--orthrus_min_len` (200 nt by default) gets a warning and is embedded
all the same. An empty sequence is skipped, with a warning.

Example: `tests/data/orthrus_test.fa`, two synthetic mRNAs of 457 and 439 nt.

### Annotation input for 6-track variants

A 6-track checkpoint needs the CDS of every transcript, and its exon lengths for the splice
channel. Give them as a TSV or as a GTF:

| Parameter | What you give | Where the CDS and the exons come from |
|-----------|---------------|---------------------------------------|
| `--orthrus_annotation` | A TSV with a header row | Its columns, described below |
| `--orthrus_gtf` | A GENCODE or Ensembl GTF, plain or `.gz` | RNA Zoo derives each transcript's CDS and exon lengths from the GTF, matching IDs without version suffixes |

The TSV has these columns:

| Column | Content |
|--------|---------|
| `name` | The FASTA ID, which is the header's first word, before any `|`, without a version suffix |
| `cds_start`, `cds_end` | The CDS in 0-based transcript coordinates, end exclusive |
| `exon_lengths` (optional) | The exon lengths in transcript order, separated by commas. Without this column the splice channel is all zeros |

```
name	cds_start	cds_end	exon_lengths
tx1	78	1578	78,450,123,50,899
```

What RNA Zoo does with the annotation:

- If you give both a TSV and a GTF, the TSV is used.
- A sequence without annotation is skipped, with a warning, so the output can have fewer rows
  than the FASTA.
- The table can be a CSV only if it has no `exon_lengths` column, because the exon lengths are
  themselves separated by commas.

!!! warning "With a GTF, a transcript without CDS records is treated as all CDS"
    If the GTF has no CDS records for a transcript, RNA Zoo fills the codon channel along the
    whole length of that transcript, without a warning. The transcript is then embedded as if
    it were one CDS from its first nucleotide to its last. Check that the transcripts of a
    6-track run have CDS records in the GTF.

## Output

In `orthrus_out/`:

- `sequence_embeddings.npy`: shape `(N, D)`, with D the variant's width (512 or 256)
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, D)`, for each sequence (spaces and
  `/` in the header become `_`; every other character stays, so quote these names in a shell)

Example, for `tests/data/orthrus_test.fa` with the default checkpoint:

```python
import numpy as np
emb = np.load("orthrus_out/sequence_embeddings.npy")       # shape (2, 512)
names = open("orthrus_out/labels.txt").read().splitlines()  # full headers: 'test_mrna_1 synthetic ...'
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,gpu --orthrus_input /path/to/input.fa

# 6-track variant, annotation derived from a GTF
nextflow run main.nf -profile docker,gpu \
  --orthrus_input /path/to/input.fa \
  --orthrus_variant 6track \
  --orthrus_gtf /path/to/gencode.gtf.gz
```

Results go to `results/orthrus/orthrus_out/`.

## Run with Docker

```bash
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all \
  -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-orthrus:latest \
  orthrus_predict.py -i /data/input.fa -o /out
```

For a 6-track checkpoint, mount the annotation and add, for example,
`--variant 6track --annotation /data/annotation.tsv` (or `--gtf /data/annotation.gtf.gz`).
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--orthrus_input` | `null` | FASTA file |
| `--orthrus_variant` | `large-4track` | Checkpoint (see [Variants](#variants)) |
| `--orthrus_annotation` | `null` | Annotation TSV for 6-track variants |
| `--orthrus_gtf` | `null` | GTF for 6-track variants |
| `--orthrus_per_token` | `false` | Also write per-nucleotide embeddings |
| `--orthrus_min_len` | `200` | Warn about sequences shorter than this many nt |

## Fine-tuning

Train a linear, MLP or XGBoost head on Orthrus embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `orthrus`:
`--orthrus_finetune_input` and `--orthrus_finetune_label` are required.

Embedding the sequences needs a GPU, so a run that has to embed them is skipped under
`-profile cpu`. Such a run always embeds with `large-4track`, whatever `--orthrus_variant`
says.

If you pass saved embeddings with `--orthrus_finetune_embeddings`, the head trains on the CPU,
in the `rnazoo-finetune-head` image, so embeddings from any checkpoint work.

## Limitations

- **Known issue.** With `--orthrus_gtf`, a transcript without CDS records is read as all CDS
  ([warning](#annotation-input-for-6-track-variants)).
- Orthrus was trained on full mature transcripts. Fragments such as CDS-only sequences or single
  exons are unlike what it was trained on.
