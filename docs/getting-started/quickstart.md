# Quick start

This page walks through a first run with one small model, then shows how to run your own data
and several models in one command. You need Nextflow, Docker and a clone of the repository
([Installation](installation.md)), and you type the commands in the cloned folder.

The commands use Docker and the CPU images. With an NVIDIA GPU, write `gpu` instead of `cpu` in
the profile. With Singularity or Apptainer, write `singularity` instead of `docker`
([Run on a cluster](cluster.md)). Orthrus, HydraRNA and DRfold2 need a GPU and are skipped under
`cpu`.

## A first run

Predict the secondary structure of one short RNA with SPOT-RNA. The input is a test file that
comes with the clone:

```bash
nextflow run main.nf -profile docker,cpu --spotrna_input tests/data/spotrna_test.fa
```

`--spotrna_input` does two things: it names the input file, and it is what makes SPOT-RNA run.
The first time, the run also downloads the SPOT-RNA image (0.6 GB), so it takes longer than it
will afterwards.

Nextflow prints a header and then one line per model, which it updates in place. At the end
the screen looks like this:

```
 N E X T F L O W   ~  version 26.04.6

Launching `main.nf` [tiny_babbage] revision: d0959bfd7e

executor >  local (1)
[d0/f57b6e] RNAZOO:SPOTRNA (spotrna) | 1 of 1 ✔
```

The run has worked when the line of the model ends in `1 of 1 ✔`. The name in the first pair
of brackets and the code in the second differ every time, and a wide terminal or another
Nextflow version lays the line out a little differently. With the image already on the machine,
this run took about half a minute on 4 CPU cores.

The prediction is in `results/spotrna/spotrna_out/`:

```bash
cat results/spotrna/spotrna_out/structures.txt
```

```
>2zzm_B
GGCAGAUCUGAGCCUGGGAGCUCUCUGCC
((((((...(((((...).))))))))))
```

The file repeats the name and the sequence of each RNA, and adds its predicted structure in
dot-bracket notation. Two matching brackets are a base pair, and a dot is an unpaired
nucleotide. The same folder holds the structure in two more formats and the pair probabilities
([SPOT-RNA](../models/SPOTRNA.md#output) describes them).

Besides `results/`, the run leaves `work/` in the folder you ran it from. Nextflow runs each
task in a directory of its own there, and the code in brackets on the screen, `d0/f57b6e`
above, is the start of that directory's name. `.nextflow.log` and the hidden folder
`.nextflow/` hold Nextflow's own records of the runs.

If a run stops with an error instead,
[Troubleshooting](../troubleshooting.md#if-a-run-stops) shows how to read the message and how to
continue with `-resume`. It also says when to delete `work/`.

## Run one model

A model runs only when its input is set, so there is nothing to switch off. If no input is
set, or a parameter name is misspelled, Nextflow starts and ends without running anything and
without an error. To run your own data, give the model's input parameter your file:

```bash
# RNA embeddings (RNA-FM)
nextflow run main.nf -profile docker,cpu --rnafm_input my_rna.fa

# Translation efficiency (RiboNN): a TSV of 5' UTR, CDS and 3' UTR sequences
nextflow run main.nf -profile docker,cpu --ribonn_input my_transcripts.tsv

# RNA 3D structure (RhoFold+)
nextflow run main.nf -profile docker,cpu --rhofold_input my_rna.fa

# RNA modifications (MultiRM)
nextflow run main.nf -profile docker,cpu --multirm_input my_rna.fa
```

Each model's page gives its input format and parameters, and
[Choosing a model](../models/overview.md#choosing-a-model) helps you pick one.

Parameters of RNA Zoo take two dashes, as in `--rnafm_input`. Options of Nextflow itself take
one, as in `-profile` and `-resume`.

## Run several models

Set several inputs and the models run in parallel:

```bash
nextflow run main.nf -profile docker,cpu \
  --rnafm_input sequences.fa \
  --spotrna_input sequences.fa \
  --multirm_input sequences.fa
```

Each model is one task. It receives the whole input file and gets its own line on the screen.

## Output directory and CPUs

Each model writes to `<outdir>/<model>/`, with `results/` as the default `--outdir`.
`--<model>_outdir` moves one model's results. Each task gets `--task_cpus` CPUs (default 4), and
the thread limits inside the containers follow it. A value above the number of cores of the
machine stops the run. RNA Zoo sets no memory or time limit, so on a cluster you set them
yourself ([Run on a cluster](cluster.md#use-the-scheduler)).

```bash
nextflow run main.nf -profile docker,cpu \
  --rnafm_input sequences.fa \
  --outdir my_project/results \
  --task_cpus 8
```

The results are laid out by model:

```
results/
  ribonn/
    ribonn_out/
      prediction_output.txt
  rnafm/
    rnafm_out/
      sequence_embeddings.npy
      labels.txt
  spotrna/
    spotrna_out/
      structures.txt
  ...
```

Most models put their files one level down, in `<model>_out/`. Riboformer, TranslationAI and
CodonTransformer write straight into `results/<model>/`. Each model's page lists its files.
The installation tests (`test`, `test_gpu` and `test_singularity`) write to `results_test/`
instead of `results/`.

## Parameters file

For many parameters, write them to a YAML file and pass it with `-params-file`.
`nextflow.config` lists every parameter with its default.

```yaml
outdir: my_results
rnafm_input: data/rna_sequences.fa
rnafm_per_token: true
multirm_input: data/rna_sequences.fa
multirm_alpha: 0.01
```

```bash
nextflow run main.nf -profile docker,cpu -params-file my_params.yml
```

On the command line, a switch such as `--rnafm_per_token` takes `true`, `false` or no value,
which means `true`.

## Next

- [Fine-tuning](../finetuning.md): train a predictor on your own labeled sequences, with nine
  of the ten foundation models, RiboNN or UTR-LM.
- [Run on a cluster](cluster.md): Singularity or Apptainer, and a job scheduler.
- [Run without Nextflow](../direct-docker.md): each image with a plain `docker run`.
