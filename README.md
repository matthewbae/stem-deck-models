# Stem Deck models

Model files for Stem Deck, a practice app for musicians that splits a recording into drums, bass and
everything else on the phone.

The app ships without a model. When you choose one on its Models screen, it downloads the file from
this repository's releases, checks it against a fixed size and SHA-256, and keeps it in the app's own
storage. Separation then works offline.

## Models

| Model | Release file | Bytes | Licence | Details |
| --- | --- | ---: | --- | --- |
| SCNet jazz | `scnet-small-jazz-drums-bass-20s-cpu-v6.onnx` | 42,649,477 | CC BY-NC-SA 4.0 | [Model card](scnet-jazz/README.md) |

Files are attached to the release tagged
[`stem-deck-models-v1`](https://github.com/matthewbae/stem-deck-models/releases/tag/stem-deck-models-v1).
A published file is never replaced. A changed model gets a new file name.

## Checking a download

`SHA256SUMS` lists the SHA-256 of every release file, and `manifest.json` gives the same values with
sizes in a form programs can read.

```sh
shasum -a 256 -c SHA256SUMS
```

## Licence

The model files are research weights for non-commercial use, under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence](LICENSE). Each
model card names the work it builds on and the notices that travel with it. Nothing here grants
commercial rights, and the files come with no warranty.

This page is a rights record, not legal advice.
