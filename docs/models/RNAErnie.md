# RNAErnie

Turn RNA sequences of up to 2,046 nt into embeddings with a language model trained on RNAcentral.

- **Paper:** [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00836-4)
- **Source:** https://github.com/CatIIIIIIII/RNAErnie; weights: Hugging Face [`LLM-EDA/RNAErnie`](https://huggingface.co/LLM-EDA/RNAErnie)
- **License:** MIT for the original PaddlePaddle code, which the image does not include; Apache-2.0 for the `LLM-EDA/RNAErnie` weights that it loads.
- **Device:** CPU or GPU (images `rnazoo-rnaernie-cpu` and `rnazoo-rnaernie`).

## What it does

RNAErnie returns one [embedding](../embeddings.md) per sequence: a vector of 768 numbers, the
mean of the model's output over the nucleotides. With `--rnaernie_per_token` it also writes one
vector per nucleotide.

RNAErnie reads the first 2,046 nt of a sequence. That is about twice what [RNA-FM](RNAFM.md)
and [ERNIE-RNA](ERNIERNA.md) read, the two other models for non-coding RNA with a fixed limit.
For longer sequences still, [RiNALMo](RiNALMo.md) has no length limit.

The model is a 12-layer encoder, 768 wide, with 86.6 million parameters.

!!! warning "These are not the weights evaluated in the paper"
    The image runs a PyTorch RNAErnie that the author trained from scratch after the paper, on
    about 31 million RNAcentral sequences of up to 2,048 tokens, with slightly different
    tokenization, as the README of the authors' repository says. The paper's model, which was
    built on the ERNIE framework, used about 23 million RNAcentral sequences and motif-aware
    masking. The embeddings come from the later model.

## Input

Give RNAErnie a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes T to
U. A sequence can be changed or skipped without stopping the run:

- **A letter other than A, C, G, U or N becomes `[UNK]`**, the model's token for an unknown
  letter. There is no warning.
- **A sequence over 2,046 nt is cut to its first 2,046 nt** (the 5' end), with a warning that
  names it. The model has 2,048 positions, and two of them hold `[CLS]` and `[SEP]`, the tokens
  that it adds before and after the sequence.
- **An empty sequence is skipped**, with a warning.

Example (`tests/data/rnaernie_test.fa`, sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `rnaernie_out/`:

- `sequence_embeddings.npy`: shape `(N, 768)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 768)`, for each sequence (spaces and
  `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("rnaernie_out/sequence_embeddings.npy")       # shape (2, 768)
names = open("rnaernie_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --rnaernie_input tests/data/rnaernie_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/rnaernie/rnaernie_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-rnaernie-cpu:latest \
  rnaernie_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-rnaernie:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--rnaernie_input` | `null` | FASTA file |
| `--rnaernie_per_token` | `false` | Also write per-nucleotide embeddings |
| `--rnaernie_max_len` | `2046` | Truncate longer sequences to this many nt (2,046 at most) |
| `--rnaernie_batch_size` | `8` | Sequences per forward pass; lower it if GPU memory runs out |

A higher `--rnaernie_max_len` stops the run with a `RuntimeError` when a longer sequence comes.

## Fine-tuning

Train a linear, MLP or XGBoost head on RNAErnie embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `rnaernie`:
`--rnaernie_finetune_input` and `--rnaernie_finetune_label` are required, and
`--rnaernie_finetune_embeddings` reuses saved embeddings.

## Limitations

- RNA Zoo does not run the paper's type-guided fine-tuning.
- A warning at load that the pooler weights are newly initialized is expected. RNA Zoo's script
  does not use the pooler.
