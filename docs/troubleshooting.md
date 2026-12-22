# Troubleshooting

Search the page for a few words of your message. The entries describe release 1.0.4. If your
problem is not listed here, open an issue in the
[issue tracker](https://github.com/ericmalekos/RNA-Zoo/issues) and include the error block
described below and the command you ran.

## If a run stops

When a task fails, Nextflow stops and prints a block that starts with
`ERROR ~ Error executing process`. Read it from the top:

- `Command error:` holds the last lines the model printed. The cause is usually there, for
  example a message about the input file or about memory.
- `Work dir:` is the task's directory under `work/`. In it, `.command.sh` is the command that
  ran, and `.command.log` is everything it printed.
- `.nextflow.log`, in the folder you ran from, has Nextflow's own account of the run.

Once you have fixed the cause, run the same command again from the same folder with `-resume`
added. Nextflow keeps the tasks that had finished and runs only the rest. On a terminal the
lines of the kept tasks end in `cached: 1 ✔`, and in the output of a run started with `-bg`
they read `Cached process`. A model that was interrupted starts again from the beginning of its
input, because one model on one input file is a single task.

Closing the terminal ends the run. Add `-bg` to the command to run it in the background, or
start it inside `screen` or `tmux`. `work/` grows with every run and holds a second copy of each
result, so delete it when a run has finished and you will not resume it. The Nextflow
documentation explains
[caching and resuming](https://docs.seqera.io/nextflow/cache-and-resume) in full.

## The run does not start

### Nextflow prints its header and stops, with no error

No model was selected. A model runs only when its input parameter is set, and a misspelled
parameter name is not reported: `--rnafm_inputs my_rna.fa` starts nothing and ends without a
message. The exit status is 0, so in a batch job the run looks as if it had passed. Check the
spelling of the input parameter against the model's page. `--help` on the `nextflow run` command
ends the same way, because the pipeline has no help text. `nextflow.config` lists every
parameter with its default, and the scripts inside the images list their options with `--help`
([Help and debugging](direct-docker.md#help-and-debugging)).

### `ERROR ~ No such file or directory`

The message ends with the path Nextflow looked for. The input file is not there. A path without
a leading `/` is read from the folder you run the command in.

### `... is required when ... is set`

The model needs a second parameter next to its input. The message names it, for example
`pangolin_reference_fasta is required when pangolin_variants is set` or
`rnafm_finetune_label is required when rnafm_finetune_input is set`. Riboformer words it
differently: `riboformer_reference_wig and riboformer_target_wig are required for riboformer`.
The model's page lists the parameters that go together.

### `XGBoost head requires precomputed embeddings`

An XGBoost head trains only on embeddings that are already saved. Run the model once to get
`sequence_embeddings.npy`, then pass it with `--<model>_finetune_embeddings`
([Train on saved embeddings](finetuning.md#train-on-saved-embeddings)).

### `The specified configuration file does not exist`

The file given to `-c` is not in the folder you ran from. `conf/containers_v1.0.4.config` is
part of a clone of the `main` branch, and `-c` takes a local path, not a web address. Fetch the
file first ([Running a fixed release](getting-started/installation.md#running-a-fixed-release)).

### `Process requirement exceeds available CPUs`

`--task_cpus` is above the number of CPUs of the machine, or above `cpus` in the `executor` block
of a configuration file you passed. The message gives both numbers, for
example `req: 16; avail: 8`. Lower `--task_cpus`.

## A model is skipped or runs on the wrong device

### `WARN: Orthrus requires a GPU`

Orthrus, HydraRNA and DRfold2 have no CPU image. Under `cpu` RNA Zoo prints this warning with
the model's name, skips the model and runs the others. Run these three with `gpu` in the
profile on a machine with an NVIDIA GPU.

### A model runs on the CPU although the machine has a GPU

The profile has neither `gpu` nor `cpu`. RNA Zoo then uses the GPU images but passes no GPU to
them, so the model runs on the CPU from the larger image, without a warning. Always give one of
the two ([Profiles](getting-started/installation.md#profiles)).

TranslationAI is the exception. It runs on the CPU under both profiles
([TranslationAI](models/TranslationAI.md)).

## A task stops

### Exit status 137, and the error output ends in `Killed`

The task ran out of memory and the system or the scheduler ended it. Nextflow reports
`terminated with an error exit status (137)` and does not mention memory. What to do depends
on where the limit is:

- On a cluster, raise the `memory` of the job
  ([Use the scheduler](getting-started/cluster.md#use-the-scheduler)).
- With Docker Desktop, raise the memory that containers may use, in its resource settings.
- Lower the batch size where the model has one. `--rnafm_batch_size`, `--rnaernie_batch_size`,
  `--plantrnafm_batch_size` and `--splicebert_batch_size` default to 8. RiNALMo already uses 1.
- Shorten or split long sequences. Memory grows with sequence length, and steeply for some
  models. The pages of [RiNALMo](models/RiNALMo.md), [RhoFold+](models/RhoFold.md) and
  [SPOT-RNA](models/SPOTRNA.md) give what is known.

Then run the command again with `-resume`.

### `Command 'ps' required by nextflow to collect task metrics cannot be found`

You trained heads on saved embeddings with `-with-trace`, `-with-report` or `-with-timeline`.
The `rnazoo-finetune-head` image of release 1.0.4 has no `ps`, which Nextflow needs to collect
those numbers. Run without the three options. `-with-dag` works.

### One sequence fails in a file of many

What happens to the other sequences depends on the model:

- [RhoFold+](models/RhoFold.md) warns about the failed sequence, for example one over 1,022 nt,
  and the others still run. The run ends without an error, and the folder of the failed
  sequence holds only `log.txt`.
- [SPOT-RNA](models/SPOTRNA.md) finishes the other sequences, then the run fails and names the
  sequence that yielded no structure.
- [DRfold2](models/DRfold2.md) stops at the first error.

In the last two cases take the sequence out of the file and run again.

### Messages from one model

Each model's page states the detail.

| Model | Message or behavior | Cause and what to do |
|-------|---------------------|----------------------|
| [CaLM](models/CaLM.md) | `KeyError` naming a codon, for example `KeyError: 'NNN'` | A codon holds a letter other than A, C, G and U, such as N. Take such sequences out of the FASTA first. |
| [CodonTransformer](models/CodonTransformer.md) | `ValueError: Invalid organism name` | The organism must be written exactly as the model knows it, for example `Homo sapiens`. |
| [DRfold2](models/DRfold2.md) | `ERROR for <header>:` and, below it, `IndexError: list index out of range` | The sequence holds a letter that DRfold2 does not read, such as X. The sequences after it are not predicted. Take it out and run again. |
| [HydraRNA](models/HydraRNA.md) | `RuntimeError: stack expects a non-empty TensorList` | A record in the FASTA has a header and no sequence. Nothing is written. Take such records out first. |
| [MultiRM](models/MultiRM.md) | `Error: no valid sequences found in input` | Every sequence is shorter than 51 nt. MultiRM skips those. |
| [Pangolin](models/Pangolin.md) | `ERROR, variant_file needs to be a CSV or VCF.` under `Command output:`, and Nextflow reports `Missing output file(s)` | The name of the variant file must end in `.vcf` or `.csv`. Compressed files are not read. |
| [Pangolin](models/Pangolin.md) | `KeyError: "None of [Index(['CHROM', 'POS', 'REF', 'ALT']` | The CSV has other column names. Give them with `--pangolin_column_ids`. |
| [Pangolin](models/Pangolin.md) | The task ends with exit status 245 and no message | A variant lies within 5,000 nt plus `--pangolin_distance` of the start of its chromosome. The variants after it are not scored, and no file reaches `results/pangolin/`. Take such variants out of the file. |
| [Pangolin](models/Pangolin.md) | `RuntimeError: narrow(): length must be non-negative` | A variant lies within 5,000 nt minus `--pangolin_distance` of the end of its chromosome, with the same result. Take such variants out of the file. |
| [RhoFold+](models/RhoFold.md) | `Missing output file(s)` naming `unrelaxed_model.pdb` | Every sequence in the file failed, for example one sequence over 1,022 nt run alone. The task's log has `WARNING: RhoFold failed for <header>`. |
| [RiboNN](models/RiboNN.md) | `AssertionError: Not all CDS sequences have a length size of 3N!` | A CDS in the input is not a multiple of 3 nt long. The CDS column runs from the start codon through the stop codon. |
| [RiboNN](models/RiboNN.md) | `AssertionError: Not all CDS sequences end with a stop codon!` | A CDS in the input does not end in a stop codon. |
| [RiboNN](models/RiboNN.md) | `IndexError: only integers, slices` ... `are valid indices (got numpy.float64)`, or `TypeError: 'float' object is not iterable` | A row has an empty `utr5_sequence` field (the `IndexError`) or an empty `utr3_sequence` field (the `TypeError`). Drop those rows. |
| [RiboNN](models/RiboNN.md) | `RuntimeError: Attempting to deserialize object on a CUDA device` | `--ribonn_species mouse` with the CPU image. In release 1.0.4 the mouse weights do not load on the CPU. They load on the GPU image, so use `-profile docker,gpu`. |
| [Riboformer](models/Riboformer.md) | `KeyError` with the name of your sequence | The `fixedStep` line of a WIG file needs two spaces between its fields, and no sequence name may contain `chr`. |
| [Riboformer](models/Riboformer.md) | `IndexError: list index out of range` | The name of the genome file must end in `.fasta`. |
| [Riboformer](models/Riboformer.md) | `FileNotFoundError` for a `.wig` file | The WIG files of the target sample must exist, although the prediction reads only the reference sample. |
| [Saluki](models/Saluki.md) | `IndexError: list index out of range` | `--saluki_species mouse` does not work. Only `human` does. |
| [Saluki](models/Saluki.md) | `ValueError: exon lengths sum to 45, sequence has 44 nt`, with your numbers | The exon lengths of a transcript must add up to the length of its sequence. |
| [SpliceAI](models/SpliceAI.md) | `OSError: [Errno 22] Can't write record: Invalid argument` | A record has a symbolic allele such as `<DEL>`. The records after it are not scored, and no file reaches `results/spliceai/`. Take such records out first. |
| [SPOT-RNA](models/SPOTRNA.md) | `Error: SPOT-RNA failed for 1 of 4 sequences`, with your numbers | A sequence yielded no structure, as an empty record does. The message names it. No structure reaches `results/`, so take the sequence out and run again. |
| [TranslationAI](models/TranslationAI.md) | `OSError: Unable to open file`, naming an `.h5` file | TranslationAI could not read the FASTA. The cause is in the lines above this one, for example a header in another layout or a letter other than A, C, G, T and N. |
| [UTR-LM](models/UTRLM.md) | `KeyError: 'N'`, or another letter | A sequence holds N or another IUPAC code. UTR-LM reads only A, C, G, T and U, so drop or trim those records. |

## The output is not what you expected

### Fewer rows than sequences

Several models leave sequences out and say so in a warning in the task's log:

- Most of the foundation models, and DRfold2, skip empty sequences.
  [HydraRNA](models/HydraRNA.md) does not: an empty record stops its run.
- [Orthrus](models/Orthrus.md) with a 6-track checkpoint skips sequences that have no entry in
  the annotation you gave.
- [MultiRM](models/MultiRM.md) skips sequences shorter than 51 nt.
- [RiboNN](models/RiboNN.md) drops transcripts over its length limits.
- [RiboTIE](models/RiboTIE.md) skips transcripts over 30,000 nt.

Match rows to sequences by name, not by position. For embeddings the names are in `labels.txt`
([How rows match your sequences](embeddings.md#how-rows-match-your-sequences)).

### RhoFold+ writes no relaxed model

`--rhofold_relax_steps` is above 0. The run ends with a check mark, but no relaxed model is
written. The task's log has `WARNING: RhoFold failed for <name>` and
`TypeError: 'NoneType' object is not callable` for every sequence. The images cannot run the
relaxation step, so leave the parameter at 0 ([RhoFold+](models/RhoFold.md)).

### `NA` in MultiRM's scores

The window around that position holds a 3-mer that is not in MultiRM's vocabulary. That happens
with N and with any letter other than A, C, G, T and U. Those positions get `NA`, are never
called as a site, and the log says how many there are ([MultiRM](models/MultiRM.md)).

### Embeddings differ from those of an earlier release

Release 1.0.2 changed the embeddings of ERNIE-RNA and HydraRNA, so vectors computed before it
do not match and should be recomputed
([Embeddings from earlier releases](embeddings.md#embeddings-from-earlier-releases)). The
[changelog](https://github.com/ericmalekos/RNA-Zoo/blob/main/CHANGELOG.md) lists every change
to a model's output.

### The last digits differ between two machines

The same input and the same image give numbers that differ slightly between CPU types and
between a CPU and a GPU. In the tests of release 1.0.4 the largest difference in MultiRM's
probabilities between two machines was 1e-06, and embeddings from a GPU differed from the CPU's
by at most 4e-05. HydraRNA, which runs in float16, differed by up to 4e-03 between two runs on
the same GPU. Compare results with a tolerance, not byte for byte.

## Running an image directly

These apply to `docker run` and `singularity exec`, not to the pipeline, which sets the options
itself. [Run without Nextflow](direct-docker.md) has the full commands.

| What you see | Cause and fix |
|--------------|---------------|
| The output folder belongs to root | Docker created it. Make the folder before the run, and pass `-u $(id -u):$(id -g)` so that the files are yours. |
| PyTorch fails at import | You passed `-u` without `-e HOME=/tmp -e USER=$(whoami)`. PyTorch can fail at import when your user ID has no entry in the container's `/etc/passwd`. |
| The log appears only at the end | The output is piped or redirected, and Python holds it back. Add `-e PYTHONUNBUFFERED=1`. |
| `No module named 'six'`, or another package is missing | Under `singularity exec`, Python loaded packages from `~/.local` in your home folder in place of the image's. Add `--env PYTHONNOUSERSITE=1`. |
| `can't open file '//data_processing.py'` | Riboformer under `singularity exec` does not start in the image's working directory. Add `--pwd /opt/Riboformer/Riboformer`. |
| `No such file or directory: 'models/human/runs.csv'` | RiboNN was started outside `/app`. Run it as the [RiboNN command](direct-docker.md#models-with-other-inputs) does, with `cd /app` first. |

## Messages you can ignore

- ``WARN: Access to undefined parameter `device` `` appears in every run that uses a pinned
  image file such as `containers_v1.0.4.config`. The images of the device you chose are used.
- `NOTE: Your local project version looks outdated` appears from the second run with
  `-r v1.0.4`. It does not mean that a newer 1.0.4 exists. The tagged code is what runs.
- `WARNING: Overriding HOME environment variable with SINGULARITYENV_HOME is not permitted`
  opens each task's log under Singularity (seen with singularity-ce 3.10.3). The task is not
  affected.
- mRNABERT warns at load about Triton and about an uninitialized pooler, and SpliceBERT warns
  that the pooler weights are newly initialized. Both are expected. RNA Zoo does not use the
  pooler.
- DRfold2 with `--drfold2_cluster` can warn that the clustering step was stopped after
  `--drfold2_cluster_timeout` seconds (600 unless you change it). The top model is kept, and
  the alternative models are not written ([DRfold2](models/DRfold2.md)).
