# Overview

A one-page tour of the wiki. The agent rewrites this whenever the
shape of the knowledge base meaningfully changes. Read it like a
syllabus.

> This wiki documents techniques, patterns, and tools for building and hosting production LLM agents — covering architecture decisions, fine-tuning, inference optimization, and deployment.

## What this wiki is about

The wiki is a curated knowledge base about **creating and deploying LLM-powered agents**. Current coverage centers on local-first model deployment (running open-weight models on consumer hardware), retrieval-augmented generation as the grounding strategy for live-data domains, and the inference infrastructure (batching, memory management, quantization) needed to serve agents at scale.

The running worked example is a production loan agent built on Gemma 4 — a concrete case study that motivates every architectural choice covered here.

## How it's organized

Five kinds of pages do most of the work:

- **Concepts** — ideas, frameworks, terminology. Stable; rarely deleted.
- **Entities** — people, orgs, products, papers, datasets. Factual; updated when new info arrives.
- **Syntheses** — thematic essays pulling from multiple sources. Opinionated; dated.
- **Comparisons** — side-by-side: A vs. B.
- **Questions** — open threads. Each has a current best answer and the evidence on either side.

Plus two utility pages — [[index]] for navigation and [[log]] for the change history.

## Reading paths

**New to local LLM deployment?**
Start with [[entities/gemma-4]] for hardware realities, then [[concepts/lora-fine-tuning]] for adaptation, then [[concepts/rag]] for grounding.

**Building a production agent?**
Read [[syntheses/production-llm-agent-architecture]] first — it gives the full picture in one page, then links out to the details.

**Scaling / infrastructure?**
Go directly to [[concepts/continuous-batching]] and [[concepts/kv-cache]].

## What's currently strong vs. weak

- **Strong:** Local Gemma 4 deployment; LoRA fine-tuning on Apple Silicon; RAG dual-index pattern; vLLM continuous batching; KV cache quantization.
- **Weak / TODO:** No coverage yet of evaluation/benchmarking, prompt engineering patterns, agent tool use, multi-agent orchestration, or model comparison pages. Drop sources into `sources/` and run `ingest`.

## Sources

- [[sources/Gemma]] — "Building a Production-Ready AI Loan Agent with Gemma 4" (2026-06-17 ingest)
