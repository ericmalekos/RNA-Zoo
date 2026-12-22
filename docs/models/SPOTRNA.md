# SPOT-RNA

Predict RNA secondary structure, including pseudoknots and non-canonical base pairs.

- **Paper:** [Nature Communications 2019](https://doi.org/10.1038/s41467-019-13395-9)
- **Source:** https://github.com/jaswindersingh2/SPOT-RNA
- **License:** MPL-2.0 (code). The model archive is hosted outside the repository and states no
  terms of its own; the README names MPL-2.0 for the project without saying whether it covers
  the archive, so commercial use and redistribution of the weights are unclear.
- **Device:** CPU or GPU (images `rnazoo-spotrna-cpu` and `rnazoo-spotrna`).

## What it does

SPOT-RNA predicts which bases of an RNA pair with each other, from the sequence alone. Its
structures can include pseudoknots and non-canonical pairs. For each sequence you get the
structure as a dot-bracket line, the list of pairs, and the probability of every possible pair.

SPOT-RNA takes a sequence of any length, and memory is what limits it in practice (see
[Input](#input)). For a 3D structure, use [RhoFold+](RhoFold.md) or [DRfold2](DRfold2.md).

The model is five separately trained networks, built from 2D ResNet blocks, a 2D BiLSTM and a
fully connected block, with 17.5 million parameters in all. They were trained on 10,814 bpRNA
structures and then on 120 high-resolution structures by transfer learning. SPOT-RNA averages
their base-pair probability maps and calls pairs at 0.335 or more, keeping only the most
probable partner of each base.

## Input

Give SPOT-RNA a FASTA file of RNA sequences. RNA Zoo uppercases them and changes T to U. Letters
other than A, C, G and U are not refused and draw no warning.

The authors' README quotes about 16 GB of RAM for sequences under 500 nt. With longer sequences
or less memory, run your longest sequence alone first. If a task runs out of memory,
[Troubleshooting](../troubleshooting.md#exit-status-137-and-the-error-output-ends-in-killed)
says what you see and what to do.

Example (`tests/data/spotrna_test.fa`):

```
>2zzm_B
GGCAGAUCUGAGCCUGGGAGCUCUCUGCC
```

## Output

In `spotrna_out/`:

- `structures.txt`: header, sequence and dot-bracket line for each sequence; pseudoknots use
  `[]` and `{}`
- per sequence, named after the first word of its header (`/` and `:` become `_`): the pairs in
  `<name>.bpseq` and `<name>.ct`, and the L × L pair probabilities (upper triangle) in `<name>.prob`
- with plotting on: `<name>_contact.png`, a heatmap of `<name>.prob`

Example `structures.txt`, for the input above:

```
>2zzm_B
GGCAGAUCUGAGCCUGGGAGCUCUCUGCC
((((((...(((((...).))))))))))
```

### Reading the output

The pairs in `structures.txt`, `<name>.bpseq` and `<name>.ct` are the called pairs: probability
0.335 or more, one partner per base. `<name>.prob` holds the probability of every pair, as a
text matrix that `numpy.loadtxt` reads, so you can apply a cutoff of your own. The dot-bracket
line has three kinds of bracket. A pair that fits none of them is left out of the line, so the
`.bpseq` and `.ct` files are the complete record of the pairs.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --spotrna_input tests/data/spotrna_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place. Use
`-profile docker,gpu` for the GPU image. On the CPU, SPOT-RNA uses `--task_cpus` threads
(default 4). Results go to `results/spotrna/spotrna_out/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-spotrna-cpu:latest \
  spotrna_predict.py -i /data/input.fa -o /out --cpu 4
```

For the GPU image, use `rnazoo-spotrna:latest`, add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`
and replace `--cpu 4` with `--gpu 0` (the default, `--gpu -1`, runs on the CPU). Add `--plot`
for the heatmaps.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--spotrna_input` | `null` | FASTA file |
| `--spotrna_plot` | `false` | Also write `<name>_contact.png` heatmaps |

## Limitations

- If any sequence yields no structure, as an empty record does, the run ends with an error after
  the others finish. The log names each such sequence
  (`ERROR: SPOT-RNA wrote no structure for <header>`) and shows the end of SPOT-RNA's own output. Under Nextflow the task then fails, and the other structures stay in its work
  directory, not in `results/`. Take those sequences out, or fix them, and run again.
