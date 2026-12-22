# Model overview

RNA Zoo runs 23 models in six tracks. Thirteen are task-specific models, each built for one kind
of question, such as the half-life of an mRNA or the 3D structure of an RNA. Ten are foundation
models, which turn a sequence into an [embedding](../embeddings.md) that you use in your own
analyses. Each model runs in its own container image, with its weights inside.

## Choosing a model

Start from the data you have.

| You have | You want | Model | Check first |
|----------|----------|-------|-------------|
| RNA sequences | The secondary structure, pseudoknots included | [SPOT-RNA](SPOTRNA.md) | Memory. There is no length limit, and the authors' README asks for about 16 GB of RAM for sequences under 500 nt |
| RNA sequences | A 3D structure | [RhoFold+](RhoFold.md) or [DRfold2](DRfold2.md) | Length and device. RhoFold+ takes up to 1,022 nt and runs on a CPU or a GPU. DRfold2 has no length limit and needs a GPU |
| RNA sequences of at least 51 nt | Sites of 12 RNA modification types | [MultiRM](MultiRM.md) | The first and last 25 nt of each sequence are not scored |
| mRNAs, each split into 5' UTR, CDS and 3' UTR | Translation efficiency in 78 human cell types | [RiboNN](RiboNN.md) | The input is a table with one column per region, not a FASTA file |
| mRNAs with the CDS marked, and exon lengths if you have them | A half-life score | [Saluki](Saluki.md) | The FASTA marks the regions by case: UTRs in lowercase, CDS in uppercase |
| mRNAs | Translation start and stop sites, and ORFs | [TranslationAI](TranslationAI.md) | The FASTA headers must follow a fixed layout |
| 5' UTRs | Mean ribosome loading, translation efficiency or expression level | [UTR-LM](UTRLM.md) | Only the last 50 or 100 nt of each UTR are scored |
| Protein sequences | A coding sequence with codons chosen for a host organism | [CodonTransformer](CodonTransformer.md) | The organism must be spelled as in the model's list of 164 |
| Variants, with the reference genome | The effect of each variant on splicing | [SpliceAI](SpliceAI.md) or [Pangolin](Pangolin.md) | The gene annotation. SpliceAI bundles two for the human genome. Pangolin needs a database that you build once from a GTF |
| Ribosome profiling reads, mapped to the transcriptome | The ORFs that are translated | [RiboTIE](RiboTIE.md) | RiboTIE fine-tunes on every sample before it predicts |
| Ribosome profiling coverage of a reference and a target sample as WIG files, with the genome and its annotation | Ribosome density per codon in a target condition, predicted from a reference sample | [Riboformer](Riboformer.md) | Each of the five pretrained models predicts one organism and condition |
| Sequences, with or without labels of your own | An embedding of each sequence, or a predictor for your labels | One of the ten foundation models | [Which foundation model](#which-foundation-model) |

Where a row names two models, or two rows could answer your question, [By track](#by-track) says
how the models differ. Whichever row you take:

- **Device.** Orthrus, HydraRNA and DRfold2 need an NVIDIA GPU, and RNA Zoo skips them with a
  warning under `-profile cpu`. TranslationAI runs on the CPU only. Every other model runs on
  either.
- **License.** Each model keeps its own terms for its code, weights and container image. Some
  forbid commercial use, and for some the weights carry no license statement, which leaves
  their use unclear. Read the model's row under [Licenses](#licenses) before you build on it.
- **Accuracy.** These pages do not rank the models by accuracy. Where two models fit, the
  comparison here is of what each was trained on, what it reads, what it returns and what it
  needs to run.

### Which foundation model

A foundation model returns an [embedding](../embeddings.md) of each sequence and no prediction.
For nine of the ten, RNA Zoo can also train a [head](../finetuning.md) on the embeddings and
your own labels. SpliceBERT returns embeddings only.

The ten models differ in what kind of sequence they were trained on, how much of a sequence they
read, and whether they need a GPU. Start from the kind of sequence you have.

| Your sequences | Models trained on that kind | How much of each sequence is read |
|----------------|-----------------------------|-----------------------------------|
| Non-coding RNA | [RNA-FM](RNAFM.md), [ERNIE-RNA](ERNIERNA.md), [RNAErnie](RNAErnie.md), [RiNALMo](RiNALMo.md), [HydraRNA](HydraRNA.md) | RNA-FM and ERNIE-RNA: the first 1,022 nt. RNAErnie: the first 2,046 nt. RiNALMo: all of it. HydraRNA: all of it, on a GPU only |
| Whole mature mRNAs | [Orthrus](Orthrus.md), [HydraRNA](HydraRNA.md), [mRNABERT](mRNABERT.md) | Orthrus and HydraRNA: all of it, on a GPU only. mRNABERT: the first 1,022 tokens, where a token is one UTR nucleotide or one CDS codon |
| Coding sequences alone, in frame | [CaLM](CaLM.md) | The first 1,024 codons |
| Pre-mRNA with its introns, from vertebrates | [SpliceBERT](SpliceBERT.md) | The first 1,024 nt |
| Plant transcripts | [PlantRNA-FM](PlantRNAFM.md) | The first 1,024 nt |

A model with a limit reads the start of a longer sequence and drops the rest, with a warning. If
your sequences are longer than the limit, their 3' ends are never read. RiNALMo, Orthrus and
HydraRNA read a sequence of any length, each at a cost:

- **RiNALMo** needs memory that grows with the square of the sequence length.
- **Orthrus** needs a GPU.
- **HydraRNA** needs a GPU. It reads a sequence over 10,240 nt in chunks of 10,240 nt and
  averages the chunks.

If more than one model fits your sequences, run each and compare them on your own labels.
[Fine-tuning](../finetuning.md) trains a head on saved embeddings, so each model has to embed
your sequences only once.

## All models at a glance

The second column says what each model returns and, in parentheses, in what form.

| Model | Returns | Input | Device |
|-------|---------|-------|--------|
| **Translation** | | | |
| [RiboNN](RiboNN.md) | Translation efficiency in 78 human cell types (TSV, one column per cell type) | TSV of 5' UTR, CDS and 3' UTR sequences | CPU or GPU |
| [Riboformer](Riboformer.md) | Codon-level ribosome density in a target condition (one value per codon window) | Directory of WIG, FASTA and GFF3 files | CPU or GPU |
| [RiboTIE](RiboTIE.md) | Translated ORFs from ribosome profiling (CSV and GTF per sample) | Directory of FASTA, GTF and BAM files, plus a YAML config | CPU or GPU |
| [TranslationAI](TranslationAI.md) | Translation start and stop sites, and ORFs (text files) | FASTA of mRNAs, headers in TranslationAI's own layout | CPU |
| [Saluki](Saluki.md) | mRNA half-life score (TSV and NumPy array) | FASTA (UTRs lowercase, CDS uppercase), optional exon lengths | CPU or GPU |
| [CodonTransformer](CodonTransformer.md) | Codon optimization for 164 organisms (FASTA of DNA coding sequences) | FASTA of proteins | CPU or GPU |
| **RNA foundation models** | | | |
| [RNA-FM](RNAFM.md) | RNA embeddings, 640-d (NumPy, N x 640) | FASTA | CPU or GPU |
| [RiNALMo](RiNALMo.md) | RNA embeddings, 1280-d (NumPy, N x 1280) | FASTA | CPU or GPU |
| [ERNIE-RNA](ERNIERNA.md) | Structure-aware RNA embeddings, 768-d (NumPy, N x 768) | FASTA | CPU or GPU |
| [Orthrus](Orthrus.md) | Mature mRNA embeddings, 512-d, or 256-d for two of the seven checkpoints (NumPy, N x D) | FASTA of mature mRNAs | GPU only |
| [HydraRNA](HydraRNA.md) | Full-length RNA embeddings, 1024-d (NumPy, N x 1024) | FASTA | GPU only |
| [RNAErnie](RNAErnie.md) | RNA embeddings, 768-d (NumPy, N x 768) | FASTA | CPU or GPU |
| [PlantRNA-FM](PlantRNAFM.md) | Plant RNA embeddings, 480-d (NumPy, N x 480) | FASTA | CPU or GPU |
| [CaLM](CaLM.md) | Codon-level embeddings of coding sequences, 768-d (NumPy, N x 768) | FASTA of in-frame coding sequences | CPU or GPU |
| [mRNABERT](mRNABERT.md) | mRNA embeddings, 768-d (NumPy, N x 768) | FASTA of mRNAs | CPU or GPU |
| **RNA structure** | | | |
| [RhoFold+](RhoFold.md) | 3D structure from a single sequence (PDB, CT and NPZ per sequence) | FASTA | CPU or GPU |
| [SPOT-RNA](SPOTRNA.md) | Secondary structure with pseudoknots (dot-bracket, bpseq, CT and pair probabilities) | FASTA | CPU or GPU |
| [DRfold2](DRfold2.md) | 3D structure from a single sequence (PDB per sequence) | FASTA | GPU only |
| **RNA modification** | | | |
| [MultiRM](MultiRM.md) | Sites of 12 RNA modification types (TSV of probabilities and p-values) | FASTA (at least 51 nt) | CPU or GPU |
| **Splicing** | | | |
| [Pangolin](Pangolin.md) | Variant effects on splice-site strength, from models of four tissues (VCF or CSV with scores) | VCF or CSV, reference FASTA, gffutils database | CPU or GPU |
| [SpliceAI](SpliceAI.md) | Variant effects on splicing (VCF with four delta scores) | VCF, reference FASTA, gene annotation | CPU or GPU |
| [SpliceBERT](SpliceBERT.md) | Primary RNA (pre-mRNA) embeddings, 512-d (NumPy, N x 512) | FASTA | CPU or GPU |
| **mRNA design** | | | |
| [UTR-LM](UTRLM.md) | Mean ribosome loading, translation efficiency or expression level (TSV) | FASTA of 5' UTRs | CPU or GPU |

## By track

### Translation

[RiboNN](RiboNN.md), [Saluki](Saluki.md), [TranslationAI](TranslationAI.md) and
[CodonTransformer](CodonTransformer.md) read sequences alone. [RiboTIE](RiboTIE.md) and
[Riboformer](Riboformer.md) read ribosome profiling data: RiboTIE the mapped reads of a sample,
Riboformer the coverage of a reference and a target sample.

RiboNN is one of two models that predict translation efficiency. The other is
[UTR-LM](UTRLM.md), in the mRNA design track, and the two read different things. RiboNN reads
the whole mRNA, up to 12,288 nt with a 5' UTR of at most 1,381 nt. It drops a longer transcript
from the output and does not cut it. UTR-LM reads the last 50 or 100 nt of the 5' UTR, by
task, and nothing else, and its translation efficiency models were trained on HEK293T, PC3 or human muscle data.
Take RiboNN when you have the full transcript, and UTR-LM when the 5' UTR is all you have or all
you are changing.

### RNA foundation models

The nine models of this track return embeddings, and so does SpliceBERT, which is filed under
Splicing. [Using embeddings](../embeddings.md) describes the files, and
[Which foundation model](#which-foundation-model) helps you choose among the ten. This table
gives the size and training data of each:

| Model | Parameters | Width | Pretraining data |
|-------|-----------:|------:|------------------|
| [RNA-FM](RNAFM.md) | 99.5M | 640 | 23M non-coding RNAs (RNAcentral) |
| [RiNALMo](RiNALMo.md) | 650.9M | 1280 | 36M non-coding RNAs (RNAcentral and other databases) |
| [ERNIE-RNA](ERNIERNA.md) | 86.3M | 768 | 20.4M non-coding RNAs (RNAcentral) |
| [Orthrus](Orthrus.md) | 10.2M (default checkpoint) | 512 (256 for two checkpoints) | Splice isoforms of ten metazoans and orthologs from over 400 mammals, by contrastive learning |
| [HydraRNA](HydraRNA.md) | 84.2M | 1024 | 28M non-coding RNAs and mRNAs |
| [RNAErnie](RNAErnie.md) | 86.6M | 768 | About 31M RNAcentral sequences (a later PyTorch model by the authors, not the paper's) |
| [PlantRNA-FM](PlantRNAFM.md) | 33.8M | 480 | Transcripts of 1,124 plant species (about 25M sequences) |
| [CaLM](CaLM.md) | 85.7M | 768 | 9M coding sequences (European Nucleotide Archive) |
| [mRNABERT](mRNABERT.md) | 113.4M | 768 | About 18M mRNAs |
| [SpliceBERT](SpliceBERT.md) | 19.4M | 512 | Over 2M primary RNAs from 72 vertebrates |

### RNA structure

SPOT-RNA predicts secondary structure, that is, which bases pair. Its structures include
pseudoknots and non-canonical pairs. RhoFold+ and DRfold2 predict a 3D structure from a single
sequence.

For a 3D structure, length and hardware usually decide between the two:

| | RhoFold+ | DRfold2 |
|---|----------|---------|
| Sequence length | Up to 1,022 nt | No length limit |
| Device | CPU or GPU | GPU only |
| Measured time | A 100-nt sequence took 68 s on 8 CPU cores and 7 s on one RTX A5500 | On one RTX A5500, a 50-nt sequence took about 7 minutes and a 200-nt sequence about 65 minutes |
| Measured memory | 1.7 GB of RAM, or 1.7 GB of GPU memory, at 100 nt. 11.6 GB of RAM, or 13.4 GB of GPU memory, at 400 nt | 1.7 GB of GPU memory at 50 nt, 3.2 GB at 200 nt |
| Per sequence you get | A PDB model, a secondary structure (CT) and a confidence value for every residue (pLDDT) | A PDB model. With clustering on, up to five |

If you have no NVIDIA GPU, RhoFold+ is the 3D model you can run.

For secondary structure, SPOT-RNA has no length limit and runs on a CPU or a GPU. Its authors'
README asks for about 16 GB of RAM for sequences under 500 nt. RhoFold+ also writes a secondary
structure with each 3D model, limited to Watson-Crick and GU pairs.

### RNA modification

[MultiRM](MultiRM.md) is the only model in this track.

### Splicing

SpliceAI and Pangolin both predict what a genetic variant does to splicing. Each reads a variant
by its position in a reference genome and scores it only inside the genes of an annotation.
Neither takes a sequence on its own. They differ in these ways:

| | SpliceAI | Pangolin |
|---|----------|----------|
| Variant file | VCF | VCF or CSV |
| Variants scored | SNVs and simple indels, for every ALT allele | Substitutions of equal length and simple indels, for the first ALT allele of a VCF record |
| Annotation | Bundled for GRCh37 and GRCh38, or your own table | A gffutils database that you build once from a GTF |
| Trained on | Splice sites of human protein-coding genes | Splice-site usage in heart, liver, brain and testis of human, rhesus macaque, mouse and rat |
| Reports | Four delta scores per allele and gene: acceptor gain, acceptor loss, donor gain and donor loss, each with its position | Per gene, the largest increase and the largest decrease in splice score near the variant, each with its position. Scores are not reported per tissue |

The two also come under different licenses, given in their rows under [Licenses](#licenses).

SpliceBERT is a different kind of model. It does not score variants. It is a foundation model
trained on pre-mRNA, and it returns embeddings (see
[Which foundation model](#which-foundation-model)).

### mRNA design

[UTR-LM](UTRLM.md) is the only model in this track. Two models of the Translation track also
serve mRNA design: [CodonTransformer](CodonTransformer.md) chooses the codons of a coding
sequence, and [Saluki](Saluki.md) scores the half-life of a finished mRNA.

## Fine-tuning

RNA Zoo can train on your own data in these ways:

- **A head on foundation model embeddings.** For nine of the ten foundation models, RNA Zoo
  trains a linear, MLP or XGBoost head on the embeddings and your labels. The foundation model's
  own weights are not changed. See [Fine-tuning](../finetuning.md). SpliceBERT has no
  fine-tuning parameters.
- **RiboNN and UTR-LM.** Each has its own fine-tuning, described on its page:
  [RiboNN](RiboNN.md#fine-tuning-on-your-own-data) and
  [UTR-LM](UTRLM.md#fine-tuning-on-your-own-data). The test profile runs both.
- **RiboTIE.** It fine-tunes its pretrained models on each sample's reads in every run.

## Licenses

| Model | License | Upstream | Paper |
|-------|---------|--------|-------|
| RiboNN | Sanofi academic, non-commercial license (code and weights); image redistributed with the authors' permission | [Sanofi-Public/RiboNN](https://github.com/Sanofi-Public/RiboNN) | [Nature Biotechnology 2025](https://www.nature.com/articles/s41587-025-02712-x) |
| Riboformer | MIT (code and weights) | [lingxusb/Riboformer](https://github.com/lingxusb/Riboformer) | [Nature Communications 2024](https://www.nature.com/articles/s41467-024-46241-8) |
| RiboTIE | MIT (code and weights) | [TRISTAN-ORF/TRISTAN](https://github.com/TRISTAN-ORF/TRISTAN) | [Nature Communications 2025](https://www.nature.com/articles/s41467-025-56543-0) |
| TranslationAI | AGPL-3.0 (code); CC BY-NC 4.0 (weights) | [rnasys/TranslationAI](https://github.com/rnasys/TranslationAI) | [NAR 2025](https://academic.oup.com/nar/article/53/7/gkaf277/8112693) |
| Saluki | Apache-2.0 (code); CC BY 4.0 (weights) | [calico/basenji](https://github.com/calico/basenji) | [Genome Biology 2022](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-022-02811-x) |
| CodonTransformer | Apache-2.0 (code and weights) | [Adibvafa/CodonTransformer](https://github.com/Adibvafa/CodonTransformer) | [Nature Communications 2025](https://www.nature.com/articles/s41467-025-58588-7) |
| RNA-FM | MIT (code); Apache-2.0 (weights) | [ml4bio/RNA-FM](https://github.com/ml4bio/RNA-FM) | [arXiv 2022](https://arxiv.org/abs/2204.00300) |
| RiNALMo | Apache-2.0 (code); CC BY 4.0 (weights) | [lbcb-sci/RiNALMo](https://github.com/lbcb-sci/RiNALMo) | [Nature Communications 2025](https://www.nature.com/articles/s41467-025-60872-5) |
| ERNIE-RNA | MIT (code); no license stated for the weights | [Bruce-ywj/ERNIE-RNA](https://github.com/Bruce-ywj/ERNIE-RNA) | [Nature Communications 2025](https://www.nature.com/articles/s41467-025-64972-0) |
| Orthrus | MIT (code and weights); the image's CUDA base (nvidia/cuda 11.8) is under the NVIDIA Deep Learning Container License | [bowang-lab/Orthrus](https://github.com/bowang-lab/Orthrus) | [Nature Methods 2026](https://www.nature.com/articles/s41592-026-03064-3) |
| HydraRNA | MIT (code, weights and the vendored fairseq); the image's CUDA base (nvidia/cuda 11.8) is under the NVIDIA Deep Learning Container License | [GuipengLi/HydraRNA](https://github.com/GuipengLi/HydraRNA) | [Genome Biology 2025](https://doi.org/10.1186/s13059-025-03853-7) |
| RNAErnie | Apache-2.0 (the `LLM-EDA/RNAErnie` weights the image loads); MIT (the original PaddlePaddle code, not in the image) | [CatIIIIIIII/RNAErnie](https://github.com/CatIIIIIIII/RNAErnie) | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00836-4) |
| PlantRNA-FM | MIT (weights; the image holds no PlantRNA-FM code) | [yangheng/PlantRNA-FM](https://huggingface.co/yangheng/PlantRNA-FM) | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00946-z) |
| CaLM | BSD-3-Clause (code); no license stated for the weights | [oxpig/CaLM](https://github.com/oxpig/CaLM) | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00791-0) |
| mRNABERT | Apache-2.0 (code and weights) | [yyly6/mRNABERT](https://github.com/yyly6/mRNABERT) | [Nature Communications 2025](https://doi.org/10.1038/s41467-025-65340-8) |
| RhoFold+ | Apache-2.0 (code and weights) | [ml4bio/RhoFold](https://github.com/ml4bio/RhoFold) | [Nature Methods 2024](https://doi.org/10.1038/s41592-024-02487-0) |
| SPOT-RNA | MPL-2.0 (code); no license stated for the weights | [jaswindersingh2/SPOT-RNA](https://github.com/jaswindersingh2/SPOT-RNA) | [Nature Communications 2019](https://doi.org/10.1038/s41467-019-13395-9) |
| DRfold2 | MIT, stated in the README (no LICENSE file); no license stated for the weights; the bundled Arena declares no license (its `pstream.h` is BSL-1.0); image redistributed with the authors' permission | [leeyang/DRfold2](https://github.com/leeyang/DRfold2) | [PLOS Biology 2026](https://doi.org/10.1371/journal.pbio.3003659) |
| MultiRM | MIT (code and weights) | [Tsedao/MultiRM](https://github.com/Tsedao/MultiRM) | [Nature Communications 2021](https://doi.org/10.1038/s41467-021-24313-3) |
| Pangolin | GPL-3.0 (code and models) | [tkzeng/Pangolin](https://github.com/tkzeng/Pangolin) | [Genome Biology 2022](https://doi.org/10.1186/s13059-022-02664-4) |
| SpliceAI | Installed release 1.3.1: GPL-3.0-or-later (code), no license stated for the weights. The upstream repository now: PolyForm Strict 1.0.0 (code), CC BY-NC 4.0 (weights). Image redistributed with the authors' permission | [Illumina/SpliceAI](https://github.com/Illumina/SpliceAI) | [Cell 2019](https://doi.org/10.1016/j.cell.2018.12.015) |
| SpliceBERT | BSD-3-Clause (code); CC BY 4.0 (weights) | [biomed-AI/SpliceBERT](https://github.com/biomed-AI/SpliceBERT) | [Briefings in Bioinformatics 2024](https://doi.org/10.1093/bib/bbae163) |
| UTR-LM | GPL-3.0 (code and weights); the bundled ESM fork is MIT | [a96123155/UTR-LM](https://github.com/a96123155/UTR-LM) | [Nature Machine Intelligence 2024](https://doi.org/10.1038/s42256-024-00823-9) |
