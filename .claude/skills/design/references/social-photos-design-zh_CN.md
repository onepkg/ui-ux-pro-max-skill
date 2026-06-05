# 社交媒体图片设计指南

通过 HTML/CSS 渲染加截图导出设计社交媒体图片。协调使用 `ui-ux-pro-max`、`brand`、`design-system` 和 `chrome-devtools` 技能。

## 平台尺寸

| 平台 | 类型 | 尺寸 (px) | 宽高比 |
|----------|------|-----------|--------|
| Instagram | 帖文 | 1080 x 1080 | 1:1 |
| Instagram | 故事/Reel | 1080 x 1920 | 9:16 |
| Instagram | 轮播 | 1080 x 1350 | 4:5 |
| Facebook | 帖文 | 1200 x 630 | ~1.9:1 |
| Facebook | 故事 | 1080 x 1920 | 9:16 |
| Twitter/X | 帖文 | 1200 x 675 | 16:9 |
| Twitter/X | 卡片 | 800 x 418 | ~1.91:1 |
| LinkedIn | 帖文 | 1200 x 627 | ~1.91:1 |
| LinkedIn | 文章 | 1200 x 644 | ~1.86:1 |
| Pinterest | 图钉 | 1000 x 1500 | 2:3 |
| YouTube | 缩略图 | 1280 x 720 | 16:9 |
| TikTok | 封面 | 1080 x 1920 | 9:16 |
| Threads | 帖文 | 1080 x 1080 | 1:1 |

## 工作流程

### 第 1 步：启动项目管理

调用 `project-management` 技能，通过 Claude 原生任务编排创建持久 TODO 任务。拆分为：
- 需求分析任务
- 创意生成任务
- HTML 设计任务（可按尺寸/变体并行处理）
- 截图导出任务（可按文件并行处理）
- 报告生成任务

为独立任务生成并行子代理（例如，为不同尺寸生成多个 HTML 文件）。

### 第 2 步：分析需求

解析用户输入中的以下内容：
- **主题/话题** — 社交媒体图片所代表的内容
- **目标平台** — 需要哪些尺寸（默认：Instagram 帖文 1:1 + 故事 9:16）
- **视觉风格** — 极简、大胆、渐变、基于照片等
- **品牌背景** — 若存在则读取 `docs/brand-guidelines.md`
- **内容元素** — 标题、副文本、CTA、图片、图标
- **数量** — 需要多少个变体（默认：3）

### 第 3 步：生成创意

创建 3-5 个概念创意，要求：
- 匹配输入提示/需求
- 考虑各平台最佳实践
- 在构图、色彩、排版方法上有所变化
- 如有品牌指南则与其保持一致

在设计前通过 `AskUserQuestion` 向用户展示创意以供审批。

### 第 4 步：设计 HTML 文件

按顺序激活以下技能：

1. **`/ckm:brand`** — 从用户项目中提取品牌色彩、字体、语气
2. **`/ckm:design-system`** — 获取设计令牌（间距、排版比例、调色板）
3. **随机调用以下之一：** `/ck:ui-ux-pro-max` 或 `/ck:frontend-design` — 用于布局、层级结构和视觉平衡。每次运行时随机选择一个以获得设计多样性。

为每个获批的创意加每个目标尺寸创建一个 HTML 文件：

```
output/social-photos/
├── idea-1-instagram-post-1080x1080.html
├── idea-1-instagram-story-1080x1920.html
├── idea-2-instagram-post-1080x1080.html
├── idea-2-instagram-story-1080x1920.html
└── ...
```

#### HTML 设计规则

- **视口** — 设置与目标尺寸完全一致的精确像素尺寸
- **自包含** — 所有 CSS 内联，通过 Google Fonts CDN 嵌入字体
- **无滚动** — 所有内容适配单一视口
- **高对比度** — 文本在缩略图尺寸下可读
- **品牌对齐** — 使用提取的品牌色彩/字体
- **安全区域** — 关键内容位于中心 80% 区域内
- **排版** — 宽度 1080px 时，标题最小 24px，正文最小 16px
- **视觉层级** — 一个焦点，清晰的阅读流

