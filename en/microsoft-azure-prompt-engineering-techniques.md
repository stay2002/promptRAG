---
title: "Microsoft Azure OpenAI: Prompt Engineering Techniques"
vendor: "Microsoft"
source_url: "https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/prompt-engineering"
source_language: "en"
template_type: "Few-shot examples, cues, and clear syntax"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Microsoft Azure OpenAI: Prompt Engineering Techniques

Source: https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/prompt-engineering

## Why It Matters
Useful for reusable classification/extraction templates, few-shot examples, cues, and syntax separators.

## English Notes
- Few-shot examples can condition the model on desired labels or output style.
- Output cues can prime concise formats such as bullet lists or query strings.
- Clear syntax, separators, and repeated final instructions can improve parseability.

## Reusable Template
```text
System: You classify user project ideas into a practical prompt category. Return one label and a short reason.

Examples:
Idea: {{example_idea_1}}
Label: {{example_label_1}}
Reason: {{example_reason_1}}
---
Idea: {{example_idea_2}}
Label: {{example_label_2}}
Reason: {{example_reason_2}}
---
Idea: {{user_idea}}
Label:
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompt engineering techniques - Microsoft Foundry | Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft Edge to take advantage of the latest features, security updates, and technical support. Download Microsoft Edge More info about Internet Explorer and Microsoft Edge Table of contents Exit editor mode Ask Learn Ask Learn Reading mode Table of contents Read in English Add Add to plan Edit Copy Markdown Print Note Access to this page requires authorization. You can try signing in or changing directories . Access to this page requires authorization. You can try changing directories . Prompt engineering techniques Feedback Summarize this article for me In this article These techniques aren't recommended for reasoning models like gpt-5 and o-series models. Prompt construction can be difficult. In practice, the prompt acts to help the model complete the desired task, but it's more of an art than a science, often requiring experience and intuition to craft a successful prompt. The goal of this article is to help get you started with this learning process. This article attempts to capture general concepts and ...
