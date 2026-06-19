---
title: "Building rag1 loan agent — session notes 2026-06-17"
author: Vivek Singh (conversation with Claude)
url: (local session)
date: 2026-06-17
why-it-matters: >
  End-to-end build of a FastAPI + LlamaIndex + ChromaDB loan agent using a local
  Gemma model via MLX. Documents several hard-won lessons: mlx_lm.server tool
  calling is broken, the pre-search pipeline pattern that works instead, and
  LlamaIndex API breaking changes in the workflow-based agent rewrite.
---

## Project

- Location: `/Users/viveksingh/Documents/rag1`
- Stack: FastAPI · LlamaIndex · ChromaDB · ddgs (web search) · local MLX server
- Goal: loan officer assistant with RAG + live web search, deployable to cloud

## Lessons learned

### mlx_lm.server does NOT support tool calling
- Passing `tools` and `tool_choice` to the OpenAI-compatible API is silently ignored
- The model answers from memory regardless of `tool_choice: "required"`
- Confirmed on mlx-lm 0.31.3, Gemma 3 12B IT 4-bit
- Gemma 4 12B crashes the server when `tool_choice` is used with complex prompts

### Working pattern: pre-search pipeline
Instead of tool calling, detect time-sensitive keywords in the query, run web
search proactively, inject results into the prompt, then generate:
```
if keywords_in(query, {"rate", "current", "price", "today", ...}):
    context = web_search(query)
inject context above user question → call LLM → return answer
```

### LlamaIndex breaking changes (current version as of 2026-06)
- `ReActAgent.from_tools(...)` → gone. Now `ReActAgent(tools=..., llm=..., ...)`
- `FunctionAgent` also has same constructor
- Both are now async workflow-based: `await agent.run(user_msg="...")`
- `from llama_index.llms.openai import OpenAI` validates against real OpenAI models
- Use `from llama_index.llms.openai_like import OpenAILike` for local servers
  (package: `llama-index-llms-openai-like`)

### ddgs package rename
- `duckduckgo_search` package renamed to `ddgs`
- Old: `from duckduckgo_search import DDGS`
- New: `from ddgs import DDGS`
- pip: `pip install ddgs`

### Gemma 4 instability with mlx_lm.server
- Gemma 4 12B QAT 4-bit loaded fine but crashed the server under tool calling load
- Gemma 3 12B IT 4-bit is more stable for serving
- Both ~7 GB RAM on 16 GB M2 Pro

### Memory management on M2 16 GB
- Model: ~7 GB · macOS: ~3–4 GB · leaves ~5 GB headroom
- Docker Desktop alone reserves ~3 GB even when idle → close before loading model
- openclaw-gateway was a hidden daemon using 428 MB → fully removed
- `pkill -f mlx_lm.server` to kill; `sudo mactop` to monitor
