# Riboformer

Predict codon-level ribosome density in a target condition from a reference ribo-seq dataset and
the coding sequence.

- **Paper:** [Nature Communications 2024](https://www.nature.com/articles/s41467-024-46241-8)
- **Source:** https://github.com/lingxusb/Riboformer
- **License:** MIT (code and weights)
- **Device:** CPU or GPU (images `rnazoo-riboformer-cpu` and `rnazoo-riboformer`).

## What it does

Riboformer takes ribosome profiling coverage you have measured in one sample, the reference, and
predicts the coverage the same genes would show in a second condition, the target, one value per
codon. You get a column of predicted densities, one line per scored codon, and a second file that
says which gene and codon each line belongs to.

Each of the five pretrained models was trained on one pair of conditions. `bacteria_cm_mg`, for
example, reads coverage from a chloramphenicol-filtered E. coli sample and predicts what the
high-Mg flash-frozen protocol would have measured, which is how the authors separate a
protocol's artifacts from the biology. Use Riboformer when your organism and condition match one
of the five rows below. If what you want is which ORFs are translated in your samples, use
[RiboTIE](RiboTIE.md), which reads the aligned reads directly.

The model has 163,577 parameters: five convolution blocks and one transformer block for each of
its two inputs, the reference density in a 40-codon window and the identity of those 40 codons.
RNA Zoo runs the authors' two programs in order, `data_processing.py` to turn your coverage files
into those windows and `transfer.py` to apply one of the pretrained models:

| Model | Predicts |
|-------|----------|
| `yeast_disome` (default) | Yeast disome profiles, from monosome occupancy |
| `bacteria_cm_mg` | E. coli profiles, high-Mg flash-frozen protocol |
| `yeast_aging` | Aged yeast (day 4) |
| `worm_aging` | Aged worm (day 12) |
| `covid_model` | SARS-CoV-2 (24 hpi) |

## Input

Put six files in one directory and give the directory as `--riboformer_input`:

| File | What it is |
|------|------------|
| `<reference>_f.wig`, `<reference>_r.wig` | The reference sample's coverage, one file per strand: `_f` forward, `_r` reverse |
| `<target>_f.wig`, `<target>_r.wig` | The target sample's coverage, the same two strands |
| one file ending in `.fasta` | The genome |
| one file ending in `.gff3` | The annotation |

`<reference>` and `<target>` are the names you pass as `--riboformer_reference_wig` and
`--riboformer_target_wig`. The target files must be present, because the preprocessing step reads
them as it builds its windows, although the prediction itself uses only the reference.
`tests/data/riboformer/` is a working example to copy. If the directory holds more than one
`.fasta` or `.gff3` file, the first of each is used and the others are ignored.

Riboformer's own code reads these files by fixed rules, so check four things:

1. **The WIG header line** has the layout of the bundled files,
   `fixedStep  chrom=<FASTA id>  start=1  step=1`, with two spaces between the fields. The code
   finds the chromosome name by its position in the line.
2. **The first line of each WIG** is skipped. In the bundled files it is a track line.
3. **No FASTA ID contains "chr".** The code strips "chr" from the chromosome name wherever it
   appears in the WIG header, and the name then has to match a FASTA ID exactly.
4. **A FASTA record named `Mito`** is skipped.

Not every gene is scored: only coding sequences over 200 nt, and of those only the top
`--riboformer_threshold` percent by mean coverage in the reference.

## Output

Riboformer writes:

- `model_prediction.txt`: one predicted density per window and line, on the log2 scale used in
  training
- `pause_indices.txt`: copied through only if the input directory has one
- `ribosome_density_plot.png`: with `--riboformer_plot true`

The gene and codon of each window (`zc.txt`) stay in the task's directory under `work/`, in
`datasets/nf_input/`. Its two columns are the gene's position in the list of CDS features read
from the GFF3, counted within its own FASTA record, and the codon's position along that gene, in
the row order of `model_prediction.txt`, which carries no identifiers of its own.

Example (test profile on the CPU image, `bacteria_cm_mg`). On the GPU image the values agree to
about three decimals (largest difference 0.002 over the 8,460 codons) and change by as much from
one GPU run to the next:

```
5.106406211853027344e+00
4.372481346130371094e+00
```

### Reading the output

A value is the predicted read count of that codon in the target condition, after the counts were
divided by the mean coverage of the genes over 200 nt and put on a log2 scale with an offset. A
codon the model expects no reads at is 0, and higher values mean more ribosome density. Because
that normalization uses the mean coverage of the run's own reference sample, compare values
within one run and not between runs.

??? note "Details: the exact scale"
    `data_processing.py` stores each coverage value as `log2(d * 50 / m + 32) * 100`, where `d`
    is the reads summed over a codon's three nucleotides and `m` is the mean per-nucleotide
    reference coverage over the genes longer than 200 nt. `transfer.py` rescales the model's
    input by `v / 100 - 5`, and the model was trained on labels rescaled the same way, so a
    predicted value `p` stands for `d = m * (2 ** p - 1) / 1.5625`. The codon index in `zc.txt`
    counts from 30 nt before the annotated start, since the code adds 30 nt of context at each
    end of a gene.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu \
  --riboformer_input /path/to/data_dir \
  --riboformer_reference_wig ref_sample \
  --riboformer_target_wig target_sample
```

Use `-profile docker,gpu` for the GPU image. Results go to `results/riboformer/`.

From a clone of the repository, this command runs Riboformer on the example directory, which
holds a subsample of the E. coli dataset:

```bash
nextflow run main.nf -profile docker,cpu \
  --riboformer_input tests/data/riboformer \
  --riboformer_reference_wig GSM3358138_filter_Cm_ctrl \
  --riboformer_target_wig GSM3358140_freeze_Mg_ctrl \
  --riboformer_model bacteria_cm_mg
```

## Run with Docker

Mount the data directory into `datasets/`. The outputs, `zc.txt` included, are written into it.

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/data_dir:/opt/Riboformer/datasets/my_data \
  ghcr.io/ericmalekos/rnazoo-riboformer-cpu:latest \
  bash -c "python data_processing.py -d my_data -r ref_sample -t target_sample && python transfer.py -i my_data -m yeast_disome"
```

For the GPU image, use `rnazoo-riboformer:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--riboformer_input` | `null` | Input directory |
| `--riboformer_reference_wig` | `null` | Reference WIG name, without `_f.wig` (required) |
| `--riboformer_target_wig` | `null` | Target WIG name (required) |
| `--riboformer_model` | `yeast_disome` | Pretrained model |
| `--riboformer_psite` | `14` | P-site offset (nt) |
| `--riboformer_wsize` | `40` | Window in codons; the models need 40 |
| `--riboformer_threshold` | `25` | Percent of genes kept, by reference coverage |
| `--riboformer_bundled_dataset` | `null` | Dataset in the image, instead of `--riboformer_input` |
| `--riboformer_plot` | `false` | Plot the predictions |

`--riboformer_wsize` is halved in the code, so an odd value is rounded down without a message
(`41` gives the same output as `40`). Anything below 40 stops in TensorFlow, and a value of 42 or
more runs but changes the output without a message.

## Bundled datasets

The image carries the authors' own datasets in `/opt/Riboformer/datasets/`. Only
`GSE119104_Mg_buffer` (E. coli) and `GSE139036_disome` (yeast) hold WIG, FASTA and GFF3 files,
so only those two can be run with `--riboformer_bundled_dataset`. For the E. coli set:

```bash
nextflow run main.nf -profile docker,cpu \
  --riboformer_bundled_dataset GSE119104_Mg_buffer \
  --riboformer_reference_wig GSM3358138_filter_Cm_ctrl \
  --riboformer_target_wig GSM3358140_freeze_Mg_ctrl \
  --riboformer_model bacteria_cm_mg
```

## Limitations

- **Known issue.** `transfer.py` predicts from every file ending in `xc.txt` in the dataset
  folder, and each bundled dataset already holds one, so a bundled run mixes the authors'
  precomputed windows into the output. Keep no other `*xc.txt` in your own input directory.
- **Known issue.** Preprocessing stops when no coding sequence in the GFF3 is longer than 200 nt,
  because the normalization step then takes a percentile of an empty list.
  `--riboformer_threshold` cannot cause that and raising it cannot cure it. A threshold of `0`
  instead leaves no scored windows and ends with `IndexError: too many indices for array`, and
  there raising it is the fix. The annotation needs at least two coding sequences over 200 nt:
  with exactly one, the run ends with that same `IndexError` at every threshold. The message the
  pipeline prints asks you to lower the threshold, which helps in none of these cases.
- A pretrained model knows one organism and one pair of conditions. Nothing in the pipeline
  checks that your data match the model you chose.
