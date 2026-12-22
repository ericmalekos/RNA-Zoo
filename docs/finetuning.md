# Fine-tuning

If you have sequences with a measurement or a class for each one, RNA Zoo can train a predictor
for that label on top of a foundation model. The foundation model turns each sequence into an
embedding, and a small model, called a head, learns to predict your label from the embedding.
The head can be linear, an MLP or XGBoost. The label can be a number (regression) or a class
(classification). The foundation model's own weights are not changed.

This page covers the nine models of the RNA foundation models track. SpliceBERT, the tenth
foundation model, has no fine-tuning parameters. RiboNN, UTR-LM and RiboTIE are fine-tuned in
their own ways, described under [Other fine-tuning](#other-fine-tuning).

## Quick start

```bash
nextflow run main.nf -profile docker,cpu \
  --rnafm_finetune_input my_labels.tsv \
  --rnafm_finetune_label te
```

This command embeds the sequences of `my_labels.tsv` with RNA-FM and trains a linear head to
predict the column `te`. Results go to `results/rnafm_finetune/rnafm_finetune_out/`. For another
model, change the prefix (see [Supported models](#supported-models)).

## Input

A table with a header row. RNA Zoo reads it as tab-separated, or as comma-separated if the file
name ends in `.csv`. It needs the columns `name` and `sequence` and a label column, whose name
you give with `--<prefix>_finetune_label`. An empty name, sequence or label stops the run. Other
columns are ignored, so one table can hold several label columns.

```
name	sequence	te
seq_001	GGGUGCGAU...	1.42
seq_002	AUUCCGAGA...	0.87
```

RNA Zoo decides from the labels which kind of predictor to train:

- **Classification**, if any label is not a number, or if all labels are whole numbers with at
  most 10 distinct values.
- **Regression** otherwise.

`--<prefix>_finetune_task regression` or `classification` overrides this. Set `regression` if
your labels are measurements that happen to be whole numbers with few distinct values, such as
scores from 1 to 5. RNA Zoo would otherwise read them as classes. `metrics.json` records the
task that was used.

## Supported models

Each model's parameters start with its prefix, for example `--rnafm_finetune_input`.

| Model | Prefix | Embedding width | Embed and train in one run |
|-------|--------|-----------------|----------------------------|
| [RNA-FM](models/RNAFM.md) | `rnafm` | 640 | CPU or GPU |
| [RiNALMo](models/RiNALMo.md) | `rinalmo` | 1280 | CPU or GPU |
| [ERNIE-RNA](models/ERNIERNA.md) | `ernierna` | 768 | CPU or GPU |
| [Orthrus](models/Orthrus.md) | `orthrus` | 512 | GPU only; always embeds with `large-4track` |
| [HydraRNA](models/HydraRNA.md) | `hydrarna` | 1024 | GPU only |
| [RNAErnie](models/RNAErnie.md) | `rnaernie` | 768 | CPU or GPU |
| [PlantRNA-FM](models/PlantRNAFM.md) | `plantrnafm` | 480 | CPU or GPU |
| [CaLM](models/CaLM.md) | `calm` | 768 | CPU or GPU |
| [mRNABERT](models/mRNABERT.md) | `mrnabert` | 768 | CPU or GPU |

Training on saved embeddings runs on the CPU for every model and accepts any width, for
example 256 from an Orthrus `base-4track` run.

## Two ways to run

RNA Zoo can embed the sequences and train the head in one run, or train on embeddings that an
earlier run saved. The first takes one command. Use the second when you want to try several
heads or several labels, because the sequences are then embedded only once.

### Embed and train in one run

This is what the [quick start](#quick-start) does, and it is the default. RNA Zoo embeds the
`sequence` column in the model's own image and then trains the head. The `linear` and `mlp`
heads are available this way, and `xgboost` stops the run with an error.

The embedding step runs with the model's default settings. The model's other parameters, such
as `--rnafm_max_len` or `--rnafm_batch_size`, do not reach it, so Orthrus always embeds with
`large-4track`, whatever `--orthrus_variant` says. The one exception is `--ernierna_pooling`,
which ERNIE-RNA applies here too. The input rules of the model's page still hold, so a model
that cuts long sequences cuts them here as well. To embed with other settings, embed first and
train on the saved embeddings.

### Train on saved embeddings

Give the `sequence_embeddings.npy` of an earlier run with `--<prefix>_finetune_embeddings`. RNA
Zoo then skips the foundation model and trains the head in the CPU-only `rnazoo-finetune-head`
image. All three heads work, and the `sequence` column is not needed.

```bash
# 1. Embed once; my_seqs.fa holds the table's sequences in the table's order
nextflow run main.nf -profile docker,cpu --rnafm_input my_seqs.fa --outdir results_emb

# 2. Train heads on the saved embeddings, as often as needed
nextflow run main.nf -profile docker,cpu \
  --rnafm_finetune_input my_labels.tsv \
  --rnafm_finetune_label te \
  --rnafm_finetune_embeddings results_emb/rnafm/rnafm_out/sequence_embeddings.npy \
  --rnafm_finetune_head_type xgboost \
  --rnafm_finetune_lr 0.1
```

The example sets `--rnafm_finetune_lr 0.1`, because an XGBoost head at the default learning
rate predicts close to the mean label (see [Reading the output](#reading-the-output)).

!!! warning "The table and the embedding file must have the same rows in the same order"
    The rows of the `.npy` must be the table's rows, in the same order. The trainer checks only
    that the two have the same number of rows. It does not check the order, and it does not
    check which model or which sequences made the file. A table in another order, or an
    embedding file from another run with as many rows, trains without an error and gives
    predictions that mean nothing.

    The embedding run writes `labels.txt` beside the `.npy`, with the sequence names in row
    order. Put the rows of your table in that order. If the embedding run skipped a sequence,
    the `.npy` has fewer rows than the table, and training stops with an error such as
    `labels rows (30) != embeddings rows (29)`.

**Known issue.** The `rnazoo-finetune-head` image has no `ps`, which Nextflow needs to collect
task metrics. A run on saved embeddings with `-with-trace`, `-with-report` or `-with-timeline`
stops with exit 1 and the message
`Command 'ps' required by nextflow to collect task metrics cannot be found`. Leave those three
options off for such a run. `-with-dag` works.

## Heads

Choose the head with `--<prefix>_finetune_head_type`.

| Head | Architecture | Runs in |
|------|--------------|---------|
| `linear` (default) | One linear layer | Either way |
| `mlp` | Linear layer to 64 units, ReLU, dropout 0.2, linear output layer | Either way |
| `xgboost` | XGBoost, up to 200 trees of depth 6 | Saved embeddings only |

If you have no reason to prefer one, start with `linear`. To compare heads, save the embeddings
once and train each head on them, so that each gets the same training and validation rows.

### How a head is trained

1. **Split.** RNA Zoo puts 80% of your rows in a training set and 20% in a validation set, at
   random with a fixed seed (42). For classification it draws the split within each class, so
   every class with two or more rows is in both sets.
2. **Train.** The linear and MLP heads are trained with the Adam optimizer, 32 rows at a time.
   Training stops after 5 epochs without improvement, and the weights with the lowest validation
   loss are kept. XGBoost stops after 10 rounds without improvement on the validation rows.
3. **Scale.** For regression with a linear or MLP head, the labels are standardized on the
   training rows. Predictions are returned on the original scale of your labels.

## Outputs

In `results/<prefix>_finetune/<prefix>_finetune_out/`:

- `predictions.tsv`: for every row, `name`, `true`, `predicted` and `split` (`train` or `val`);
  classification adds a `prob_<class>` column per class.
- `metrics.json`: metrics for all rows, the training rows and the validation rows. Regression:
  MSE, R², Pearson r and Spearman r. Classification: accuracy, macro and weighted F1, AUROC (two
  classes only), the confusion matrix, and precision, recall and F1 per class. A metric that
  cannot be computed is `null`.
- `best_head.pt`: the linear or MLP head's weights and settings. An XGBoost head is saved as
  `best_head.ubj`, with its settings in `best_head_config.json`.

### Reading the output

`metrics.json` gives the metrics three times, in the blocks `overall` (all rows), `train` and
`val`, after the row counts `n_total`, `n_train` and `n_val`. Judge the head by `val`, because
`train` is computed on the rows the head was fitted to and `overall` mixes the two sets. The
validation rows are not an independent test either, because they decide when training stops.
For a number that you intend to report, hold out a test set.

Known issues in these numbers:

- **An XGBoost head at the default learning rate predicts close to the mean label.** XGBoost
  gets the default of the other heads, `1e-3`, and at most 200 trees. On the 30 sequences of
  `tests/data/foundation_finetune.tsv`, with RNA-FM embeddings, its validation R² was then
  -0.93, against 0.60 at a learning rate of 0.1. Set `--<prefix>_finetune_lr` when you choose
  `xgboost`.
- **AUROC can be `null` for two classes.** In a run that embeds and trains, AUROC is written as
  `null`, without a message, for RiNALMo, RNAErnie, PlantRNA-FM, CaLM and mRNABERT, whose images
  have no scikit-learn. Training on saved embeddings computes it.
- **Spearman r ignores ties.** Equal predictions get different ranks. This matters for an
  XGBoost head, whose predictions repeat. In one test with 8 distinct predictions in 30 rows,
  `metrics.json` reported a validation Spearman r of 0.600, and the tie-aware value was 0.878.

### Holding out a test set

The workflow has no parameter for a test set. The training script, `finetune_head.py`, has one:
`--split-file`. Run the script yourself in the `rnazoo-finetune-head` image, on saved
embeddings, in a directory that holds your table, the embedding file and the split file.
[Run without Nextflow](direct-docker.md) shows how to start a container on your own files.

```bash
tsv_to_fasta.py -i my_labels.tsv -o table --label-col te --no-fasta
finetune_head.py -e sequence_embeddings.npy -l table_labels.txt --names table_names.txt \
  --split-file my_split.txt -o head_out
```

These are the two commands that the workflow runs when it trains on saved embeddings, with
`--split-file` added. The first writes the labels and the names of the table to
`table_labels.txt` and `table_names.txt`, one per line. `my_split.txt` is a file that you write.
It has one line per row of the table, in the same order, and each line is `train` or `test`.

The `test` rows are kept out of training and out of the decision when to stop. The validation
rows are drawn from the `train` rows only. `metrics.json` then has a fourth block, `test`, and
`predictions.tsv` marks those rows `test`. The script also takes `--head-type`, `--task`,
`--epochs` and `--lr`, with the defaults of the table below.

## Common parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--<prefix>_finetune_input` | `null` | Labeled table; setting it starts fine-tuning |
| `--<prefix>_finetune_label` | `null` | Label column (required) |
| `--<prefix>_finetune_embeddings` | `null` | Saved `(N, D)` embeddings `.npy`; the head is then trained on them and the sequences are not embedded |
| `--<prefix>_finetune_head_type` | `linear` | `linear`, `mlp` or `xgboost` (`xgboost` on saved embeddings only) |
| `--<prefix>_finetune_task` | `auto` | `auto`, `regression` or `classification` |
| `--<prefix>_finetune_epochs` | `20` | Maximum epochs for the linear and MLP heads |
| `--<prefix>_finetune_lr` | `1e-3` | Learning rate, for Adam or XGBoost |
| `--<prefix>_finetune_outdir` | `null` | Output directory; `<outdir>/<prefix>_finetune` when unset |

## Test profiles

```bash
# Embed and train in one run, regression; also runs the inference test profile
nextflow run main.nf -profile test_finetune,docker,cpu

# Train on saved embeddings, regression
nextflow run main.nf -profile test_finetune_from_emb,docker,cpu

# Train on saved embeddings, classification of two classes
nextflow run main.nf -profile test_finetune_classify,docker,cpu
```

Each covers eight of the nine models (all but HydraRNA) on 30 sequences whose labels follow GC
content. Under `cpu`, `test_finetune` skips Orthrus. The two profiles that train on saved
embeddings use a random embedding file. The profiles show that every step runs, not how well
the heads learn, and nothing in them compares a metric. `test_finetune` writes to
`results_test/`, and the other two write to `results/`.

## Limitations

- **Known issues** are described where they apply, under
  [Train on saved embeddings](#train-on-saved-embeddings) and
  [Reading the output](#reading-the-output).
- Each row has one label. Multi-label classification is not supported.
- Classes are not reweighted, so a rare class weighs only as much as its rows.
- There is no hyperparameter search. The validation fraction, the patience and the batch size
  are fixed.
- The workflow has no test set of its own ([Holding out a test set](#holding-out-a-test-set)).

## Other fine-tuning

- **[RiboTIE](models/RiboTIE.md):** every run fine-tunes the pretrained models on the sample's
  reads before it calls ORFs. `--ribotie_max_epochs` and `--ribotie_patience` control the
  training.
- **[RiboNN](models/RiboNN.md#fine-tuning-on-your-own-data):** transfer learning from the
  pretrained human model to a new translation efficiency (TE) column, with cross-validation.
- **[UTR-LM](models/UTRLM.md#fine-tuning-on-your-own-data):** fine-tunes the pretrained model
  and a new head on 5' UTRs with a numeric label, as the authors' fine-tuning scripts do.

The test profile runs RiboNN and UTR-LM fine-tuning on small synthetic tables. In releases up
to 1.0.1 neither ran to the end. The
[changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md) has the details.
