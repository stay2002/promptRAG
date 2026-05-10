# promptRAG

Chinese-first prompt engineering template knowledge base for RAG experiments and prompt-advisor products.

This repository contains concise prompt engineering template cards collected and adapted from public documentation. It is intended as a lightweight public knowledge base for projects like Superprompt, where a rough user idea needs to be transformed into a structured, executable prompt.

## What's Inside

- `zh/` - Chinese adapted template cards, recommended as the primary RAG corpus.
- `en/` - English companion cards for cross-checking original concepts.
- `index.md` - Source index and quick navigation table.
- `metadata/sources.json` - Public source metadata, canonical URLs, and card paths.
- `metadata/source-status.json` - Local source-download status without mirroring full third-party files.

## Source Policy

The public repository intentionally includes only concise derivative notes, templates, and source metadata. Full third-party raw HTML caches and downloaded source-document mirrors are not published here. Follow the canonical URLs in `metadata/` for original documents, and check each source's terms before redistributing full upstream content.

## Suggested Use

Use `zh/` as the main retrieval corpus, then combine source metadata with your app's prompt generator. A practical RAG pipeline can retrieve a relevant card, extract the reusable template pattern, and compose a final prompt with:

- role and task
- project context
- constraints
- input variables
- examples
- output schema
- evaluation checklist

## Sources

The cards summarize public materials from OpenAI, Anthropic, Google Gemini, Microsoft Azure OpenAI and Prompt Flow, LangSmith, LlamaIndex, and Hugging Face Transformers. See `metadata/sources.json` for the full list.
