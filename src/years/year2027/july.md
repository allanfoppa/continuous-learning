---
layout: month
title: July
permalink: /2027/july/
---

## Focus: Fine-tuning

This is the only Python month. The month ends with a fine-tuned small model measured against the June eval baseline.

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Fine-tuning decisions: prompt vs RAG vs fine-tuning, PyTorch, Hugging Face, PEFT or Unsloth, cloud GPU | Documented decision based on June evals and a running environment |
| 2 | Dataset: curation, instruction format, synthetic data, deduplication, and quality | Training and validation dataset for a specific task |
| 3 | SFT with LoRA and QLoRA: hyperparameters, training metrics, and overfitting | Fine-tuned small model |
| 4 | Evaluation and quantization: baseline comparison, DPO overview, distillation, quantization, merged and quantized exports | Comparative report and deployable model weights |

### Reference Materials

- Hugging Face Transformers, PEFT, and TRL documentation
- Unsloth documentation
- LoRA, QLoRA, and DPO papers
- Fine-tuning chapter in *AI Engineering* by Chip Huyen
