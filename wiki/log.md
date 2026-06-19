# Change Log

Append-only. One entry per ingest / lint / recompile / schema
change. Newest at the top.

Format:
```
## YYYY-MM-DD — <one-line summary>
- created/updated: <path>  ← <source or reason>
- notes: <optional>
```

---

## 2026-06-19 — Qwen3 reasoning tokens, tool_choice options, tool schema, observability logging
- updated: `wiki/concepts/mlx-inference.md` — Qwen3 think/no_think flag, token cost of reasoning in agentic loops, tool_choice options table, tool schema field-by-field explanation, request+response logging patterns
- notes: disable `think` via `extra_body={"think": False}` for tool-selection iterations; `description` field drives tool selection (not parameters); `ChatCompletionMessage` objects must be serialised with `.model_dump()` before re-appending to messages list

## 2026-06-19 — Ollama + Qwen3 8B: e2e tool calling confirmed working
- updated: `wiki/concepts/mlx-inference.md` — Ollama setup, Qwen3 8B e2e verified, Metal memory ghost fix, standard tool calling flow
- updated: `wiki/syntheses/production-llm-agent-architecture.md` — updated stack table to Ollama + Qwen3:8b, removed Gemma 3 / Rapid-MLX as primary
- notes: first clean tool_calls → web_search → final answer loop without any keyword detection or content parsing; Ollama FLASH_ATTENTION + KV_CACHE_TYPE flags important for RAM

## 2026-06-18 — add quick reference: start/stop/debug commands
- updated: `wiki/concepts/mlx-inference.md` — added quick reference section (kill ports, sudo purge, Rapid-MLX debug flags, uvicorn debug+reload, smoke test curl)

## 2026-06-18 — hybrid agent: e2e working with Rapid-MLX + Gemma 3
- updated: `wiki/concepts/mlx-inference.md` — Gemma 4 QAT memory reality (10.3 GB disk, 15.4 GB working set, not 7 GB), hermes parser limitation for Gemma 3, hybrid agent pattern
- updated: `wiki/syntheses/production-llm-agent-architecture.md` — hybrid agent design (pre-search + RAG tool), why pure tool calling fails on 16 GB M2
- notes: e2e verified working — pre-search pipeline guarantees live data; RAG tool available for model to call; pure LLM-driven tool calling unreliable on Gemma 3 with hermes parser

## 2026-06-18 — coordinator agent pattern + Rapid-MLX setup
- updated: `wiki/concepts/mlx-inference.md` — added Rapid-MLX install/run commands, prompt cache explanation, coordinator agent pattern
- updated: `wiki/syntheses/production-llm-agent-architecture.md` — added agentic loop diagram, replaced pre-search pipeline with tool-calling design
- notes: agent.py rewritten — removed hardcoded keyword detection, LLM now decides which tools to call via OpenAI tool_calls API; requires Rapid-MLX

## 2026-06-18 — ingest tool calling status and concurrency benchmarks
- updated: `wiki/concepts/mlx-inference.md` — added tool calling status section (mlx-lm 2026 support, Gemma issues, Rapid-MLX as fix), added concurrent request handling section with backend comparison table
- notes: corrected earlier misconception that mlx_lm.server handles concurrent requests well — it queues them just like Ollama; only vLLM-MLX has real batching on Apple Silicon

## 2026-06-17 — ingest logging and OOM crash fixes
- updated: `wiki/concepts/mlx-inference.md` — added verbose server logging section (`--log-level DEBUG`), OOM crash pattern + root cause, recovery steps
- updated: `wiki/syntheses/production-llm-agent-architecture.md` — added Observability section (FastAPI structured logging pattern, mlx_lm.server debug flag)
- notes: two bugs found and fixed in rag1 — dangling history on LLM failure + prompt bloat leading to Metal OOM; see page for details

## 2026-06-17 — index monitoring and memory management
- updated: `wiki/concepts/mlx-inference.md` — added mactop monitoring section, M2 memory management tips, per-panel interpretation guide

## 2026-06-17 — index rag1 build session
- created: `sources/session-2026-06-17-rag1-build.meta.md` ← conversation session
- updated: `wiki/concepts/mlx-inference.md` — added tool calling limitation, pre-search pipeline pattern, LlamaIndex compat notes, ddgs rename
- updated: `wiki/syntheses/production-llm-agent-architecture.md` — added local dev stack table, rag1 project reference

## 2026-06-17 — confirmed MLX server working on M2 Mac
- updated: `wiki/concepts/mlx-inference.md` — added verified working setup (gemma-3-12b-it-4bit, mlx-lm 0.31.3, macOS 15.5, Apple G14S GPU)
- notes: user ran gemma-3 (not gemma-4); both work identically with same command

## 2026-06-17 — add MLX inference guidance for M2 16GB
- created: `wiki/concepts/mlx-inference.md` ← conversation, no primary source yet
- updated: `wiki/entities/gemma-4.md` — added M2 16GB model recommendation, memory budget, run commands
- updated: `wiki/index.md` — added mlx-inference concept

## 2026-06-17 — add mlx-community Gemma 4 12B URL index
- created: `sources/gemma-4-12b-mlx-community-urls.meta.md` ← web search (mlx-community HF collection)
- updated: `wiki/entities/gemma-4.md` — added MLX-community models table and source reference

## 2026-06-17 — ingest Gemma.pdf
- created: `sources/Gemma.meta.md` ← Gemma.pdf (meta file, no prior sibling)
- created: `wiki/entities/gemma-4.md` ← Gemma.pdf §1–3
- created: `wiki/concepts/lora-fine-tuning.md` ← Gemma.pdf §2–3
- created: `wiki/concepts/rag.md` ← Gemma.pdf §4
- created: `wiki/concepts/continuous-batching.md` ← Gemma.pdf §6
- created: `wiki/concepts/kv-cache.md` ← Gemma.pdf §7
- created: `wiki/syntheses/production-llm-agent-architecture.md` ← Gemma.pdf §4–7
- updated: `wiki/index.md` — added all new pages

## YYYY-MM-DD — wiki initialized
- created: `CLAUDE.md` (schema, v1)
- created: scaffolding under `wiki/` and `sources/`
- notes: cloned from `llm-wiki-starter`. Ready to ingest sources.
