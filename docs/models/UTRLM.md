# UTR-LM

Predict mean ribosome loading, translation efficiency or expression level from 5' UTR sequences.

- **Paper:** [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00823-9)
- **Source:** https://github.com/a96123155/UTR-LM
- **License:** GPL-3.0
- **Device:** CPU or GPU (images `rnazoo-utrlm-cpu` and `rnazoo-utrlm`).

## What it does

UTR-LM reads a 5' UTR and returns one number for it. Which number depends on `--utrlm_task`:
mean ribosome loading (MRL), which is the number of ribosomes carried by a reporter mRNA with
that UTR, log translation efficiency (TE), or log expression level. Higher means more in each
case.

It reads only the last 50 nt (`mrl`) or 100 nt (`te`, `el`) of a sequence, the part next to the
start codon, so a longer UTR is scored on its 3' end alone. That suits a 5' UTR you are designing
or comparing, for example a set of candidates for a construct. The `mrl` head
was trained on synthetic 50-nt libraries, which makes it the one to use for designed UTRs of that
length. For translation efficiency of a whole mRNA, rather than of a UTR in a reporter, use
[RiboNN](RiboNN.md).

The model is a 6-layer transformer with 1.2 million parameters including the MRL head,
pretrained on 5' UTRs, among them 214,349 Ensembl 5' UTRs from human, rat, mouse, chicken and
zebrafish. A small head reads the embedding of the start token:

| Task | Predicts | Scored part of each UTR | Head trained on |
|------|----------|-------------------------|-----------------|
| `mrl` | Mean ribosome loading | Last 50 nt | Synthetic 50-nt 5' UTR libraries |
| `te` | Log translation efficiency (Ribo-seq over RNA-seq RPKM) | Last 100 nt | HEK293T, PC3 or human muscle (`--utrlm_cell_line`) |
| `el` | Log expression level (RNA-seq RPKM) | Last 100 nt | Same three |

## Input

Give UTR-LM a FASTA file of 5' UTR sequences. RNA Zoo uppercases them and changes U to T. A, C,
G, T and U are the only letters it can read: an `N`, or any other IUPAC code, stops the run with
a bare `KeyError` from the tokenizer. 5' UTRs taken from an assembly do carry N, so drop or trim
those records first.

- **A sequence longer than the task's window keeps its last 50 nt (`mrl`) or 100 nt (`te`,
  `el`).** The 5' end beyond that is not read, and the `sequence` column of the output shows the
  part that was.
- **A shorter sequence is scored whole.**
- **An empty record is skipped** with a warning, so the output has one row fewer than your FASTA
  has records.

Example (from `tests/data/utrlm_test.fa`):

```
>synthetic_utr_1
AATTCCGGAATTCCGGAATTCCGGAATTCCGGAATTCCGGAATTCCGGAA
>synthetic_utr_3
ATGATGATGATGATGATGATGATGATGATGATGATGATGATGATGATGATG
```

## Output

`utrlm_out/predictions.tsv`: `header`, `sequence` (the scored part) and one prediction column,
`mean_ribosome_loading`, `translation_efficiency_log` or `expression_level_log`.

Example, `mrl` task (the 51-nt `synthetic_utr_3` loses its first base):

```
header	sequence	mean_ribosome_loading
synthetic_utr_1	AATTCCGGAATTCCGGAATTCCGGAATTCCGGAATTCCGGAATTCCGGAA	8.053340
synthetic_utr_3	TGATGATGATGATGATGATGATGATGATGATGATGATGATGATGATGATG	6.575327
```

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --utrlm_input tests/data/utrlm_test.fa --utrlm_task mrl
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/utrlm/utrlm_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-utrlm-cpu:latest \
  utrlm_predict.py -i /data/input.fa -o /out --task mrl --model-dir /opt/utrlm/Model
```

For the GPU image, use `rnazoo-utrlm:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
For `te` or `el`, add `--cell-line HEK`, `pc3` or `Muscle`. Prediction uses cross-validation
fold 0. With `--folds all` the 10 folds of `te` and `el` are averaged, and `mrl` ships fold 0
only.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--utrlm_input` | `null` | FASTA of 5' UTRs |
| `--utrlm_task` | `mrl` | `mrl`, `te` or `el` |
| `--utrlm_cell_line` | `HEK` | `HEK`, `pc3` or `Muscle`; used by `te` and `el` |
| `--utrlm_checkpoint` | `null` | Absolute path to a fine-tuned `.pt`, used instead of the bundled weights; the run stops if it does not fit the task's model |

## Fine-tuning on your own data

If you have measured ribosome loading, translation efficiency or expression for 5' UTRs of your
own, RNA Zoo can train UTR-LM on them. It starts from the pretrained backbone for the task and
trains the whole model, backbone and new head, the way the authors' own fine-tuning scripts do
(`MJ3_...` for MRL and `MJ4_...` for TE and EL, in `Scripts/UTRLM_downstream/`). Use it when your
measurements come from a library or a cell type the bundled heads were not trained on.

### Input

A table with one row per UTR and two columns that matter:

| Column | What it holds |
|--------|---------------|
| `utr` | The 5' UTR sequence. RNA Zoo uppercases it and changes U to T |
| your label column | The measured value, as a number. Name it with `--utrlm_finetune_label` |

RNA Zoo reads the file as tab-separated only if its name ends in `.tsv`, and as comma-separated
otherwise. A row with no value in the label column is dropped before training.

### Command

```bash
nextflow run main.nf -profile docker,cpu \
  --utrlm_finetune_input my_training_data.csv \
  --utrlm_finetune_label my_mrl \
  --utrlm_finetune_task mrl
