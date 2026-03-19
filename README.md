# Lightweight Fine-Tuning

Fine-tuning GPT-2 for binary sentiment classification (SST-2) using LoRA via the Hugging Face PEFT library.

## Overview
- **Model:** GPT-2 (small)
- **PEFT Technique:** LoRA (Low-Rank Adaptation)
- **Dataset:** SST-2 (GLUE benchmark)
- **Metric:** Accuracy

## Results
| Model | Accuracy |
|-------|----------|
| Foundation (GPT-2) | 50.46% |
| Fine-tuned (LoRA) | 71.44% |

## Files
- `LightweightFineTuning.ipynb` — Full training and evaluation notebook
- `gpt2-lora-sst2/` — Saved LoRA adapter weights
