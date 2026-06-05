# {{TITLE}}

{{DESCRIPTION}}
{{QUICK_REFERENCE}}
# 前置条件

检查 Python 是否已安装：

```bash
python3 --version || python --version
```

如果 Python 未安装，根据用户的操作系统进行安装：

**macOS：**
```bash
brew install python3
```

**Ubuntu/Debian：**
```bash
sudo apt update && sudo apt install python3
```

**Windows：**
```powershell
winget install Python.Python.3.12
```

---

## 如何使用此技能

当用户提出以下任何请求时，使用此技能：

| 场景 | 触发示例 | 从何开始 |
|----------|-----------------|------------|
| **新项目 / 页面** | "做一个 landing page"、"Build a dashboard" | 第 1 步 → 第 2 步（设计系统） |
| **新组件** | "Create a pricing card"、"Add a modal" | 第 3 步（领域搜索：style, ux） |
| **选择样式 / 颜色 / 字体** | "What style fits a fintech app?"、"推荐配色" | 第 2 步（设计系统） |
| **审查现有 UI** | "Review this page for UX issues"、"检查无障碍" | 上方快速参考清单 |
| **修复 UI 缺陷** | "Button hover is broken"、"Layout shifts on load" | 快速参考 → 相关章节 |
| **改进 / 优化** | "Make this faster"、"Improve mobile experience" | 第 3 步（领域搜索：ux, react） |
| **实现暗色模式** | "Add dark mode support" | 第 3 步（领域：style "dark mode"） |
| **添加图表 / 数据可视化** | "Add an analytics dashboard chart" | 第 3 步（领域：chart） |
| **技术栈最佳实践** | "React performance tips"、"SwiftUI navigation" | 第 4 步（技术栈搜索） |

遵循以下工作流程：

### 第 1 步：分析用户需求

从用户请求中提取关键信息：
- **产品类型**：娱乐（社交、视频、音乐、游戏）、工具（扫描仪、编辑器、转换器）、生产力（任务管理器、笔记、日历）或混合型
- **目标受众**：C 端消费者用户；考虑年龄段、使用场景（通勤、休闲、工作）
- **风格关键词**：趣味、活力、极简、暗色模式、内容优先、沉浸式等
- **技术栈**：React Native（本项目的唯一技术栈）

### 第 2 步：生成设计系统（必需）

**始终以 `--design-system` 开始**，获取带有推理依据的全面推荐：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
```

此命令：
1. 并行搜索多个领域（product, style, color, landing, typography）
2. 应用 `ui-reasoning.csv` 中的推理规则来选择最佳匹配
3. 返回完整的设计系统：布局模式、样式、颜色、字体、效果
4. 包含应避免的反模式

**示例：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 第 2b 步：持久化设计系统（主文件 + 覆盖模式）

要将设计系统保存为**跨会话的层级化检索**，添加 `--persist`：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name"
```

这将创建：
- `design-system/MASTER.md` — 包含所有设计规则的全局唯一真相源
- `design-system/pages/` — 页面特定覆盖规则的文件夹

**带页面特定覆盖：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" --page "dashboard"
```

这还将创建：
- `design-system/pages/dashboard.md` — 页面特定与主文件的偏差

**层级化检索的工作原理：**
1. 构建特定页面时（例如"结账"），首先检查 `design-system/pages/checkout.md`
2. 如果页面文件存在，其规则**覆盖**主文件
3. 如果不存在，仅使用 `design-system/MASTER.md`

**上下文感知检索提示：**
```
I am building the [Page Name] page. Please read design-system/MASTER.md.
Also check if design-system/pages/[page-name].md exists.
If the page file exists, prioritize its rules.
If not, use the Master rules exclusively.
Now, generate the code...
```

### 第 3 步：补充详细搜索（按需）

获取设计系统后，使用领域搜索获取更多细节：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
```

**何时使用详细搜索：**

| 需求 | 领域 | 示例 |
|------|--------|---------|
| 产品类型模式 | `product` | `--domain product "entertainment social"` |
| 更多样式选项 | `style` | `--domain style "glassmorphism dark"` |
| 调色板 | `color` | `--domain color "entertainment vibrant"` |
| 字体搭配 | `typography` | `--domain typography "playful modern"` |
| 图表推荐 | `chart` | `--domain chart "real-time dashboard"` |
| UX 最佳实践 | `ux` | `--domain ux "animation accessibility"` |
| 着陆页结构 | `landing` | `--domain landing "hero social-proof"` |
| React Native 性能 | `react` | `--domain react "rerender memo list"` |
| 应用界面无障碍 | `web` | `--domain web "accessibilityLabel touch safe-areas"` |
| AI 提示词 / CSS 关键词 | `prompt` | `--domain prompt "minimalism"` |

