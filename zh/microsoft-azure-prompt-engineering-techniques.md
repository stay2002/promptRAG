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

# Microsoft Azure OpenAI: Prompt Engineering Techniques（中文卡片）

来源：https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/prompt-engineering

## 为什么收录
适合沉淀分类、抽取、少样本、输出引导和语法分隔符模板。

## 中文要点
- 少样本样例可以让模型理解目标标签、分类边界和输出风格。
- 输出提示语可以把模型引导到列表、查询词、短句等指定格式。
- 清晰语法、分隔符和末尾重复关键指令有助于可解析性。

## 可复用中文模板
```text
系统：你负责把用户的项目想法分类为实用的提示词类型。只返回一个标签和简短理由。

样例：
想法：{{example_idea_1}}
标签：{{example_label_1}}
理由：{{example_reason_1}}
---
想法：{{example_idea_2}}
标签：{{example_label_2}}
理由：{{example_reason_2}}
---
想法：{{user_idea}}
标签：
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
