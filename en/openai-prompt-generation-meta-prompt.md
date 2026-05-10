---
title: "OpenAI Cookbook: Prompt Optimization Example"
vendor: "OpenAI"
source_url: "https://github.com/openai/openai-cookbook/blob/main/examples/Optimize_Prompts.ipynb"
source_language: "en"
template_type: "Meta-prompt for generating or improving prompts"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# OpenAI Prompt Generation: Meta-prompt Pattern

Source: https://platform.openai.com/docs/guides/prompt-generation/prompt-generation

## Why It Matters
Provides a practical pattern for turning a task description into a complete system prompt and output contract.

## English Notes
- A meta-prompt can generate or improve prompts from a task description.
- Good generated prompts clarify task, constraints, examples, output format, and edge cases.
- For structured tasks, prefer explicit schemas or JSON contracts that can be validated.

## Reusable Template
```text
Given a task description or existing prompt, produce a stronger system prompt.

# Analyze
Identify the goal, required inputs, constraints, risks, audience, and desired output.

# Improve
Preserve requirements. Add context, variables, examples, and validation rules only when useful.

# Output Format
Return only the improved prompt. Include Role, Inputs, Steps, Output Format, Examples, Notes when relevant.

Task or current prompt:
{{task_or_prompt}}
```

## Local Source Excerpt
This is a short automatically extracted excerpt for offline recall, not a full reproduction of the page.

File not found · GitHub Skip to content Navigation Menu Toggle navigation Sign in Appearance settings Platform AI CODE CREATION GitHub Copilot Write better code with AI GitHub Spark Build and deploy intelligent apps GitHub Models Manage and compare prompts MCP Registry New Integrate external tools DEVELOPER WORKFLOWS Actions Automate any workflow Codespaces Instant dev environments Issues Plan and track work Code Review Manage code changes APPLICATION SECURITY GitHub Advanced Security Find and fix vulnerabilities Code security Secure your code as you build Secret protection Stop leaks before they start EXPLORE Why GitHub Documentation Blog Changelog Marketplace View all features Solutions BY COMPANY SIZE Enterprises Small and medium teams Startups Nonprofits BY USE CASE App Modernization DevSecOps DevOps CI/CD View all use cases BY INDUSTRY Healthcare Financial services Manufacturing Government View all industries View all solutions Resources EXPLORE BY TOPIC AI Software Development DevOps Security View all topics EXPLORE BY TYPE Customer stories Events & webinars Ebooks & reports Business insights GitHub Skills SUPPORT & SERVICES Documentation Customer support Community forum ...
