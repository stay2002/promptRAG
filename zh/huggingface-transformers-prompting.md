---
title: "Hugging Face Transformers: Prompt Engineering"
vendor: "Hugging Face"
source_url: "https://huggingface.co/docs/transformers/tasks/prompting"
source_language: "en"
template_type: "Chat template and few-shot conversation structure"
fetched_at: "2026-05-10T14:54:27+00:00"
http_status: 200
fetch_error: null
---

# Hugging Face Transformers: Prompt Engineering（中文卡片）

来源：https://huggingface.co/docs/transformers/tasks/prompting

## 为什么收录
补充模型运行时视角：聊天模板、少样本消息和 transformer pipeline 格式化。

## 中文要点
- 聊天模型通常期待对话格式输入，而不只是单个纯文本字符串。
- 少样本样例可以表示为之前的 user/assistant 轮次。
- 运行时 chat template 能减少提示词文本与模型格式之间的不匹配。

## 可复用中文模板
```text
messages = [
  {"role": "system", "content": "你是一个简洁的提示词质量评审员。"},
  {"role": "user", "content": "提示词：{{example_prompt}}"},
  {"role": "assistant", "content": "评分：{{example_score}}\n问题：{{example_issue}}"},
  {"role": "user", "content": "提示词：{{candidate_prompt}}"}
]

期望助手响应：
评分：<1-10>
问题：<主要弱点>
修复：<一个具体改进>
```

## 适合 Superprompt 的用法
- 可以作为“提示词生成器”的模板候选。
- 可以拆成固定指令、变量字段、输出契约、评测备注四块入库。
- 后续做 RAG 时，优先召回模板卡，不直接把原网页长文塞进上下文。
