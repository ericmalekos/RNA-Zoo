# CodonTransformer

Optimize codon usage for protein sequences across 164 organisms.

- **Paper:** [Nature Communications 2025](https://www.nature.com/articles/s41467-025-58588-7)
- **Source:** https://github.com/Adibvafa/CodonTransformer
- **License:** Apache 2.0
- **Device:** CPU or GPU (images `rnazoo-codontransformer-cpu` and `rnazoo-codontransformer`).

## What it does

For each protein you give it, CodonTransformer writes one DNA coding sequence whose codons are
the ones the target organism uses in its highly expressed genes. You get a FASTA file of those
coding sequences.

Reach for it when you are about to express a protein in a host and want its codons chosen for
that host. You name the host with `--codontransformer_organism`, and the model reads the protein
sequence alone, with no expression data, no UTRs and no annotation. With the default setting it
picks one codon per residue, and in RNA Zoo's test runs the output translated back to the input
protein exactly. Nothing forces that: the authors' `match_protein` option is off, and sampling can
change a residue. Check the translation if you sampled, or if the protein is 2,046 amino acids or
longer, where the stop codon is lost.

The model is a transformer encoder of 89.6 million parameters, in the BigBird form, which reads
the organism, each amino acid and the codon positions together. The base model was trained on
about 1 million genes from 164 organisms. The image holds the model its authors then fine-tuned
on highly expressed genes, the top 10% by codon usage index, of 13 organisms and two chloroplast
genomes.

## Input

Give CodonTransformer a FASTA file of protein sequences, in one-letter code. Lowercase is
accepted, and a trailing `*` or `_` is read as the stop. A `*` inside the sequence is accepted
without a warning and encoded as something else (`MALW*MRLLPLL` came back as codons for
`MALWQQMRLLPLL` and a stop), so remove internal stops first.

```
>test_protein_1
MALWMRLLPLLALLALWGPDPAAAFVN
```

The organism must be spelled as one of the 164 entries of `ORGANISM2ID` in the authors'
[`CodonUtils.py`](https://github.com/Adibvafa/CodonTransformer/blob/v1.6.7/CodonTransformer/CodonUtils.py),
for example `Homo sapiens`, `Mus musculus` or `Escherichia coli general`. Any other spelling
stops the run with `ValueError: Invalid organism name`.

A protein of 2,046 amino acids or more loses its stop codon, without a warning: the model reads
2,046 tokens and the stop is one of them, so the output is 2,046 codons either way. A protein of
exactly 2,046 residues keeps every residue but ends in an amino acid codon, and a longer one
loses the residues past 2,046 as well.

An ambiguous residue is replaced, also without a warning: `X` becomes alanine, `U` cysteine and
`O` lysine, while `B`, `Z` and `J` become one of the two residues each stands for, drawn at
random. The output then encodes a slightly different protein. Any other character, for example a
digit or a gap, stops the run with
`ValueError: Invalid characters in protein sequence`, and an empty record with
`ValueError: Protein sequence cannot be empty`. The output file then holds the records written
before the one that stopped it.

## Output

`optimized_codons.fa`: one DNA coding sequence per protein, under the same header, ending in a
stop codon for proteins up to 2,045 amino acids. Example (`tests/data/codontransformer_test.fa`, `Homo sapiens`, test profile):

```
>test_protein_1
ATGGCCCTGTGGATGAGGCTGCTGCCCCTGCTGGCCCTGCTGGCCCTGTGGGGCCCTGACCCTGCTGCCGCCTTTGTGAACTGA
```

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu \
  --codontransformer_input tests/data/codontransformer_test.fa \
  --codontransformer_organism "Homo sapiens"
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
Use `-profile docker,gpu` for the GPU image. Results go to `results/codontransformer/`.

## Run with Docker

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-codontransformer-cpu:latest \
  codon_transformer_predict.py -i /data/input.fa -o /out/optimized_codons.fa \
    --organism "Homo sapiens"
```

For the GPU image, use `rnazoo-codontransformer:latest` and add `--runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all`.
Add `--no-deterministic` to sample codons.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--codontransformer_input` | `null` | Protein FASTA |
| `--codontransformer_organism` | `Homo sapiens` | Target organism, spelled as in the authors' list |
| `--codontransformer_deterministic` | `true` | `true` takes the most likely codons; `false` samples |

With `false`, two runs on the same protein can differ.

## Limitations

- **Known issue.** In releases up to 1.0.2, `--codontransformer_deterministic false` on the
  command line left the decoding deterministic. On those releases, set
  `codontransformer_deterministic: false` in a `-params-file`
  ([changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md)).
- The model reads at most 2,046 tokens, which is 2,045 amino acids and their stop codon, and it
  says nothing about the UTRs, the vector or the expression itself.
