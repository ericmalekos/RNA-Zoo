# RiboNN

Predict translation efficiency (TE) from mRNA sequence for 78 human cell types and tissues.

- **Paper:** [Nature Biotechnology 2025](https://www.nature.com/articles/s41587-025-02712-x)
- **Source:** https://github.com/Sanofi-Public/RiboNN
- **License:** Sanofi academic, non-commercial license for the code ([LICENSE](https://github.com/Sanofi-Public/RiboNN/blob/main/LICENSE)) and the weights ([MODEL WEIGHTS LICENSE](https://github.com/Sanofi-Public/RiboNN/blob/main/MODEL%20WEIGHTS%20LICENSE.txt)). The grant covers use, copying, modification and merging for academic or non-profit, non-commercial purposes only. The RNA Zoo image is redistributed with the permission of the model's authors; anyone using it is bound by these terms.
- **Device:** CPU or GPU (images `rnazoo-ribonn-cpu` and `rnazoo-ribonn`).

## What it does

RiboNN predicts translation efficiency (TE), the ribosome footprints on an mRNA relative to the
amount of that mRNA. For each transcript you get one TE value in each of 78 human cell types and
tissues at once, and their mean, as a table.

Use it when you know an mRNA's three regions separately, because the input is a table with one
column for the 5' UTR, one for the CDS and one for the 3' UTR, not a FASTA file. Pass
`--ribonn_species mouse` for the mouse models, which cover 68 cell types and load only on the
GPU image (see [Limitations](#limitations)). For stability rather
than translation, [Saluki](Saluki.md) reads the same regions from one FASTA file that marks the
CDS in uppercase.

The model is a convolutional network of 250,382 parameters: an input layer, 10 convolution blocks
and a two-layer head that returns one value per cell type. Its authors trained it on TE measured
in 1,076 human and 835 mouse ribosome profiling samples with matched RNA-seq, from the Gene
Expression Omnibus. RNA Zoo averages 50 separately trained copies of the network.

## Input

Give RiboNN a tab-separated table with a header row and the columns `tx_id`, `utr5_sequence`,
`cds_sequence` (start through stop codon) and `utr3_sequence`.

What RiboNN does with a row it cannot use depends on the problem:

- **A CDS that is not a multiple of 3 nt, or does not end in a stop codon, fails the run.** Fix
  the column before running, or drop that transcript.
- **An empty `utr5_sequence` or `utr3_sequence` field also fails the run**, with an `IndexError`
  or a `TypeError` and no rows written. Transcripts with no annotated 5' UTR are ordinary in
  GENCODE, so drop those rows.
- **A transcript over the model's input size is dropped from the output**, without stopping the run,
  so the output has fewer rows than your table. The limits are 12,288 nt in all, 1,381 nt for the
  5' UTR and 11,937 nt for the CDS plus the 3' UTR together.

Example (`tests/data/ribonn_prediction_input.txt`, sequences shortened):

```
tx_id	utr5_sequence	cds_sequence	utr3_sequence
ENST00000215375.7	AGACGTCCCTGCGCGTCG...	ATGCTGCCCGCCGCGCTG...	GCGGTGCGTACCCGGTGT...
```

## Output

`ribonn_out/prediction_output.txt`, tab-separated: the input columns, one
`predicted_TE_<cell type>` column per cell type, and `mean_predicted_TE` (the mean over cell
types). Values are on the paper's TE scale, a log-ratio residual, not log2 TE.

Example (sequence columns omitted):

```
tx_id	predicted_TE_HEK293	predicted_TE_HeLa	...	mean_predicted_TE
ENST00000215375.7	1.0705105	1.0321615	...	1.0564895
```

### Reading the output

The scale comes from how the training labels were made. For each sample the authors normalized
the ribosome profiling and RNA-seq counts of every transcript with a centered log-ratio, then
took TE as the residual of a regression of one on the other. A value is therefore a relative
measure within its column: a higher number means more ribosome footprints than that regression
predicts from the transcript's mRNA level, compared with the other transcripts in the same
sample. It is not the log2 ratio of ribosome footprints to mRNA, and it has no unit.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --ribonn_input tests/data/ribonn_prediction_input.txt
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/ribonn/ribonn_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.tsv:/data/input.tsv \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-ribonn-cpu:latest \
  bash -c "cd /app && python3 /opt/bin/ribonn_predict.py -i /data/input.tsv -o /out --species human"
```

For the GPU image, use `rnazoo-ribonn:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
For a fine-tuned checkpoint, mount it and add `--checkpoint <file> --target <column>`.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--ribonn_input` | `null` | Input table |
| `--ribonn_species` | `human` | `human` or `mouse` models; ignored with `--ribonn_checkpoint` |
| `--ribonn_checkpoint` | `null` | Absolute path to a fine-tuned `.ckpt`, used instead of the pretrained models |
| `--ribonn_finetune_target` | `null` | With `--ribonn_checkpoint`: the column the checkpoint was trained on; names the output column |

## Fine-tuning on your own data

If you have measured TE yourself, in a cell type or a condition the model does not cover, RNA Zoo
can carry the pretrained human model over to it: the convolution layers keep what they learned
from the published data, and a new head is trained on your column.

### Input

The same table as for prediction, with one more column: your TE values, as numbers. Name that
column with `--ribonn_finetune_target`. A row with no value in it is dropped.

```bash
nextflow run main.nf -profile docker,cpu \
  --ribonn_finetune_input my_training_data.tsv \
  --ribonn_finetune_target TE_MyCondition
```

### Outputs

In `results/ribonn_finetune/ribonn_finetune_out/`:

- `predictions.tsv`: `tx_id`, `fold` and `predicted_<target>`, each transcript predicted while
  held out
- `fold<k>/`: the checkpoint with the best validation R² in fold k

Each transcript is predicted by the fold that did not train on it, so compare `predictions.tsv`
with your own column to judge the fine-tuned model.

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--ribonn_finetune_input` | `null` | Training table |
| `--ribonn_finetune_target` | `null` (required) | Column with the TE values |
| `--ribonn_finetune_phase1_epochs` | `50` | Phase 1: new head on frozen convolution layers |
| `--ribonn_finetune_phase2_epochs` | `150` | Phase 2: all layers, learning rate cut tenfold to 1e-5 |
| `--ribonn_finetune_patience` | `50` | Phase 2 early stopping on validation R² |
| `--ribonn_finetune_folds` | `5` | Cross-validation folds, at least 2 |

The folds, the validation rows and the new head's initialization are seeded (42), so a rerun on
the same data and the same kind of device repeats. A CPU run and a GPU run split the data the
same way but train slightly different models. Under `-profile gpu` both phases run on the GPU.

### Predicting with the result

Run the prediction step again with `--ribonn_checkpoint` set to the `.ckpt` file in one of the
`fold<k>/` folders, and `--ribonn_finetune_target` set to the same column name. Give the
checkpoint as an absolute path, because this step runs from `/app` inside the image, and it is not
copied into the task, so the container has to be able to see it. The output then holds `tx_id` and
`predicted_<target>` only, since a fine-tuned model predicts your one column instead of the 78.
Without `--ribonn_finetune_target` that column is named `predicted_TE`.

## Limitations

- **Known issue.** `--ribonn_species mouse` fails on the CPU image. The mouse checkpoints were
  saved on a GPU and the model's loader reads them without mapping them to the CPU, so the run
  stops with `RuntimeError: Attempting to deserialize object on a CUDA device but
  torch.cuda.is_available() is False`. On the GPU image, with a GPU present, they load and
  predict (checked on an NVIDIA RTX A5500), so use `-profile docker,gpu` for the mouse models.
- **Known issue.** Releases up to 1.0.1 stopped at the second fold of fine-tuning
  ([changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md)).
- Fine-tuning starts from the human model only. `--ribonn_species` applies to prediction and has
  no effect on it.
- The test profile fine-tunes on `tests/data/ribonn_finetune.tsv`, which is 200 synthetic
  transcripts with 2 folds and 1 epoch per phase. It checks that the step runs, not what it
  learns, so its predictions mean nothing.
