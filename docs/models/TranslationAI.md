# TranslationAI

Predict translation initiation sites (TIS), translation termination sites (TTS), and ORFs from mRNA sequence.

- **Paper:** [NAR 2025](https://academic.oup.com/nar/article/53/7/gkaf277/8112693)
- **Source:** https://github.com/rnasys/TranslationAI
- **License:** AGPL-3.0 (source code) + CC BY-NC 4.0 (model weights, non-commercial only)
- **Device:** CPU only. The pipeline runs `rnazoo-translationai-cpu` under both profiles. The
  registry also has `rnazoo-translationai`, which no profile uses.

## What it does

For each mRNA you give it, TranslationAI scores every position as a translation initiation site
(TIS) and as a translation termination site (TTS), then pairs the calls into ORFs. You get three
text files: the TIS per transcript, the TTS, and the TIS-TTS pairs, each with its score.

All it needs is the sequence of a transcript you already have, at any length. Use it to find
where translation starts and stops, including at starts that are not the annotated one. If you
have ribosome profiling reads for your samples, [RiboTIE](RiboTIE.md) calls ORFs from those
reads instead of from the sequence.

The model is a 32-layer dilated residual convolutional network of 727,683 parameters per copy,
trained on human RefSeq protein-coding transcripts. It scores each position with 2,000 nt of
context, 1,000 nt on each side, and RNA Zoo averages five separately trained copies.

## Input

Give TranslationAI a FASTA file of mRNA sequences, each on a single line, with headers in the
layout its own reader expects, `>chrN:start-end(strand)(name)(TIS, TTS,)`
(`tests/data/translationai_test.fa` is a working example to copy):

```
>chr3:28283123-28361264(+)(CMC1)(241, 568,)
GAGGGAACGGGTCCTGGCGGTGCTTTGCAAAGGG...
```

The reader splits the header at the first colon and then at the parentheses, and only the layout
is checked. The text before the colon, the coordinates, the strand and the name are not read: the
sequence is scored as you wrote it and is never reverse complemented. The last field has to hold
two numbers, each followed by a comma and the two separated by one space. They are not scored,
and the predictions are the same whichever numbers they are, so `(0, 0,)` works when you do not
know the annotated positions. The whole header is copied to the start of each output line, which
is how you match a prediction to its transcript.

!!! warning "Each sequence must be on one line"
    A wrapped FASTA usually stops with
    `!!!ERROR: The sequence numbers from the .h5 file and the .fa file do not match!`, but some
    wrappings pass that check: the run then finishes with no error and scores only the first line
    of a sequence, or prints sequence text where the header should be. Unwrap the FASTA before
    you run it.

Three other kinds of input stop the run. The first two end in a Python traceback whose last line
is an h5py message about a missing `.h5` file, so read the lines above it:

- **A letter other than A, C, G, T or N**, U among them, raises
  `ValueError: Invalid sequence. Only A, C, G, T, and N are allowed.` Lowercase is accepted and
  gives the same scores as uppercase.
- **A header that does not split into the parts above.** With no colon, for example a plain
  `>CMC1`, the run ends with `Exception: Seq header format error: >CMC1`. With a colon inside the
  name group, with only a name and a colon, or with the wrong number of parenthesized groups, it
  ends with `Exception: .fa header format error!`.
- **A number without its trailing comma**, for example `(241 568)`, ends with
  `UnboundLocalError: local variable 'ind_threshold' referenced before assignment`, which names
  nothing. Check the commas in the header.

## Output

Three files, named after the input file and the thresholds:

- `<input>_predTIS_<t>.txt`: per transcript, the header, then one `position,score` per predicted
  TIS, the highest score first
- `<input>_predTTS_<t>.txt`: the same for TTS
- `<input>_predORFs_<t>_<t>.txt`: per transcript, the header, then one
  `TIS,TTS,TIS_score,TTS_score` per pair, the highest product of the two scores first

Positions are 0-based and mark the first base of the start or stop codon. A transcript with no
TIS-TTS pair is left out of the ORF file, so that file can have fewer lines than your FASTA has
records.

Example (`translationai_test_predTIS_0.5.txt` from the test profile):

```
>chr3:28283123-28361264(+)(CMC1)(241, 568,)	241,0.8824475854635239
```

The digits past the seventh decimal depend on the CPU the run lands on.

## Run with Nextflow

```bash
nextflow run main.nf -profile docker,cpu --translationai_input tests/data/translationai_test.fa
```

This runs from a clone of the repository, on the test file. Put your own file in its place.
`-profile docker,gpu` runs the same CPU image. Results go to `results/translationai/`.

## Run with Docker

TranslationAI writes next to its input, so the command works on a copy in `/tmp`:

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -e USER=$(whoami) \
  -v /path/to/input.fa:/data/input.fa \
  -v /path/to/output:/out \
  ghcr.io/ericmalekos/rnazoo-translationai-cpu:latest \
  bash -c "cp /data/input.fa /tmp/input.fa && translationai -I /tmp/input.fa -t 0.5,0.5 && cp /tmp/input_pred*.txt /out/"
```

!!! warning "Do not make a GPU visible to TranslationAI"
    TranslationAI's command-line program hides every GPU from itself
    (`CUDA_VISIBLE_DEVICES=-1`). Leave it that way. In a test with the GPU made visible
    (TensorFlow 1.15 on an NVIDIA RTX A5500), every transcript got the same wrong scores, no
    error was raised, and the run was about ten times slower.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--translationai_input` | `null` | FASTA file |
| `--translationai_tis_threshold` | `0.5` | A value below 1 is a score cutoff: TIS with at least this score are reported. A value of 1 or more is a count: that many top-scoring TIS are reported per transcript |
| `--translationai_tts_threshold` | `0.5` | The same for TTS |

Both thresholds also name the output files, so a run with other values does not overwrite this
one.

## Limitations

- An ORF pairs any predicted TIS with any predicted TTS downstream in the same frame, without
  checking for stop codons in between. Check the sequence between a pair before you treat it as
  an ORF.
