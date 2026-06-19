# Retrieval-Augmented Generation (RAG)

> A pattern that grounds LLM responses in retrieved documents at inference time, preventing hallucination of facts the model never learned or that have since changed.

## What it is

RAG separates knowledge storage from the model itself. At query time, a retriever searches one or more document indexes and injects the top-k chunks into the prompt. The LLM generates a response conditioned on those retrieved chunks rather than relying solely on parametric memory.

## Why it matters

Fine-tuned models bake knowledge into weights — but weights are frozen after training. For any domain with live data (interest rates, product prices, regulations), fine-tuning alone will produce confident, stale answers. RAG keeps the knowledge layer updatable independently of the model.

## Key ideas

- **Chunking strategy matters**: large chunks (500–800 words) suit stable reference material; small chunks (50–100 words) suit frequently updated, precise lookups.
- **Multi-index routing**: different corpora can be stored in separate indexes and a router decides which to query. Reduces noise by not mixing stable rules with live feeds.
- **Agentic routing**: an LLM itself can decide which index to query based on the question type — an example of a simple agentic behavior.

## Dual-index pattern (example: loan agent)

| Index | Content | Chunk size | Update frequency |
|-------|---------|------------|-----------------|
| A — Master Vault | Generic rules, ~300 pages | 500–800 words | Rarely |
| B — Live Feed | Vehicle rates, ~50 pages | 50–100 words | Frequently |

## Related

- [[concepts/lora-fine-tuning]] — fine-tuning complements RAG; neither alone is sufficient
- [[concepts/kv-cache]] — KV cache affects how much retrieved context fits in a single call
- [[syntheses/production-llm-agent-architecture]]

## Sources

- [[sources/Gemma]] — section 4

## Continue reading

- **Serving at scale** → [[concepts/continuous-batching]]
- **Full architecture** → [[syntheses/production-llm-agent-architecture]]
