# Evaluation results

Completed December 10, 2026 (UTC). Experiment 001 compares the original BF16 Nemotron 3.5 Transcribe checkpoint and the merged step-300 export. Both arms completed all 228 clips across the two test sets.

## Paired word error rate

| Evaluation set | Clips per arm | Base WER | Step-300 WER | Change (pp) | 95% interval for change (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedTerm-90 held-out test | 100 | 20.91% | 29.49% | +8.58 | −7.66 to +27.76 |
| LibriSpeech test-clean subset | 128 | 1.66% | 2.04% | +0.38 | +0.11 to +0.72 |

WER is total word edit errors divided by total reference words. Changes use unrounded WER and are expressed as tuned minus base in percentage points. The 95% percentile intervals use 10,000 paired clip bootstrap samples per corpus with seed 1012. Each sample resamples clips with replacement and recomputes pooled WER on both arms. Speaker groups were unavailable for the medical split, so the intervals describe clip-level resampling.

## Counts behind the comparison

| Evaluation set | Reference words | Base errors | Step-300 errors | Base limit hits | Step-300 limit hits |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedTerm-90 held-out test | 49,184 | 10,283 | 14,502 | 2 | 8 |
| LibriSpeech test-clean subset | 2,645 | 44 | 54 | 0 | 0 |

A generation-limit hit means the output reached the configured cap. These hits remain in the WER calculation.

## Change in word errors by clip

| Evaluation set | Fewer errors | Same errors | More errors |
| --- | ---: | ---: | ---: |
| MedTerm-90 held-out test | 92 | 0 | 8 |
| LibriSpeech test-clean subset | 1 | 119 | 8 |

The medical references contained 547 patient-name placeholders. The base model emitted 0 and the tuned model emitted 1,222. These are output totals. Assessing redaction accuracy requires aligning predictions to the correct references and scoring those events directly.

## Medical sensitivity checks

The duration quartiles summarize the same 100 medical clips in groups of 25, from shortest to longest.

| Medical duration group | Clips | Base WER | Step-300 WER | Change (pp) |
| --- | ---: | ---: | ---: | ---: |
| Q1 (43–117 s) | 25 | 49.66% | 41.44% | −8.23 |
| Q2 (123–210 s) | 25 | 22.89% | 13.65% | −9.25 |
| Q3 (213–303 s) | 25 | 15.16% | 4.99% | −10.18 |
| Q4 (323–699 s) | 25 | 15.41% | 50.91% | +35.50 |

All eight tuned outputs that reached the token limit had more errors than their paired base outputs. Four of those cases were in the longest quarter. Determining why the outputs reached the cap requires reviewing those generations.

Among the 90 medical clips where both outputs stayed below the token cap, WER was 19.49% for the base model and 7.11% for the tuned model (−12.38 pp). The uncapped comparison excludes clips based on model output behavior. Treat it as exploratory.

## Training validation

The separate smoke test passed at 20 updates. The training run completed 300 optimizer updates and logged the following loss on the 100-clip validation split. Held-out WER comes from the decoding and scoring run above.

| Optimizer step | Validation loss |
| ---: | ---: |
| 48 | 0.3359 |
| 95 | 0.2969 |
| 142 | 0.2871 |
| 189 | 0.2871 |
| 237 | 0.2832 |
| 284 | 0.2832 |

For data preparation, scoring details and limitations, see the [study report](STUDY.md) and [experiment setup](experiments/001-appen-lora.md).
