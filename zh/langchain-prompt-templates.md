---
title: "LangSmith: Prompt Template Format"
vendor: "LangChain"
source_url: "https://docs.langchain.com/langsmith/prompt-template-format"
source_language: "en"
template_type: "PromptTemplate and ChatPromptTemplate concepts"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# LangSmith: Prompt Template Format（中文卡片）

来源：https://docs.langchain.com/langsmith/prompt-template-format

## 为什么收录
从工程角度说明如何把提示词字符串变成可复用、可参数化组件。

## 中文要点
- PromptTemplate 把变量字典渲染成完整模型输入。
- ChatPromptTemplate 可以拆分 system、human、assistant 等消息角色。
- 模板化能让提示词逻辑更易测试，并可复用到链或 agent。

## 可复用中文模板
```text
System：你是 {product_name} 的提示词顾问。必须严格遵循输出 schema。
Human：项目想法：{project_idea}
Human：已知答案：{wizard_answers}
Human：供应商限制：{provider_constraints}
Assistant：返回 JSON，字段包括：gap_questions、prompt_versions、final_prompt、scores。
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
