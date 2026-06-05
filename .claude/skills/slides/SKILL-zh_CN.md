---
name: ckm:slides
description: 创建战略性 HTML 演示文稿，包含 Chart.js 数据可视化、设计令牌、响应式布局、文案撰写公式和上下文相关的幻灯片策略。
argument-hint: "[主题] [幻灯片数量]"
metadata:
  author: claudekit
  version: "1.0.0"
---

# 幻灯片

战略性 HTML 演示文稿设计，支持数据可视化。

<args>$ARGUMENTS</args>

## 何时使用

- 营销演示文稿和推介文档
- 数据驱动型幻灯片（使用 Chart.js）
- 带布局模式的战略性幻灯片设计
- 文案优化后的演示文稿内容

## 子命令

| 子命令 | 描述 | 参考 |
|------------|-------------|-----------|
| `create` | 创建战略性演示文稿幻灯片 | `references/create.md` |

## 参考资料（知识库）

| 主题 | 文件 |
|-------|------|
| 布局模式 | `references/layout-patterns.md` |
| HTML 模板 | `references/html-template.md` |
| 文案撰写公式 | `references/copywriting-formulas.md` |
| 幻灯片策略 | `references/slide-strategies.md` |

## 路由

1. 从 `$ARGUMENTS` 中解析子命令（第一个单词）
2. 加载对应的 `references/{subcommand}.md`
3. 使用剩余参数执行
