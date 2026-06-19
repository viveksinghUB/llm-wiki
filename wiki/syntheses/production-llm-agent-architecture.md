# Production LLM Agent Architecture

> Fine-tuning teaches style; RAG provides facts; continuous batching handles scale — you need all three to ship a production agent.

## The core argument

A common mistake is reaching for fine-tuning as the answer to domain adaptation. Fine-tuning is great at teaching the model *how to behave* (tone, format, routing logic) but terrible at keeping facts current. For any domain with live data — interest rates, inventory, regulations — the model's baked-in knowledge becomes stale the moment training ends. The winning pattern combines three layers:

1. **Model selection + local execution** — pick a model that fits your hardware budget ([[entities/gemma-4]] covers the size/RAM matrix). Running locally gives privacy and eliminates per-token costs.
2. **RAG over a tiered document store** — split your corpus into a stable "master vault" and a "live feed" with different chunk sizes and update frequencies. An agentic router decides which index to hit per query. See [[concepts/rag]].
3. **Fine-tuning for style and routing** — use LoRA to teach the model the domain's vocabulary, the format of its answers, and which intent should trigger which index. Not for facts. See [[concepts/lora-fine-tuning]].

## Session isolation (stateless model, stateful backend)

The LLM itself is stateless — it has no memory between calls. User isolation is entirely a backend concern:

- Each user gets a **session ID** (e.g., `session_123`).
- Conversation history is persisted in a fast store (e.g., Redis), keyed by session ID.
- On each request, the backend retrieves that user's history and prepends it to the prompt. The model never "knows" about other users.

## Serving at scale

Once multiple users hit the system concurrently:

- Use **continuous batching** (vLLM) so the GPU processes all in-flight requests in one matrix pass rather than serially. See [[concepts/continuous-batching]].
- Pre-allocate the **KV cache** using PagedAttention to prevent OOM under load. See [[concepts/kv-cache]].
- Quantize aggressively if memory-constrained: INT4 halves memory vs FP16 with modest quality loss.

## Local dev stack (Apple Silicon, 2026-06)

Working scaffold at `/Users/viveksingh/Documents/rag1`:

| Layer      | Tool                                     | Notes                                           |
| ---------- | ---------------------------------------- | ----------------------------------------------- |
| Inference  | Ollama (port 11434)                      | Qwen3 8B, 5.2 GB, MLX backend on Apple Silicon  |
| API server | FastAPI + uvicorn (port 8000)            | `uvicorn app.main:app --reload`                 |
| RAG        | LlamaIndex + ChromaDB                    | `POST /ingest` to add PDFs                      |
| Web search | `ddgs` via tool calling                  | LLM decides when to call — no keyword detection |
| Embeddings | `BAAI/bge-small-en-v1.5` via HuggingFace | ~130 MB, cached after first run                 |

**Evolution**: started with a hardcoded pre-search pipeline (keyword detection → inject results → call LLM). Replaced with a proper coordinator agent once Rapid-MLX provided working tool calling.

### Coordinator agent pattern (current design)

The LLM acts as coordinator — it receives the user message, decides which tools it needs, calls them, and loops until it has enough information to answer. No hardcoded keyword detection.

```
User message
    │
    ▼
LLM (coordinator) ──tool_calls──► web_search(query) ──► DuckDuckGo
    │                         └──► search_knowledge_base(query) ──► ChromaDB
    │
    │  (LLM sees tool results, loops if needed)
    │
    ▼
Final answer
```

The agentic loop in Python:
```python
for iteration in range(MAX_TOOL_ITERATIONS):
    resp = client.chat.completions.create(messages=messages, tools=TOOLS, tool_choice="auto")
    if resp.choices[0].finish_reason == "tool_calls":
        # execute each tool, append results, loop back
        for tc in resp.choices[0].message.tool_calls:
            result = run_tool(tc.function.name, tc.function.arguments)
            messages.append({"role": "tool", "tool_call_id": tc.id, "content": result})
        continue
    return resp.choices[0].message.content  # final answer
```

Two tools exposed to the LLM:
- `web_search` — DuckDuckGo, for rates/market/news
- `search_knowledge_base` — ChromaDB RAG, for internal docs/policies

Requires **Rapid-MLX** as the inference server (mlx_lm.server ignores tool calling for Gemma).

### Observability

**FastAPI app** — structured logging via Python `logging` module, one logger per module (`main`, `agent`). Each `/chat` request logs:
```
▶ POST /chat  session=… message=…
🔍 keyword match → web search triggered
🌐 running web_search …
✅ web_search done in 1.8s — 2341 chars
── step 3: calling LLM  model=… url=…
── step 4: LLM responded in 18s  finish=stop  tokens(prompt=312, completion=198)
✅ /chat complete in 20s
```

**mlx_lm.server** — enable verbose server-side logging:
```bash
mlx_lm.server --model mlx-community/gemma-3-12b-it-4bit --port 8080 --log-level DEBUG
```
Shows full request payload, per-token generation progress, KV cache hits, memory allocation.

## Cloud GPU options for experimentation

Vast.ai, RunPod, Thunder Compute, Lambda Labs, Google Colab — in roughly ascending order of cost and ease of setup.

## Related

- [[entities/gemma-4]]
- [[concepts/rag]]
- [[concepts/lora-fine-tuning]]
- [[concepts/continuous-batching]]
- [[concepts/kv-cache]]

## Sources

- [[sources/Gemma]] — sections 4–7
- [[sources/session-2026-06-17-rag1-build]] — local build session, lessons learned

## Continue reading

- **Model sizing details** → [[entities/gemma-4]]
- **RAG chunking strategy** → [[concepts/rag]]
