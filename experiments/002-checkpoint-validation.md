# Experiment 002 · Checkpoint selection and generation limits

This follow-up compares the original BF16 model and the saved 100-, 200-, and 300-update checkpoints on the same 100 MedTerm-90 validation clips. It uses the same greedy decoding, generation budget, and normalized scoring method as the first study.

We verified 400 validation scores and eight focused held-out replays. All three tuned exports passed tensor and timestamp-head verification, and the tokenizer and generation configuration files matched the base model.

## Validation WER

| Checkpoint | All 100 clips | Longest 25 clips | Generation-limit hits | Hits without EOS |
| --- | ---: | ---: | ---: | ---: |
| Base BF16 | 19.28% | 13.05% | 1 | 1 |
| Step 100 | 18.10% | 5.56% | 12 | 12 |
| Step 200 | 17.24% | 4.90% | 10 | 10 |
| Step 300 | 11.92% | 4.97% | 6 | 6 |

Step 300 had the lowest overall validation WER, at 11.92%. Step 200 had the lowest WER on the longest 25 clips, at 4.90%. This cohort contains clips at least 327 seconds long.

All 29 validation outputs that reached their caps contained a repeated block near the end. The table reports the corresponding counts without EOS for each checkpoint.

Each normalized WER uses 49,519 reference words for all clips and 19,943 for the longest 25. Raw whitespace WER, which retains formatting and case, also favored step 300. It fell from 32.68% for the base model to 17.31% for step 300.

## Held-out cap diagnostics

We replayed eight step-300 held-out cases that reached the generation limit in the original study. Five reproduced the original scoring counts. Six reached the cap again without a final end-of-sequence token.

Five outputs contained an exact block repeating at least three times and ending within 64 tokens of the output boundary. The median repeated-block share across all eight replays was 73.5% of generated tokens. The detector looks for exact token patterns and uses periods of up to 64 tokens.

Checkpoint selection uses the validation split. The held-out replays target known cap hits and describe those cases.

## Interpretation

Step 300 is a candidate for a fresh speaker-disjoint evaluation against the base model. The original held-out WER still favors the base model. Test long-audio segmentation or a repetition-aware stopping rule on validation before extending training.

[Original study report](../STUDY.md) and [held-out results](../RESULTS.md).
