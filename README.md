# MedTerm-90 Transcribe study

This project evaluates whether fine-tuning NVIDIA Nemotron 3.5 Transcribe improves verbatim English medical dictation while preserving general-English transcription accuracy. The first experiment uses Appen MedTerm-90 for supervised adaptation.

- [Study report and presenter brief](STUDY.md)
- [Evaluation results](RESULTS.md)
- [Experiment setup](experiments/001-appen-lora.md)
- [Checkpoint validation and generation-limit follow-up](experiments/002-checkpoint-validation.md)
- [Decoding stability and LibriSpeech check](experiments/003-decoding-stability.md)
- [Retry decoder results on the original medical test](experiments/004-heldout-retry.md)
- [Appen clinical entity recall handoff guide](experiments/APPEN_RECALL_SCENARIOS.md)
- [Download the detailed study presentation with prompts and speaker notes](presentations/MedTerm-90-Transcribe-Detailed-Study.pptx)
- [Download the original held-out evaluation presentation](presentations/MedTerm-90-Transcribe-Evaluation.pptx)

## Dataset

Appen MedTerm-90 v1.3.1-candidate contains **823 recordings and 56.41 hours** of English clinical dictation. The audio is mono, 16 kHz, 16-bit FLAC. Clips range from **33 seconds to 20 minutes 38 seconds**, with a median of **3 minutes 33 seconds**. Transcripts were machine-assisted and partially human-reviewed.

| Split | Recordings | Audio hours |
| --- | ---: | ---: |
| Training | 623 | 43.09 |
| Validation | 100 | 6.62 |
| Held-out test | 100 | 6.70 |

The split is stratified by recording duration. Speaker and source-session independence are unverified because the supplied manifest carries clip IDs only.

Appen owns the dataset. This repository contains aggregate statistics, experimental methods, and aggregate results.
