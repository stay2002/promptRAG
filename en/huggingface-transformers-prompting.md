---
title: "Hugging Face Transformers: Prompt Engineering"
vendor: "Hugging Face"
source_url: "https://huggingface.co/docs/transformers/tasks/prompting"
source_language: "en"
template_type: "Chat template and few-shot conversation structure"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---
# Hugging Face Transformers: Prompt Engineering

Source: https://huggingface.co/docs/transformers/tasks/prompting

## Why It Matters
Adds model/runtime perspective: chat templates, few-shot messages, and formatting for transformer pipelines.

## English Notes
- Chat models often expect conversation-formatted inputs rather than a single plain string.
- Few-shot examples can be represented as prior user/assistant turns.
- Runtime chat templates reduce formatting mismatch between prompt text and model expectations.

## Reusable Template
```text
messages = [
  {"role": "system", "content": "You are a concise prompt quality reviewer."},
  {"role": "user", "content": "Prompt: {{example_prompt}}"},
  {"role": "assistant", "content": "Score: {{example_score}}
Issue: {{example_issue}}"},
  {"role": "user", "content": "Prompt: {{candidate_prompt}}"}
]

Expected assistant response:
Score: <1-10>
Issue: <main weakness>
Fix: <one concrete improvement>
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompt engineering · Hugging Face Hugging Face Models Datasets Spaces Buckets new Docs Enterprise Pricing Log In Sign Up Transformers documentation Prompt engineering Transformers 🏡 View all docs AWS Trainium & Inferentia Accelerate Argilla AutoTrain Bitsandbytes CLI Chat UI Dataset viewer Datasets Deploying on AWS Diffusers Distilabel Evaluate Google Cloud Google TPUs Gradio Hub Hub Python Library Huggingface.js Inference Endpoints (dedicated) Inference Providers Kernels LeRobot Leaderboards Lighteval Microsoft Azure Optimum PEFT Reachy Mini Safetensors Sentence Transformers TRL Tasks Text Embeddings Inference Text Generation Inference Tokenizers Trackio Transformers Transformers.js Xet smolagents timm Search documentation main v5.8.0 v5.7.0 v5.6.2 v5.5.4 v5.4.0 v5.3.0 v5.2.0 v5.1.0 v5.0.0 v4.57.6 v4.56.2 v4.55.4 v4.53.3 v4.52.3 v4.51.3 v4.50.0 v4.49.0 v4.48.2 v4.47.1 v4.46.3 v4.45.2 v4.44.2 v4.43.4 v4.42.4 v4.41.2 v4.40.2 v4.39.3 v4.38.2 v4.37.2 v4.36.1 v4.35.2 v4.34.1 v4.33.3 v4.32.1 v4.31.0 v4.30.0 v4.29.1 v4.28.1 v4.27.2 v4.26.1 v4.25.1 v4.24.0 v4.23.1 v4.22.2 v4.21.3 v4.20.1 v4.19.4 v4.18.0 v4.17.0 v4.16.2 v4.15.0 v4.14.1 v4.13.0 v4.12.5 v4.11.3 v4.10.1 v4.9.2 v4.8.2 ...
