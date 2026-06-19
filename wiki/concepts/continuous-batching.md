# Continuous Batching

> A GPU inference scheduling technique that processes multiple users' prompts simultaneously in one matrix pass, replacing the per-request overhead of naive CPU-style threading.

## What it is

GPUs execute a single large matrix operation much more efficiently than many small sequential ones. Continuous batching (also called iteration-level scheduling) glues multiple in-flight requests into a single batch. As each sequence finishes a token, new requests are inserted into the free slots — the batch is never idle waiting for the slowest user. vLLM is the most widely-used open-source engine implementing this.

## Why it matters

Naively serving one user at a time on a GPU wastes the hardware — the GPU is underutilized between requests and during the prefill/decode gap. Continuous batching can increase throughput by 10–23× over naive request-serial serving.

## Key ideas

- **Batch matrix**: prompts from N users concatenated; the GPU predicts one token for each user in a single forward pass.
- **Iteration-level scheduling**: new requests slot in immediately when a sequence finishes, not at fixed batch boundaries.
- **PagedAttention** (vLLM): manages the KV cache as virtual memory pages, preventing fragmentation and enabling more concurrent sequences. See [[concepts/kv-cache]].
- **vLLM** is the reference implementation; alternatives include TGI (HuggingFace), TensorRT-LLM (NVIDIA).

## Related

- [[concepts/kv-cache]] — PagedAttention is the memory management layer enabling continuous batching
- [[syntheses/production-llm-agent-architecture]]
- [[entities/gemma-4]] — served via vLLM in production deployments

## Sources

- [[sources/Gemma]] — section 6

## Continue reading

- **Memory management under the hood** → [[concepts/kv-cache]]
- **Full production stack** → [[syntheses/production-llm-agent-architecture]]
