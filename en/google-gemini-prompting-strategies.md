---
title: "Google Gemini: Prompting Strategies"
vendor: "Google"
source_url: "https://ai.google.dev/gemini-api/docs/prompting-strategies"
source_language: "en"
template_type: "Task/context/example/constraint structure"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Google Gemini: Prompting Strategies

Source: https://ai.google.dev/gemini-api/docs/prompting-strategies

## Why It Matters
Broad model-agnostic prompting strategies with examples for constraints, personas, steps, and multimodal input.

## English Notes
- Strong prompts usually include task, context, constraints, examples, and expected output shape.
- Break complex work into steps and provide examples when desired behavior is subtle.
- Tune prompts iteratively and verify outputs instead of relying on a single perfect wording.

## Reusable Template
```text
# Task
{{task}}

# Context
{{context}}

# Constraints
- Audience: {{audience}}
- Length: {{length}}
- Must include: {{must_include}}
- Must avoid: {{must_avoid}}

# Examples
Input: {{example_input}}
Output: {{example_output}}

# Final Output
Produce {{deliverable}} in {{format}}.
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompt design strategies | Gemini API | Google AI for Developers Skip to main content / English Deutsch Español – América Latina Français Indonesia Italiano Polski Português – Brasil Shqip Tiếng Việt Türkçe Русский עברית العربيّة فارسی हिंदी বাংলা ภาษาไทย 中文 – 简体 中文 – 繁體 日本語 한국어 Get API key Cookbook Community Sign in Docs API reference Gemini API Docs API reference Get API key Cookbook Community Get started Overview Quickstart API keys Libraries Pricing Interactions API Coding agent setup Models All models Gemini 3 Nano Banana Veo Lyria 3 Lyria RealTime Imagen Text-to-speech Embeddings Robotics Core capabilities Text Image Image generation 🍌 Image understanding Video Video generation Video understanding Documents Speech and audio Speech generation Audio understanding Thinking Thinking Thought signatures Structured outputs Function calling Long context Agents Overview Deep Research Agent Tools Overview Google Search Google Maps Code execution URL context Computer Use File Search Combine Tools and Function calling Live API Overview Get started Get started using the GenAI SDK Get started using raw WebSockets Capabilities Tool use Session management Ephemeral tokens Best ...
