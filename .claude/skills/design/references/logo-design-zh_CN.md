# Logo Design 设计参考

基于AI的Logo设计，提供55+种风格、30种配色方案、25个行业指南。使用Gemini Nano Banana模型。

## 脚本

| 脚本 | 用途 |
|--------|---------|
| `scripts/logo/search.py` | 搜索风格、颜色、行业；生成设计简报 |
| `scripts/logo/generate.py` | 使用Gemini Nano Banana生成Logo |
| `scripts/logo/core.py` | 用于Logo数据的BM25搜索引擎 |

## 命令

### 设计简报（从这里开始）

```bash
python3 ~/.claude/skills/design/scripts/logo/search.py "tech startup modern" --design-brief -p "BrandName"
```

### 搜索领域

```bash
# Styles
python3 ~/.claude/skills/design/scripts/logo/search.py "minimalist clean" --domain style

# Color palettes
python3 ~/.claude/skills/design/scripts/logo/search.py "tech professional" --domain color

# Industry guidelines
python3 ~/.claude/skills/design/scripts/logo/search.py "healthcare medical" --domain industry
```

### 生成Logo

**始终**使用白色背景作为输出Logo的背景。

```bash
python3 ~/.claude/skills/design/scripts/logo/generate.py --brand "TechFlow" --style minimalist --industry tech
python3 ~/.claude/skills/design/scripts/logo/generate.py --prompt "coffee shop vintage badge" --style vintage
```

选项：`--style`、`--industry`、`--prompt`

## 可用风格

| 类别 | 风格 |
|----------|--------|
| 通用 | Minimalist, Wordmark, Lettermark, Pictorial Mark, Abstract Mark, Mascot, Emblem, Combination Mark |
| 美学 | Vintage/Retro, Art Deco, Luxury, Playful, Corporate, Organic, Neon, Grunge, Watercolor |
| 现代 | Gradient, Flat Design, 3D/Isometric, Geometric, Line Art, Duotone, Motion-Ready |
| 创意 | Negative Space, Monoline, Split/Fragmented, Responsive/Adaptive |

## 色彩心理学

| 颜色 | 心理学含义 | 最佳适用 |
|-------|------------|----------|
| Blue | 信任、稳定 | 金融、科技、医疗 |
| Green | 成长、自然 | 环保、健康、有机 |
| Red | 能量、激情 | 食品、体育、娱乐 |
| Gold | 奢华、高端 | 时尚、珠宝、酒店 |
| Purple | 创意、创新 | 美容、创意、科技 |

## 行业默认配置

| 行业 | 风格 | 颜色 | 字体 |
|----------|-------|--------|------------|
| 科技 | Minimalist, Abstract | 蓝色系、紫色系、渐变 | Geometric sans |
| 医疗 | Professional, Line Art | 蓝色系、绿色系、青色系 | Clean sans |
| 金融 | Corporate, Emblem | 海军蓝、金色 | Serif或Clean sans |
| 食品 | Vintage Badge, Mascot | 暖红色系、橙色系 | Friendly、Script |
| 时尚 | Wordmark, Luxury | 黑色、金色、白色 | Elegant serif |

## 工作流程

1. 生成设计简报 → `scripts/logo/search.py --design-brief`
2. 生成Logo变体 → `scripts/logo/generate.py --brand --style --industry`
3. 询问用户是否需要HTML预览 → `AskUserQuestion` 工具
4. 如果需要，调用 `/ui-ux-pro-max` 生成HTML画廊

## 详细参考

- `references/logo-style-guide.md` - 详细的风格描述
- `references/logo-color-psychology.md` - 色彩含义与组合
- `references/logo-prompt-engineering.md` - AI生成提示词

## 设置

```bash
export GEMINI_API_KEY="your-key"
pip install google-genai
```
