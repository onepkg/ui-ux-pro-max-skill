# CIP 设计参考

企业识别方案设计，包含 50+ 交付物、20 种风格、20 个行业。使用 Gemini Nano Banana（Flash/Pro）生成模拟效果图。

## 脚本

| 脚本 | 用途 |
|--------|---------|
| `scripts/cip/search.py` | 搜索交付物、风格、行业；生成 CIP 概要 |
| `scripts/cip/generate.py` | 使用 Gemini（Flash/Pro）生成 CIP 模拟效果图 |
| `scripts/cip/render-html.py` | 从 CIP 模拟效果图渲染 HTML 演示文稿 |
| `scripts/cip/core.py` | CIP 数据的 BM25 搜索引擎 |

## 命令

### CIP 概要（从这里开始）

```bash
python3 ~/.claude/skills/design/scripts/cip/search.py "tech startup" --cip-brief -b "BrandName"
```

### 搜索领域

```bash
# 交付物
python3 ~/.claude/skills/design/scripts/cip/search.py "business card letterhead" --domain deliverable

# 设计风格
python3 ~/.claude/skills/design/scripts/cip/search.py "luxury premium elegant" --domain style

# 行业指南
python3 ~/.claude/skills/design/scripts/cip/search.py "hospitality hotel" --domain industry

# 模拟效果图场景
python3 ~/.claude/skills/design/scripts/cip/search.py "office reception" --domain mockup
```

### 生成模拟效果图

```bash
# 使用标志（推荐 - 使用图像编辑）
python3 ~/.claude/skills/design/scripts/cip/generate.py --brand "TopGroup" --logo /path/to/logo.png --deliverable "business card" --industry "consulting"

# 完整 CIP 套件（含标志）
python3 ~/.claude/skills/design/scripts/cip/generate.py --brand "TopGroup" --logo /path/to/logo.png --industry "consulting" --set

# 专业版模型，用于 4K 文本渲染
python3 ~/.claude/skills/design/scripts/cip/generate.py --brand "TopGroup" --logo logo.png --deliverable "business card" --model pro

# 自定义交付物（含宽高比）
python3 ~/.claude/skills/design/scripts/cip/generate.py --brand "GreenLeaf" --logo logo.png --industry "organic food" --deliverables "letterhead,packaging,vehicle" --ratio 16:9

# 无标志（AI 生成解释性内容）
python3 ~/.claude/skills/design/scripts/cip/generate.py --brand "TechFlow" --deliverable "business card" --no-logo-prompt
```

### 渲染 HTML 演示文稿

```bash
python3 ~/.claude/skills/design/scripts/cip/render-html.py --brand "TopGroup" --industry "consulting" --images /path/to/cip-output
python3 ~/.claude/skills/design/scripts/cip/render-html.py --brand "TopGroup" --industry "consulting" --images ./topgroup-cip --output presentation.html
```

## 模型

- `flash`（默认）：`gemini-2.5-flash-image` - 快速、经济高效
- `pro`：`gemini-3-pro-image-preview` - 高质量、4K 文本渲染

## 交付物类别

| 类别 | 项目 |
|----------|-------|
| 核心标识 | 标志、标志变体 |
| 文具用品 | 名片、信笺、信封、文件夹、笔记本、笔 |
| 安防/门禁 | 胸牌、挂绳、门禁卡 |
| 办公环境 | 接待标识、导视系统、会议室标牌、墙面图形 |
| 服装 | Polo 衫、T 恤、帽子、夹克、围裙 |
| 促销用品 | 手提袋、礼盒、U 盘、水瓶、马克杯、雨伞 |
| 车辆 | 轿车、面包车、卡车 |
| 数字 | 社交媒体、电子邮件签名、PowerPoint、文档模板 |
| 产品 | 包装盒、标签、吊牌、零售展示 |
| 活动 | 展会展台、易拉宝、桌布、背景板 |

## 设计风格

| 风格 | 颜色 | 适用场景 |
|-------|--------|----------|
| 企业简约 | 深蓝、白色、蓝色 | 金融、法律、咨询 |
| 现代科技 | 紫色、青色、绿色 | 科技、初创、SaaS |
| 奢华高端 | 黑色、金色、白色 | 时尚、珠宝、酒店 |
| 温暖有机 | 棕色、绿色、米色 | 食品、有机、手工艺 |
| 大胆动感 | 红色、橙色、黑色 | 体育、娱乐 |

## HTML 演示文稿功能

- 英雄区域，包含品牌名称、行业、风格、氛围
- 交付物卡片（含模拟效果图）
- 描述：概念、用途、规格
- 响应式桌面/移动端、深色主题
- 图像以 base64 嵌入（单文件便携）

## 工作流程

1. 生成 CIP 概要 → `scripts/cip/search.py --cip-brief`
2. 使用标志生成模拟效果图 → `scripts/cip/generate.py --brand --logo --industry --set`
3. 渲染 HTML 演示文稿 → `scripts/cip/render-html.py --brand --industry --images`

**提示：** 如果尚无标志，请先使用标志设计（内置）生成一个。

## 详细参考资料

- `references/cip-deliverable-guide.md` - 交付物规格
- `references/cip-style-guide.md` - 设计风格描述
- `references/cip-prompt-engineering.md` - AI 生成提示词

## 设置

```bash
export GEMINI_API_KEY="your-key"
pip install google-genai pillow
```
