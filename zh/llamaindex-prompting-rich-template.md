---
title: "LlamaIndex: Prompting and RichPromptTemplate"
vendor: "LlamaIndex"
source_url: "https://docs.llamaindex.ai/en/stable/use_cases/prompting/"
source_language: "en"
template_type: "RAG prompt template with retrieved context"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# LlamaIndex: Prompting and RichPromptTemplate（中文卡片）

来源：https://docs.llamaindex.ai/en/stable/use_cases/prompting/

## 为什么收录
贴合后续 RAG 里程碑：把检索上下文、问题和回答约束组合进提示词。

## 中文要点
- RAG 提示词应把检索上下文、用户问题和回答规则分开。
- 提示词抽象方便检查、定制和串联检索类提示词。
- 当存在多个上下文片段时，模板可包含循环或富输入。

## 可复用中文模板
```text
你只能基于下面的检索上下文回答。

<context>
{% for chunk in context_chunks %}
[{{ loop.index }}] {{ chunk }}
{% endfor %}
</context>

问题：{{ question }}

规则：
- 如果上下文不足，说明缺少什么。
- 断言事实时引用片段编号。
- 最后给出一个简短的下一步建议。
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
