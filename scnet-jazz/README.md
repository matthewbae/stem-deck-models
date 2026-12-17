# SCNet jazz

Drums and bass separation for small-group jazz, tuned from the SCNet Small weights and converted to
run on an iPhone processor.

| | |
| --- | --- |
| File | `scnet-small-jazz-drums-bass-20s-cpu-v6.onnx` |
| Bytes | 42,649,477 |
| SHA-256 | `47d15882ab52f6353eb5d5667cfa1a211b25af032d64be9497c2dc8fd80291d4` |
| Licence | CC BY-NC-SA 4.0 |
| Status | Research weights. Not cleared for commercial use. |

## What it does

The network takes 20 seconds of 44.1 kHz stereo audio and returns two stems, drums and bass. Stem
Deck computes a third stem, other, as the mix minus both. There is no vocal stem.

Stem Deck cuts a recording into 20-second segments that overlap by 2.5 seconds and blends the
overlaps.

## Where it comes from

1. **SCNet Small, original weights.** Released by the SCNet authors, whose maintainer confirmed that
   the weights and format-converted versions are under the MIT licence
   ([statement](https://github.com/starrytong/SCNet/issues/35#issuecomment-4999873539)). The notice
   is in [`SCNET-MIT.txt`](SCNET-MIT.txt). Those weights were trained on MUSDB18-HQ, which its
   publishers offer for academic use.
2. **Further training on jazz.** The weights were trained further on
   [JazzSAMBA v1.0.0](https://doi.org/10.5281/zenodo.22943963) by Phillip Long and co-authors, which
   is under CC BY-NC-SA 4.0. Training used 40 songs from its studio training split and 20 from its
   live training split, with the live targets corrected for microphone bleed. It also used 15 takes
   of the developer's own piano trio.
3. **Blend.** The trained weights were blended with the original weights, 0.75 to 0.25, which kept
   more of the original behaviour on music that is not jazz.
4. **Conversion.** The result was exported to ONNX with 32-bit weights, and several slow steps in the
   graph were replaced by operators written for the app. The learned weights did not change in this
   step.

Research references:

- Weinan Tong and others, "SCNet: Sparse Compression Network for Music Source Separation", ICASSP
  2024.
- JazzSAMBA v1.0.0, Zenodo, DOI 10.5281/zenodo.22943963. See that record for its citation.

## Running it

The file is ONNX, opset 17, and also uses operators from the domain `com.stemdeck.scnet`. Those
operators are part of Stem Deck, so the file does not load in a stock ONNX Runtime. Stem Deck runs it
with ONNX Runtime 1.24.3 on the processor with two threads.

Checked against the PyTorch model it was exported from: on a real jazz excerpt the two agree to
90 dB for drums, 88 dB for bass and 98 dB for other.

## Limits

- It was tuned for acoustic small-group jazz. Other music may separate worse than with the original
  SCNet weights.
- The studio part of JazzSAMBA has one drummer, one bassist and one pianist throughout, and the
  developer's trio was also used for training. The model has not been scored on jazz players it has
  never heard.
- Separation is an estimate. Expect some bleed between stems, and artefacts on dense passages.

## Licence and attribution

SCNet jazz, copyright 2026 the Stem Deck developer, is licensed under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence](../LICENSE).

It is adapted from the SCNet Small weights, copyright 2024 starrytong, MIT licence, and was trained
on JazzSAMBA v1.0.0, CC BY-NC-SA 4.0. Changes are listed under "Where it comes from".

You may share and adapt the file for non-commercial purposes if you give credit, link the licence,
say what you changed, and share your version under the same licence. Nothing here grants commercial
rights, and nothing here widens the rights given by the works it builds on.

The file is experimental and provided as is, without warranty of any kind. This page is a rights
record, not legal advice.
