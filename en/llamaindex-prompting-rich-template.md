---
title: "LlamaIndex: Prompting and RichPromptTemplate"
vendor: "LlamaIndex"
source_url: "https://docs.llamaindex.ai/en/stable/use_cases/prompting/"
source_language: "en"
template_type: "RAG prompt template with retrieved context"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# LlamaIndex: Prompting and RichPromptTemplate

Source: https://docs.llamaindex.ai/en/stable/use_cases/prompting/

## Why It Matters
Relevant for future RAG milestone: prompts that combine retrieved context, query, and answer constraints.

## English Notes
- RAG prompts should separate retrieved context from the user query and answer instructions.
- Prompt abstractions make it easier to inspect, customize, and chain retrieval prompts.
- Templates can include loops or rich inputs when multiple context chunks are involved.

## Reusable Template
```text
You answer using the retrieved context below.

<context>
{% for chunk in context_chunks %}
[{{ loop.index }}] {{ chunk }}
{% endfor %}
</context>

Question: {{ question }}

Rules:
- If the context is insufficient, say what is missing.
- Cite chunk numbers when making claims.
- End with a short next-step suggestion.
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompting | Developer Documentation Skip to content Developer Documentation LlamaParse LiteParse LlamaAgents LlamaIndex Framework LlamaIndex Framework LlamaParse LlamaParse LiteParse LiteParse LlamaAgents LlamaAgents LlamaIndex Framework LlamaIndex Framework Search Ctrl K Auto Light Dark LlamaParse LiteParse LlamaAgents LlamaIndex Framework Welcome to LlamaIndex 🦙 ! Getting Started High-Level Concepts Installation and Setup How to read these docs Starter Tutorial (Using OpenAI) Starter Tutorial (Using Local LLMs) Discover LlamaIndex Video Series Frequently Asked Questions (FAQ) Starter Tools Starter Tools RAG CLI Async Programming in Python Learn Building an LLM application Using LLMs Building agents Building an agent Using existing tools Maintaining state Streaming output and events Human in the loop Multi-agent patterns in LlamaIndex Using Structured Output Building a RAG pipeline Introduction to RAG Indexing Indexing Loading Loading Data (Ingestion) Loading from LlamaCloud LlamaHub Querying Querying Storing Storing Structured Data Extraction Introduction to Structured Data Extraction Using Structured LLMs Structured Prediction Low-level structured data extraction Structured ...
