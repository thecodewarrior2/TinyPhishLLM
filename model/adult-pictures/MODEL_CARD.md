# adult-pictures 1.0.0

A small picture classifier the S.P.R.U.C.E programs can run on the pictures in an email, to tell adult pictures apart. It
is kept beside phish-tiny under the same rules: made and checked in TinyPhishLLM_Private_Training, published to
TinyPhishLLM, and taken by each program at one commit with each file's SHA-256.

- **What it is:** nsfwjs 4.4.0's MobileNetV2 model (224×224), MIT licence, Copyright (c) 2019 Infinite Red, Inc.
  (https://github.com/infinitered/nsfwjs; `LICENSE` here). Not trained here: taken from the npm package (its SHA-256 is
  checked) and converted to ONNX, nothing else changed. On 40 test inputs the ONNX model's answers were within 0.00003 of
  the original's (TensorFlow.js), with the same top class every time.
- **Input:** one picture, RGB, resized to 224×224 (bilinear, corners aligned), each value pixel / 255; NHWC `[1, 224, 224, 3]`.
- **Output:** five probabilities: Drawing, Hentai, Neutral, Porn, Sexy. The programs count **only Porn and Hentai**
  (explicit photos and explicit drawings); Sexy (swimwear, underwear, suggestive poses) and the others are never counted.
- **False alarms:** expect some. Pictures with much bare skin (beach and pool photos, swimwear and underwear advertising,
  baby photos, art, medical and health pictures) can score high, and a model this small makes mistakes. The source's
  authors report about 90–93% accuracy on their own test pictures; it was not measured here (no such pictures are kept or
  used). A program never moves or flags an email on a picture's answer alone.
- **Training:** none here. If it ever is retrained: public data only, never swimwear or underwear advertising (the
  maintainer's rule, 2026-12-09).
- **Reference:** `model/reference/adult-pictures-reference.json`: 16 made-up colour grids and the model's answers.
