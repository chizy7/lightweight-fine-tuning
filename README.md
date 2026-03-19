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

## References
- [Hugging Face PEFT](https://github.com/huggingface/peft)
- [Hugging Face Datasets](https://huggingface.co/datasets?task_categories=task_categories:text-classification)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/main/en/main_classes/model#transformers.PreTrainedModel.save_pretrained)
- [Hugging Face PEFT Documentation](https://huggingface.co/docs/peft/index)
- [Hugging Face PEFT Configuration](https://huggingface.co/docs/peft/package_reference/config)
- [Hugging Face LoRA Adapter](https://huggingface.co/docs/peft/package_reference/lora)
- [Hugging Face Models Save Pretrained](https://huggingface.co/docs/transformers/main/en/main_classes/model#transformers.PreTrainedModel.save_pretrained)
- [Hugging Face Text Generation](https://huggingface.co/docs/transformers/main_classes/text_generation)