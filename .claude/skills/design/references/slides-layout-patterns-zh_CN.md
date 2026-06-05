# 布局模式

25 种幻灯片布局，包含 CSS 结构和动画类。

## 按使用场景选择布局

| 布局 | 使用场景 | 动画 |
|--------|----------|-----------|
| 标题幻灯片 | 开场/第一印象 | `animate-fade-up` |
| 问题陈述 | 建立痛点认知 | `animate-stagger` |
| 方案概述 | 介绍解决方案 | `animate-scale` |
| 功能网格 | 展示能力（3-6 张卡片） | `animate-stagger` |
| 指标面板 | 显示 KPI（3-4 个指标） | `animate-stagger-scale` |
| 对比表格 | 比较选项 | `animate-fade-up` |
| 时间线流程 | 展示进展 | `animate-stagger` |
| 团队网格 | 介绍团队成员 | `animate-stagger` |
| 引语推荐 | 客户背书 | `animate-fade-up` |
| 两栏布局 | 比较/对照 | `animate-fade-up` |
| 大数字英雄 | 单个强指标 | `animate-count` |
| 产品截图 | 展示产品 UI | `animate-scale` |
| 定价卡片 | 展示价格层级 | `animate-stagger` |
| CTA 收尾 | 促进行动 | `animate-pulse` |

## CSS 结构

### 标题幻灯片
```css
.slide-title {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
}
```

### 两栏布局
```css
.slide-split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 48px;
    align-items: center;
}
@media (max-width: 768px) {
    .slide-split { grid-template-columns: 1fr; gap: 24px; }
}
```

### 功能网格（3 列）
```css
.slide-features {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}
@media (max-width: 768px) {
    .slide-features { grid-template-columns: repeat(2, 1fr); gap: 16px; }
}
@media (max-width: 480px) {
    .slide-features { grid-template-columns: 1fr; }
}
```

### 指标面板（4 列）
```css
.slide-metrics {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
}
@media (max-width: 768px) {
    .slide-metrics { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 480px) {
    .slide-metrics { grid-template-columns: 1fr; }
}
```

## 组件变体

### 卡片样式
| 样式 | CSS 类名 | 用途 |
|-------|-----------|---------|
| 图标左置 | `.card-icon-left` | 带图标的特性 |
| 强调条 | `.card-accent-bar` | 高亮特性 |
| 指标卡片 | `.card-metric` | 数字/统计 |
| 头像卡片 | `.card-avatar` | 团队成员 |
| 定价卡片 | `.card-pricing` | 价格层级 |

### 指标样式
| 样式 | 效果 |
|-------|--------|
| `gradient-number` | 数字渐变文字 |
| `oversized` | 超大尺寸（120px+） |
| `sparkline` | 小型内联图表 |
| `funnel-numbers` | 转化阶段 |

## 视觉处理

| 处理方式 | 使用时机 |
|-----------|-------------|
| `gradient-glow` | 标题幻灯片、CTA |
| `subtle-border` | 问题陈述 |
| `icon-top` | 功能网格 |
| `screenshot-shadow` | 产品截图 |
| `popular-highlight` | 定价（放大 1.05 倍） |
| `bg-overlay` | 背景图片 |
| `contrast-pair` | 前后对比 |
| `logo-grayscale` | 客户 Logo |

## 搜索命令

```bash
# Find layout for specific use
python .claude/skills/design-system/scripts/search-slides.py "metrics dashboard" -d layout

# Contextual recommendation
python .claude/skills/design-system/scripts/search-slides.py "traction slide" \
  --context --position 4 --total 10
```

## 布局决策流程

```
1. 幻灯片的目的是什么？
   └─> 搜索 layout-logic.csv

2. 应该触发什么情绪？
   └─> 搜索 color-logic.csv

3. 内容类型是什么？
   └─> 搜索 typography.csv

4. 是否需要打破模式？
   └─> 检查位置（1/3、2/3）→ 使用 full-bleed
```
