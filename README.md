# RNA Zoo

[![CI (Lint)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci.yml/badge.svg)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci.yml)
[![CI (Pipeline)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci-pipeline.yml/badge.svg)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci-pipeline.yml)
[![CI (Singularity)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci-singularity.yml/badge.svg)](https://github.com/ericmalekos/RNA-Zoo/actions/workflows/ci-singularity.yml)
[![Lint](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)
[![Documentation](https://img.shields.io/badge/docs-ericmalekos.github.io%2FRNA--Zoo-blue)](https://ericmalekos.github.io/RNA-Zoo)

RNA Zoo runs 23 models for RNA deep learning from one command line. You give it sequences,
variants or ribosome profiling data, and it returns each model's predictions: translation
efficiency, mRNA half-life, secondary and 3D structure, the effect of variants on splicing, RNA
modification sites, and embeddings from ten foundation models. Each model comes as a container
image with its code and weights inside, and a Nextflow pipeline runs the images. You install
[Nextflow](https://docs.seqera.io/nextflow/install) and a container engine (Docker, Singularity
or Apptainer), not the models.

```bash
git clone https://github.com/ericmalekos/RNA-Zoo.git
cd RNA-Zoo

# Test run: 19 models on the test inputs in tests/data/ (downloads about 30 GB of CPU images)
nextflow run main.nf -profile test,docker,cpu

# One model on your own FASTA
nextflow run main.nf -profile docker,cpu --rnafm_input my_sequences.fa
```

The [documentation](https://ericmalekos.github.io/RNA-Zoo) has the installation steps, a
walk-through of a first run, a page for clusters with Singularity or Apptainer, and a page for
each model with its input, output, parameters and limitations. It describes release 1.0.4.

## Models

| Model | Track | Task | Paper | License |
|-------|-------|------|-------|---------|
| [RiboNN](https://github.com/Sanofi-Public/RiboNN) | Translation | Translation efficiency in 78 human cell types | [Nature Biotech 2025](https://www.nature.com/articles/s41587-025-02712-x) | Sanofi non-commercial (code and weights) |
| [Riboformer](https://github.com/lingxusb/Riboformer) | Translation | Codon-level ribosome density in a target condition | [Nature Comms 2024](https://www.nature.com/articles/s41467-024-46241-8) | MIT |
| [RiboTIE](https://github.com/TRISTAN-ORF/TRISTAN) | Translation | Translated ORFs from ribosome profiling | [Nature Comms 2025](https://www.nature.com/articles/s41467-025-56543-0) | MIT |
| [TranslationAI](https://github.com/rnasys/TranslationAI) | Translation | Translation start and stop sites, and ORFs | [NAR 2025](https://academic.oup.com/nar/article/53/7/gkaf277/8112693) | AGPL-3.0 + CC BY-NC 4.0 |
| [Saluki](https://github.com/calico/basenji) | Translation | mRNA half-life score | [Genome Biology 2022](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-022-02811-x) | Apache-2.0 (code) + CC BY 4.0 (weights) |
| [CodonTransformer](https://github.com/Adibvafa/CodonTransformer) | Translation | Codon optimization for 164 organisms | [Nature Comms 2025](https://www.nature.com/articles/s41467-025-58588-7) | Apache 2.0 |
| [RNA-FM](https://github.com/ml4bio/RNA-FM) | Foundation | RNA embeddings, 640-d | [arXiv 2022](https://arxiv.org/abs/2204.00300) | MIT (code) + Apache-2.0 (weights) |
| [RiNALMo](https://github.com/lbcb-sci/RiNALMo) | Foundation | RNA embeddings, 1280-d | [Nat. Commun. 2025](https://www.nature.com/articles/s41467-025-60872-5) | Apache-2.0 (code) + CC BY 4.0 (weights) |
| [ERNIE-RNA](https://github.com/Bruce-ywj/ERNIE-RNA) | Foundation | Structure-aware RNA embeddings, 768-d | [Nature Comms 2025](https://www.nature.com/articles/s41467-025-64972-0) | MIT (code); weights: none stated |
| [Orthrus](https://github.com/bowang-lab/Orthrus) | Foundation | Mature mRNA embeddings, 512-d, or 256-d for two of the seven checkpoints (default `large-4track`; GPU only) | [Nature Methods 2026](https://www.nature.com/articles/s41592-026-03064-3) | MIT |
| [HydraRNA](https://github.com/GuipengLi/HydraRNA) | Foundation | Full-length RNA embeddings, 1024-d (GPU only) | [Genome Biology 2025](https://doi.org/10.1186/s13059-025-03853-7) | MIT |
| [RNAErnie](https://github.com/CatIIIIIIII/RNAErnie) | Foundation | RNA embeddings, 768-d | [Nature Mach Intell 2024](https://doi.org/10.1038/s42256-024-00836-4) | Apache-2.0 (weights the image loads); MIT (original code, not in the image) |
| [PlantRNA-FM](https://huggingface.co/yangheng/PlantRNA-FM) | Foundation | Plant RNA embeddings, 480-d | [Nature Mach Intell 2024](https://doi.org/10.1038/s42256-024-00946-z) | MIT |
| [CaLM](https://github.com/oxpig/CaLM) | Foundation | Codon-level embeddings of coding sequences, 768-d | [Nature Mach Intell 2024](https://doi.org/10.1038/s42256-024-00791-0) | BSD-3-Clause (code); weights: none stated |
| [mRNABERT](https://huggingface.co/YYLY66/mRNABERT) | Foundation | mRNA embeddings, 768-d | [Nature Comms 2025](https://doi.org/10.1038/s41467-025-65340-8) | Apache-2.0 |
| [RhoFold+](https://github.com/ml4bio/RhoFold) | Structure | 3D structure from a single sequence | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02487-0) | Apache 2.0 |
| [SPOT-RNA](https://github.com/jaswindersingh2/SPOT-RNA) | Structure | Secondary structure with pseudoknots | [Nature Comms 2019](https://doi.org/10.1038/s41467-019-13395-9) | MPL-2.0 (code); weights: none stated |
| [DRfold2](https://github.com/leeyang/DRfold2) | Structure | Ab initio 3D structure from a single sequence (GPU only) | [PLOS Biology 2026](https://doi.org/10.1371/journal.pbio.3003659) | MIT (stated in README; no LICENSE file); weights: none stated; bundled Arena: none stated |
| [Pangolin](https://github.com/tkzeng/Pangolin) | Splicing | Variant effects on splice-site strength, from models of four tissues | [Genome Biology 2022](https://doi.org/10.1186/s13059-022-02664-4) | GPL-3.0 |
| [SpliceAI](https://github.com/Illumina/SpliceAI) | Splicing | Variant effects on splicing (four delta scores) | [Cell 2019](https://doi.org/10.1016/j.cell.2018.12.015) | Installed 1.3.1: GPL-3.0-or-later, weights none stated; upstream now PolyForm Strict + CC BY-NC 4.0 |
| [SpliceBERT](https://github.com/biomed-AI/SpliceBERT) | Splicing | Primary RNA (pre-mRNA) embeddings, 512-d | [Brief. Bioinform. 2024](https://doi.org/10.1093/bib/bbae163) | BSD-3-Clause (code) + CC BY 4.0 (weights) |
| [MultiRM](https://github.com/Tsedao/MultiRM) | Modification | Sites of 12 RNA modification types | [Nat. Commun. 2021](https://doi.org/10.1038/s41467-021-24313-3) | MIT |
| [UTR-LM](https://github.com/a96123155/UTR-LM) | mRNA Design | Mean ribosome loading, translation efficiency or expression level of a 5' UTR | [Nature Mach Intell 2024](https://doi.org/10.1038/s42256-024-00823-9) | GPL-3.0 |

## License

The RNA Zoo pipeline code is released under the [MIT License](LICENSE). Each model keeps its own
terms for its code, weights and container image, listed in the table above and in
[docs/models/overview.md](docs/models/overview.md); several restrict commercial use. Please cite
RNA Zoo ([CITATION.cff](CITATION.cff)) and the paper of every model you run.

## Citing and getting help

[CITATION.cff](CITATION.cff) gives the title, author and version of RNA Zoo (1.0.4). It has no
DOI, so state the version you ran when you cite it. The paper of each model is linked in the
table above.

To report a problem or ask a question, open an
[issue](https://github.com/ericmalekos/RNA-Zoo/issues). The [changelog](CHANGELOG.md) lists what
each release changed.
