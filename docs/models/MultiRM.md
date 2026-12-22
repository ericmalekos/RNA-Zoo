# MultiRM

Predict sites of 12 RNA modification types from sequence.

- **Paper:** [Nature Communications 2021](https://doi.org/10.1038/s41467-021-24313-3)
- **Source:** https://github.com/Tsedao/MultiRM
- **License:** MIT
- **Device:** CPU or GPU (images `rnazoo-multirm-cpu` and `rnazoo-multirm`).

## What it does

MultiRM predicts where an RNA is likely to be modified. It scores each position of a sequence
for 12 modifications: Am, Cm, Gm and Um (2'-O-methylation), m1A, m5C, m5U, m6A, m6Am, m7G, Psi
(pseudouridine) and AtoI (A-to-I editing). You get a table with the 12 probabilities of every
scored position, and a shorter table of the sites that pass a significance cutoff.

MultiRM is the only modification model in RNA Zoo. Its only input is the sequence, so a
transcript gets the same scores whatever the cell type or condition.

The model reads the 51 nt around a position as 49 overlapping 3-mers, each as a word2vec
embedding. A bidirectional LSTM with attention turns them into the 12 probabilities through 12
task heads, which are output branches, one per modification. The model has 2.1 million
parameters and was trained on 20 base-resolution epitranscriptome profiles from 15 technologies.

## Input

Give MultiRM a FASTA file of RNA sequences. RNA Zoo uppercases them and changes U to T.

Not every nucleotide you give gets a score:

- **A sequence shorter than 51 nt is skipped**, with a warning, and has no rows in the output.
  If every sequence is that short, the run stops.
- **The first and last 25 nt of each sequence are not scored**, because the model needs 25 nt
  on each side of a position.
- **A window with an ambiguous letter may get `NA` in place of scores**, with a warning (see
  [Limitations](#limitations)).

Example (`tests/data/multirm_test.fa`):

```
>test_rna_modification
GGGGCCGTGGATACCTGCCTTTTAATTCTTTTTTATTCGCCCATCGGGGCCGCGGATACCTGCTTTTTATTTTTTTTTCCTTAGCCCATCGGGG
```

## Output

In `multirm_out/`:

- `modification_scores.tsv`: one row per scored position (1-based), with its base and the 12
  probabilities
- `predicted_sites.tsv`: each position and modification with a p-value below the cutoff
- with plotting on: a heatmap per sequence, `<header>_modifications.png` (`/` and spaces become `_`)

Example rows, from a GPU run on ATF4 (ENST00000674920.3). The CPU image calls the same 508
sites. Its scores differ by up to 0.002 (by 3e-5 or less in the rows shown), and a p-value can
differ by one step:

```
header	position	base	Am	Cm	Gm	...	m7G	Psi	AtoI
ATF4|ENST00000674920.3	27	G	0.000019	0.000000	0.434129	...	0.373000	0.000266	0.000000

header	modification	position	base	probability	p_value
ATF4|ENST00000674920.3	m6A	601	A	0.693416	0.040000
```

### Reading the output

Start with `predicted_sites.tsv`, which lists the called sites. `modification_scores.tsv` is the
full record behind it, for when you want another cutoff or a profile along the sequence.

A site is called by its p-value and not by its probability, as in the authors' script. The
probability is the model's score for one modification at one position. The p-value is the
fraction of the null scores stored with the original MultiRM (`neg_prob.csv`) that are higher
than the score. Each modification has its own null scores, 150 of them (149 for AtoI), and the
fraction is always taken over 150. It follows that:

- A p-value is a multiple of 1/150. In the example above, 6 of the 150 null scores for m6A are
  higher than 0.693416, which gives 0.04.
- The same probability can be a call for one modification and not for another. Compare
  probabilities within a modification, and p-values across modifications.
- The cutoff is applied to every position and every modification separately, so a long
  sequence gets many calls at the default of 0.05. Lower `--multirm_alpha` for a shorter list.

MultiRM scores all 12 modifications at every position, whatever the base there, and a call is
not checked against the base. The `base` column lets you check, for example, that an m6A call
is at an A.

!!! warning "Scores differ from those of the authors' script"
    MultiRM's own script, `Scripts/main.py`, transposes the 3-mer input before the model reads
    it. Each score it reports then depends only on the first 3-mer of the window. RNA Zoo
    passes the whole window, as 49 3-mers, which is the input described under
    [What it does](#what-it-does). Scores from RNA Zoo and from that script do not match.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --multirm_input tests/data/multirm_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place. Use
`-profile docker,gpu` for the GPU image. Results go to `results/multirm/multirm_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-multirm-cpu:latest \
  multirm_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-multirm:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
`multirm_predict.py` also takes `--alpha` (default 0.05) and `--plot`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--multirm_input` | `null` | FASTA file |
| `--multirm_alpha` | `0.05` | p-value cutoff for `predicted_sites.tsv` |
| `--multirm_plot` | `false` | Also write per-sequence heatmaps |

## Limitations

- **Known issue.** Scores differ from those of the authors' script `Scripts/main.py`
  ([Output](#output)).
- MultiRM's vocabulary holds the 64 3-mers of A, C, G and T, only 30 of the 61 3-mers with N and
  none with other letters. A window with any other 3-mer cannot be encoded. Its scores are `NA`,
  it is never called as a site, and the run warns with the number of such windows per sequence.
  One letter outside A, C, G, T, U and N puts `NA` at every position whose window holds it,
  which is up to 51 positions.
- RNA Zoo does not write the attention report of the authors' script, which names the
  nucleotides with the highest attention weights (its `--top` and `--att_window` options). It
  writes the probabilities and the p-values only.
