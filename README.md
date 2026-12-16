# Digital Electronics LLM Fine-Tuning using QLoRA

## Overview
An experimental project exploring domain-specific fine-tuning of a small language model for Digital Electronics question answering.

## Model
- Base Model: Qwen2.5-0.5B-Instruct
- Quantization: 4-bit NF4
- Fine-Tuning: QLoRA
- Adapter: LoRA
- Dataset: Custom Digital Electronics instruction-response dataset

## Technologies
Python, PyTorch, Hugging Face Transformers, PEFT, BitsAndBytes, Google Colab.

## Workflow
1. Load the pretrained Qwen model.
2. Apply 4-bit NF4 quantization.
3. Prepare the Digital Electronics dataset.
4. Configure LoRA adapters.
5. Fine-tune the model using QLoRA.
6. Save the trained adapter.
7. Evaluate the base and fine-tuned models.

## Project Status
QLoRA training and adapter saving completed. Base model evaluation completed. Fine-tuned model evaluation is pending GPU availability.

## Future Improvements
- Expand the Digital Electronics dataset.
- Improve technical correctness of generated answers.
- Complete comparative evaluation.
- Explore additional VLSI and digital design topics.