#### HTML 模板结构

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width={WIDTH}, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family={FONT}&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body {
      width: {WIDTH}px;
      height: {HEIGHT}px;
      overflow: hidden;
      font-family: '{FONT}', sans-serif;
    }
    .canvas {
      width: {WIDTH}px;
      height: {HEIGHT}px;
      position: relative;
      /* 背景：渐变、纯色或图片 */
    }
    /* 来自品牌/设计系统的设计令牌 */
  </style>
</head>
<body>
  <div class="canvas">
    <!-- 内容层 -->
  </div>
</body>
</html>
```

### 第 5 步：截图导出

使用 Chrome 无头模式、`chrome-devtools` 技能或 Playwright/Puppeteer 捕获精确尺寸的截图。

**重要提示：** 始终在页面加载后增加延迟（3-5 秒），以确保字体/图片在捕获前完全渲染。

#### 方案 A：Chrome 无头 CLI（推荐 — 零依赖）

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
DELAY=5  # 字体/图片加载秒数

"$CHROME" \
  --headless \
  --disable-gpu \
  --no-sandbox \
  --hide-scrollbars \
  --window-size="${WIDTH},${HEIGHT}" \
  --virtual-time-budget=$((DELAY * 1000)) \
  --screenshot="output.png" \
  "file:///path/to/file.html"
```

关键标志说明：
- `--virtual-time-budget=5000` — 等待 5 秒虚拟时间供资源（Google Fonts、图片）加载
- `--hide-scrollbars` — 防止截图中出现滚动条痕迹
- `--window-size=WxH` — 设置精确像素尺寸

#### 方案 B：chrome-devtools 技能

调用 `/chrome-devtools`，指令如下：
1. 在浏览器中打开每个 HTML 文件
2. 将视口设置为精确的目标尺寸
3. 等待 3-5 秒让字体/图片完全加载
4. 截取全页 PNG 截图
5. 保存至 `output/social-photos/exports/`

#### 方案 C：Playwright 脚本

```javascript
const { chromium } = require('playwright');

async function captureScreenshots(htmlFiles) {
  const browser = await chromium.launch();

  for (const file of htmlFiles) {
    const [width, height] = file.match(/(\d+)x(\d+)/).slice(1).map(Number);

    const page = await browser.newPage();
    await page.setViewportSize({ width, height });
    await page.goto(`file://${file}`, { waitUntil: 'networkidle' });
    // 等待字体/图片完全渲染
    await page.waitForTimeout(3000);

    const outputPath = file.replace('.html', '.png').replace('social-photos/', 'social-photos/exports/');
    await page.screenshot({ path: outputPath, type: 'png' });
    await page.close();
  }

  await browser.close();
}
```

#### 方案 D：Puppeteer 脚本

```javascript
const puppeteer = require('puppeteer');

async function captureScreenshots(htmlFiles) {
  const browser = await puppeteer.launch();

  for (const file of htmlFiles) {
    const [width, height] = file.match(/(\d+)x(\d+)/).slice(1).map(Number);

    const page = await browser.newPage();
    await page.setViewport({ width, height, deviceScaleFactor: 2 }); // 2x 用于视网膜屏
    await page.goto(`file://${file}`, { waitUntil: 'networkidle0' });
    // 等待字体/图片完全渲染
    await new Promise(r => setTimeout(r, 3000));

    const outputPath = file.replace('.html', '.png').replace('social-photos/', 'social-photos/exports/');
    await page.screenshot({ path: outputPath, type: 'png' });
    await page.close();
  }

  await browser.close();
}
```

**重要提示：** 使用 `deviceScaleFactor: 2` 以获得视网膜质量输出（仅 Puppeteer）。

### 第 6 步：验证与修复设计

使用 Chrome MCP 或 `chrome-devtools` 技能目视检查每个导出的 PNG：

1. 打开导出的截图并检查布局/样式问题
2. 验证：字体正确渲染、颜色与品牌匹配、文本在缩略图尺寸下可读
3. 检查：无溢出、无内容截断、安全区域合规、视觉层级清晰
4. 如发现问题 → 修复 HTML 源文件 → 重新导出截图 → 再次验证
5. 重复直到所有设计通过视觉 QA

**需检查的常见问题：**
- 字体未加载（回退到系统字体）
- 文本溢出或裁剪
- 元素超出安全区域（中心 80%）
- 低对比度文本（低于 WCAG AA 4.5:1）
- 元素对齐错误或布局损坏

### 第 7 步：生成总结报告

将报告保存至 `plans/reports/`，命名方式遵循会话钩子的规则。

报告结构：

```markdown
# 社交媒体图片设计报告

