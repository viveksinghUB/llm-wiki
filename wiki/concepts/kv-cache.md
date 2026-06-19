# KV Cache

> The memory structure that stores computed key-value attention tensors so tokens don't need to be reprocessed on every generation step.

## What it is

During autoregressive generation, the transformer reuses the attention keys and values of all previously processed tokens. Without caching, each new token would require recomputing the full attention over the entire context — O(n²) cost. The KV cache stores those tensors in GPU memory, reducing per-step cost to O(n).

## Why it matters

The KV cache is the main memory bottleneck in LLM serving. A large context window or many concurrent users can exhaust VRAM and cause Out-of-Memory (OOM) crashes. Understanding its size is essential for capacity planning.

## Memory sizing

Memory per parameter is determined by dtype:

| Precision | Bytes/param | 12B model |
|-----------|-------------|-----------|
| FP16 | 2 | ~24 GB |
| INT8 | 1 | ~12 GB |
| INT4 | 0.5 | ~6 GB |

The KV cache itself adds memory on top of model weights — proportional to `batch_size × context_length × num_layers × hidden_dim`.

## PagedAttention

vLLM solves KV cache fragmentation with PagedAttention: the cache is split into fixed-size pages (like OS virtual memory). Pages are allocated on demand and can be shared across requests (e.g., for shared system prompts). This dramatically reduces waste and enables more concurrent sequences without OOM.

## Related

- [[concepts/continuous-batching]] — PagedAttention is vLLM's enabling layer for continuous batching
- [[syntheses/production-llm-agent-architecture]]
- [[entities/gemma-4]] — quantization table directly derived from Gemma 4 model sizes

## Sources

- [[sources/Gemma]] — section 7

## Continue reading

- **How batching uses the KV cache** → [[concepts/continuous-batching]]
- **Full production stack** → [[syntheses/production-llm-agent-architecture]]
