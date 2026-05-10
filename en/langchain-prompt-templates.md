---
title: "LangSmith: Prompt Template Format"
vendor: "LangChain"
source_url: "https://docs.langchain.com/langsmith/prompt-template-format"
source_language: "en"
template_type: "PromptTemplate and ChatPromptTemplate concepts"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# LangChain: Prompt Templates

Source: https://python.langchain.com/docs/concepts/prompt_templates/

## Why It Matters
Engineering-oriented source for turning prompt strings into reusable, parameterized components.

## English Notes
- Prompt templates convert variable dictionaries into complete model inputs.
- Chat prompt templates separate system, human, and assistant messages for structured conversations.
- Templates help keep prompt logic testable and reusable across chains or agents.

## Reusable Template
```text
System: You are a prompt advisor for {product_name}. Follow the output schema exactly.
Human: Project idea: {project_idea}
Human: Known answers: {wizard_answers}
Human: Provider constraints: {provider_constraints}
Assistant: Return JSON with keys: gap_questions, prompt_versions, final_prompt, scores.
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompt template format guide - Docs by LangChain Skip to main content Join us May 13th & May 14th at Interrupt, the Agent Conference by LangChain. Buy tickets > Docs by LangChain home page LangSmith Search... ⌘ K Ask AI GitHub Try LangSmith Try LangSmith Search... Navigation Create and update prompts Prompt template format guide Get started Observability Evaluation Prompt engineering Agent deployment Platform setup Reference Overview Quickstart Concepts Polly AI assistant Model providers Create and update prompts Create a prompt Manage prompts Manage prompts programmatically Prompt template format Configure prompt settings Use tools in a prompt Include multimodal content in a prompt Write your prompt with AI Connect to models Tutorials Optimize a classifier Sync prompts with GitHub Test multi-turn conversations On this page F-string syntax Basic variables Variable names Literal braces Limitations Mustache syntax Basic variables Nested object access Sections Nested loops Array elements by index Conditionals Inverted sections Comments Special variables for evaluators and threads Thread message variables Example with thread context Few-shot examples Few-shot placeholder Conversion ...
