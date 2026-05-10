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

# Microsoft Prompt Flow: Jinja Prompt Tool（中文卡片）

来源：https://learn.microsoft.com/en-us/azure/ai-studio/how-to/prompt-flow-tools/prompt-tool

## 为什么收录
提供条件文本、变量和提示词工具流程的具体模板语法。

## 中文要点
- Jinja 风格模板支持变量和条件分支，可用于动态提示词。
- 条件块能个性化输出，同时避免复制多份完整提示词。
- 显式输入变量让提示词更容易接入流程和测试用例。

## 可复用中文模板
```text
欢迎使用 {{ product_name }}。
{% if user_name %}
你好，{{ user_name }}。
{% else %}
你好。
{% endif %}

你正在为这个场景准备提示词：
{{ scenario }}

{% if constraints %}
限制条件：
{% for item in constraints %}
- {{ item }}
{% endfor %}
{% endif %}

返回一版提示词草案，以及用于验证它的检查清单。
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
