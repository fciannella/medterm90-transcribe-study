# Experiment 004 — Retry decoder on the original medical test

We evaluated the frozen step-300 checkpoint with repetition-triggered retry on all 100 original MedTerm-90 held-out recordings. WER fell from **29.49% to 9.36%** relative to the original step-300 decoder. The original base model scored **20.91%** on the same recordings.

## Setup

We used the same 100 recordings, 49,184 reference words, medical instruction, model revision and normalized WER scorer as the original evaluation. The base and original step-300 columns use saved scores from that evaluation. We ran the retry arm on OCI with four two-GPU workers. Each worker applied the policy selected on medical validation. It stopped generation on a sustained exact repetition and retried in shorter segments. The decoder also retried if the first pass reached the token limit without an end-of-sequence token. [Original paired evaluation](../RESULTS.md) and [policy selection](003-decoding-stability.md).

## Results

| Test recordings | Base BF16 WER | Step 300, original decoder WER | Step 300, retry WER |
| --- | ---: | ---: | ---: |
| All 100 recordings | 20.91% | 29.49% | 9.36% |
| Longest 25 recordings | 15.41% | 50.91% | 5.47% |
| Eight cases used in the earlier cap diagnosis | 19.25% | 215.82% | 26.52% |
| Other 92 recordings | 21.10% | 7.26% | 7.31% |

The three arms made **10,283**, **14,502** and **4,603** word edits, respectively. Retry reduced WER by **20.13 percentage points** relative to the original step-300 run and **11.55 points** relative to the base model. The corresponding 95% clip-bootstrap intervals were −38.42 to −5.03 and −14.93 to −8.03 points.

The new run retried six recordings. Five triggered the repetition detector and one reached the initial token limit without an end-of-sequence token. Two final outputs still hit the limit, both outside the longest quarter. The original step-300 run had eight limit hits, including four in the longest quarter.

The six retries all fell within the eight cases previously replayed to diagnose the generation problem. Across the other 92, the two step-300 passes scored 7.26% and 7.31% WER, with zero retries. WER can exceed 100% when insertions outnumber reference words, as the original step-300 decoder did on the eight diagnostic cases. [Earlier cap diagnosis](002-checkpoint-validation.md).

## Scope

This follow-up answers what happens on the original medical test with the retry policy selected on validation. Eight cases from that test informed the earlier diagnosis, and the supplied metadata lacks speaker and session identifiers. A fresh clinical evaluation with verifiable speaker and session separation remains open.