```

From a clone of the repository, this command fine-tunes on the test fixture, 200 synthetic UTRs
with 2 epochs, which checks that the step runs and not what it learns:

```bash
nextflow run main.nf -profile docker,cpu \
  --utrlm_finetune_input tests/data/utrlm_finetune.csv \
  --utrlm_finetune_label mrl_test \
  --utrlm_finetune_epochs 2 \
  --utrlm_finetune_patience 1
```

### Outputs

In `results/utrlm_finetune/utrlm_finetune_out/`:

- `best_model.pt`: the weights from the epoch with the lowest validation loss
- `predictions.tsv`: the input table with a `predicted` column added, for every row, training
  rows included

`predictions.tsv` does not mark which rows were held out, so a correlation computed over the
whole file is optimistic: most of those rows trained the model. For a measure of fit, read the
training and validation loss, which the log prints every ten epochs. To predict new UTRs with the
result, pass the absolute path of `best_model.pt` as `--utrlm_checkpoint` with the same
`--utrlm_task`. That file is not copied into the task, so it has to be at a path the container
can see.

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--utrlm_finetune_input` | `null` | Training table |
| `--utrlm_finetune_label` | `null` (required) | Label column |
| `--utrlm_finetune_task` | `mrl` | `mrl`, `te` or `el`; sets the backbone variant, its pretrained weights and the scored length |
| `--utrlm_finetune_epochs` | `100` | Maximum epochs |
| `--utrlm_finetune_patience` | `20` | Early-stopping patience (epochs) |
| `--utrlm_finetune_lr` | `0.01` | SGD learning rate |
| `--utrlm_finetune_batch_size` | `32` | Batch size |
| `--utrlm_finetune_val_frac` | `0.2` | Fraction of rows held out for validation |
| `--utrlm_finetune_pretrained` | `null` | Starting weights: leave unset for the task's pretrained backbone, `none` for random weights, or a file (below) |
| `--utrlm_finetune_seed` | `1337` | Seed of every random draw: split, initialization, batch order, dropout |

Training follows the authors' settings: stochastic gradient descent with momentum 0.9 and weight
decay 1e-4, the Huber loss, and no learning-rate schedule. By default it starts from the
pretrained backbone that the authors' README fine-tunes for the task, in
`/opt/utrlm/Model/Pretrained/`: `ESM2SISS_FS4.1_..._epoch93.pkl` for `mrl` and
`ESM2SI_3.1_..._MLMLossMin.pkl` for `te` and `el`.

### Starting weights

`--utrlm_finetune_pretrained` decides what training starts from:

| Value | Training starts from |
|-------|----------------------|
| not set (the default) | The pretrained backbone for the task, as described above |
| `none` | Random weights |
| A pretraining checkpoint, for example another file in `/opt/utrlm/Model/Pretrained/` | That backbone. Such a file holds the backbone alone |
| A whole predictor: a `best_model.pt` from an earlier run, or a file in `/opt/utrlm/Model/Downstream/` | Its backbone and its head |

A file must be at a path that is visible inside the container. Leave the parameter out for the
default. The literal word `null` is read as a file name and stops the run with
`Error: starting checkpoint not found: null`.

Before training starts, the log reports how many tensors were loaded. If any backbone tensor
does not load, the run stops there. The only tensors that may be missing from the file, or
present in it and unused, are the output layers of the two pretraining objectives
(`supervised_linear` and `structure_linear`). The predictor does not use them.

??? note "Details: repeatability, and where this differs from the authors' scripts"
    Every random draw, which is the train and validation split, the initialization of new
    weights, the batch order and dropout, follows `--utrlm_finetune_seed`, 1337 by default as in
    the authors' scripts. A run with the same seed, input, CPU model and number of CPU threads
    repeats exactly. Another thread count or CPU model changes the rounding of the arithmetic,
    and with it the results slightly, by about 2e-6 in the predictions on the test data. Two
    GPU runs also repeat exactly, but a GPU run and a CPU run train different models: on the
    test data their predictions differed by up to 1.25.

    Three things differ from the authors' fine-tuning scripts, each for a reason:

    - **Split.** RNA Zoo makes one random split, of the size `--utrlm_finetune_val_frac`, since
      this step returns one model. The authors cross-validate over 10 folds, and the README's
      MRL command trains the first fold only.
    - **Batches.** `--utrlm_finetune_batch_size` is a number of UTRs per batch, as the parameter
      has always meant here. The authors fill each batch with up to 4,096 tokens of UTRs of
      similar length, which is about 80 UTRs of 50 nt or 40 of 100 nt.
    - **Stopping and selection.** RNA Zoo runs at most 100 epochs, stops after 20 without a
      lower validation loss, and keeps the weights with the lowest one, which bounds the run
      time. The authors run 300 epochs and keep the weights with the highest validation Spearman
      correlation.

## Limitations

- **Known issue.** For `el` with `Muscle`, two checkpoints match each fold, and RNA Zoo's script
  `utrlm_predict.py` takes whichever the file system lists first.
- **Known issue.** Releases up to 1.0.1 failed at the first batch of fine-tuning
  ([changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md)).
- `mrl` uses a different backbone from `te` and `el`, so a `te` or `el` value is not comparable
  with an `mrl` value.
