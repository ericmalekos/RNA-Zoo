# mRNABERT

Turn mRNA sequences into embeddings with a model that reads UTRs as nucleotides and the CDS as codons.

- **Paper:** [Nature Communications 2025](https://doi.org/10.1038/s41467-025-65340-8)
- **Source:** https://github.com/yyly6/mRNABERT; weights and model code: Hugging Face [`YYLY66/mRNABERT`](https://huggingface.co/YYLY66/mRNABERT)
- **License:** Apache-2.0 (code and weights, per the Hugging Face model card)
- **Device:** CPU or GPU (images `rnazoo-mrnabert-cpu` and `rnazoo-mrnabert`).

## What it does

mRNABERT returns one [embedding](../embeddings.md) per mRNA: a vector of 768 numbers, the mean
of the model's output over the tokens. A token is one nucleotide in the UTRs and one codon in
the CDS. With `--mrnabert_per_token` it also writes one vector per token.

mRNABERT is for whole mRNAs, and it runs on a CPU or a GPU. You do not say where the CDS is,
because RNA Zoo picks an ORF itself (see [Input](#input)). The model reads the first 1,022
tokens of an mRNA. A codon counts as one token, so 1,022 tokens can cover more than 1,022 nt.
[Orthrus](Orthrus.md) and [HydraRNA](HydraRNA.md) read a transcript of any length, and both
need a GPU. [CaLM](CaLM.md) reads a coding sequence alone, which you give in frame.

The model is a 12-layer BERT-style encoder, 768 wide, with 113.4 million parameters. It uses
ALiBi attention biases instead of position embeddings. Its authors trained it on about 18
million mRNA sequences to fill in hidden tokens (masked language modeling). They then aligned it
with protein embeddings by contrastive learning on 500,000 pairs of a CDS and its protein.

## Input

Give mRNABERT a FASTA file of mRNA sequences, with T or U. RNA Zoo prepares each sequence in
four steps:

1. It uppercases the sequence and turns U into T.
2. It picks the CDS itself. The CDS is the longest ORF that runs from an ATG to the first
   in-frame stop codon. A sequence without an ORF is read as all UTR.
3. It splits the sequence into tokens: codons inside the ORF and single nucleotides outside it.
4. It keeps the first 1,022 tokens (1,024 with `[CLS]` and `[SEP]`) and prints a warning if it
   cut anything.

An empty sequence is skipped, with a warning.

!!! warning "Check the ORF that RNA Zoo picked"
    The CDS is chosen by ORF length alone, and you cannot supply CDS coordinates. If a sequence
    holds an ORF that is longer than its true CDS, RNA Zoo takes the longer one. The sequence is
    then split into different tokens, and no warning is printed. The log has one line per
    sequence with the ORF that was picked, for example
    `test_rna_2: ORF at 45-62 (1-based, len=18)`. Compare those lines with the CDS that you
    expect.

The ORF is found on the whole sequence, before the cut to 1,022 tokens. The tokens that are
kept start at the 5' end, with the 5' UTR and then as many codons as fit, so they can cover up
to 3,066 nt. Do not shorten a long mRNA yourself before the run. A shortened sequence can lose
its stop codon, and RNA Zoo then picks another ORF, or none.

Example (`tests/data/rnafm_test.fa`, used by the test profile; sequences shortened; only
`test_rna_2` has an ORF):

```
>test_rna_1
GGGUGCGAUCAUACCAGCACUAAUGCCCUCCUGG...
>test_rna_2
AUUCCGAGAGCUAACGGAGAACUCUGUUCGAUUU...
```

## Output

In `mrnabert_out/`:

- `sequence_embeddings.npy`: shape `(N, 768)`, one row per sequence (`[CLS]` and `[SEP]` excluded
  from the mean)
- `labels.txt`: the FASTA headers, in row order
- with per-token output: `<header>_tokens.npy`, shape `(T, 768)` for T tokens, including `[CLS]`
  (first row) and `[SEP]` (last row). Spaces and `/` in the header become `_`.

The example on the model card averages over all tokens, `[CLS]` and `[SEP]` included. To get
that vector, take the mean over all rows of the per-token file.

Example, for the input above:

```python
import numpy as np
emb = np.load("mrnabert_out/sequence_embeddings.npy")       # shape (2, 768)
names = open("mrnabert_out/labels.txt").read().splitlines()  # ['test_rna_1', 'test_rna_2']
```

[Using embeddings](../embeddings.md) says how the rows match your sequences and what you can do
with the files.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --mrnabert_input tests/data/rnafm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/mrnabert/mrnabert_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-mrnabert-cpu:latest \
  mrnabert_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-mrnabert:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--per-token` for per-token embeddings.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--mrnabert_input` | `null` | FASTA file |
| `--mrnabert_per_token` | `false` | Also write per-token embeddings |
| `--mrnabert_max_tokens` | `1024` | Maximum tokens, `[CLS]` and `[SEP]` included (ALiBi sets no hard limit; the paper tested 3,066) |

A higher `--mrnabert_max_tokens` is accepted, and an mRNA up to the new limit
is then embedded whole.

## Fine-tuning

Train a linear, MLP or XGBoost head on mRNABERT embeddings and your own labels, as
[Fine-tuning](../finetuning.md) describes. Its
[common parameters](../finetuning.md#common-parameters) take the prefix `mrnabert`:
`--mrnabert_finetune_input` and `--mrnabert_finetune_label` are required, and
`--mrnabert_finetune_embeddings` reuses saved embeddings.

## Limitations

- The CDS is chosen by ORF length alone ([warning](#input)).
- Two messages at load can be ignored. The first is
  `Unable to import Triton; defaulting MosaicBERT attention implementation to pytorch`. Both
  images use plain PyTorch attention, and the GPU image disables the Triton kernel of the
  authors' code, which does not compile there. The warning itself says that this reduces
  throughput. The second, `Some weights of BertModel were not initialized from the model
  checkpoint`, names the pooler, which RNA Zoo's script does not use.
