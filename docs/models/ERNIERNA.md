# ERNIE-RNA

Turn RNA sequences into structure-aware embeddings with a language model trained on non-coding RNA.

- **Paper:** [Nature Communications 2025](https://www.nature.com/articles/s41467-025-64972-0)
- **Source:** https://github.com/Bruce-ywj/ERNIE-RNA
- **License:** MIT (code). The pretrained weights carry no license statement (the README's
  license sentence names the source code only), so their commercial use and redistribution are
  unclear.
- **Device:** CPU or GPU; one image, `rnazoo-ernierna`, serves both profiles.

## What it does

ERNIE-RNA returns one [embedding](../embeddings.md) per sequence, a vector of 768 numbers. By
default it is the mean of the model's last layer over the nucleotides. With
`--ernierna_pooling cls` it is the last layer's classification token (CLS), which the model
places before the sequence. Keep the default unless you want the CLS token, because the mean
is what the other foundation models in RNA Zoo return. With `--ernierna_per_token` RNA Zoo also
writes one vector per nucleotide. The per-token files hold the nucleotides only, with either
pooling.

ERNIE-RNA was trained on non-coding RNA and reads at most 1,022 nt of a sequence, like
[RNA-FM](RNAFM.md). Unlike the other models for non-coding RNA in RNA Zoo, it is given
information about base pairing in its attention. For longer non-coding RNAs,
[RNAErnie](RNAErnie.md) reads 2,046 nt and [RiNALMo](RiNALMo.md) has no length limit.

The model is a 12-layer BERT-style encoder, 768 wide, with 86 million parameters. Its attention
carries a base-pairing bias, which the paper describes as prior knowledge about the base pairs
a sequence could form. Its authors trained it on 20.4 million non-coding RNAs from RNAcentral to
fill in hidden nucleotides (masked language modeling).

## Input

Give ERNIE-RNA a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes T
to U.

A sequence over 1,022 nt is cut to its first 1,022 nt (the 5' end), with a warning that names
it. 1,022 nt is the most that the authors' own script allows. An empty sequence is skipped,
with a warning.

Example (`tests/data/rnafm_test.fa`, sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `ernierna_out/`:

- `sequence_embeddings.npy`: shape `(N, 768)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 768)`, for each sequence (spaces and
  `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("ernierna_out/sequence_embeddings.npy")       # shape (2, 768)
names = open("ernierna_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

!!! note "Changed in release 1.0.2"
    ERNIE-RNA embeddings made with an earlier release differ from the current ones and should be
    recomputed. Before release 1.0.2 the sequence embedding was the CLS token of the second of
    the 12 layers, because RNA Zoo's script passed `layer_idx=1`, which the authors' model reads
    as an index into its layer outputs. That vector records mostly the first nucleotide of the
    input. On 5,000 human and mouse transcripts a linear classifier recovers it for every
    sequence, and the vectors cluster by it. From 1.0.2 every output comes from the last layer,
    and the default is the mean over nucleotides, as for the other RNA Zoo foundation models.
    `--ernierna_pooling cls` (or `--pooling cls` in the container) gives the last layer's CLS
    token.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --ernierna_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for a GPU. Results go to `results/ernierna/ernierna_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-ernierna:latest \
  ernierna_predict.py -i /data/input.fa -o /out
```

For a GPU, add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all` (same image).
Add `--per-token` for per-nucleotide embeddings and `--pooling cls` for the CLS token
instead of the mean.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--ernierna_input` | `null` | FASTA file |
| `--ernierna_per_token` | `false` | Also write per-nucleotide embeddings |
| `--ernierna_max_len` | `1022` | Truncate longer sequences to this many nt |
| `--ernierna_pooling` | `mean` | Sequence embedding: `mean` over nucleotides or `cls` for the CLS token |

A higher `--ernierna_max_len` is accepted without a warning, and a sequence up to the new
limit is then embedded whole.

## Fine-tuning

Train a linear, MLP or XGBoost head on ERNIE-RNA embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `ernierna`:
`--ernierna_finetune_input` and `--ernierna_finetune_label` are required, and
`--ernierna_finetune_embeddings` reuses saved embeddings.

A run that embeds the sequences and trains the head uses the sequence embedding that
`--ernierna_pooling` selects.

## Limitations

- RNA Zoo does not include the authors' models for secondary structure, 3D closeness and mean
  ribosome load.
