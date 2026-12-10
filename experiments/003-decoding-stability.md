# Decoding stability after step 300

Repetition-triggered retry reduced validation word error rate (WER) from 11.92% to 9.27% and reduced the number of recordings ending at the token limit without an end-of-sequence token from six to four. WER on the longest 25 recordings held at 4.97%.

## Setup

We used the frozen step-300 LoRA checkpoint and the same 100 Appen MedTerm-90 validation recordings from the checkpoint comparison. Each recording was scored with all three decoding policies. Four two-GPU workers ran the comparison on one OCI node. WER is the total number of word edits divided by the total number of reference words. [Checkpoint comparison](002-checkpoint-validation.md)

- **Whole recording.** Greedy decoding with the existing duration-scaled token limit.
- **Quiet-point segmentation.** Recordings over 90 seconds were decoded in roughly 90-second segments. Cut points were chosen from lower-energy positions within about eight seconds of the target boundary. Segments covered the original audio in order without overlap, and the segment hypotheses were joined before scoring.
- **Repetition-triggered retry.** Decode the whole recording first. Check every 16 generated tokens for an exact repeated suffix with at least four copies, spanning at least 64 tokens. Stop and retry with segmentation if the detector fires or the decoder reaches its token limit without an end-of-sequence token. On validation, potential triggers were replayed with a live stopping rule to verify when decoding would stop.

We selected a policy only if it reduced both overall validation WER and token-limit failures relative to the fresh whole-recording control, kept WER on the longest quarter at or below that control, and scored below the saved base model. If both policies qualified, the lower overall validation WER would decide.

## Medical validation

| Step-300 decoding policy | All 100 WER | Longest 25 WER | Recordings that reached the token limit without EOS |
| --- | ---: | ---: | ---: |
| Whole recording | 11.92% | 4.97% | 6 |
| Quiet-point segmentation | 10.13% | 5.13% | 6 |
| Repetition-triggered retry | 9.27% | 4.97% | 4 |

The saved base model scored 19.28% WER on the same validation set and 13.05% on the longest 25 recordings. The fresh whole-recording pass matched the earlier step-300 word-error count on 99 of 100 recordings. Its overall WER also rounded to 11.92%.

All six repetition triggers fired during live replay, and all six generated prefixes matched their original decode. Every retry reduced the number of word edits, and two no longer reached the token limit without an end-of-sequence token. The number of word edits stayed the same on the other 94 recordings. Always segmenting resolved one token-limit failure and introduced one. It also increased WER slightly on the longest 25 recordings.

In a paired bootstrap over validation recordings, the 95% percentile interval for the WER change was −5.47 to −0.54 percentage points for repetition-triggered retry and −4.61 to +0.46 points for quiet-point segmentation. The intervals use 10,000 clip-level resamples. Speaker-level uncertainty cannot be estimated from the available metadata.

## General-English check

We locked the repetition-triggered policy using the medical validation results, then ran it on the original 128-clip LibriSpeech subset. The policy scored 2.04% WER, matching the earlier step-300 error count on every clip. The saved base model scored 1.66%. The repetition detector never triggered a retry, and zero clips reached their token limit without an end-of-sequence token.

## Interpretation

Repetition-triggered retry met the validation selection rule at step 300. Four recordings still hit the token limit without an end-of-sequence token after retry. The comparison uses medical validation only. A clinical evaluation with verified speaker and session separation is still needed to measure generalization. [Original held-out test results](../RESULTS.md)
