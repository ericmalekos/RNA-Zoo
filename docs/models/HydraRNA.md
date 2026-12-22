# HydraRNA

Turn full-length RNA sequences into embeddings with a language model trained on non-coding RNAs and mRNAs.

- **Paper:** [Genome Biology 2025](https://doi.org/10.1186/s13059-025-03853-7)
- **Source:** https://github.com/GuipengLi/HydraRNA
- **License:** MIT (code and weights)
- **Device:** GPU only (image `rnazoo-hydrarna`); skipped with a warning under `-profile cpu`.

## What it does

HydraRNA returns one [embedding](../embeddings.md) per sequence: a vector of 1,024 numbers, the
mean of the model's output over the nucleotides. With `--hydrarna_per_token` it also writes one
vector per nucleotide.

HydraRNA was trained on non-coding RNAs and on mRNAs, and it reads a sequence of any length to
its end. It needs an NVIDIA GPU. [Orthrus](Orthrus.md), the other GPU-only foundation model,
was trained on mature mRNAs. [RiNALMo](RiNALMo.md) also has no length limit and runs on a CPU,
but it was trained on non-coding RNA, and its memory grows with the square of the length.

The model has 12 layers of width 1,024 and 84 million parameters. They are bidirectional Hydra
state-space layers, with attention in the 6th and 12th. Its authors trained it on 28 million
non-coding RNAs and mRNAs to fill in hidden nucleotides (masked language modeling), with
sequences over 4,096 nt split into segments. The image holds the base model from the authors'
Zenodo record [20481998](https://doi.org/10.5281/zenodo.20481998), and RNA Zoo runs it in
float16. HydraRNA embeddings therefore agree only to within about 0.01 in each value, between
two runs on the same GPU and between a sequence's embedding and the mean of its per-token rows.

## Input

Give HydraRNA a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes U to
T, because T is the letter HydraRNA was trained on and its dictionary has no U.

No sequence is cut. The model reads at most 10,240 nt per pass, so RNA Zoo splits a longer
sequence into consecutive chunks of 10,240 nt, embeds each chunk and averages the chunk
embeddings.

!!! warning "A short last chunk counts as much as a full one"
    The chunks are averaged with equal weight. For a sequence of 10,300 nt, the last 60 nt
    count as much in the embedding as the first 10,240 nt.

!!! warning "An empty sequence stops the run"
    HydraRNA does not skip a record that has a header and no sequence. The run ends with
    `RuntimeError: stack expects a non-empty TensorList`, and no embedding is written, for the
    other records either. Take empty records out of the FASTA first.

Two other lengths appear on this page, and neither changes an output. 4,096 nt is the longest
segment that the authors trained on. 10,000 nt is the default of `--hydrarna_max_len`. The log
prints how many sequences are longer than this, and a sequence of 10,001 to 10,240 nt is counted
and still read in one pass.

Example (`tests/data/rnafm_test.fa`, sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `hydrarna_out/`:

- `sequence_embeddings.npy`: shape `(N, 1024)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 1024)`, covering at most the first
  10,240 nt (spaces and `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("hydrarna_out/sequence_embeddings.npy")       # shape (2, 1024)
names = open("hydrarna_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

!!! note "Changed in release 1.0.2"
    HydraRNA embeddings made with an earlier release differ from the current ones and should be
    recomputed. Before release 1.0.2, RNA Zoo's script changed T to U. HydraRNA's dictionary has
    no U, so the model read every U and T of the input as an unknown token. The
    [changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md) has the details.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,gpu --hydrarna_input /path/to/input.fa
```

Results go to `results/hydrarna/hydrarna_out/`.

## Run with Docker

```bash
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all \
  -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-hydrarna:latest \
  hydrarna_predict.py -i /data/input.fa -o /out
```

Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--hydrarna_input` | `null` | FASTA file |
| `--hydrarna_per_token` | `false` | Also write per-nucleotide embeddings |
| `--hydrarna_max_len` | `10000` | Print a note for sequences longer than this (no truncation) |

## Fine-tuning

Train a linear, MLP or XGBoost head on HydraRNA embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `hydrarna`:
`--hydrarna_finetune_input` and `--hydrarna_finetune_label` are required.

Embedding the sequences needs a GPU, so a run that has to embed them is skipped under
`-profile cpu`. If you pass saved embeddings with `--hydrarna_finetune_embeddings`, the head
trains on the CPU, in the `rnazoo-finetune-head` image.

## Limitations

- RNA Zoo does not include the authors' `HydraRNA_model_V2.pt` or their secondary structure
  model.
