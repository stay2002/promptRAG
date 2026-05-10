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

# Anthropic: Be Clear and Direct（中文卡片）

来源：https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-and-direct

## 为什么收录
适合学习简洁明确的任务表达，以及降低歧义的分区标记。

## 中文要点
- 任务要直接说明，不要让模型猜你的真实意图。
- 用标题或 XML 风格标签区分指令、上下文和样例。
- 明确告诉模型信息不足时应如何处理。

## 可复用中文模板
```text
任务：{{task}}

指令：
- 除非明确标记为假设，否则只能使用 <context> 中的信息。
- 如果缺少关键信息，最多提出 {{question_limit}} 个澄清问题。
- 最终回答面向 {{audience}}，语气为 {{tone}}。

<context>
{{context}}
</context>

<output_requirements>
{{output_requirements}}
</output_requirements>
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
