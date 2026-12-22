# SpliceBERT

Turn pre-mRNA sequences into embeddings with a language model trained on vertebrate primary RNA.

- **Paper:** [Briefings in Bioinformatics 2024](https://doi.org/10.1093/bib/bbae163)
- **Source:** https://github.com/biomed-AI/SpliceBERT
- **License:** BSD-3-Clause (code), CC BY 4.0 (weights, [Zenodo 7995778](https://doi.org/10.5281/zenodo.7995778)); both allow public Docker redistribution.
- **Device:** CPU or GPU (images `rnazoo-splicebert-cpu` and `rnazoo-splicebert`).

## What it does

SpliceBERT returns one [embedding](../embeddings.md) per sequence: a vector of 512 numbers, the
mean of the model's output over the nucleotides. With `--splicebert_per_token` it also writes
one vector per nucleotide. It is listed under Splicing, but it works like the nine models of
the foundation models track, and it does not predict splice sites or score variants.

Use SpliceBERT for vertebrate sequences that still have their introns, such as a stretch of
pre-mRNA around a splice site. It is the one foundation model in RNA Zoo that was trained on
primary RNA, where the others were trained on non-coding RNAs, mature mRNAs, coding sequences
or plant transcripts (see [Which foundation model](overview.md#which-foundation-model)). It
reads the first 1,024 nt of a sequence, so for a longer pre-mRNA you choose the region that it
sees.

The model is a 6-layer BERT encoder, 512 wide, with 16 attention heads and 19.4 million
parameters. Its authors trained it on over 2 million primary RNA sequences, introns included,
from 72 vertebrates, to fill in hidden nucleotides (masked language modeling). The image holds
the `SpliceBERT.1024nt` set of trained weights (checkpoint).

## Input

Give SpliceBERT a FASTA file of sequences, with T or U. RNA Zoo uppercases every sequence and
changes U to T, because the model was trained on DNA letters. What happens to a sequence that
does not fit:

- **A sequence over 1,024 nt is cut to its first 1,024 nt** (the 5' end), with a warning that
  names it. The model has 1,026 positions, and two of them hold the start and end tokens.
- **A sequence under 64 nt is embedded without a warning**, but the authors warn that the model
  may not work on it. 64 nt is the shortest length in its pretraining.
- **An empty sequence is skipped**, with a warning.

Example (`tests/data/splicebert_test.fa`, sequences shortened):

```
>splicebert_test_1_exon_intron_exon
CAGAGCAGACAACUAAGUGCUAUCAACUAGGC...
>splicebert_test_4_short
GCAACACACCGUAUCGGUCCUAGGAGGUCUGC...
```

## Output

In `splicebert_out/`:

- `sequence_embeddings.npy`: shape `(N, 512)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 512)`, for each sequence (spaces and
  `/` in the header become `_`)

Example, for the four sequences in `tests/data/splicebert_test.fa`:

```python
import numpy as np
emb = np.load("splicebert_out/sequence_embeddings.npy")       # shape (4, 512)
names = open("splicebert_out/labels.txt").read().splitlines()  # ['splicebert_test_1_exon_intron_exon', ...]
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --splicebert_input tests/data/splicebert_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/splicebert/splicebert_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-splicebert-cpu:latest \
  splicebert_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-splicebert:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--splicebert_input` | `null` | FASTA file |
| `--splicebert_per_token` | `false` | Also write per-nucleotide embeddings |
| `--splicebert_max_len` | `1024` | Truncate longer sequences to this many nt (1,024 at most) |
| `--splicebert_batch_size` | `8` | Sequences per forward pass; lower it if GPU memory runs out |

A higher `--splicebert_max_len` stops the run with a `RuntimeError` when a longer sequence
comes.

## Limitations

- RNA Zoo does not run the authors' examples for splice-site and branchpoint prediction. It
  returns embeddings only.
- RNA Zoo has no fine-tuning parameters for SpliceBERT, unlike the nine models of the foundation
  models track.
- A warning at load that the pooler weights are newly initialized is expected. RNA Zoo's script
  does not use the pooler.
