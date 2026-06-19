# LoRA Fine-Tuning

> A parameter-efficient technique that trains only small adapter matrices instead of updating all model weights, making fine-tuning feasible on consumer hardware.

## What it is

LoRA (Low-Rank Adaptation) freezes the original model weights and injects trainable low-rank decomposition matrices into the attention layers. Because the rank is small (typically 4–64), the number of trainable parameters is a tiny fraction of the full model — often <1%. On Apple Silicon, the MLX framework enables LoRA training using unified CPU/GPU memory.

## Why it matters

Full fine-tuning a 12B model requires hundreds of GB of VRAM and hours on multi-GPU clusters. LoRA makes the same task feasible on a MacBook Pro in under an hour. This closes the gap between closed API providers and local, privacy-preserving deployments.

## Key ideas

- Freeze base weights; train only rank-decomposed adapter matrices (A, B where W ≈ W₀ + BA).
- `--lora-layers` controls how many transformer layers get adapters; more layers = more capacity, more memory.
- Adapters can be merged back into the base weights at inference time (no runtime overhead).
- MLX's unified memory means no explicit CPU↔GPU transfers — the full model fits in RAM on M-series chips.

## When fine-tuning is (and isn't) the right tool

Fine-tuning teaches the model **style and format**, not live facts. For a loan agent with changing interest rates, fine-tuning alone will hallucinate stale data. The correct pairing is fine-tuning for tone/routing + [[concepts/rag]] for live facts.

## Related

- [[entities/gemma-4]] — example model fine-tuned with MLX LoRA
- [[concepts/rag]] — complements fine-tuning for fact-grounded answers
- [[syntheses/production-llm-agent-architecture]]

## Sources

- [[sources/Gemma]] — sections 2–3

## Continue reading

- **When to use RAG instead** → [[concepts/rag]]
- **Full production stack** → [[syntheses/production-llm-agent-architecture]]
