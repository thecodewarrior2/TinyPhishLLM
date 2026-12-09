# TinyPhishLLM: the phish-tiny model

**phish-tiny** is a small language model (an ELECTRA-small classifier since 0.18.0, 13.5 million parameters, 14 MB) that
reads an email and says how likely it is phishing. This repository is where the programs that use it
get it: the released model, its input format, and the made-up reference answers the programs test
themselves against. There is one model, trained in one place.

**Current model: phish-tiny 0.18.0**, an **ELECTRA-small** classifier (12 layers, 13.5 million parameters, 14 MB at
8 bits; `"arch": "electra"` in `model.json`), reading **input format 2** as 0.16.0 did. A program running it must
run that architecture (the embeddings' projection to 256 and a classification head on the first token, in place of
BERT's pooler; `model.onnx` already is that network). Its scores are in `model/phish-tiny/MODEL_CARD.md` and
`CHANGELOG.md`. **`model/phish-tiny-old/`** is the BERT-tiny model phish-tiny was until 0.17.0, kept for reference
and **not used** by any program.

The training (scripts, published examples, check sets) is in a separate **private** repository,
TinyPhishLLM_Private_Training. Nothing used to train the model is here, and nothing here comes from anyone's
mailbox.

## Who uses the model

| Program | Where the model goes | How it runs it |
|---|---|---|
| **S.P.R.U.C.E+ browser extension** (`spruce-browser-extension`, branch `llm_testing`) | `models/phish-tiny/` (`model.bin`, `model.json`, `vocab.txt`, `MODEL_CARD.md`) | plain JavaScript (`ai.js`), on the user's computer |
| **S.P.R.U.C.E Mail Protection Service** (`spruce-google-service_testing`, released to `spruce-google-service_main`) | `vendor/spruce/models/phish-tiny/` (`model.onnx`, `model.json`, `vocab.txt`, `MODEL_CARD.md`) | ONNX Runtime, in the district's own Google Cloud project |

Each program **pins one commit of this repository and each file's SHA-256** (`models/phish-tiny/SOURCE.json`
in the extension; `vendor/spruce/VENDOR.json`, `modelSource`, in the service), written by its
`node tools/sync-model.js <TinyPhishLLM folder>`. The programs don't keep the model files themselves:
`tools/fetch-model.js` in each downloads them from this repository at the pinned commit when the program
is built (the extension's package; the service's image, on install, on update from Cloud Shell and on
Settings → Update) or tested, and stops if a file's SHA-256 is not the pinned one. So this repository
must stay public, and a commit a program pins must stay on `main` (never rewrite it).

Nothing is downloaded while the programs run: the model is inside each built package or image.

## Layout

| Path | What |
|---|---|
| `model/phish-tiny/` | The model: `model.bin` (8-bit weights), `model.onnx` (the same network for ONNX Runtime), `model.json` (manifest, metrics), `vocab.txt`, `MODEL_CARD.md` |
| `model/adult-pictures/` | (2026-12-09) A separate picture classifier (nsfwjs's MobileNetV2, MIT, converted to ONNX): `model.onnx`, `model.json`, `MODEL_CARD.md`, `LICENSE`. Only its Porn and Hentai answers are counted |
| `model/reference/adult-pictures-reference.json` | Made-up colour grids and the adult-picture model's answers: the programs' copies must match them |
| `model/reference/input-format.jsonl` | 94 made-up emails' facts and the exact text the model reads for each: every program's copy of the input format is tested against it |
| `model/reference/ai-vectors.json` | Token ids and outputs for made-up texts: the JavaScript runtime must match them |
| `model/reference/model-reference.json` | 400 made-up inputs and the model's answers: the ONNX runtime must match them |
| `tools/model-input.js` | The input format: the text the model reads, built from an email's facts (the training repository's own copy, published unchanged) |
| `tools/check.js` | Checks the files agree, the format matches its reference, and only the model and made-up references are here |

## A new model

It is trained, scored and checked in TinyPhishLLM_Private_Training, then `node training/publish.js <this folder>`
copies the model and its references here (nothing else), `node tools/check.js` passes, and a
`CHANGELOG.md` entry gives its scores. Each program then syncs it (`node tools/sync-model.js`), runs its
tests, and releases it under its own rules: a new model reaches people only in a program's version
that the maintainer has tried and approved. Committing here releases nothing.

## Privacy

No real person's details, no email from anyone's mailbox, no training example and no bank details are in
this repository. The references are made-up emails (`.example` domains, made-up names). Examples from a
district's own mail are used only on the computer that trains and are never committed anywhere.

The base model is BERT-tiny (Google's BERT miniatures, as published by prajjwal1 under the MIT licence).
