# 设计路由指南

何时使用每个设计子技能。

## 技能概览

| 技能 | 用途 | 关键文件 |
|-------|---------|-----------|
| brand | 品牌识别、声音、资产 | SKILL.md + 10 个参考文件 + 3 个脚本 |
| design-system | 令牌架构、规格说明 | SKILL.md + 7 个参考文件 + 2 个脚本 |
| ui-styling | 组件实现 | SKILL.md + 7 个参考文件 + 2 个脚本 |
| logo-design | AI 标志生成（55 种风格、30 个调色板） | SKILL.md + 4 个参考文件 + 2 个脚本 |
| cip-design | 企业识别程序（50 项交付物） | SKILL.md + 3 个参考文件 + 3 个脚本 |
| slides | 使用 Chart.js 的 HTML 演示文稿 | SKILL.md + 4 个参考文件 |
| banner-design | 社交媒体、广告、网页、印刷品横幅（22 种风格） | SKILL.md + 1 个参考文件 |
| icon-design | SVG 图标生成（15 种风格，Gemini 3.1 Pro） | SKILL.md + 1 个参考文件 + 1 个脚本 |

## 按任务类型路由

### 品牌识别任务
**→ brand**

- 定义品牌颜色和排版
- 创建标志使用指南
- 建立品牌声音和语气
- 组织和验证资产
- 创建消息框架
- 审计品牌一致性

### 令牌系统任务
**→ design-system**

- 创建设计令牌 JSON
- 生成 CSS 变量
- 定义组件规格
- 将令牌映射到 Tailwind 配置
- 验证代码中的令牌使用
- 记录状态和变体

### 实现任务
**→ ui-styling**

- 添加 shadcn/ui 组件
- 使用 Tailwind 类进行样式设计
- 实现深色模式
- 创建响应式布局
- 构建可访问组件

### 标志设计任务
**→ logo-design**

- 使用 AI (Gemini Nano Banana) 创建标志
- 搜索标志风格、调色板、行业指南
- 生成设计简报
- 探索 55 多种风格（极简、复古、奢华、几何等）

### 企业识别程序任务
**→ cip-design**

- 生成 CIP 交付物（名片、信纸、标识标牌、车辆、服装）
- 创建包含行业/风格分析的 CIP 简报
- 生成带/不带标志的样机（Gemini Flash/Pro）
- 从 CIP 样机渲染 HTML 演示文稿

### 演示文稿任务
**→ slides**

- 创建战略性 HTML 演示文稿
- 使用 Chart.js 进行数据可视化
- 将文案公式应用于幻灯片内容
- 使用布局模式和设计令牌

### 横幅设计任务
**→ banner-design**

- 为社交媒体（Facebook、Twitter、LinkedIn、YouTube、Instagram）设计横幅
- 创建广告横幅（Google Ads、Meta Ads）
- 网站主页横幅和页头
- 印刷横幅和封面
- 22 种艺术指导风格（极简、粗体排版、渐变、玻璃态等）

### 图标设计任务
**→ icon-design**

- 使用 AI (Gemini 3.1 Pro Preview) 生成 SVG 图标
- 批量生成多种风格的图标变体
- 多尺寸导出（16px、24px、32px、48px）
- 15 种风格：轮廓、填充、双色、圆角、锐利、渐变等
- 12 个类别：导航、操作、通信、媒体、商务、数据

## 按问题类型路由

| 问题 | 技能 |
|----------|-------|
| "这个应该用什么颜色？" | brand |
| "如何为 X 创建令牌？" | design-system |
| "如何构建按钮组件？" | ui-styling |
| "这符合品牌规范吗？" | brand |
| "我应该在这里使用 CSS 变量吗？" | design-system |
| "如何添加深色模式？" | ui-styling |
| "为我的品牌创建一个标志" | logo-design |
| "生成名片样机" | cip-design |
| "创建融资演讲稿" | slides |
| "设计品牌识别套餐" | cip-design |
| "什么标志风格适合我的行业？" | logo-design |
| "设计 Facebook 封面" | banner-design |
| "为 Google 创建广告横幅" | banner-design |
| "制作网站主页横幅" | banner-design |
| "生成一个设置图标" | icon-design |
| "为我的应用创建 SVG 图标" | icon-design |
| "设计一套图标" | icon-design |

## 多技能工作流

### 新项目设置

```
1. brand → 定义识别
   - 颜色、排版、声音

2. design-system → 创建令牌
   - 原始、语义、组件

3. ui-styling → 实现
   - 配置 Tailwind、添加组件
```

### 设计系统迁移

```
1. brand → 审计现有
   - 提取品牌颜色、字体

2. design-system → 形式化令牌
   - 创建三层架构

3. ui-styling → 更新代码
   - 替换硬编码值
```

### 组件创建

```
1. design-system → 参考规格
   - 按钮状态、尺寸、变体

2. ui-styling → 实现
   - 使用 shadcn/ui + Tailwind 构建
```

## 技能依赖关系

```
brand
    ↓ (颜色、排版)
design-system
    ↓ (令牌、规格)
ui-styling
    ↓ (组件)
应用程序代码
```

## 快速命令

**品牌：**
```bash
node .claude/skills/brand/scripts/inject-brand-context.cjs
node .claude/skills/brand/scripts/validate-asset.cjs <path>
```

**令牌：**
```bash
node .claude/skills/design-system/scripts/generate-tokens.cjs -c tokens.json
node .claude/skills/design-system/scripts/validate-tokens.cjs -d src/
```

**组件：**
```bash
npx shadcn@latest add button card input
```

## 何时使用多个技能

**全部八个**用于：
- 从零开始完成品牌套餐（标志 → CIP → 演示文稿）

**brand + design-system + ui-styling** 用于：
- 设计系统设置和实现

**logo-design + cip-design** 用于：
- 完整的品牌识别套餐及交付物样机

**logo-design + cip-design + slides** 用于：
- 品牌推介：生成标志，创建 CIP 样机，构建融资演讲稿

**banner-design + brand** 用于：
- 社交媒体形象：跨所有平台的品牌横幅

**icon-design + design-system** 用于：
- 匹配设计令牌和组件规格的自定义图标集

**brand + design-system** 用于：
- 定义设计语言但不进行实现

**design-system + ui-styling** 用于：
- 在代码中实现现有品牌
- 构建组件库
