# RNA-FM

Turn RNA sequences into embeddings with a language model trained on non-coding RNA.

- **Paper:** [arXiv 2022](https://arxiv.org/abs/2204.00300)
- **Source:** https://github.com/ml4bio/RNA-FM
- **License:** MIT (code), Apache-2.0 (weights)
- **Device:** CPU or GPU (images `rnazoo-rnafm-cpu` and `rnazoo-rnafm`).

## What it does

RNA-FM returns one [embedding](../embeddings.md) per sequence: a vector of 640 numbers, the mean
of the model's output over the nucleotides. With `--rnafm_per_token` it also writes one vector
per nucleotide.

RNA-FM was trained on non-coding RNA only, and it reads at most 1,022 nt of a sequence. If your
sequences are mRNAs, or longer than that, see
[Which foundation model](overview.md#which-foundation-model).

The model is a 12-layer transformer encoder, 640 wide, with 99.5 million parameters. Its authors
trained it on 23 million non-coding RNA sequences from RNAcentral to fill in hidden nucleotides
(masked language modeling).

## Input

Give RNA-FM a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes T to U.

A sequence over 1,022 nt is cut to its first 1,022 nt (the 5' end), with a warning that names
it. The model has 1,024 positions and uses two of them for its start and end tokens. An empty
sequence is skipped, with a warning.

Example (`tests/data/rnafm_test.fa`, sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `rnafm_out/`:

- `sequence_embeddings.npy`: shape `(N, 640)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 640)`, for each sequence (spaces and
  `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("rnafm_out/sequence_embeddings.npy")       # shape (2, 640)
names = open("rnafm_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --rnafm_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/rnafm/rnafm_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-rnafm-cpu:latest \
  rnafm_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-rnafm:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--rnafm_input` | `null` | FASTA file |
| `--rnafm_per_token` | `false` | Also write per-nucleotide embeddings |
| `--rnafm_max_len` | `1022` | Truncate longer sequences to this many nt (1,022 at most) |
| `--rnafm_batch_size` | `8` | Sequences per forward pass; lower it if GPU memory runs out |

A higher `--rnafm_max_len` stops the run with an `IndexError` when a longer sequence comes.

## Fine-tuning

Train a linear, MLP or XGBoost head on RNA-FM embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `rnafm`:
`--rnafm_finetune_input` and `--rnafm_finetune_label` are required, and
`--rnafm_finetune_embeddings` reuses saved embeddings.

## Limitations

- RNA Zoo does not include the authors' mRNA-FM, which was trained on coding sequences and
  returns embeddings of 1,280 numbers. The image holds the non-coding RNA model only.
