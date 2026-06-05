---
name: ckm:design-system
description: Token 架构、组件规范、幻灯片生成。三层 tokens（基础层→语义层→组件层），CSS 变量，间距/排版比例，组件规范，策略性幻灯片创建。用于 design tokens、系统化设计、品牌合规演示文稿。
argument-hint: "[component or token]"
license: MIT
metadata:
  author: claudekit
  version: "1.0.0"
---

# Design System

Token 架构、组件规范、系统化设计、幻灯片生成。

## 使用时机

- Design token 创建
- 组件状态定义
- CSS 变量系统
- 间距/排版比例
- 设计到代码交接
- Tailwind 主题配置
- **幻灯片/演示文稿生成**

## Token 架构

加载：`references/token-architecture.md`

### 三层结构

```
基础层（原始值）
       ↓
语义层（用途别名）
       ↓
组件层（组件特定）
```

**示例：**
```css
/* Primitive */
--color-blue-600: #2563EB;

/* Semantic */
--color-primary: var(--color-blue-600);

/* Component */
--button-bg: var(--color-primary);
```

## 快速开始

**生成 tokens：**
```bash
node scripts/generate-tokens.cjs --config tokens.json -o tokens.css
```

**验证使用：**
```bash
node scripts/validate-tokens.cjs --dir src/
```

## 参考文档

| 主题 | 文件 |
|------|------|
| Token 架构 | `references/token-architecture.md` |
| 基础层 Tokens | `references/primitive-tokens.md` |
| 语义层 Tokens | `references/semantic-tokens.md` |
| 组件层 Tokens | `references/component-tokens.md` |
| 组件规范 | `references/component-specs.md` |
| 状态与变体 | `references/states-and-variants.md` |
| Tailwind 集成 | `references/tailwind-integration.md` |

## 组件规范模式

| 属性 | 默认 | Hover | Active | Disabled |
|------|------|-------|--------|----------|
| 背景色 | primary | primary-dark | primary-darker | muted |
| 文本色 | white | white | white | muted-fg |
| 边框 | none | none | none | muted-border |
| 阴影 | sm | md | none | none |

## 脚本

| 脚本 | 用途 |
|------|------|
| `generate-tokens.cjs` | 从 JSON token 配置生成 CSS |
| `validate-tokens.cjs` | 检查代码中的硬编码值 |
| `search-slides.py` | BM25 搜索 + 上下文推荐 |
| `slide-token-validator.py` | 验证幻灯片 HTML 是否符合 token 规范 |
| `fetch-background.py` | 从 Pexels/Unsplash 获取图片 |

## 模板

| 模板 | 用途 |
|------|------|
| `design-tokens-starter.json` | 包含三层结构的 Starter JSON |

## 集成

**与 brand 结合：** 从品牌颜色/排版中提取基础层
**与 ui-styling 结合：** 组件 tokens → Tailwind 配置

**Skill 依赖：** brand, ui-styling
**主要 Agents：** ui-ux-designer, frontend-developer

## 幻灯片系统

使用 design tokens + Chart.js + 上下文决策系统的品牌合规演示文稿。

### 数据源

| 文件 | 用途 |
|------|------|
| `docs/brand-guidelines.md` | 品牌标识、语气、颜色 |
| `assets/design-tokens.json` | Token 定义（基础层→语义层→组件层） |
| `assets/design-tokens.css` | CSS 变量（在幻灯片中导入） |
| `assets/css/slide-animations.css` | CSS 动画库 |

### 幻灯片搜索（BM25）

```bash
# 基础搜索（自动检测领域）
python scripts/search-slides.py "investor pitch"

# 领域特定搜索
python scripts/search-slides.py "problem agitation" -d copy
python scripts/search-slides.py "revenue growth" -d chart

# 上下文搜索（高级系统）
python scripts/search-slides.py "problem slide" --context --position 2 --total 9
python scripts/search-slides.py "cta" --context --position 9 --prev-emotion frustration
```

### 决策系统 CSV 文件

| 文件 | 用途 |
|------|------|
| `data/slide-strategies.csv` | 15 种 Deck 结构 + 情感弧 + sparkline 节拍 |
| `data/slide-layouts.csv` | 25 种布局 + 组件变体 + 动画 |
| `data/slide-layout-logic.csv` | 目标 → 布局 + break_pattern 标志 |
| `data/slide-typography.csv` | 内容类型 → 排版比例 |
| `data/slide-color-logic.csv` | 情感 → 颜色处理 |
| `data/slide-backgrounds.csv` | 幻灯片类型 → 图片类别（Pexels/Unsplash） |
| `data/slide-copy.csv` | 25 种文案公式（PAS, AIDA, FAB） |
| `data/slide-charts.csv` | 25 种图表类型及 Chart.js 配置 |

### 上下文决策流程

```
1. 解析目标/上下文
        ↓
2. 搜索 slide-strategies.csv → 获取策略 + 情感节拍
        ↓
3. 每张幻灯片：
   a. 查询 slide-layout-logic.csv → 布局 + break_pattern
   b. 查询 slide-typography.csv → 排版比例
   c. 查询 slide-color-logic.csv → 颜色处理
   d. 查询 slide-backgrounds.csv → 图片（如需）
   e. 应用 slide-animations.css 中的动画类
        ↓
4. 使用 design tokens 生成 HTML
        ↓
5. 使用 slide-token-validator.py 验证
```

### 模式打断（Duarte Sparkline）

高级 Deck 在情感之间交替以保持参与度：
```
"What Is"（挫败感）↔ "What Could Be"（希望）
```

系统在 1/3 和 2/3 位置计算模式打断。

### 幻灯片要求

**所有幻灯片必须：**
1. 导入 `assets/design-tokens.css` - 单一数据源
2. 使用 CSS 变量：`var(--color-primary)`、`var(--slide-bg)` 等
3. 使用 Chart.js 制作图表（非纯 CSS 柱状图）
4. 包含导航功能（键盘方向键、点击、进度条）
5. 内容居中
6. 聚焦于说服/转化

### Chart.js 集成

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

<canvas id="revenueChart"></canvas>
<script>
new Chart(document.getElementById('revenueChart'), {
    type: 'line',
    data: {
        labels: ['Sep', 'Oct', 'Nov', 'Dec'],
        datasets: [{
            data: [5, 12, 28, 45],
            borderColor: '#FF6B6B',  // Use brand coral
            backgroundColor: 'rgba(255, 107, 107, 0.1)',
            fill: true,
            tension: 0.4
        }]
    }
});
</script>
```

### Token 合规性

```css
/* 正确 - 使用 token */
background: var(--slide-bg);
color: var(--color-primary);
font-family: var(--typography-font-heading);

/* 错误 - 硬编码 */
background: #0D0D0D;
color: #FF6B6B;
font-family: 'Space Grotesk';
```

### 参考实现

包含所有功能的可工作示例：
```
assets/designs/slides/claudekit-pitch-251223.html
```

### 命令

```bash
/slides:create "10-slide investor pitch for ClaudeKit Marketing"
```

## 最佳实践

1. 切勿在组件中使用原始十六进制颜色 - 始终引用 tokens
2. 语义层支持主题切换（亮色/暗色）
3. 组件层支持每个组件的自定义
4. 使用 HSL 格式以便控制不透明度
5. 记录每个 token 的用途
6. **幻灯片必须导入 design-tokens.css 并仅使用 var()**
