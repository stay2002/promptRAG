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

# OpenAI Cookbook: Prompt Optimization Example（中文卡片）

来源：https://github.com/openai/openai-cookbook/blob/main/examples/Optimize_Prompts.ipynb

## 为什么收录
提供把任务描述或旧提示词改写成更完整系统提示词与输出契约的实用模式。

## 中文要点
- 元提示词可以把任务描述或旧提示词改写成更完整的系统提示词。
- 高质量生成提示词通常包含任务目标、约束、样例、输出格式和边界情况。
- 结构化任务应优先定义可验证的 JSON 或字段契约。

## 可复用中文模板
```text
给定一个任务描述或现有提示词，请产出一个更强的系统提示词。

# 分析
识别任务目标、必需输入、限制条件、风险点、目标受众和期望输出。

# 改进
保留用户已给出的要求。只在有帮助时补充上下文、变量、样例和验证规则。

# 输出格式
只返回改进后的提示词。必要时包含：角色、输入、步骤、输出格式、样例、备注。

任务或当前提示词：
{{task_or_prompt}}
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
