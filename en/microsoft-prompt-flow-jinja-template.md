---
title: "Microsoft Prompt Flow: Jinja Prompt Tool"
vendor: "Microsoft"
source_url: "https://learn.microsoft.com/en-us/azure/ai-studio/how-to/prompt-flow-tools/prompt-tool"
source_language: "en"
template_type: "Jinja conditional prompt template"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Microsoft Prompt Flow: Jinja Prompt Tool

Source: https://learn.microsoft.com/en-us/azure/ai-studio/how-to/prompt-flow-tools/prompt-tool

## Why It Matters
Concrete template syntax for conditional text, variables, and prompt tooling workflows.

## English Notes
- Jinja-style templates support variables and conditionals inside prompt text.
- Conditional prompt blocks help personalize output without duplicating entire prompts.
- Explicit input variables make prompts easier to wire into flows and test cases.

## Reusable Template
```text
Welcome to {{ product_name }}.
{% if user_name %}
Hello, {{ user_name }}.
{% else %}
Hello.
{% endif %}

You are preparing a prompt for this scenario:
{{ scenario }}

{% if constraints %}
Constraints:
{% for item in constraints %}
- {{ item }}
{% endfor %}
{% endif %}

Return a prompt draft and a checklist for validating it.
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

Prompt tool for flows in Microsoft Foundry portal (classic) - Microsoft Foundry (classic) portal | Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft Edge to take advantage of the latest features, security updates, and technical support. Download Microsoft Edge More info about Internet Explorer and Microsoft Edge Table of contents Exit editor mode Ask Learn Ask Learn Reading mode Table of contents Read in English Add Add to plan Edit Copy Markdown Print Note Access to this page requires authorization. You can try signing in or changing directories . Access to this page requires authorization. You can try changing directories . Prompt tool for flows in Microsoft Foundry portal (classic) Feedback Summarize this article for me In this article Applies only to: Foundry (classic) portal . This article isn't available for the new Foundry portal. Learn more about the new portal . Note Links in this article might open content in the new Microsoft Foundry documentation instead of the Foundry (classic) documentation you're viewing now. Warning Prompt Flow feature development ended on April 20, 2026. The feature ...