### 第 4 步：技术栈指南（React Native）

获取 React Native 实现层面的最佳实践：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack react-native
```

---

## 搜索参考

### 可用领域

| 领域 | 用途 | 示例关键词 |
|--------|---------|------------------|
| `product` | 产品类型推荐 | SaaS, e-commerce, portfolio, healthcare, beauty, service |
| `style` | UI 样式、颜色、效果 | glassmorphism, minimalism, dark mode, brutalism |
| `typography` | 字体搭配、Google Fonts | elegant, playful, professional, modern |
| `color` | 按产品类型的调色板 | saas, ecommerce, healthcare, beauty, fintech, service |
| `landing` | 页面结构、CTA 策略 | hero, hero-centric, testimonial, pricing, social-proof |
| `chart` | 图表类型、库推荐 | trend, comparison, timeline, funnel, pie |
| `ux` | 最佳实践、反模式 | animation, accessibility, z-index, loading |
| `react` | React/Next.js 性能 | waterfall, bundle, suspense, memo, rerender, cache |
| `web` | 应用界面指南（iOS/Android/React Native） | accessibilityLabel, touch targets, safe areas, Dynamic Type |
| `prompt` | AI 提示词、CSS 关键词 | (样式名称) |

### 可用技术栈

| 技术栈 | 重点 |
|-------|-------|
| `react-native` | 组件、导航、列表 |

---

## 示例工作流程

**用户请求：** "Make an AI search homepage。"

### 第 1 步：分析需求
- 产品类型：工具（AI 搜索引擎）
- 目标受众：寻求快速、智能搜索的 C 端用户
- 风格关键词：现代、极简、内容优先、暗色模式
- 技术栈：React Native

### 第 2 步：生成设计系统（必需）

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "AI search tool modern minimal" --design-system -p "AI Search"
```

**输出：** 包含布局模式、样式、颜色、字体、效果和反模式的完整设计系统。

### 第 3 步：补充详细搜索（按需）

```bash
# 获取现代工具产品的样式选项
python3 skills/ui-ux-pro-max/scripts/search.py "minimalism dark mode" --domain style

# 获取搜索交互和加载的 UX 最佳实践
python3 skills/ui-ux-pro-max/scripts/search.py "search loading animation" --domain ux
```

### 第 4 步：技术栈指南

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "list performance navigation" --stack react-native
```

**然后：** 综合设计系统 + 详细搜索并实现设计。

---

## 输出格式

`--design-system` 标志支持两种输出格式：

```bash
# ASCII 框（默认）— 最适合终端显示
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system

