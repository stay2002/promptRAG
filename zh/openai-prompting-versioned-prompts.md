---
title: "OpenAI Cookbook: GPT-4.1 Prompting Guide"
vendor: "OpenAI"
source_url: "https://github.com/openai/openai-cookbook/blob/main/examples/gpt4-1_prompting_guide.ipynb"
source_language: "en"
template_type: "Versioned prompt object and variables"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# OpenAI Cookbook: GPT-4.1 Prompting Guide（中文卡片）

来源：https://github.com/openai/openai-cookbook/blob/main/examples/gpt4-1_prompting_guide.ipynb

## 为什么收录
收录 OpenAI Cookbook 的提示策略，用于沉淀可版本化、可评测、可回滚的提示词资产。

## 中文要点
- 把提示词当成可复用、可版本化的项目资产，而不是散落在代码里的字符串。
- 把稳定指令和动态变量拆开，便于评测、回滚和团队协作。
- 系统消息负责长期行为边界，用户消息承载本次任务事实、样例和输入。

## 可复用中文模板
```text
# 稳定角色
你是{助手角色}。你的任务是为{目标用户}完成{待完成工作}。

# 变量输入
- 项目：{{project_name}}
- 受众：{{audience}}
- 限制条件：{{constraints}}
- 来源材料：{{source_material}}

# 任务
产出{{output_type}}，帮助用户把粗略想法推进为可执行方案。

# 输出契约
使用 Markdown 返回：摘要、假设、待确认问题、草案提示词、质量检查清单。

# 评测备注
发布此提示词版本前，使用 {{eval_dataset_name}} 做回归评测。
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
