# MLX Inference

> Apple's MLX framework is the Apple Silicon equivalent of vLLM — it runs quantized LLMs on unified memory using the Neural Engine and GPU, with an OpenAI-compatible server built in.

## What it is

MLX is an array framework from Apple optimized for Apple Silicon's unified memory architecture (M1/M2/M3/M4). The `mlx-lm` package wraps it for language model inference. It is the correct tool for running large models locally on Mac hardware — vLLM requires CUDA and does not run on Apple Silicon.

## Why it matters

On a 16 GB M2, `mlx-lm` can comfortably serve a 12B parameter model at 4-bit quantization. The unified memory architecture means the CPU, GPU, and Neural Engine all share the same memory pool — no PCIe bandwidth bottleneck, no separate VRAM limit.

## Key ideas

- **Quantization formats**: standard 4-bit, 8-bit, QAT 4-bit (quantization-aware training — better quality, same size), and OptiQ 4-bit (calibrated post-training quantization).
- **OpenAI-compatible server**: `mlx_lm.server` exposes `/v1/chat/completions` — any code written against vLLM or OpenAI's API works unchanged, just point it at `localhost`.
- **mlx-community**: the community org on Hugging Face that pre-converts and publishes MLX-quantized models so you don't need to quantize yourself.

## Quick start

```bash
# activate the mlx virtualenv first
source ~/mlx-env/bin/activate

# generate
mlx_lm.generate --model mlx-community/gemma-4-12B-it-qat-4bit \
  --prompt "Hello" --max-tokens 256

# serve (OpenAI-compatible at http://localhost:8080/v1)
mlx_lm.server --model mlx-community/gemma-4-12B-it-qat-4bit --port 8080
```

## Verified working (2026-06-17)

Confirmed on **M2 Mac, macOS 15.5, mlx-lm 0.31.3**:

```bash
source ~/mlx-env/bin/activate
mlx_lm.server --model mlx-community/gemma-3-12b-it-4bit --port 8080
```

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/gemma-3-12b-it-4bit",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

Response received in ~2s, 25 tokens total (11 prompt + 14 completion). GPU: Apple G14S (M2).

> Note: `gemma-3-12b-it-4bit` (Gemma 3) was used here, not `gemma-4-12b-it-qat-4bit` (Gemma 4). Both work identically with this setup — swap the model name to upgrade to Gemma 4.

## Concurrent request handling

A common misconception: `mlx_lm.server` does NOT handle concurrent requests through batching — it queues them. Neither does Ollama. Benchmarks from 2026:

| Backend | Single-user speed | Concurrent throughput | Tool calling |
|--|--|--|--|
| mlx_lm.server | Baseline | Queues (no batching) | Broken for Gemma |
| Rapid-MLX | 4.2x faster than Ollama | Not benchmarked | 17 parsers, 100% |
| Ollama 0.19+ | 15-30% slower than MLX* | Queues (no batching) | Works |
| vLLM-MLX | Similar to MLX | 3.4x at 5 concurrent (continuous batching) | Works |
| vLLM (CUDA) | GPU cloud only | Production-grade batching | Works |

*Ollama 0.19 (March 2026) switched to an MLX backend on Apple Silicon, closing most of the gap.

**Rule of thumb:** For single-user local dev, all options are comparable. For >5 concurrent users, only vLLM-MLX or vLLM (cloud) scales.

## vLLM vs MLX

| Dimension | vLLM | MLX |
|-----------|------|-----|
| Hardware | NVIDIA CUDA only | Apple Silicon only |
| API | OpenAI-compatible `/v1` | OpenAI-compatible `/v1` |
| Batching | Continuous batching (PagedAttention) | Single-user optimized |
| Best for | Multi-user production, cloud GPU | Local dev, single-user on Mac |
| Quantization | AWQ, GPTQ, FP8 | 4-bit, 8-bit, QAT, OptiQ |

