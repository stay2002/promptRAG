---
title: "Google Gemini: Prompting Strategies"
vendor: "Google"
source_url: "https://ai.google.dev/gemini-api/docs/prompting-strategies"
source_language: "en"
template_type: "Task/context/example/constraint structure"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Google Gemini: Prompting Strategies（中文卡片）

来源：https://ai.google.dev/gemini-api/docs/prompting-strategies

## 为什么收录
提供较通用的提示策略，覆盖约束、角色、步骤和多模态输入。

## 中文要点
- 强提示词通常包含任务、上下文、约束、样例和期望输出形态。
- 复杂任务应拆成步骤；目标行为微妙时应提供样例。
- 提示词需要迭代和验证，不应依赖一次性完美措辞。

## 可复用中文模板
```text
# 任务
{{task}}

# 上下文
{{context}}

# 约束
- 受众：{{audience}}
- 长度：{{length}}
- 必须包含：{{must_include}}
- 必须避免：{{must_avoid}}

# 样例
输入：{{example_input}}
输出：{{example_output}}

# 最终输出
以 {{format}} 格式产出 {{deliverable}}。
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
