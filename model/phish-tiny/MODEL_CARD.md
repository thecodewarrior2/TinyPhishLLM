# phish-tiny 0.32.0

An ELECTRA-small classifier (google/electra-small-discriminator, 12 layers, 13.5 million parameters) fine-tuned to tell phishing from
genuine email, from the facts the programs collect (subject, sender name and domain, DMARC result,
links and their checks) and the email's text with addresses and numbers redacted. It reads input format 4: format 3's facts (who the sender's name claims to be and whether the domain is theirs, Reply-To domains that aren't the sender's, the attached files' kinds, failing SPF/DKIM, text in capitals), plus, when a program has them, the facts beyond the email in a "context:" line (Gmail's category, unsubscribe and mailer, how long and how often the organization has had clean mail from the sender, the thread, how many of the organization's mailboxes got copies, the sender domain's age) and the text of attached documents and pictures ("attachment text:", "picture text:"). Without those facts its text is format 3's. A program must build that format's text for it (`model-input.js`, `model.json` `inputFormat`). Made 2026-12-06 by
TinyPhishLLM's `training/soup.py`, with no new training: the weights of six runs averaged into one model (each 8-bit row turned back into floats, the six averaged, stored in 8 bits again). The six are candidates "dz" and "db" (seeds 7, 8 and 9 of each), both trained by `training/train.py` from phish-tiny 0.31.0 (`--init`) with 0.31.0's recipe (2 epochs at learning rate 0.00005 on a Kaggle GPU, `--distill 0.8 --distill-where-right`), on the generator's data and the published research collections' scrubbed rows (`training/public/README.md`; not Phishing Pot's or PhishFuzzer's) with a district's own de-identified examples mixed in (9,042 rows, every one through the service's `check-training-file.js --final`; uploaded only as a Private Kaggle dataset and deleted after the run; never committed or published). Run db's data adds the generator's payment-redirect fraud (`bankchange`) and its genuine side (`paymentsetup`), all made up, and the service's 0.6.165 ownership rules (a sender on a brand's own top-level domain is the brand's). Weights stored in 8 bits.

A text longer than 256 tokens is read by its first 192 and its last 62 word pieces (`model.json` `config.headTokens`): a program must cut it the same way.

**Scores** (`training/compare.py`, 2026-12-06; at the 50% line, then the service's 65% line):

| Set | n | Missed (50%) | False alarms (50%) | Missed (65%) | False alarms (65%) |
|---|---|---|---|---|---|
| Synthetic test (same templates, other seed) | 1800 | 1 | 0 | 1 | 0 |
| Hand-written (not from the templates) | 33 | 0 | 0 | 0 | 0 |
| Real-world, held out (3 variants of each of 318 published phishing examples never trained on) | 954 | 12 | - | 13 | - |
| Real-world genuine, held out (3 variants of each of 278 published genuine emails) | 834 | - | 7 | - | 7 |
| Genuine look-alikes (hand-written, never trained on) | 24 | - | 0 | - | 0 |
| Research collections' phishing, held out | 3035 | 24 | - | 27 | - |
| Research collections' genuine, held out | 4072 | - | 82 | - | 77 |
| Research collections' spam, held out (missed: not called spam or phishing) | 4917 | 224 | - | 246 | - |

On a district's own held-out mail (never trained on, never published) it calls far fewer genuine emails unwanted than 0.31.0
(at 65%: 438 -> 124 of the inbox sample), with no phishing missed there. `training/check-model.py`: every check passes
(regressions 19/19, hand-written 33/33, look-alikes 24/24, trigger words 25/25, platform shares 14/14, context pairs 55/55).

**The spam answer** (output `spam_logits`, `model.json` `spam`): P(spam) = (1 - P(phishing)) x softmax(spam_logits)[1]. Spam is
unwanted bulk mail that sells something and doesn't try to steal; it is not phishing, so the phishing answer
(`logits`) is trained to stay low on it. The spam check set (36, hand-written): 36 safe, 32 right among the three classes.

**Limits:** the synthetic score mostly measures how well it learned the templates. The hand-written
score is the better check, but it is small, and it is OPTIMISTIC: while building this experiment the
generator was improved after looking at which hand-written emails the model got wrong, so those emails
have partly shaped the training.

The genuine look-alikes (`training/eval-lookalikes.jsonl`) are the false-alarm check: genuine mail that
resembles spear phishing and scams (a leader asking for a call, payroll and closing notices that mention
deposits and wires, real DocuSign, Microsoft and PayPal notices). They were written alongside the
generator's genuine look-alike kinds, by the same hand, so the score is somewhat optimistic; they are
never trained on, and the generator is not changed to fit them. Model 0.4.0 called 10 of these 24
phishing.

The real-world held-out set is the most honest number for missed phishing, with three caveats: it is all
phishing (it measures missed phishing, not false alarms); it is small (variants of 318 published examples, mostly
aimed at universities); and its variants get the same random sender, layout and wording changes as the
training data. It was never trained on, and the generator was not changed to fit it, but its score was
seen between training runs (model 0.10.0, before 183 more examples from new sources were added: 549 of
564 on this set, and 484 of the 528 held-out genuine variants right). Held-out emails often come from
the same sources as trained ones (several emails from one payroll office or archive), so these scores
are somewhat optimistic. One training run's scores move with its random seed (by up to 24 of 243
genuine variants on 0.8.0's data), which is why this model averages several runs.

**Regression cases** (`training/regressions.jsonl`): emails earlier versions got wrong, reported
by the maintainer and paraphrased without personal data: genuine ones (a deal-site newsletter, a security
vendor's sales thread, an automated district reimbursement statement) and missed spam (a credit-card
offer in pictures, a fake cloud-storage notice, an IPTV offer); plus genuine look-alikes of that spam (a
store coupon in pictures, a bank's card offer, a real storage-full notice). The generator was extended
because of them, so they are a regression check, not an independent score. Real-world accuracy needs
real, labelled, de-identified examples (add them in `training/data/extra/`). English only. Advisory only
in the extension: it never clears a warning or moves email.
