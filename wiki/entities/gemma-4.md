# Gemma 4

> Google's open-weight model family designed to run locally on consumer hardware, from phones to high-end workstations.

## Summary

Gemma 4 is a family of open-weight language models released by Google. The family spans from tiny edge variants (E2B, E4B) up to a 31B model, with hardware requirements scaled accordingly. Because weights are downloadable, users get full privacy, zero API costs, and offline capability. The models use the chat format `<start_of_turn>user` / `<start_of_turn>model` delimiters.

## Key facts

- released by: Google
- notable for: local execution, range from phone-class to workstation-class hardware
- license: open-weight (weights downloadable via Hugging Face)
- fine-tuning support: LoRA via MLX on Apple Silicon; standard PEFT on CUDA

## Model variants

| Variant | Ideal hardware | RAM |
|---------|---------------|-----|
| E2B / E4B | Phones, older laptops | ~4–15 GB |
| 12B | Modern laptops, Mac Minis | ~8–16 GB |
| 26B-A4B | Desktops with GPUs | ~18–30 GB |
| 31B | High-end PCs / workstations | ~20–34+ GB |

## Fine-tuning on Apple Silicon

Uses the MLX framework with LoRA:

```bash
pip install mlx-lm pandas
huggingface-cli login
mlx_lm.lora --model google/gemma-4-12b-it --train --data ./ \
  --iters 500 --batch-size 2 --lora-layers 16
```

Training data can be supplied as raw-text JSONL or messages-format JSONL (preferred for instruction-tuned variants).

## MLX-community models (Apple Silicon)

Pre-quantized builds available on Hugging Face under
[mlx-community/gemma-4](https://huggingface.co/collections/mlx-community/gemma-4):

| Model | Quantization | Notes |
|-------|-------------|-------|
| [gemma-4-12B-4bit](https://huggingface.co/mlx-community/gemma-4-12B-4bit) | 4-bit | base, ~11 GB |
| [gemma-4-12B-8bit](https://huggingface.co/mlx-community/gemma-4-12B-8bit) | 8-bit | base |
| [gemma-4-12B-it-4bit](https://huggingface.co/mlx-community/gemma-4-12B-it-4bit) | 4-bit | instruction-tuned |
| [gemma-4-12B-it-8bit](https://huggingface.co/mlx-community/gemma-4-12B-it-8bit) | 8-bit | instruction-tuned, ~12.7 GB |
| [gemma-4-12B-it-qat-4bit](https://huggingface.co/mlx-community/gemma-4-12B-it-qat-4bit) | 4-bit QAT | quantization-aware training |
| [gemma-4-12B-it-qat-assistant-4bit](https://huggingface.co/mlx-community/gemma-4-12B-it-qat-assistant-4bit) | 4-bit QAT | assistant prompt format |
| [gemma-4-12B-it-OptiQ-4bit](https://huggingface.co/mlx-community/gemma-4-12B-it-OptiQ-4bit) | 4-bit OptiQ | optimized via mlx-optiq |

## Running locally on Apple Silicon M2 (16 GB)

> vLLM requires CUDA and does not run on Apple Silicon. Use [[concepts/mlx-inference]] instead.

**Recommended model:** `mlx-community/gemma-4-12B-it-qat-4bit`

QAT (quantization-aware training) was trained knowing it would be quantized, recovering most quality lost in standard 4-bit — same ~11 GB size, better output.

Memory budget on a 16 GB M2:

| Consumer | GB |
|----------|----|
| macOS idle | ~3–4 |
| Model (QAT 4-bit) | ~11 |
| KV cache + app headroom | ~1–2 |

```bash
pip install mlx-lm

# one-shot test
mlx_lm.generate \
  --model mlx-community/gemma-4-12B-it-qat-4bit \
  --prompt "You are a loan officer assistant. What documents are needed for a home loan?" \
  --max-tokens 512

# OpenAI-compatible server (same API as vLLM)
mlx_lm.server \
  --model mlx-community/gemma-4-12B-it-qat-4bit \
  --port 8080
```

If you hit OOM: close other apps or drop `--max-tokens` to 256.

## Related

- [[concepts/mlx-inference]]
- [[concepts/lora-fine-tuning]]
- [[concepts/rag]]
- [[syntheses/production-llm-agent-architecture]]

## Sources

- [[sources/Gemma]] — complete guide, sections 1–3
- [[sources/gemma-4-12b-mlx-community-urls]] — mlx-community HF model URL index

## Continue reading

- **Serving on Apple Silicon** → [[concepts/mlx-inference]]
- **How to fine-tune with LoRA** → [[concepts/lora-fine-tuning]]
- **Full production architecture** → [[syntheses/production-llm-agent-architecture]]
