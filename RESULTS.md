# Progress and results

## Experiment 001 · Appen MedTerm-90 adaptation

Updated December 9, 2026.

The separate 20-update smoke test passed. The fine-tuning run completed **300 optimizer updates**. The base checkpoint evaluation is in progress. The step-300 export and its paired evaluation follow training.

### Training validation

The table shows validation loss on the 100-clip medical validation split. Word error rate comes from decoding and scoring recorded speech in the paired evaluation.

| Optimizer step | Validation loss |
| ---: | ---: |
| 48 | 0.3359 |
| 95 | 0.2969 |
| 142 | 0.2871 |
| 189 | 0.2871 |
| 237 | 0.2832 |
| 284 | 0.2832 |

### Word error rate

| Evaluation set | Clips | Base model | Step-300 model | Change |
| --- | ---: | --- | --- | --- |
| MedTerm-90 held-out test | 100 | Pending | Pending | Pending |
| LibriSpeech test-clean subset | 128 | Pending | Pending | Pending |

The [experiment setup](experiments/001-appen-lora.md) defines the comparison and scoring rules.
