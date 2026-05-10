---
title: "Anthropic: Be Clear and Direct"
vendor: "Anthropic"
source_url: "https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-and-direct"
source_language: "en"
template_type: "Clear instruction with delimiters/XML sections"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Anthropic: Be Clear and Direct

Source: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-and-direct

## Why It Matters
Good source for concise, explicit task framing and section delimiters that reduce ambiguity.

## English Notes
- State the task plainly and directly; avoid forcing the model to infer intent.
- Use labeled sections or XML-style tags to separate instructions, context, and examples.
- Tell the model exactly what to do when information is insufficient.

## Reusable Template
```text
Task: {{task}}

Instructions:
- Use only the information in <context> unless clearly marked as an assumption.
- If essential information is missing, ask up to {{question_limit}} clarifying questions.
- Keep the final answer in {{tone}} tone for {{audience}}.

<context>
{{context}}
</context>

<output_requirements>
{{output_requirements}}
</output_requirements>
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

App unavailable in region | Claude Meet Claude Products Claude Claude Code Claude Cowork Claude Security Features Claude for Chrome Claude for Slack Claude for Microsoft 365 Skills Models Opus Sonnet Haiku Platform Overview Developer docs Pricing Console login Solutions Use cases AI agents Coding Departments Security Industries Customer support Education Financial services Government Healthcare Life sciences Nonprofits Pricing Overview API Plans Pro Max Team Enterprise Resources Insights Blog Customer stories Anthropic news Learn Anthropic Academy Courses Tutorials Use cases Tools Connectors Plugins Connect Events Community Login Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Meet Claude Products Claude Claude Code Claude Cowork Claude Security Features Claude for Chrome Claude for Slack Claude for Microsoft 365 Skills Models Opus Sonnet Haiku Platform Overview Developer docs Pricing Console login Solutions Use cases AI agents ...
