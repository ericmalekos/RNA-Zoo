# CaLM

Turn protein-coding sequences into embeddings with a model that reads them codon by codon.

- **Paper:** [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00791-0)
- **Source:** https://github.com/oxpig/CaLM
- **License:** BSD-3-Clause (code). The weights, downloaded from opig.stats.ox.ac.uk, carry no license statement in the repository or the paper, so their commercial use and redistribution are unclear.
- **Device:** CPU or GPU (images `rnazoo-calm-cpu` and `rnazoo-calm`).

## What it does

CaLM returns one [embedding](../embeddings.md) per coding sequence: a vector of 768 numbers, the
mean of the model's output over the codons. CaLM reads codons, not nucleotides, so a token is a
codon, and with `--calm_per_token` it also writes one vector per codon.

CaLM is for coding sequences given alone and in frame. It does not look for the CDS in an mRNA,
and it reads the first 1,024 codons of a sequence. If you have whole mRNAs with their UTRs,
[mRNABERT](mRNABERT.md) picks an ORF itself and reads it as codons, and [Orthrus](Orthrus.md)
and [HydraRNA](HydraRNA.md) read whole transcripts on a GPU.

The model is a 12-layer transformer encoder, 768 wide, with rotary positions and 85.7 million
parameters. Its authors trained it on 9 million non-redundant coding sequences from the European
Nucleotide Archive, cropped to 1,024 codons, to fill in hidden codons (masked language
modeling).

## Input

Give CaLM a FASTA file of coding sequences. Give each CDS alone and in frame, because RNA Zoo
reads a sequence as codons from its first base. UTRs would be read as codons too. RNA Zoo
uppercases every sequence and changes T to U.

What happens to a sequence that does not fit:

- **A length that is not a multiple of 3 is trimmed to the last full codon**, with a warning.
  The last 1 or 2 nt are dropped. A sequence of only 1 or 2 nt is trimmed to nothing, and its
  row in `sequence_embeddings.npy` is then all NaN.
- **A sequence over 1,024 codons is cut to its first 1,024 codons**, the first 3,072 nt from
  the 5' end, with a warning.
- **An empty sequence is skipped**, with a warning.
- **A codon with a letter other than A, C, G or U stops the run**, and
  `sequence_embeddings.npy` is not written. The error names the codon that holds the letter. One N in a codon GCN, for example,
  ends the run with `KeyError: 'GCN'`. Take such sequences out of the FASTA first.

Example (`tests/data/rnafm_test.fa`). It is a test input that only checks that the model runs,
not a set of real CDSs, and its first sequence is trimmed from 103 to 102 nt:

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `calm_out/`:

- `sequence_embeddings.npy`: shape `(N, 768)`, one row per sequence (`<cls>` and `<eos>` excluded
  from the mean)
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(C + 2, 768)` for C codons; unlike the
  mean, it keeps `<cls>` (first row) and `<eos>` (last row). Spaces and `/` in the header become `_`.

Example, for the input above:

```python
import numpy as np
emb = np.load("calm_out/sequence_embeddings.npy")       # shape (2, 768)
names = open("calm_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --calm_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/calm/calm_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-calm-cpu:latest \
  calm_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-calm:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-codon embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--calm_input` | `null` | FASTA file of coding sequences |
| `--calm_per_token` | `false` | Also write per-codon embeddings |
| `--calm_max_codons` | `1024` | Truncate longer sequences to this many codons |

A higher `--calm_max_codons` is accepted without a warning, and a sequence up to the new
limit is then embedded whole, beyond the 1,024 codons that the model was trained on.

## Fine-tuning

Train a linear, MLP or XGBoost head on CaLM embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `calm`:
`--calm_finetune_input` and `--calm_finetune_label` are required, and
`--calm_finetune_embeddings` reuses saved embeddings. Put in-frame coding sequences in the
`sequence` column.

## Limitations

- **Known issue.** A codon with a letter other than A, C, G or U stops the run with a
  `KeyError`, and a sequence of 1 or 2 nt gets a row of NaN (see [Input](#input)).
