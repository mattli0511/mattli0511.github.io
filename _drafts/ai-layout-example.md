---
layout: ai
title: "示例：用 AI 生成的一篇文章"
date: 2026-12-01 20:00:00 +0800
author: Matt Li
categories:
- note
tags: [AI, 示例, Material You]
tokens: 12800
ai_model: DeepSeek-V3.2
token_note: 含 3 轮修改
---

> 这是一篇用于演示 `layout: ai`（“AI 生成”布局）的示例文章，不会出现在正式站点里（放在 `_drafts/`）。把 front matter 里的 `layout` 改成 `ai`，正文底部就会自动出现词元消耗统计。

## 这个布局做了什么

“AI 生成”布局继承了普通文章布局的全部能力，并额外提供两个元素：

1. 标题上方的 **AI 生成** 徽章（可用 `ai_model` 显示模型名）；
2. 正文底部的词元统计，例如“本文章及其步骤（如有）共花费 12800 个词元（token）”。

### 最小用法

```yaml
---
layout: ai
title: 我的一篇 AI 文章
tokens: 12800     # 必填：本次生成消耗的词元总数
---
```

### 可选字段

| 字段 | 说明 | 示例 |
|:--|:--|:--|
| `tokens` | 词元总数，也接受 `token` / `ai_tokens` / `token_count` | `12800` |
| `ai_model` | 模型名称，显示为芯片徽章 | `DeepSeek-V3.2` |
| `token_note` | 补充说明，显示在括号里 | `含 3 轮修改` |

## 排版示例

正文里可以使用**粗体**、*斜体*、`行内代码`，以及[链接](/)：

- 无序列表第一项
- 无序列表第二项
  - 嵌套列表

1. 有序列表第一项
2. 有序列表第二项

引用块：

> Material You 的核心是“取色于内容、服务于用户”，
> 排版、圆角与色调都围绕可读性展开。

代码块：

```python
def tokens_per_article(text: str) -> int:
    """粗略估算词元数量"""
    return max(1, len(text) // 4)
```

---

如果词元数缺失，布局会显示“未知”，而不会破坏版式。
