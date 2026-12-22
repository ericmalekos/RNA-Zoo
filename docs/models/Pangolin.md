# Pangolin

Predict how genetic variants change splice-site strength, with models trained on four tissues.

- **Paper:** [Genome Biology 2022](https://doi.org/10.1186/s13059-022-02664-4)
- **Source:** https://github.com/tkzeng/Pangolin
- **License:** [GPL-3.0](https://github.com/tkzeng/Pangolin/blob/main/LICENSE), a copyleft license, for the code and the models it ships. Public Docker distribution is permitted (the Dockerfile is in this repository, and rebuilders are bound by the same license); commercial users should review the GPL-3.0 redistribution clauses for their use.
- **Device:** CPU or GPU (images `rnazoo-pangolin-cpu` and `rnazoo-pangolin`).

## What it does

Pangolin predicts how a genetic variant changes the strength of the splice sites near it. For
each variant and gene you get two numbers: the largest increase and the largest decrease in
splice score among the positions around the variant, each with its position.

Pangolin reads a variant by its position in a reference genome. It therefore needs the genome
FASTA and a gene annotation as well as the variants, and it scores a variant only inside an
annotated gene. The annotation is a database that you build once from a GTF (see
[Building the annotation database](#building-the-annotation-database)).
[SpliceAI](SpliceAI.md) answers the same question, and [Splicing](overview.md#splicing) sets
the two side by side.

The model is a dilated residual convolutional network trained on splice-site usage from RNA-seq
of heart, liver, brain and testis in human, rhesus macaque, mouse and rat. Twelve models, three
per tissue, read 5,000 nt on each side of a variant and score each position within
`--pangolin_distance` of it. Each position keeps its largest increase and its largest decrease
across tissues.

## Input

Pangolin needs three files:

1. **Variants.** A VCF, or a CSV with a header row and the columns `CHROM,POS,REF,ALT` (other
   names via `--pangolin_column_ids`). The file name must end in `.vcf` or `.csv`. Compressed
   files are not read.
2. **A reference FASTA**, plain or gzipped. Pangolin reads it with pyfastx, which builds its own
   index, a file `<fasta>.fxi` beside the FASTA. When you run the image directly, that folder
   must be writable the first time.
3. **A gffutils annotation database**, built from a GTF as described below.

Chromosome names must be the same in the FASTA and in the annotation. Between the variant file
and the FASTA, Pangolin adds or removes a `chr` prefix where that makes the names match.

Example VCF (Pangolin's own `examples/brca.vcf`, GRCh37):

```
##fileformat=VCFv4.2
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO
chr17	41276135	.	T	G	.	.	.
```

### Building the annotation database

Pangolin uses the exon boundaries of the annotation as the annotated splice sites. Build the
database once from a GTF with Pangolin's `create_db.py`. The image includes the script:

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/gtf_dir:/work \
  ghcr.io/ericmalekos/rnazoo-pangolin-cpu:latest \
  python /opt/conda/envs/pangolin/bin/create_db.py /work/gencode.v38.annotation.gtf.gz
# writes /work/gencode.v38.annotation.db
```

By default `create_db.py` keeps only transcripts tagged `Ensembl_canonical` (`--filter None`
keeps all). The [authors' README](https://github.com/tkzeng/Pangolin) links prebuilt GENCODE
release 38 databases for GRCh38 and GRCh37.

!!! warning "A GTF without `Ensembl_canonical` tags needs `--filter None`"
    If no transcript in your GTF carries the tag, the default database holds the genes and none
    of their exons. Pangolin still runs. With the mask on, which is the default, it then reports
    no decrease in splice score for any variant, and every entry ends in
    `Warnings:NoAnnotatedSitesToMaskForThisGene`. Add `--filter None` to the end of the
    `create_db.py` command and build the database again.

## Output

RNA Zoo writes one file, `pangolin_out/<input name>.pangolin.vcf` (or `.csv`). It is your input
with a `Pangolin` INFO field added (VCF) or a `Pangolin` column added (CSV).

The field holds one entry per overlapping gene, and the entries are joined by commas. In a CSV,
each entry after the first lands in an extra, unnamed column. An entry has four parts:

```
gene_id|pos:largest_increase|pos:largest_decrease|Warnings:
```

- `gene_id`: the gene, as named in the annotation database
- `pos:largest_increase`: the position where the splice score rises most, and the size of the
  rise
- `pos:largest_decrease`: the position where the splice score falls most, and the size of the
  fall
- `Warnings:`: nothing, or `NoAnnotatedSitesToMaskForThisGene` (see
  [Building the annotation database](#building-the-annotation-database))

Positions are relative to the variant. With `--pangolin_score_cutoff`, every position whose
change reaches the cutoff is listed instead of the largest two.

This example is a ZEB2 variant from a GRCh38 CSV run with `--pangolin_distance 500`. Scores are
rounded to two decimals but can print with extra digits:

```
CHROM,POS,REF,ALT,Pangolin
chr2,144401198,C,T,ENSG00000169554.24|-12:0.5299999713897705|1:-0.8600000143051147|Warnings:
```

### Reading the output

A score is a change in the probability that Pangolin gives a position of being a splice site,
that is, the value with the variant minus the value without it. It lies between -1 and 1, and a
negative number is a decrease. A negative position has a lower genome coordinate than the
variant, and a positive position a higher one.

With the mask on, which is the default, an increase is reported only at a position that is not
an annotated splice site, and a decrease only at an annotated one. In the example, the score of
an annotated splice site falls by 0.86 at position 1, and the score of position -12, which is
not an annotated site, rises by 0.53.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu \
  --pangolin_variants /path/to/variants.vcf \
  --pangolin_reference_fasta /path/to/genome.fa \
  --pangolin_annotation_db /path/to/annotation.db
```

Use `-profile docker,gpu` for the GPU image. Results go to `results/pangolin/pangolin_out/`.

From a clone of the repository, this command runs Pangolin on the repository's test files, which
are one variant, a 12,000-nt reference and a database with one gene:

```bash
nextflow run main.nf -profile docker,cpu \
  --pangolin_variants tests/data/pangolin/test_variants.vcf \
  --pangolin_reference_fasta tests/data/pangolin/mini_ref.fa \
  --pangolin_annotation_db tests/data/pangolin/mini_annotation.db
```

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/inputs:/work \
  ghcr.io/ericmalekos/rnazoo-pangolin-cpu:latest \
  pangolin_predict.py -i /work/variants.vcf -r /work/genome.fa \
    -a /work/annotation.db -o /work/variants.pangolin
```

For the GPU image, use `rnazoo-pangolin:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Pangolin adds `.vcf` or `.csv` to the output prefix. The distance, mask, score cutoff and CSV
column names are `-d`, `-m` (`True` or `False`), `-s` and `-c`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--pangolin_variants` | `null` | VCF or CSV of variants |
| `--pangolin_reference_fasta` | `null` | Reference FASTA; required |
| `--pangolin_annotation_db` | `null` | gffutils database; required |
| `--pangolin_distance` | `50` | Positions scored on each side of the variant |
| `--pangolin_mask` | `'True'` | `True` sets gains at annotated sites and losses at unannotated sites to 0; `false` turns this off |
| `--pangolin_score_cutoff` | `null` | List every position with an absolute change at or above this value |
| `--pangolin_column_ids` | `null` | CSV only: chromosome, position, REF and ALT column names (`CHROM,POS,REF,ALT` when unset) |

## Limitations

- **Known issue.** A variant near either end of a chromosome stops the run. Pangolin's README
  says that such variants are skipped, and in the release 1.0.4 images they are not. Within
  5,000 nt plus `--pangolin_distance` of the start of a chromosome, the program ends without a
  message (exit code 245). Within 5,000 nt minus `--pangolin_distance` of the end, a variant
  inside a gene stops it with a Python `RuntimeError`, in most cases
  `narrow(): length must be non-negative`. In both cases the
  output file holds only the records before that variant, or none if it is the first, and the
  variants after it are not scored. Under Nextflow the task fails and no file is written to
  `results/pangolin/`. A variant a little further from the end, up to 5,000 nt plus
  `--pangolin_distance`, is scored without a warning, over fewer positions. Before you run, take
  out every variant that close to either end. Such variants are most likely on a short sequence,
  such as a small contig or the mitochondrial genome.
- Only substitutions (REF and ALT of equal length) and simple indels (REF or ALT a single base)
  are scored, and in a VCF only the first ALT allele of each record.
- A variant gets no score, and a warning in the log, when it lies outside annotated genes, has a
  REF allele longer than twice `--pangolin_distance`, or does not match the reference. Its
  record is written to the output without a `Pangolin` entry.
- Scores are not reported per tissue.