For multi-user production scale on cloud GPUs, switch to vLLM. For local development on Apple Silicon, MLX is the only viable option.

## Monitoring performance with mactop

`mactop` is the best tool for watching model inference on Apple Silicon — shows GPU%, ANE%, memory, and bandwidth in a live dashboard.

```bash
brew install mactop
sudo mactop                          # full dashboard
sudo mactop -i 500                   # 500ms refresh
sudo mactop --pid $(pgrep -f mlx_lm.server)   # single process
sudo mactop --overlay --overlay-sections cpu,gpu,memory  # floating HUD
```

What to watch during inference:

| Panel | Expected during generation | Idle |
|-------|---------------------------|------|
| GPU% | 60–90% | 0% |
| ANE% | varies (MLX may offload here) | 0% |
| Memory | ~11 GB with 12B 4-bit model loaded | drops after `pkill` |
| Memory BW | spikes in GB/s | near zero |

CPU should stay low — inference is GPU-side. Memory BW is the key perf indicator on M2.

**Memory management on 16 GB M2 before loading a model:**
- Close Docker Desktop (~3 GB reserved even when idle)
- Close Chrome/Arc tabs
- Close unused Claude Code sessions (each uses ~270 MB)
- After killing the model: `sudo purge` flushes file cache and clears swap
- Check what's using RAM: `ps aux | sort -k4 -rn | head -15`
- Kill a process: `pkill -f mlx_lm.server`

## Gemma 4 QAT memory reality (16 GB M2)

Gemma 4 12B QAT is **not** 7 GB like standard 4-bit. Rapid-MLX measures:

```
Model on disk:         10.3 GB   ← QAT stores extra calibration data
Est. working set:      15.4 GB   ← model × 1.5 for activations + KV cache
OS overhead:            4.8 GB
Total system RAM:      16.0 GB
Projected utilization: 126%      ← kernel panic territory
```

Rapid-MLX warns before starting and recommends `--gpu-memory-utilization 0.75` or a smaller model. On 16 GB M2, **Gemma 4 12B QAT will OOM and crash**. Use Gemma 3 12B 4-bit (7.5 GB on disk, 103% projected — tight but works with sudo purge first).

## Tool calling status (2026-06)

Tool calling was added to `mlx_lm.server` in early 2026. It works by reading the model's tokenizer config to detect special tool tokens. **But it is still unreliable for Gemma models:**

