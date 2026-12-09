# Experiment 001 · Appen MedTerm-90 adaptation

## Question

Does supervised adaptation improve English medical dictation under Appen's verbatim transcription conventions? The comparison also checks for regression on general-English read speech.

## Training setup

| Setting | Value |
| --- | --- |
| Starting checkpoint | NVIDIA Nemotron 3.5 Transcribe 30B-A4B, BF16 |
| Training system | NeMo Speech SpeechLM2 on two NVIDIA A100 80 GB GPUs with FSDP2 |
| Trainable components | LoRA adapters and the modality projection |
| LoRA rank and alpha | 32 and 64 |
| Peak learning rate | 1e-4 |
| Optimizer updates | 300, including 30 warmup updates |
| Packed batch budget | 20,480 tokens per GPU |
| Dataset passes | About five, measured at 60 batches per rank per epoch |
| Checkpoint steps | 100, 200, 300 |
| Split and training seed | 1012 |

Training uses 623 real Appen recordings. The model sees the same Appen-provided instruction for every medical example. It asks for verbatim dictation, including spoken punctuation commands and numbers written as spoken, and defines a placeholder for patient names.

The NeMo manifests use absolute audio paths and one JSON object per line. Packed sequence sampling is enabled. Bucketing and maximum-token filtering are disabled. The sampler accounted for all 623 training clips, including the longest recording. A separate 20-update smoke test verified weight restoration, gradient finiteness, and validation on the two-GPU setup.

The training runtime pins [NeMo Speech revision e5d79d5](https://github.com/NVIDIA-NeMo/Speech/tree/e5d79d5a49cbec49d79440b0070aac0c32a8dbb8). The model card describes the public release of the model family.

See the [base model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) and the [NeMo Speech fine-tuning guide](https://github.com/NVIDIA-NeMo/Speech/blob/main/examples/speechlm2/finetuning/docs/fine-tuning-guide.md).

## Evaluation

- Compare the original BF16 checkpoint and the merged step-300 checkpoint. Step 300 is fixed in advance for this first experiment.
- Score both models on the same 100 held-out MedTerm-90 clips and the same fixed 128-clip LibriSpeech test-clean subset. The LibriSpeech subset measures general-English retention.
- Use matched greedy decoding settings and the same prompt for both models on each corpus. Apply the same duration-based output limit to each pair of predictions.
- Report pooled word error rate (WER), reference word counts, absolute WER change, and any generation-limit hits. The scorer folds case and ignores formatting punctuation while preserving spoken numbers and counting each redaction or unintelligible marker as a single token.
- Treat medical WER as agreement with the supplied, partially reviewed references. The clip-level split supports a held-out recording comparison. Speaker-level generalization remains unverified.

See the [LibriSpeech dataset](https://openslr.org/12/).
