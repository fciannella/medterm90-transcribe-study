# MedTerm-90 fine-tuning study

We adapted NVIDIA Nemotron 3.5 Transcribe 30B-A4B to Appen's English clinical dictation conventions. The study compares the original BF16 checkpoint with a fixed 300-update export on held-out medical recordings and a general-English read-speech check.

On MedTerm-90, WER rose from **20.91%** to **29.49%** (+8.58 percentage points). On LibriSpeech test-clean, WER rose from **1.66%** to **2.04%** (+0.38 percentage points).

The tuned model made fewer errors on **92 of 100** medical clips. In the longest quarter, WER rose from **15.41%** to **50.91%**, which drove the pooled increase. This pilot identifies long-clip output behavior as a priority for the next controlled evaluation.

| Evaluation set | Clips per arm | Base WER | Step-300 WER | Change (pp) | 95% interval for change (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedTerm-90 held-out test | 100 | 20.91% | 29.49% | +8.58 | −7.66 to +27.76 |
| LibriSpeech test-clean subset | 128 | 1.66% | 2.04% | +0.38 | +0.11 to +0.72 |

The medical interval spans zero, leaving the direction uncertain under clip resampling. The LibriSpeech interval lies above zero under clip resampling. The results page reports the counts and sensitivity checks. [Evaluation results](RESULTS.md)

## Data and split

Appen MedTerm-90 v1.3.1-candidate supplied 823 mono, 16 kHz, 16-bit FLAC recordings totaling 56.41 hours. The clips range from 33 seconds to 20 minutes 38 seconds, with a median of 3 minutes 33 seconds. Appen produced machine-assisted transcripts with partial human review. The training package uses one NeMo JSON object per recording and supplies an instruction for verbatim transcription, including spoken punctuation commands, numbers as spoken, and a patient-name placeholder.

| Split | Recordings | Hours | Role |
| --- | ---: | ---: | --- |
| Training | 623 | 43.09 | Fine-tuning |
| Validation | 100 | 6.62 | Track training loss |
| Held-out medical test | 100 | 6.70 | Compare base and tuned WER |
| **Total** | **823** | **56.41** | |

The split uses clips as the sampling unit and random seed 1012. We stratified the eligible clips by duration and kept the eight longest recordings in training. The longest held-out medical clip was 11 minutes 39 seconds. The supplied manifest identifies clips. Speaker and source-session independence remain unverified.

The general-English check uses a fixed 128-utterance subset of LibriSpeech test-clean, totaling 16.15 minutes. The corpus contains read English from audiobooks. The subset estimates general-domain retention for this setting.

## What we trained

The 20-update smoke test ran separately and checked model restoration, finite gradients, and validation. The 300-update run used 623 real recordings on two NVIDIA A100 80 GB GPUs with FSDP2. We trained rank-32 LoRA adapters with alpha 64 and the modality projection. The run used a peak learning rate of 1e-4, 30 warmup updates, 20,480 packed tokens per GPU, and about five passes through the training split. The data loader disabled bucketing and maximum-token filtering. The sampler audit covered all 623 training clips, including the longest recording.

We saved checkpoints at updates 100, 200, and 300. The paired evaluation used the fixed step-300 export. The BF16 merge checked 1,307 required tensors and preserved 38 timestamp-head tensors exactly. The configuration and the validation-loss series are documented separately. [Experiment setup](experiments/001-appen-lora.md) and [training validation](RESULTS.md#training-validation).

## What we compared

The two arms used the same held-out clips, reference texts, per-corpus instructions, and greedy decoding settings. Medical decoding followed the Appen instruction in both arms. Each clip used the same output limit in both arms, with a minimum of 256 tokens and a duration-based budget above that.

We calculate pooled word error rate as the sum of substitutions, deletions and insertions divided by the total number of reference words. Normalization folds case and removes formatting punctuation. It preserves spoken-number forms and counts the patient-name and unintelligible markers as one token each. The report expresses absolute WER changes as tuned minus base, in percentage points. A negative change means fewer word errors per reference word.

A one-GPU inference attempt exhausted memory on long clips. The paired evaluation used four workers on eight A100 GPUs, with each worker distributing decoder layers and their cache over two GPUs. The two-GPU probe reproduced single-GPU greedy tokens on one check clip per model and successfully scored the two model–clip cases that had previously failed. The run reused saved word-error counts under the same scoring configuration and scheduled the remaining clips. Local staging of the pinned code and precomputed worker assignments let the run proceed through shared-storage delays. The successful eight-GPU run took 45 minutes 19 seconds for startup, the remaining clips and aggregation.

## How to interpret the comparison

- Medical WER measures agreement with the supplied Appen references. Partial human review leaves uncertainty about individual reference errors.
- The recording-level split and the deliberate placement of the longest clips in training limit conclusions about unseen speakers, source sessions, and very long audio.
- LibriSpeech test-clean provides a 128-clip check on read English. Broader general-domain claims require additional evaluation sets.
- WER measures whole-transcript errors. Medical terminology accuracy, patient-name redaction accuracy, timestamp accuracy, and clinical deployment readiness each require a dedicated evaluation.
- This pilot evaluates one seed and one fixed tuned checkpoint. The saved intermediate checkpoints, synthetic data, and independent clinical corpora remain separate experiments.

## Presenter brief

Lead with the pooled WER results and the duration breakdown. Explain how a few high-error outputs can outweigh many clip-level improvements. Then introduce the recording-level split and the matched decoding setup. Close with a predeclared long-clip check on speaker-disjoint, fully reviewed clinical data, with dedicated terminology and name-redaction metrics.

- **Was 300 updates the smoke test?** The smoke test ran 20 updates. The 300-update pilot covered about five passes over the full training split and produced the checkpoint evaluated here.
- **Why two GPUs for training and eight for evaluation?** The two A100s ran one distributed training job. Eight A100s supported four independent inference workers with two GPUs per worker.
- **Why include LibriSpeech?** It provides a paired read-English check outside medical dictation. The 128 clips cover one subset of test-clean.
- **Does medical WER measure medical terminology or redaction accuracy?** Whole-transcript WER includes all scored words. Validate terminology and redaction directly with reviewed references.
- **Why did held-out WER rise while validation loss fell?** The losses track optimization on the validation split. WER scores generated text on held-out recordings. All eight clips with more errors in the tuned arm reached its generation limit. Determining why those outputs ran to the cap requires error review and additional runs.

The presentation includes speaker notes and a validation-loss appendix. [Download the presentation](presentations/MedTerm-90-Transcribe-Evaluation.pptx)

## Sources and access

Appen owns MedTerm-90 and supplied it for this fine-tuning exercise. The public study contains aggregate dataset characteristics, split sizes, training methods, and aggregate results.

- [NVIDIA Nemotron 3.5 Transcribe model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)
- [NeMo Speech fine-tuning guide](https://github.com/NVIDIA-NeMo/Speech/blob/main/examples/speechlm2/finetuning/docs/fine-tuning-guide.md)
- [LibriSpeech corpus and test-clean split](https://openslr.org/12/)
