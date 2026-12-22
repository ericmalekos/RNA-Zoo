# DRfold2

Predict RNA 3D structure from a single sequence, without alignments or templates.

- **Paper:** [PLOS Biology 2026](https://doi.org/10.1371/journal.pbio.3003659)
- **Source:** https://github.com/leeyang/DRfold2
- **License:** MIT, as stated in the upstream README (the repository has no LICENSE file). The
  model weights carry no license statement, and the bundled [Arena](https://github.com/pylelab/Arena)
  refinement tool declares no license. The RNA Zoo image is redistributed with the permission of
  the model's authors.
- **Device:** GPU only (image `rnazoo-drfold2`); skipped with a warning under `-profile cpu`.

## What it does

DRfold2 predicts the 3D structure of an RNA from its sequence alone. For each sequence you get a
full-atom model as a PDB file. With `--drfold2_cluster` you also get alternative models, up to
five models in all.

DRfold2 needs an NVIDIA GPU, and one sequence takes from minutes to more than an hour (see
[Time and memory](#time-and-memory)). It has no length limit. [RhoFold+](RhoFold.md), the other
3D predictor in RNA Zoo, runs on a CPU or a GPU, takes sequences of up to 1,022 nt, and needs
far less time per sequence (see the times on both pages).

The model combines a pretrained RNA composite language model (RCLM) with a denoising structure
module. The image holds four configurations of it, each with 20 files of trained weights
(checkpoints), which come to 334.9 million parameters with the RCLM. Together they predict
end-to-end models and geometry restraints. A post-processing step then selects the top model
and optimizes it with those restraints as potentials, and Arena rebuilds the full-atom model.

## Input

Give DRfold2 a FASTA file of RNA sequences. RNA Zoo uppercases them and changes T to U. An empty
sequence is skipped with a warning.

Example (`tests/data/drfold2_test.fa`, a 24-nt UUCG hairpin):

```
>uucg_hairpin
GAGCGGCAUCUUCGGAUGCCGCUC
```

### Time and memory

In RNA Zoo's resource benchmark, on one NVIDIA RTX A5500, a 50-nt sequence took about
7 minutes, with 1.7 GB of GPU memory, and a 200-nt sequence about 65 minutes, with 3.2 GB. Both
grow with length, and no sequence over 200 nt was measured.

RNA Zoo runs each FASTA record as a separate DRfold2 job, one after another, so the times of the
sequences in a file add up.

## Output

RNA Zoo writes one PDB file per sequence to `drfold2_out/`, named after the sequence's header
(`/`, spaces and `:` become `_`):

- `<name>.pdb`: the top model, which is `relax/model_1.pdb` in DRfold2's own output
- with clustering on: the alternative models, as `<name>_alt2.pdb`, `<name>_alt3.pdb` and so on.
  DRfold2 makes up to five models in all.

Example, for the input above: `drfold2_out/uucg_hairpin.pdb`, which opens in PyMOL, ChimeraX or
Biopython.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,gpu --drfold2_input tests/data/drfold2_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Results go to `results/drfold2/drfold2_out/`.

## Run with Docker

```bash
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all \
  -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-drfold2:latest \
  drfold2_predict.py -i /data/input.fa -o /out
```

Add `--cluster` for the alternative models and `--keep-intermediate` to keep each sequence's
working directory (`_drfold2_work_<name>/` in the output directory). With `--cluster`,
`--cluster-timeout` limits the clustering step, to 600 s by default, as
[Limitations](#limitations) explains. When the clustering settles, building the alternative
models about doubles the run time: for a 30-nt sequence, 5 min 48 s to the top model and 5 min
25 s more for four alternatives.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--drfold2_input` | `null` | FASTA file |
| `--drfold2_cluster` | `false` | Also write alternative models from a clustering pass |
| `--drfold2_cluster_timeout` | `600` | Seconds the clustering step may run after the top model is written; then it is stopped and only the top model is written |
| `--drfold2_keep_intermediate` | `false` | Keep each sequence's working directory; it stays in the Nextflow task directory and is not published |

## Limitations

- **Known issue.** With `--drfold2_cluster`, you may get the top model and no alternative
  models. DRfold2's clustering step does not finish on some inputs, and the test hairpin
  `tests/data/drfold2_test.fa` is one of them. RNA Zoo stops the step once the top model has
  been written for `--drfold2_cluster_timeout` seconds without a cluster list. It keeps the top
  model and prints a warning, which reads as follows with the default timeout:

    ```
    Warning for <header>: the clustering step did not finish within 600 s of the top model and was stopped; only the top model is written
    ```

    A longer timeout does not help on such an input, because the step does not settle however
    long it runs. When it does settle, it takes seconds. Before release 1.0.4 there was no
    timeout, and such a run did not end (see the
    [changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md)).

- An error on any sequence stops the run. The sequences after it in the FASTA file are not
  predicted. A letter that DRfold2 does not read, such as X, is such an error: RNA Zoo does not
  check the letters first, so the run fails minutes in, after the model passes, with
  `IndexError: list index out of range`.

- RNA Zoo does not run DRfold2's optional OpenMM refinement (`script/refine.py`). The image has
  no OpenMM.

??? note "Details: why the clustering step may not finish"
    DRfold2's clustering step (`PotentialFold/Clust.py`) moves its RMSD cutoff in 0.2 Å steps
    until the largest cluster holds 15 to 50% of the 80 models, or until the cutoff reaches its
    lower or upper bound. On some inputs it alternates
    between two cutoffs without end. For `tests/data/drfold2_test.fa`, the largest cluster holds
    47 of the 80 models at one cutoff and 11 at the other. The time limit covers this search
    only. The alternative models are built after the cluster list and are not timed.
