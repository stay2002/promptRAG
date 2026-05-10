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

# Anthropic: Prompt Templates and Variables（中文卡片）

来源：https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables

## 为什么收录
适合在生产型顾问产品中区分提示词骨架和运行时变量。

## 中文要点
- 把重复使用的提示词骨架模板化，把每次变化的信息放进变量。
- 固定指令和变量分离后，更容易测试、维护和版本管理。
- 模板天然适合评测，因为可以系统化替换输入数据。

## 可复用中文模板
```text
你正在帮助 {{user_type}} 完成 {{task_name}}。

固定指令：
- 遵循产品目标：{{product_goal}}。
- 遵守这些限制：{{constraints}}。
- 在给最终建议前，先追问缺失的关键资料。

变量上下文：
<project_idea>{{project_idea}}</project_idea>
<answers>{{wizard_answers}}</answers>
<provider>{{provider_name}}</provider>

返回：
1. 缺口
2. 推荐提示词
3. 备选提示词版本
4. 评分和理由
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
