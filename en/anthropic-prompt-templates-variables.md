---
title: "Anthropic: Prompt Templates and Variables"
vendor: "Anthropic"
source_url: "https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables"
source_language: "en"
template_type: "Reusable template with fixed and variable parts"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Anthropic: Prompt Templates and Variables

Source: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables

## Why It Matters
Useful for distinguishing prompt skeletons from runtime variables in a production advisor product.

## English Notes
- Template repeated prompt structure and inject changing values through variables.
- Keeping fixed instructions separate from variables improves testing and prompt maintenance.
- Prompt templates pair naturally with evaluation because inputs can be swapped systematically.

## Reusable Template
```text
You are helping {{user_type}} complete {{task_name}}.

Fixed instructions:
- Follow the product goal: {{product_goal}}.
- Respect these constraints: {{constraints}}.
- Ask for missing critical information before final recommendations.

Variable context:
<project_idea>{{project_idea}}</project_idea>
<answers>{{wizard_answers}}</answers>
<provider>{{provider_name}}</provider>

Return:
1. Gaps
2. Recommended prompt
3. Alternative prompt variants
4. Score and rationale
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

App unavailable in region | Claude Meet Claude Products Claude Claude Code Claude Cowork Claude Security Features Claude for Chrome Claude for Slack Claude for Microsoft 365 Skills Models Opus Sonnet Haiku Platform Overview Developer docs Pricing Console login Solutions Use cases AI agents Coding Departments Security Industries Customer support Education Financial services Government Healthcare Life sciences Nonprofits Pricing Overview API Plans Pro Max Team Enterprise Resources Insights Blog Customer stories Anthropic news Learn Anthropic Academy Courses Tutorials Use cases Tools Connectors Plugins Connect Events Community Login Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Contact sales Contact sales Contact sales Try Claude Try Claude Try Claude Meet Claude Products Claude Claude Code Claude Cowork Claude Security Features Claude for Chrome Claude for Slack Claude for Microsoft 365 Skills Models Opus Sonnet Haiku Platform Overview Developer docs Pricing Console login Solutions Use cases AI agents ...