# Markdown — 最适合文档
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system -f markdown
```

---

## 获得更好结果的技巧

### 查询策略

- 使用**多维关键词** — 结合产品 + 行业 + 调性 + 密度：`"entertainment social vibrant content-dense"` 而不仅仅是 `"app"`
- 针对同一需求尝试不同关键词：`"playful neon"` → `"vibrant dark"` → `"content-first minimal"`
- 首先使用 `--design-system` 获取完整推荐，然后使用 `--domain` 深入任何你不确定的维度
- 始终添加 `--stack react-native` 获取实施层面的指导

### 常见痛点

| 问题 | 解决方法 |
|---------|------------|
| 无法决定样式/颜色 | 使用不同关键词重新运行 `--design-system` |
| 暗色模式对比度问题 | 快速参考 §6：`color-dark-mode` + `color-accessible-pairs` |
| 动画感觉不自然 | 快速参考 §7：`spring-physics` + `easing` + `exit-faster-than-enter` |
| 表单 UX 差 | 快速参考 §8：`inline-validation` + `error-clarity` + `focus-management` |
| 导航令人困惑 | 快速参考 §9：`nav-hierarchy` + `bottom-nav-limit` + `back-behavior` |
| 布局在小屏幕上错乱 | 快速参考 §5：`mobile-first` + `breakpoint-consistency` |
| 性能 / 卡顿 | 快速参考 §3：`virtualize-lists` + `main-thread-budget` + `debounce-throttle` |

### 交付前检查清单

- 在实施前，运行 `--domain ux "animation accessibility z-index loading"` 作为 UX 验证
- 最终审查时，逐项检查快速参考 **§1–§3**（关键 + 高优先级）
- 在 375px（小屏手机）和横屏方向下测试
- 验证启用**减少动效**和**动态字体**最大字号时的行为
- 独立检查暗色模式对比度（不要假定亮色模式的值也适用）
- 确认所有触摸目标 ≥44pt，且无内容被安全区域遮挡

---

## 专业 UI 通用规则

以下是一些经常被忽略、导致 UI 看起来不够专业的问题：
范围说明：以下规则适用于应用 UI（iOS/Android/React Native/Flutter），不适用于桌面网页交互模式。

### 图标与视觉元素

| 规则 | 标准 | 避免 | 为何重要 |
|------|----------|--------|----------------|
| **不使用 Emoji 作为结构性图标** | 使用矢量图标（例如 Lucide、react-native-vector-icons、@expo/vector-icons）。 | 使用 emoji（🎨 🚀 ⚙️）用于导航、设置或系统控件。 | Emoji 依赖字体，跨平台不一致，且无法通过设计令牌控制。 |
| **纯矢量素材** | 使用 SVG 或平台矢量图标，可清晰缩放并支持主题化。 | 会模糊或像素化的栅格 PNG 图标。 | 确保可伸缩性、清晰渲染以及暗色/亮色模式的自适应能力。 |
| **稳定的交互状态** | 使用颜色、不透明度或高度过渡来表现按压状态，不改变布局边界。 | 会移动周围内容或引发视觉抖动的布局变换。 | 防止不稳定的交互，在移动端保持流畅动感和感知质量。 |
| **正确的品牌标志** | 使用官方品牌素材并遵循其使用指南（间距、颜色、留白区域）。 | 猜测标志路径、非官方重新着色或修改比例。 | 防止品牌误用，确保法律和平台合规。 |
| **一致的图标尺寸** | 将图标大小定义为设计令牌（例如 icon-sm, icon-md = 24pt, icon-lg）。 | 随意混用 20pt / 24pt / 28pt 等值。 | 保持界面中的节奏和视觉层次。 |
| **描边一致性** | 在同一视觉层级内使用一致的描边宽度（例如 1.5px 或 2px）。 | 随意混用粗描边和细描边风格。 | 不一致的描边会降低感知精致度和整体协调性。 |
| **填充与线框的纪律** | 每个层级级别使用一种图标样式。 | 在同一层级级别混用填充和线框图标。 | 保持语义清晰和风格一致。 |
| **触摸目标最小值** | 最小 44×44pt 交互区域（如果图标较小，使用 hitSlop）。 | 小图标无扩展触控区域。 | 满足无障碍和平台可用性标准。 |
| **图标对齐** | 将图标与文本基线对齐，并保持一致的间距。 | 图标未对齐或间距不一致。 | 防止微妙的视觉不平衡，降低感知质量。 |
| **图标对比度** | 遵循 WCAG 对比度标准：小元素 4.5:1，较大 UI 图形最低 3:1。 | 低对比度图标融入背景。 | 确保亮色和暗色模式下的无障碍性。 |


### 交互（应用）

| 规则 | 应做 | 不应做 |
|------|----|----- |
| **点击反馈** | 在 80-150ms 内提供清晰的按下反馈（涟漪/不透明度/高度） | 点击时无视觉响应 |
| **动画时长** | 保持微交互在 150-300ms 左右，使用平台原生缓动效果 | 瞬间过渡或慢速动画（>500ms） |
| **无障碍焦点** | 确保屏幕阅读器焦点顺序与视觉顺序一致，且标签描述清晰 | 未标记的控件或令人困惑的焦点导航 |
| **禁用状态清晰度** | 使用禁用语义（`disabled`/原生禁用属性）、降低强调度，且无点击动作 | 看起来可点击但无任何作用的控件 |
| **触摸目标最小值** | 保持触控区域 >=44x44pt（iOS）或 >=48x48dp（Android），图标较小时扩展点击区域 | 微小触控目标或无间距的纯图标点击区域 |
| **手势冲突预防** | 每个区域保留一个主要手势，避免嵌套的点击/拖拽冲突 | 重叠手势导致意外操作 |
| **语义化原生控件** | 优先使用原生交互组件（`Button`、`Pressable`、平台等效组件）并设置正确的无障碍角色 | 将通用容器作为主控件使用且不设置语义 |

### 亮色/暗色模式对比度

| 规则 | 应做 | 不应做 |
|------|----|----- |
| **表面可读性（亮色）** | 通过足够的透明度/高度使卡片/表面与背景清晰分离 | 过于透明的表面使层次模糊 |
| **文本对比度（亮色）** | 正文字体对比度在亮色表面 >=4.5:1 | 低对比度的灰色正文字体 |
| **文本对比度（暗色）** | 暗色表面上主文本对比度 >=4.5:1，次要文本 >=3:1 | 暗色模式文本融入背景 |
| **边框和分割线可见性** | 确保分割线在两种主题下均可见（不仅是亮色模式） | 特定主题的边框在一种模式下消失 |
| **状态对比度一致性** | 保持按下/聚焦/禁用状态在亮色和暗色主题下同样可区分 | 仅为一种主题定义交互状态 |
| **令牌驱动主题化** | 使用语义化颜色令牌，按主题映射到应用的表面/文本/图标 | 每个屏幕硬编码十六进制值 |
| **遮罩层和模态框可读性** | 使用足够强的模态遮罩层以分离前景内容（通常 40-60% 黑色） | 遮罩层过弱，背景视觉上抢镜 |

### 布局与间距

| 规则 | 应做 | 不应做 |
|------|----|----- |
| **安全区域合规** | 在所有固定头部、标签栏和 CTA 栏中尊重顶部/底部安全区域 | 将固定 UI 放置在刘海、状态栏或手势区域下方 |
| **系统栏避让** | 为状态/导航栏和手势 Home 指示器增加间距 | 让可触控内容与系统 UI 元素碰撞 |
| **一致的内容宽度** | 按设备类别（手机/平板）保持可预测的内容宽度 | 在不同屏幕间混用任意宽度 |
| **8dp 间距节奏** | 使用一致的 4/8dp 间距系统用于内边距/间距/区域间隔 | 随机间距增量无节奏感 |
| **可读的文本行长** | 在大屏设备上保持长文本的可读性（避免平板上的全宽段落） | 全宽长文本损害可读性 |
| **区域间距层次** | 按层级定义清晰的垂直间距层级（例如 16/24/32/48） | 类似的 UI 层级间距不一致 |
| **按断点自适应边距** | 在更大宽度和横屏时增加水平边距 | 所有设备尺寸/方向使用相同的窄边距 |
| **滚动与固定元素共存** | 添加底部/顶部内容内边距，使列表不被固定栏遮挡 | 滚动内容被粘性头部/底部遮挡 |

---

## 交付前检查清单

在交付 UI 代码之前，验证以下项目：
范围说明：此检查清单适用于应用 UI（iOS/Android/React Native/Flutter）。

### 视觉质量
- [ ] 没有使用 emoji 作为图标（改用 SVG）
- [ ] 所有图标来自一致的图标系列和风格
- [ ] 使用官方品牌素材，比例和留白区域正确
- [ ] 按压状态视觉效果不改变布局边界或引起抖动
- [ ] 一致使用语义化主题令牌（无临时硬编码的颜色）

### 交互
- [ ] 所有可点击元素提供清晰的按下反馈（涟漪/不透明度/高度）
- [ ] 触摸目标满足最小尺寸（iOS >=44x44pt，Android >=48x48dp）
- [ ] 微交互时长保持在 150-300ms 范围，使用原生感的缓动效果
- [ ] 禁用状态视觉清晰且不可交互
- [ ] 屏幕阅读器焦点顺序与视觉顺序一致，交互标签描述清晰
- [ ] 手势区域避免嵌套/冲突的交互（点击/拖拽/返回滑动冲突）

### 亮色/暗色模式
- [ ] 主文本对比度在亮色和暗色模式下均 >=4.5:1
- [ ] 次要文本对比度在两种模式下均 >=3:1
- [ ] 分割线/边框和交互状态在两种模式下均可区分
- [ ] 模态框/抽屉遮罩层不透明度足够强以保持前景可读性（通常 40-60% 黑色）
- [ ] 交付前两种主题均已测试（不能从单一主题推断）

### 布局
- [ ] 安全区域在头部、标签栏和底部 CTA 栏中受到尊重
- [ ] 滚动内容未被固定/粘性栏遮挡
- [ ] 在小屏手机、大屏手机和平板（竖屏 + 横屏）上验证
- [ ] 水平内边距/边距根据设备尺寸和方向正确自适应
- [ ] 4/8dp 间距节奏在组件、区域和页面级别保持一致
- [ ] 长文本行长在大屏设备上保持可读性（无全宽段落）

### 无障碍
- [ ] 所有有意义的图片/图标都有无障碍标签
- [ ] 表单字段有标签、提示和清晰的错误信息
- [ ] 颜色不是唯一的指示方式
- [ ] 减少动效和动态文本大小已支持，且布局不会错乱
- [ ] 无障碍特性/角色/状态（选中、禁用、展开）正确播报
