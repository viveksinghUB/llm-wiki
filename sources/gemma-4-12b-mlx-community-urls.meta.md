---
title: "Gemma 4 12B — mlx-community Hugging Face Models"
author: mlx-community (Prince Canuma / Apple MLX team)
url: https://huggingface.co/collections/mlx-community/gemma-4
date: 2026-06-17
why-it-matters: >
  Ready-to-run quantized versions of Gemma 4 12B for Apple Silicon via MLX.
  Covers base and instruction-tuned variants in both 4-bit and 8-bit, including
  QAT (quantization-aware training) variants for better quality at low bit-width.
---

## URL index

### Collection
| URL | Notes |
|-----|-------|
| https://huggingface.co/collections/mlx-community/gemma-4 | Full mlx-community Gemma 4 collection |

### Base model
| URL | Quantization | Size |
|-----|-------------|------|
| https://huggingface.co/mlx-community/gemma-4-12B-4bit | 4-bit | ~11 GB |
| https://huggingface.co/mlx-community/gemma-4-12B-8bit | 8-bit | ~18 GB |

### Instruction-tuned (`-it`)
| URL | Quantization | Notes |
|-----|-------------|-------|
| https://huggingface.co/mlx-community/gemma-4-12B-it-4bit | 4-bit | standard |
| https://huggingface.co/mlx-community/gemma-4-12B-it-8bit | 8-bit | ~12.7 GB |
| https://huggingface.co/mlx-community/gemma-4-12B-it-qat-4bit | 4-bit QAT | quantization-aware training |
| https://huggingface.co/mlx-community/gemma-4-12B-it-qat-assistant-4bit | 4-bit QAT | assistant prompt format |
| https://huggingface.co/mlx-community/gemma-4-12B-it-OptiQ-4bit | 4-bit OptiQ | optimized quantization via mlx-optiq |

## How to run

```bash
pip install mlx-lm
mlx_lm.generate --model mlx-community/gemma-4-12B-it-4bit \
  --prompt "Hello, what can you do?"
```
