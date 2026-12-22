# RhoFold+

Predict RNA 3D structure from a single sequence.

- **Paper:** [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02487-0)
- **Source:** https://github.com/ml4bio/RhoFold
- **License:** Apache 2.0
- **Device:** CPU or GPU (images `rnazoo-rhofold-cpu` and `rnazoo-rhofold`).

## What it does

RhoFold+ predicts the 3D structure of an RNA from its sequence alone. For each sequence you get
a full-atom model as a PDB file, a secondary structure, and a confidence value for every residue
(pLDDT).

RNA Zoo runs RhoFold+ in its single-sequence mode, so you supply no multiple sequence alignment
(MSA) and none is built or read. The authors' README describes this mode as less accurate than
prediction with an MSA, and as a way to get a quick reference structure. A sequence can be up to
1,022 nt long. [DRfold2](DRfold2.md), the other 3D predictor in RNA Zoo, has no length limit,
needs a GPU, and takes far longer per sequence. For the secondary structure alone, use
[SPOT-RNA](SPOTRNA.md), which has no length limit.

The model has 126.9 million parameters. A transformer and an invariant point attention structure
module take their input from a built-in RNA-FM language model and refine the structure over 10
recycling passes.

## Input

Give RhoFold+ a FASTA file of RNA sequences. RNA Zoo uppercases them and changes T to U.

Each sequence must be at most 1,022 nt, which is the limit of the built-in RNA-FM. A longer
sequence is not cut. It fails, as an empty record does, with
`WARNING: RhoFold failed for <header>` in the log, and its directory holds only `log.txt`. The
other sequences still run, and no error is raised as long as one sequence yields a structure, so
after a run with long sequences, count the PDB files against your sequences. If every sequence
fails, for example one over-length sequence run alone, a Nextflow run stops with
`Missing output file(s) ... unrelaxed_model.pdb`.

Example (`tests/data/rhofold_test.fa`):

```
>tRNA_fragment
GCGGAUUUAGCUCAGUUGGGAGAGCGCCAGACUGAAGAUCUGGAGGUCCUGUGUUCGAUCCACAGAAUUCGCACCA
```

### Time and memory

In RNA Zoo's resource benchmark, a 100-nt sequence took 68 s on 8 CPU cores, with 1.7 GB of
RAM, and 7 s on one NVIDIA RTX A5500, with 1.7 GB of GPU memory. Memory rises with length. At
400 nt RhoFold+ used 11.6 GB of RAM, or 13.4 GB of GPU memory.

No sequence over 400 nt was measured. A longer one needs more memory, so run your longest
sequence alone first to see whether it fits. If a task runs out of memory,
[Troubleshooting](../troubleshooting.md#exit-status-137-and-the-error-output-ends-in-killed)
says what you see and what to do.

## Output

RNA Zoo writes one directory per sequence, named after the first word of its header (`/` and `:`
become `_`):

- `unrelaxed_model.pdb`: the 3D model, with pLDDT × 100 in the B-factor column
- `ss.ct`: the secondary structure (Watson-Crick and GU pairs with probability above 0.5, at
  most one partner per base)
- `results.npz`: distograms (`dist_n`, `dist_p`, `dist_c`), the base-pair probability map
  (`ss_prob_map`) and per-residue pLDDT from 0 to 1 (`plddt`)
- `log.txt`: the run log

!!! warning "pLDDT in the PDB file is shifted by one residue"
    The original RhoFold+ code writes each residue's pLDDT into the B-factor of the next
    residue, and the last residue's into the first. If you need pLDDT per residue, read `plddt`
    from `results.npz` and not the B-factor column.

pLDDT is the model's own confidence in each residue. Higher means more confident.

Example, for the input above:

```python
import numpy as np
plddt = np.load("rhofold_out/tRNA_fragment/results.npz")["plddt"][0]  # one value per residue
```

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --rhofold_input tests/data/rhofold_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place. Use
`-profile docker,gpu` for the GPU image. Results go to `results/rhofold/rhofold_out/<name>/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-rhofold-cpu:latest \
  rhofold_predict.py -i /data/input.fa -o /out
```

For the GPU image, use `rnazoo-rhofold:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
The command exits with code 0 even if every sequence fails.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--rhofold_input` | `null` | FASTA file |
| `--rhofold_relax_steps` | `0` | Amber relaxation steps; leave at `0` (see Limitations) |

## Limitations

- **Known issue.** pLDDT in the PDB file is shifted by one residue ([Output](#output)).
- RNA Zoo does not run the authors' MSA mode.
- RNA Zoo does not run Amber relaxation. The images have no OpenMM, so leave
  `--rhofold_relax_steps` at `0`. With a value above 0, each sequence fails after its unrelaxed
  outputs have been written.