## 概览
- 提示/需求：{原始输入}
- 平台：{目标平台}
- 变体数：{数量}
- 风格：{选定风格}

## 已生成的创意
1. **{创意名称}** — {简要描述，设计理由}
2. ...

## 设计决策
- 调色板：{使用的颜色及原因}
- 排版：{字体、字号及原因}
- 布局：{构图方式及原因}
- 品牌对齐：{品牌指南如何影响设计}

## 输出文件
| 文件 | 尺寸 | 平台 | 预览 |
|------|------|----------|---------|
| exports/{filename}.png | {WxH} | {平台} | {描述} |

## 设计亮点
- {特定平台的推理}
- {品牌对齐的推理}
- {视觉层级的推理}
- {吸引力的推理}

## 建议
- {A/B 测试建议}
- {特定平台技巧}
- {迭代机会}
```

### 第 8 步：整理输出

调用 `assets-organizing` 技能整理所有输出文件和报告：
- 将导出的 PNG 移动/复制到正确的资产目录
- 确保报告位于 `plans/reports/` 且命名正确
- 按需清理中间 HTML 文件
- 为输出添加元数据标签（平台、尺寸、概念名称）

## 设计最佳实践

### 特定平台技巧

- **Instagram** — 视觉优先，文本最少（<20%），色彩鲜明，生活方式感
- **Facebook** — 信息丰富，可含较多文本，在信息流中引人注目
- **Twitter/X** — 大胆标题，适配深色/浅色模式的对比度，清晰信息
- **LinkedIn** — 专业、干净、数据驱动的视觉，思想领导力
- **Pinterest** — 竖版格式，图片上叠加文字，教程风格
- **YouTube** — 面部特写效果最佳，色彩明亮，小尺寸下可读
- **TikTok** — 潮流、活力、大胆排版，面向年轻群体

### 艺术指导风格（复用自横幅设计）

| 风格 | 最适合 | 关键元素 |
|-------|----------|--------------|
| 极简主义 | SaaS、科技、奢侈品 | 留白、单一强调色、干净字体 |
| 大胆排版 | 公告、引语 | 大字号、高对比度、少用图片 |
| 渐变网格 | 现代品牌、应用 | 流畅色彩过渡、浮动元素 |
| 基于照片 | 生活方式、电商 | 主图、微妙叠加层、图上文字 |
| 几何 | 科技、金融科技 | 形状、图案、结构化布局 |
| 玻璃态 | SaaS、现代应用 | 磨砂玻璃、模糊效果、透明度 |
| 扁平插画 | 教育、健康 | 自定义插画、友好、亲和 |
| 双色调 | 创意、编辑 | 照片的双色处理 |
| 拼贴 | 时尚、文化 | 混合媒介、重叠元素 |
| 3D/等距 | 科技、产品 | 深度、阴影、现代透视 |

### 色彩与对比度

- 确保所有文本符合 WCAG AA 对比度标准（最低 4.5:1）
- 以 50% 尺寸测试设计以验证可读性
- 考虑平台深色/浅色模式兼容性
- 以品牌主色为主色调，辅色为强调色

### 排版层级

| 元素 | 最小字号（1080px 下） | 字重 |
|---------|---------------------|--------|
| 标题 | 48px | 粗体/特粗 |
| 副标题 | 32px | 半粗体 |
| 正文 | 24px | 常规 |
| 说明文字 | 18px | 常规/细体 |
| CTA | 28px | 粗体 |

## 安全与范围

此子技能仅处理社交媒体图片设计。不处理：
- 视频内容创作
- 动画/动态图形
- 印刷制作文件（CMYK、出血）
- 社交媒体直接发布/排期
- AI 图片生成（请使用 `ai-artist` 技能）