- Gemma 4 tool calling fails — [ml-explore/mlx-lm #1125](https://github.com/ml-explore/mlx-lm/issues/1125) (open as of April 2026)
- Gemma 3 fails when `<tool_call>` is tokenized as multiple sub-tokens — [ml-explore/mlx-lm #984](https://github.com/ml-explore/mlx-lm/issues/984)
- The server never converts Gemma's `<tool_code>` output blocks into OpenAI `tool_calls` format

**Gemma 3 + Rapid-MLX hermes parser limitation**

Rapid-MLX auto-detects Gemma 3 as `tool_call_parser=hermes`. In practice:
- `tool_choice="auto"` → model ignores tools, answers from training data
- `tool_choice="required"` → Rapid-MLX returns 422 when model generates text instead of tool call ("Local inference has no decoder-level constraint")
- `tool_choice={"type":"function","function":{"name":"..."}}` → model calls the tool but argument parsing returns `{}` (hermes parser misses arguments from Gemma's `tool_code` block format)

**Workaround — hybrid agent**: pre-fetch web search results via keyword detection (guaranteed), inject as context, keep RAG as an optional tool for the LLM to call. This works reliably on 16 GB M2 with Gemma 3.

**Drop-in fix: Rapid-MLX**

[Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) is an MLX-based server with 17 tool parsers and claimed 100% tool calling pass rate across 30 test scenarios, including Gemma 4. It is OpenAI-compatible on the same `/v1` endpoint — no client code changes needed:

```bash
pip install rapid-mlx
rapid-mlx --model mlx-community/gemma-3-12b-it-4bit --port 8080
```

## Known limitation: tool calling is broken (as of mlx-lm 0.31.3)

`mlx_lm.server` silently ignores the `tools` and `tool_choice` parameters in the OpenAI API. The model answers from its training data regardless of `tool_choice: "required"`. Confirmed with Gemma 3 12B IT 4-bit. Gemma 4 crashes the server under tool-calling load.

**Workaround — pre-search pipeline pattern:**

Instead of relying on tool calling, detect time-sensitive keywords in the query, run the search proactively in Python, inject the results into the prompt, then call the model:

```python
LIVE_KEYWORDS = {"rate", "rates", "current", "today", "price", "market", "2026"}

def chat(query):
    context = ""
    if set(query.lower().split()) & LIVE_KEYWORDS:
        context = web_search(query)   # run before calling LLM
    prompt = f"{context}\n\nUser: {query}" if context else query
    return llm.complete(prompt)
```

This is more reliable than tool calling for local models and works with any inference server.

## LlamaIndex compatibility notes (2026-06)

If using LlamaIndex with a local mlx_lm.server:

- Use `OpenAILike` not `OpenAI` — the `OpenAI` class validates model names against real OpenAI models and rejects local names
  ```python
  from llama_index.llms.openai_like import OpenAILike  # pip install llama-index-llms-openai-like
  ```
- `ReActAgent.from_tools(...)` and `FunctionAgent.from_tools(...)` no longer exist — agents are now workflow-based and async:
  ```python
  agent = FunctionAgent(tools=tools, llm=llm, system_prompt="...")
  response = await agent.run(user_msg="hello")
  ```

## Web search package

`duckduckgo_search` was renamed to `ddgs`:
```bash
pip install ddgs
```
```python
from ddgs import DDGS  # not duckduckgo_search
```

## OOM crash: `kIOGPUCommandBufferCallbackErrorOutOfMemory`

**Symptom:** Server aborts mid-generation with:
```
libc++abi: terminating due to uncaught exception of type std::runtime_error:
[METAL] Command buffer execution failed: Insufficient Memory (00000008:kIOGPUCommandBufferCallbackErrorOutOfMemory)
```

**Root cause — bloated prompt from accumulated history:**

When `mlx_lm.server` crashes mid-completion, the client (FastAPI app) raises `APIConnectionError`. If the app appended the user message to history *before* the failed LLM call, the history now has a dangling message with no assistant reply. On the next request, that stale message is still in history, inflating the prompt. Repeated crashes compound the problem — each failed turn adds more tokens. A prompt that was 111 tokens balloons to 979 tokens after two crash-retry cycles, which OOMs the model.

**Fix — rollback on failure + cap history:**
```python
self._messages.append({"role": "user", "content": content})
if len(self._messages) > 10:          # cap at 5 turns
    self._messages = self._messages[-10:]
try:
    resp = client.chat.completions.create(...)
except Exception:
    self._messages.pop()              # roll back on failure
    raise
```

**Recovery after a crash:**
1. `sudo purge` — flush file cache, reduce swap pressure
2. Restart `mlx_lm.server`
3. Clear the stale session: `curl -X DELETE http://localhost:8000/sessions/<session_id>`
   OR restart uvicorn (clears all in-memory sessions)

**Prevention:**
- Keep Docker closed (~3 GB freed)
- Don't run more than one Claude Code session at once
- Use `sudo mactop` to watch memory before starting the server — aim for < 8 GB in use before loading a 12B model

## Verbose server logging

To see per-request payloads, per-token progress, KV cache events, and memory allocation on the server side:

```bash
mlx_lm.server --model mlx-community/gemma-3-12b-it-4bit --port 8080 --log-level DEBUG
```

Without `--log-level DEBUG` the server only logs the HTTP method and path (one line per request). With it you get the full prompt, attention mask shapes, and streamed token output. Useful for verifying that your context injection actually reached the model.

## Qwen3 reasoning tokens — cost and control

Qwen3 has a built-in chain-of-thought mode. Every response includes a `<think>` block that Ollama surfaces as a `reasoning` field on the message. This is useful for complex multi-step problems but wastes tokens on simple routing decisions like "which tool should I call?"

**Token cost in practice:** a tool-selection iteration that just needs to output `web_search("some query")` can burn 300–400 completion tokens on reasoning alone, adding ~10–15s latency per iteration.

**Disable reasoning via `extra_body`** (Ollama OpenAI-compatible endpoint):

```python
resp = client.chat.completions.create(
    model=LLM_MODEL,
    messages=messages,
    tools=TOOLS,
    tool_choice="auto",
    max_tokens=1024,
    temperature=0.1,
    extra_body={"think": False},   # suppress <think> block
)
```

Alternatively, append `/no_think` to the system prompt string (model-level switch). Use `/think` to re-enable.

**Rule of thumb for an agentic loop:**

| Iteration | Task | `think` |
|-----------|------|---------|
| Tool-call iterations | Route to tool, generate query string | `False` — simple decision |
| Final answer iteration | Synthesise search results into response | `False` for factual lookups; `True` only for complex multi-step reasoning |

For a loan officer assistant (factual lookups + summarisation), **disable reasoning entirely** — the web search result already provides the facts. Reasoning tokens help for maths, logic, and multi-step deduction, not "summarise these 3 DuckDuckGo results."

## `tool_choice` options

The `tool_choice` parameter on `chat.completions.create` controls whether and which tool the model calls:

| Value | Behaviour |
|-------|-----------|
| `"auto"` | Model decides — can call a tool or answer directly. Best default. |
| `"required"` | Model must call at least one tool every iteration, even for simple questions. |
| `{"type":"function","function":{"name":"web_search"}}` | Forces exactly this tool; model only fills in arguments. |
| `"none"` | Disables all tools — model answers from training data only. |

**When to use each:**
- `"auto"` — default for your loan agent; Qwen3 correctly decides when live data is needed.
- `"required"` — use when you never want stale training-data answers (wastes calls on simple questions).
- Specific function — use for fixed pipelines where step 1 is always a retrieval call.
- `"none"` — use to force a pure summarisation pass with no further tool loops.

## Tool schema: what each field does

The JSON schema sent in `tools[]` serves two purposes: telling the model *when* to call a tool and *what arguments* to generate.

```json
{
  "type": "function",
  "function": {
    "name": "web_search",
    "description": "Search web for current rates, prices, or recent news.",
    "parameters": {
      "type": "object",
      "properties": {"query": {"type": "string"}},
      "required": ["query"]
    }
  }
}
```

- **`description`** — the most important field. The model reads this to decide *whether* to call the tool at all. Write it as a one-line policy: "call this when X".
- **`parameters`** — constrains the output format. Without it the model might output `{"search_term": "..."}` instead of `{"query": "..."}`, breaking `args.get("query")`.
- **`name`** — matched by your agent to dispatch to the right Python function.

The model never "calls" anything — it outputs a structured JSON block. Your agent reads `tool_calls[].function.name` and `tool_calls[].function.arguments`, then calls the actual Python function and feeds the result back as a `role: "tool"` message.

## Observability: logging request and response payloads

To see exactly what is sent to and received from the LLM on each iteration, log both sides in the agentic loop:

```python
# Before the API call — full request body
log.info("── LLM request payload:\n%s", json.dumps({
    "model": LLM_MODEL,
    "messages": messages,
    "tools": TOOLS,
    "tool_choice": "auto",
    "max_tokens": 1024,
    "temperature": 0.1,
}, indent=2, default=str))

# After the API call — full response
log.info("── LLM response:\n%s", json.dumps({
    "finish_reason": choice.finish_reason,
    "message": {
        "role": choice.message.role,
        "content": content,
        "tool_calls": [
            {"id": tc.id, "function": {"name": tc.function.name, "arguments": tc.function.arguments}}
            for tc in (choice.message.tool_calls or [])
        ],
    },
}, indent=2))
```

**Important:** `messages` and `tools` are siblings in the HTTP body — not nested. The logged `messages` array does not include the tool definitions. Ollama injects the tool definitions into the actual prompt using Qwen3's built-in tool-calling template from its Modelfile.

## Ollama: recommended server for tool calling on M2 16 GB

Ollama 0.19+ uses an MLX backend on Apple Silicon — same GPU acceleration as mlx_lm, but with reliable tool calling. Confirmed working with Qwen3 8B.

**Install and pull model (once):**
```bash
brew install ollama
ollama pull qwen3:8b   # 5.2 GB, fits well on 16 GB
```

**Start with memory optimisations:**
```bash
OLLAMA_FLASH_ATTENTION=1 OLLAMA_KV_CACHE_TYPE=q8_0 ollama serve
# OLLAMA_FLASH_ATTENTION=1  → faster attention, lower memory for long contexts
# OLLAMA_KV_CACHE_TYPE=q8_0 → quantise KV cache to 8-bit (~30% RAM saving vs FP16)
```

**`.env` for rag1:**
```
LLM_BASE_URL=http://localhost:11434/v1
LLM_MODEL=qwen3:8b
```

**Verified e2e tool calling (2026-06-19):**
```
iteration 1: finish=tool_calls → web_search("current mortgage rates")
iteration 2: finish=stop       → answer with cited URLs
```
No keyword detection. No content parsing. Standard OpenAI tool_calls flow works cleanly.

**After stopping Ollama — free Metal memory:**
```bash
pkill -SIGTERM ollama
sudo purge   # forces macOS to reclaim ~5-9 GB of Metal allocations
```
Metal GPU memory is not immediately released when a process exits on Apple Silicon. The model weights stay cached until `sudo purge` or reboot.

## Quick reference: start, stop, debug

```bash
# ── kill everything on dev ports ──────────────────────────────────
kill $(lsof -ti:8000,8080) 2>/dev/null

# ── free RAM before loading a model (always do this first) ────────
sudo purge

# ── Rapid-MLX with debug logging ──────────────────────────────────
source ~/mlx-env/bin/activate
rapid-mlx serve mlx-community/gemma-3-12b-it-4bit \
  --port 8080 \
  --log-level debug
# debug output shows: tool call parsing, cache hits, batch scheduler,
# Metal memory allocation, per-request token counts

# ── FastAPI server with reload + debug ────────────────────────────
cd /Users/viveksingh/Documents/rag1
source ~/mlx-env/bin/activate
uvicorn app.main:app --port 8000 --reload --log-level debug
# --reload watches .py files; --log-level debug adds uvicorn internals
# on top of the app's own structured logging

# ── smoke test ────────────────────────────────────────────────────
curl http://localhost:8000/health
curl -s -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What are current mortgage rates?","session_id":"test1"}'
```

## Open questions

- Will a future mlx-lm release fix tool calling for Gemma models?
- OptiQ vs QAT quality difference on domain-specific (e.g. loan) tasks — no benchmark found yet.

## Related

- [[entities/gemma-4]]
- [[concepts/continuous-batching]]
- [[concepts/kv-cache]]
- [[syntheses/production-llm-agent-architecture]]

## Sources

- [[sources/gemma-4-12b-mlx-community-urls]] — mlx-community model list
- *Derived from conversation 2026-06-17 — no primary source yet.*

## Continue reading

- **Model sizing and variants** → [[entities/gemma-4]]
- **What vLLM does under the hood** → [[concepts/continuous-batching]]
- **Full production stack** → [[syntheses/production-llm-agent-architecture]]
