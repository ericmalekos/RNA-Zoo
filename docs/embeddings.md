# Using embeddings

Ten RNA Zoo models return embeddings and no prediction: the nine models of the RNA foundation
models track and SpliceBERT. An embedding is a vector of numbers that represents a sequence as
the model reads it.

## The files

All ten models write the same kind of output, in `results/<model>/<model>_out/`:

- `sequence_embeddings.npy`: a NumPy array of shape `(N, D)`. Each of the N rows is the
  embedding of one sequence, and D is the width of the model.
- `labels.txt`: the FASTA headers, one per line, in the order of the rows.
- `<header>_tokens.npy`: one file per sequence, written only if you ask for
  [per-token output](#per-token-output).

To load the first two, for example after an RNA-FM run on `tests/data/rnafm_test.fa`:

```python
import numpy as np

emb = np.load("results/rnafm/rnafm_out/sequence_embeddings.npy")        # shape (N, 640)
names = open("results/rnafm/rnafm_out/labels.txt").read().splitlines()   # N FASTA headers
assert len(names) == emb.shape[0]

by_name = dict(zip(names, emb))
vec = by_name["test_rna_1"]                                              # shape (640,)
```

## How rows match your sequences

Row i of the array belongs to line i of `labels.txt`. Match embeddings to your sequences by
these names, not by their position in your FASTA file:

- A name is the whole header line after the `>`, not only its first word.
- A skipped sequence has no row and no line. The output then has fewer rows than your FASTA
  has records. Most model pages list under "Input" what the model skips, which is usually an
  empty sequence. Orthrus, when it runs one of its 6-track checkpoints, also skips a sequence
  that has no annotation.

Nothing in the files says which model or which settings made them. Keep each run's files in
their own directory, as RNA Zoo does with `results/<model>/`.

## What one embedding covers

The embedding of a sequence is the mean of the model's output over the positions of that
sequence. The positions that a model adds before and after the sequence are left out of the
mean. There are two exceptions. ERNIE-RNA with `--ernierna_pooling cls` returns its
classification token and not the mean. HydraRNA cuts a sequence over 10,240 nt into pieces,
takes the mean of each piece and averages the pieces.

A model with a length limit reads the start of a longer sequence, its 5' end, and drops the
rest, with a warning. The embedding then covers that first part only.

| Model | Width D | How much of a sequence is read | Rows of a per-token file |
|-------|--------:|--------------------------------|--------------------------|
| [RNA-FM](models/RNAFM.md) | 640 | The first 1,022 nt | One per nucleotide |
| [RiNALMo](models/RiNALMo.md) | 1280 | All of it | One per nucleotide |
| [ERNIE-RNA](models/ERNIERNA.md) | 768 | The first 1,022 nt | One per nucleotide |
| [Orthrus](models/Orthrus.md) | 512 (256 for `base-4track` and `small-6track`) | All of it | One per nucleotide |
| [HydraRNA](models/HydraRNA.md) | 1024 | All of it, in pieces of 10,240 nt | One per nucleotide, for the first 10,240 nt |
| [RNAErnie](models/RNAErnie.md) | 768 | The first 2,046 nt | One per nucleotide |
| [PlantRNA-FM](models/PlantRNAFM.md) | 480 | The first 1,024 nt | One per nucleotide |
| [CaLM](models/CaLM.md) | 768 | The first 1,024 codons | One per codon, plus a first and a last row for the start and end tokens |
| [mRNABERT](models/mRNABERT.md) | 768 | The first 1,022 tokens (a token is one UTR nucleotide or one CDS codon) | One per token, plus a first and a last row for the start and end tokens |
| [SpliceBERT](models/SpliceBERT.md) | 512 | The first 1,024 nt | One per nucleotide |

## Per-token output

With `--<model>_per_token`, RNA Zoo also writes one file for every sequence,
`<header>_tokens.npy`. Spaces and `/` in the header become `_` in the file name. The array has
the shape `(L, D)`, with one row per position in the order of the sequence. For a sequence over
the model's limit, L counts only the part that was read.

Eight of the ten models leave the start and end tokens out of these files. CaLM and mRNABERT
keep them, as the first and the last row. Drop those two rows to get one row per codon or per
token. The mean of the rows that remain is the sequence embedding.

Per-token files are large, about L x D x 4 bytes each, so a 1,000-nt sequence from RiNALMo
takes about 5 MB and 10,000 such sequences about 50 GB. `sequence_embeddings.npy` is small by
comparison, N x D x 4 bytes, which is about 0.5 GB for 100,000 RiNALMo embeddings.

## What you can do with them

- **Predict a label of your own.** [Fine-tuning](finetuning.md) trains a head on the embeddings
  and a measurement or class for each sequence, for the nine models of the foundation models
  track. It can train on a saved `sequence_embeddings.npy`, so you embed the sequences once and
  train as often as you need.

- **Compare sequences**, for example by cosine similarity:

    ```python
    unit = emb / np.linalg.norm(emb, axis=1, keepdims=True)
    sim = unit @ unit.T        # sim[i, j]: cosine similarity of sequences i and j
    ```

- **Cluster or plot**, for example with k-means, PCA or UMAP.

RNA Zoo itself does only the first of these.

## Embeddings from earlier releases

ERNIE-RNA and HydraRNA embeddings made with a release before 1.0.2 differ from those of later
releases, because a fault in each was corrected in 1.0.2. Recompute them. The
[changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md) describes both
corrections.
