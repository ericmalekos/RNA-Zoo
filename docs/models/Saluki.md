# Saluki

Predict mRNA half-life from sequence.

- **Paper:** [Genome Biology 2022](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-022-02811-x)
- **Source:** https://github.com/calico/basenji (Saluki model)
- **License:** Apache-2.0 code; CC BY 4.0 weights (Zenodo)
- **Device:** CPU or GPU (images `rnazoo-saluki-cpu` and `rnazoo-saluki`).

## What it does

Saluki gives each mRNA one stability score. The score is the first principal component of
standardized log half-lives: unitless, not hours or log2 units. Higher means more stable. Use the
scores to rank transcripts or to compare variants of a construct.

Saluki reads where the coding sequence starts and ends and where the exons meet, so give it
mRNAs whose CDS you know. It was trained on human and mouse genes, and RNA Zoo runs the human
output. Give the exon lengths if you have them, because without them one of the model's six
inputs stays at zero, which is not what the model saw in training.

The network reads six values per nucleotide: A, C, G, U, a codon-frame bit at the first
nucleotide of each CDS codon, and a splice bit at the last nucleotide of each exon. Six
convolution blocks, a GRU and dense layers turn those into one number. The authors trained it on
consensus half-lives of 13,921 human and 14,463 mouse genes, from 39 human and 27 mouse decay
datasets. RNA Zoo averages 50 separately trained copies of the network.

## Input

Give Saluki a FASTA file of mRNA sequences with the UTRs in lowercase and the CDS in uppercase.
A transcript is named by the first word of its header. Three rules follow from the encoding:

- **The uppercase span sets the CDS**, from its first to its last uppercase letter. The frame
  bits are set only if that span is a multiple of 3 nt. A sequence written entirely in lowercase
  has no CDS and no frame bits, and one written entirely in uppercase is read as all CDS.
- **A transcript over 12,288 nt keeps its last 12,288 nt**, which is the length the model reads.
  The 5' end beyond that is dropped.
- **A shorter transcript is filled with zeros at its 3' end** to that length, as in the authors'
  own FASTA script.

```
>tx1
gcgccgagcggcATGCTGTGCGGCCGCTGGTGAcgaccgtctag
```

Give the exon lengths as well, in a TSV with the columns `name` and `exon_lengths`, as a
comma-separated list in transcript order. This sets the splice bits as in training. The lengths
of a transcript must sum to its sequence length, or the run stops. A transcript with no row gets
no splice bits and is named in a warning, which says how many transcripts are affected. For a
single-exon construct the list is one number, the length of the sequence.

```
name	exon_lengths
tx1	20,24
```

## Output

Saluki writes three files:

- `predictions.tsv`: one row per transcript, with the mean and standard deviation over the 50
  models and whether exon lengths were given
- `preds.npy`: every model's score, shape `(N, 1, 50)`, in the row order of `names.txt`
- `names.txt`: the transcript names, one per line, in the order of the rows of `preds.npy`

For `tests/data/saluki_test.fa`, run on the CPU image, `predictions.tsv` is:

```
name	saluki_score_mean	saluki_score_sd	splice_channel_set
test_transcript_1	-0.346583	0.438420	false
```

### Reading the output

Read `saluki_score_mean` as a rank, not a measurement. The training labels were standardized log
half-lives, so the scale is centered on the human genes the model was trained on, and the spread
you see depends on which transcripts you chose to score. `saluki_score_sd` is the
spread across the 50 copies of the network, which says how much they agree, not how accurate they
are. `splice_channel_set` is `false` for every transcript you gave no exon lengths for, and those
scores are not comparable with the rest.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu \
  --saluki_input /path/to/input.fa --saluki_exons /path/to/exons.tsv
```

Use `-profile docker,gpu` for the GPU image. Results go to `results/saluki/saluki_out/`.

From a clone of the repository, this command runs Saluki on its test file, which has no exon
lengths:

```bash
nextflow run main.nf -profile docker,cpu --saluki_input tests/data/saluki_test.fa
```

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/exons.tsv:/data/exons.tsv \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-saluki-cpu:latest \
  saluki_predict.py -i /data/input.fa --exons /data/exons.tsv -o /out
```

For the GPU image, use `rnazoo-saluki:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--saluki_input` | `null` | FASTA, UTRs lowercase and CDS uppercase |
| `--saluki_exons` | `null` | Exon-length TSV (`name`, `exon_lengths`); recommended |
| `--saluki_species` | `human` | Which output to read; only `human` works |

**Known issue with `--saluki_species mouse`.** The run fails. Saluki's network was trained with a
human and a mouse output, but the image builds it with one output, so reading the mouse one
(`--data-head 1` in RNA Zoo's script `saluki_predict.py`) raises an `IndexError`. Leave the
parameter at `human`.

## Limitations

- **Known issue.** `--saluki_species mouse` fails with an `IndexError`
  ([Parameters](#parameters)). Leave it at `human`.
