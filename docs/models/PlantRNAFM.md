# PlantRNA-FM

Turn plant RNA sequences into embeddings with a language model trained on plant transcriptomes.

- **Paper:** [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00946-z)
- **Source:** Hugging Face [`yangheng/PlantRNA-FM`](https://huggingface.co/yangheng/PlantRNA-FM)
- **License:** MIT (weights, per the Hugging Face model card); the image holds no PlantRNA-FM code.
- **Device:** CPU or GPU (images `rnazoo-plantrnafm-cpu` and `rnazoo-plantrnafm`).

## What it does

PlantRNA-FM returns one [embedding](../embeddings.md) per sequence: a vector of 480 numbers, the
mean of the model's output over the nucleotides. With `--plantrnafm_per_token` it also writes
one vector per nucleotide.

If your sequences are plant transcripts, this is the foundation model in RNA Zoo that was
trained on that kind of sequence and no other. It reads the first 1,024 nt of a sequence and
runs on a CPU or a GPU. For sequences from other organisms, see
[Which foundation model](overview.md#which-foundation-model).

The model is a 12-layer transformer encoder in the style of ESM, 480 wide, with rotary positions
and 33.8 million parameters. Its authors trained it on protein-coding transcripts of 1,124 plant
species (the 1KP dataset, about 25 million sequences). Training had three tasks: to fill in
hidden nucleotides (masked nucleotide modeling), to predict secondary structure, and to predict
which regions are UTR and which are CDS.

## Input

Give PlantRNA-FM a FASTA file of RNA sequences. RNA Zoo uppercases every sequence and changes T
to U.

A sequence over 1,024 nt is cut to its first 1,024 nt (the 5' end), with a warning that names
it. With the start and end tokens the model then sees 1,026 tokens, and the paper gives
1,026 nt as the model's maximum length. An empty sequence is skipped, with a warning.

Example (`tests/data/rnafm_test.fa`, used by the test profile; sequences shortened):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `plantrnafm_out/`:

- `sequence_embeddings.npy`: shape `(N, 480)`, one row per sequence
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(L, 480)`, for each sequence (spaces and
  `/` in the header become `_`)

Example, for the input above:

```python
import numpy as np
emb = np.load("plantrnafm_out/sequence_embeddings.npy")       # shape (2, 480)
names = open("plantrnafm_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --plantrnafm_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/plantrnafm/plantrnafm_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-plantrnafm-cpu:latest \
  plantrnafm_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-plantrnafm:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-nucleotide embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--plantrnafm_input` | `null` | FASTA file |
| `--plantrnafm_per_token` | `false` | Also write per-nucleotide embeddings |
| `--plantrnafm_max_len` | `1024` | Truncate longer sequences to this many nt |
| `--plantrnafm_batch_size` | `8` | Sequences per forward pass; lower it if GPU memory runs out |

A higher `--plantrnafm_max_len` is accepted without a warning, and a sequence up to the new
limit is then embedded whole.

## Fine-tuning

Train a linear, MLP or XGBoost head on PlantRNA-FM embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `plantrnafm`:
`--plantrnafm_finetune_input` and `--plantrnafm_finetune_label` are required, and
`--plantrnafm_finetune_embeddings` reuses saved embeddings.

## Limitations

- PlantRNA-FM was pretrained on plant transcripts only.
- A warning at load that the pooler weights are newly initialized is expected. RNA Zoo's script
  does not use the pooler.
