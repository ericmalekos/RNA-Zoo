# RiNALMo

Turn RNA sequences of any length into embeddings with a language model trained on non-coding RNA.

- **Paper:** [Nature Communications 2025](https://www.nature.com/articles/s41467-025-60872-5)
- **Source:** https://github.com/lbcb-sci/RiNALMo
- **License:** Apache-2.0 (code), CC BY 4.0 (weights)
- **Device:** CPU or GPU (images `rnazoo-rinalmo-cpu` and `rnazoo-rinalmo`).

## What it does

RiNALMo returns one [embedding](../embeddings.md) per sequence: a vector of 1,280 numbers, the
mean of the model's output over the nucleotides. With `--rinalmo_per_token` it also writes one
vector per nucleotide.

RiNALMo was trained on non-coding RNA, and it reads a sequence of any length, so nothing is cut.
What limits it is memory, which grows with the square of the sequence length. It is the largest
of the ten foundation models in RNA Zoo and returns the widest embedding. The three other models
trained on non-coding RNA alone are smaller and read a fixed length. [RNA-FM](RNAFM.md) and
[ERNIE-RNA](ERNIERNA.md) read the first 1,022 nt, and [RNAErnie](RNAErnie.md) reads the first
2,046 nt. [HydraRNA](HydraRNA.md), trained on non-coding RNAs and mRNAs, also reads a sequence
of any length, on a GPU only.

The model is a 33-layer transformer encoder, 1,280 wide, with 650 million parameters and rotary
position embeddings. Its authors trained it on 36 million non-coding RNA sequences from
RNAcentral and other databases to fill in hidden nucleotides (masked language modeling). The
image runs the giga model, built from the `non_flash` branch of the authors' repository, which
needs no FlashAttention.

## Input

Give RiNALMo a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes T to
U. An empty sequence is skipped, with a warning.

Example (`tests/data/rnafm_test.fa`, sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `rinalmo_out/`:

- `sequence_embeddings.npy`: shape `(N, 1280)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 1280)`, for each sequence (spaces
  and `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("rinalmo_out/sequence_embeddings.npy")       # shape (2, 1280)
names = open("rinalmo_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --rinalmo_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/rinalmo/rinalmo_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-rinalmo-cpu:latest \
  rinalmo_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-rinalmo:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--rinalmo_input` | `null` | FASTA file |
| `--rinalmo_per_token` | `false` | Also write per-nucleotide embeddings |
| `--rinalmo_batch_size` | `1` | Sequences per forward pass; kept at 1 to limit memory |

## Fine-tuning

Train a linear, MLP or XGBoost head on RiNALMo embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `rinalmo`:
`--rinalmo_finetune_input` and `--rinalmo_finetune_label` are required, and
`--rinalmo_finetune_embeddings` reuses saved embeddings.

## Limitations

- Attention memory grows with the square of the sequence length, so long sequences can run out
  of memory. If a run stops for lack of memory, look at the longest sequences in your FASTA
  first, and leave `--rinalmo_batch_size` at 1. Loading the model alone takes about 5 GB of RAM
  on a CPU, even for short sequences.
- RNA Zoo does not include the authors' smaller models, mega (148M parameters) and micro
  (33.5M). The image holds the giga model only.
