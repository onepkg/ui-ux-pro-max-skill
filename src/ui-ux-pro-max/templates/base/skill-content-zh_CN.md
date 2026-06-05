# {{TITLE}}

{{DESCRIPTION}}
{{QUICK_REFERENCE}}
# 前置条件

检查是否已安装 Python：

```bash
python3 --version || python --version
```

如果未安装 Python，请根据用户的操作系统安装：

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

## 如何使用本技能

当用户提出以下任何需求时，使用本技能：

| 场景 | 触发示例 | 从何处开始 |
|----------|-----------------|------------|
| **新项目/页面** | "做一个 landing page"、"Build a dashboard" | 步骤 1 → 步骤 2 (design system) |
| **新组件** | "Create a pricing card"、"Add a modal" | 步骤 3 (domain search: style, ux) |
| **选择样式/颜色/字体** | "What style fits a fintech app?"、"推荐配色" | 步骤 2 (design system) |
| **审查现有 UI** | "Review this page for UX issues"、"检查无障碍" | 上方快速参考清单 |
| **修复 UI Bug** | "Button hover is broken"、"Layout shifts on load" | 快速参考 → 相关章节 |
| **改进/优化** | "Make this faster"、"Improve mobile experience" | 步骤 3 (domain search: ux, react) |
| **实现暗色模式** | "Add dark mode support" | 步骤 3 (domain: style "dark mode") |
| **添加图表/数据可视化** | "Add an analytics dashboard chart" | 步骤 3 (domain: chart) |
| **技术栈最佳实践** | "React performance tips"、"SwiftUI navigation" | 步骤 4 (stack search) |

遵循以下工作流程：

### 步骤 1：分析用户需求

从用户请求中提取关键信息：
- **产品类型**：娱乐（社交、视频、音乐、游戏）、工具（扫描仪、编辑器、转换器）、生产力（任务管理、笔记、日历）或混合型
- **目标受众**：C 端消费者用户；考虑年龄段、使用场景（通勤、休闲、工作）
- **风格关键词**：playful、vibrant、minimal、dark mode、content-first、immersive 等
- **技术栈**：React Native（本项目的唯一技术栈）

### 步骤 2：生成设计系统（必需）

**始终以 `--design-system` 开始**，获取带有推理依据的全面推荐：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
```

此命令：
1. 并行搜索多个领域（product、style、color、landing、typography）
2. 应用 `ui-reasoning.csv` 中的推理规则，选择最佳匹配
3. 返回完整的设计系统：pattern、style、colors、typography、effects
4. 包含需要避免的反模式

**示例：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 步骤 2b：持久化设计系统（主文件 + 覆盖模式）

要保存设计系统以供**跨会话的层次化检索**，请添加 `--persist`：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name"
```

这会创建：
- `design-system/MASTER.md` — 包含所有设计规则的全局真相源
- `design-system/pages/` — 用于页面特定覆盖的文件夹

**带页面特定覆盖：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" --page "dashboard"
```

同时还会创建：
- `design-system/pages/dashboard.md` — 页面特定相对于主文件的偏差

**层次化检索的工作原理：**
1. 当构建特定页面（如"Checkout"）时，首先检查 `design-system/pages/checkout.md`
2. 如果页面文件存在，其规则**覆盖**主文件
3. 如果不存在，则仅使用 `design-system/MASTER.md`

**上下文感知检索提示：**
```
I am building the [Page Name] page. Please read design-system/MASTER.md.
Also check if design-system/pages/[page-name].md exists.
If the page file exists, prioritize its rules.
If not, use the Master rules exclusively.
Now, generate the code...
```

### 步骤 3：补充详细搜索（按需）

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
| Landing 页结构 | `landing` | `--domain landing "hero social-proof"` |
| React Native 性能 | `react` | `--domain react "rerender memo list"` |
| 应用界面无障碍 | `web` | `--domain web "accessibilityLabel touch safe-areas"` |
| AI 提示词 / CSS 关键词 | `prompt` | `--domain prompt "minimalism"` |

### 步骤 4：技术栈指南（React Native）

获取 React Native 实现相关的最佳实践：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack react-native
```

---

## 搜索参考

### 可用领域

| 领域 | 用途 | 示例关键词 |
|--------|---------|------------------|
| `product` | 产品类型推荐 | SaaS、e-commerce、portfolio、healthcare、beauty、service |
| `style` | UI 样式、颜色、效果 | glassmorphism、minimalism、dark mode、brutalism |
| `typography` | 字体搭配、Google Fonts | elegant、playful、professional、modern |
| `color` | 按产品类型的调色板 | saas、ecommerce、healthcare、beauty、fintech、service |
| `landing` | 页面结构、CTA 策略 | hero、hero-centric、testimonial、pricing、social-proof |
| `chart` | 图表类型、库推荐 | trend、comparison、timeline、funnel、pie |
| `ux` | 最佳实践、反模式 | animation、accessibility、z-index、loading |
| `react` | React/Next.js 性能 | waterfall、bundle、suspense、memo、rerender、cache |
| `web` | 应用界面指南（iOS/Android/React Native） | accessibilityLabel、touch targets、safe areas、Dynamic Type |
| `prompt` | AI 提示词、CSS 关键词 | (样式名称) |

### 可用技术栈

| 技术栈 | 焦点 |
|-------|-------|
| `react-native` | 组件、导航、列表 |

---

## 示例工作流程

**用户请求：**"Make an AI search homepage。"

### 步骤 1：分析需求
- 产品类型：工具（AI 搜索引擎）
- 目标受众：寻求快速智能搜索的 C 端用户
- 风格关键词：modern、minimal、content-first、dark mode
- 技术栈：React Native

### 步骤 2：生成设计系统（必需）

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "AI search tool modern minimal" --design-system -p "AI Search"
```

**输出：**包含 pattern、style、colors、typography、effects 和反模式的完整设计系统。

### 步骤 3：补充详细搜索（按需）

```bash
# Get style options for a modern tool product
python3 skills/ui-ux-pro-max/scripts/search.py "minimalism dark mode" --domain style

# Get UX best practices for search interaction and loading
python3 skills/ui-ux-pro-max/scripts/search.py "search loading animation" --domain ux
```

### 步骤 4：技术栈指南

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "list performance navigation" --stack react-native
```

**然后：**综合设计系统和详细搜索结果，实现设计。

---

## 输出格式

`--design-system` 标志支持两种输出格式：

```bash
# ASCII box (default) - best for terminal display
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system

# Markdown - best for documentation
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system -f markdown
```

---

## 获得更好效果的技巧

### 查询策略

- 使用**多维关键词** — 结合 product + industry + tone + density：`"entertainment social vibrant content-dense"`，而不仅仅是 `"app"`
- 对同一需求尝试不同的关键词：`"playful neon"` → `"vibrant dark"` → `"content-first minimal"`
- 先使用 `--design-system` 获取全面推荐，然后使用 `--domain` 深入挖掘任何不确定的维度
- 始终添加 `--stack react-native` 获取实现层面的指导

### 常见难点

| 问题 | 解决方法 |
|---------|------------|
| 无法决定样式/颜色 | 使用不同关键词重新运行 `--design-system` |
| 暗色模式对比度问题 | 快速参考 §6：`color-dark-mode` + `color-accessible-pairs` |
| 动画感觉不自然 | 快速参考 §7：`spring-physics` + `easing` + `exit-faster-than-enter` |
| 表单 UX 不佳 | 快速参考 §8：`inline-validation` + `error-clarity` + `focus-management` |
| 导航令人困惑 | 快速参考 §9：`nav-hierarchy` + `bottom-nav-limit` + `back-behavior` |
| 小屏幕布局异常 | 快速参考 §5：`mobile-first` + `breakpoint-consistency` |
| 性能/卡顿 | 快速参考 §3：`virtualize-lists` + `main-thread-budget` + `debounce-throttle` |

### 交付前检查清单

- 在实施之前运行 `--domain ux "animation accessibility z-index loading"` 作为 UX 验证
- 最终审查时逐项检查快速参考 **§1–§3**（关键 + 高优先级）
- 在 375px（小屏手机）和横屏方向上测试
- 验证在启用 **reduced-motion** 和 **Dynamic Type** 最大字号时的行为
- 独立检查暗色模式对比度（不要假定亮色模式值也适用）
- 确认所有触摸目标 ≥44pt，且没有内容隐藏在安全区域后方

---

## 专业 UI 的通用规则

以下是一些经常被忽略、影响 UI 专业度的问题：
范围说明：以下规则适用于应用 UI（iOS/Android/React Native/Flutter），而非桌面 Web 交互模式。

### 图标与视觉元素

- 默认图标库使用 **Phosphor (`@phosphor-icons/react`)**。`src/ui-ux-pro-max/data/icons.csv` 中列出的只是常用推荐图标，不是完整集合。
- 当推荐表中找不到合适的图标时：
  - **优先继续从 Phosphor 的完整图标集中选择任何语义更贴切的图标**；
  - 如果 Phosphor 也没有理想选项，可以使用 **Heroicons (`@heroicons/react`)** 作为备选，注意保持风格一致（线性/填充、笔画粗细、圆角风格）。

| 规则 | 标准 | 避免 | 为何重要 |
|------|----------|--------|----------------|
| **不要使用 Emoji 作为结构图标** | 使用矢量图标（如 Phosphor `@phosphor-icons/react`、Heroicons `@heroicons/react`、react-native-vector-icons、@expo/vector-icons）。 | 在导航、设置或系统控制中使用 emoji（🎨 🚀 ⚙️）。 | Emoji 依赖字体、跨平台不一致，且无法通过 design tokens 控制。 |
| **仅使用矢量资源** | 使用 SVG 或平台矢量图标，确保清晰缩放并支持主题化。 | 会模糊或像素化的光栅 PNG 图标。 | 确保可扩展性、清晰渲染以及暗色/亮色模式适配性。 |
| **稳定的交互状态** | 使用颜色、不透明度或高度变化来表示按下状态，不改变布局边界。 | 改变周围内容位置或引起视觉抖动的布局偏移变换。 | 防止不稳定的交互，保持移动端流畅的动感和感知质量。 |
| **正确的品牌标志** | 使用官方品牌资源并遵循其使用指南（间距、颜色、留白区域）。 | 猜测 logo 路径、非官方重新着色或修改比例。 | 防止品牌滥用，确保法律/平台合规性。 |
| **一致的图标尺寸** | 将图标尺寸定义为 design tokens（如 icon-sm、icon-md = 24pt、icon-lg）。 | 随意混用 20pt / 24pt / 28pt 等任意值。 | 保持界面节奏和视觉层次。 |
| **描边一致性** | 在同一视觉层内使用一致的描边宽度（如 1.5px 或 2px）。 | 随意混用粗细描边样式。 | 不一致的描边会降低感知精致度和凝聚力。 |
| **填充与轮廓的规范** | 每个层级使用一种图标风格。 | 在同一层级混用填充和轮廓图标。 | 保持语义清晰和风格一致性。 |
| **触摸目标最小尺寸** | 最小 44×44pt 交互区域（如果图标较小，使用 hitSlop）。 | 没有扩展点击区域的小图标。 | 满足无障碍和平台可用性标准。 |
| **图标对齐** | 将图标与文本基线对齐，并保持一致的间距。 | 图标对齐错误或周围间距不一致。 | 防止微妙的视觉失衡降低感知质量。 |
| **图标对比度** | 遵循 WCAG 对比度标准：小元素 4.5:1，较大 UI 图标最低 3:1。 | 与背景融为一体的低对比度图标。 | 确保亮色和暗色模式下的无障碍性。 |


### 交互（应用）

| 规则 | 应当 | 不应 |
|------|----|----- |
| **点击反馈** | 在 80-150ms 内提供清晰的按下反馈（涟漪/不透明度/高度变化） | 点击时无视觉响应 |
| **动画时机** | 保持微交互在 150-300ms 左右，使用平台原生缓动函数 | 瞬间过渡或慢速动画（>500ms） |
| **无障碍焦点** | 确保屏幕阅读器焦点顺序与视觉顺序一致，且标签具有描述性 | 未标记的控件或混乱的焦点遍历 |
| **禁用状态清晰性** | 使用禁用语义（`disabled`/原生禁用属性）、降低强调度，且无点击响应 | 看起来可点击但无任何反应的控件 |
| **触摸目标最小尺寸** | 保持点击区域 >=44x44pt（iOS）或 >=48x48dp（Android），图标较小时扩展点击区域 | 微小的点击目标或没有内边距的纯图标点击区域 |
| **手势冲突预防** | 每个区域保持一个主要手势，避免嵌套的点击/拖拽冲突 | 重叠手势导致意外操作 |
| **语义化原生控件** | 优先使用原生交互原语（`Button`、`Pressable`、平台等效组件），并赋予适当的无障碍角色 | 将通用容器作为主要控件使用而不带语义 |

### 亮色/暗色模式对比度

| 规则 | 应当 | 不应 |
|------|----|----- |
| **表面可读性（亮色）** | 保持卡片/表面通过足够的不透明度/高度与背景清晰区分 | 过于透明而模糊层次感的表面 |
| **文本对比度（亮色）** | 保持正文文本在亮色表面的对比度 >=4.5:1 | 低对比度的灰色正文文本 |
| **文本对比度（暗色）** | 保持主要文本对比度 >=4.5:1，次要文本 >=3:1（暗色表面） | 融入背景的暗色模式文本 |
| **边框和分割线可见性** | 确保分隔符在两个主题中都可见（不仅仅是亮色模式） | 特定主题的边框在一种模式下消失 |
| **状态对比度对等性** | 保持按下/聚焦/禁用状态在亮色和暗色主题中同样可区分 | 仅为一个主题定义交互状态 |
| **Token 驱动主题化** | 在每个主题中跨应用表面/文本/图标使用语义化颜色 token | 每屏硬编码的 hex 值 |
| **遮罩层和模态框可读性** | 使用足够强的模态遮罩来隔离前景内容（通常 40-60% 黑色） | 弱遮罩导致背景仍然在视觉上与前景竞争 |

### 布局与间距

| 规则 | 应当 | 不应 |
|------|----|----- |
| **安全区域合规** | 对所有固定头部、标签栏和 CTA 栏尊重顶部/底部安全区域 | 将固定 UI 放置在刘海、状态栏或手势区域下方 |
| **系统栏留空** | 为状态栏/导航栏和手势主页指示器添加间距 | 让可点击内容与 OS 界面元素碰撞 |
| **一致的内容宽度** | 每类设备（手机/平板）保持可预测的内容宽度 | 在不同屏幕之间混用任意宽度 |
| **8dp 间距韵律** | 使用一致的 4/8dp 间距系统进行内边距/间距/分区间距 | 无节奏的随机间距增量 |
| **可读的文本宽度** | 保持长文本在大屏设备上可读（避免平板上边缘到边缘的段落） | 降低可读性的全宽长文本 |
| **分区间距层级** | 按层级定义清晰的垂直节奏层级（如 16/24/32/48） | 相似 UI 层级使用不一致的间距 |
| **按断点自适应边距** | 在更宽的尺寸和横屏方向上增加水平内边距 | 所有设备尺寸/方向上使用相同的窄边距 |
| **滚动与固定元素共存** | 添加底部/顶部内容内边距，使列表不被固定栏遮挡 | 滚动内容被粘性页眉/页脚遮挡 |

---

## 交付前检查清单

在交付 UI 代码之前，请验证以下项目：
范围说明：此检查清单适用于应用 UI（iOS/Android/React Native/Flutter）。

### 视觉质量
- [ ] 没有使用 emoji 作为图标（使用 SVG 替代）
- [ ] 所有图标来自一致的图标族和风格
- [ ] 使用官方品牌资源，比例正确且有足够留白
- [ ] 按下状态的视觉效果不改变布局边界或引起抖动
- [ ] 一致使用语义化主题 token（没有临时每屏硬编码的颜色）

### 交互
- [ ] 所有可点击元素提供清晰的按下反馈（涟漪/不透明度/高度变化）
- [ ] 触摸目标满足最小尺寸（>=44x44pt iOS, >=48x48dp Android）
- [ ] 微交互的时长保持在 150-300ms 范围内，使用原生感的缓动函数
- [ ] 禁用状态在视觉上清晰，且不可交互
- [ ] 屏幕阅读器焦点顺序与视觉顺序一致，交互标签具有描述性
- [ ] 手势区域避免嵌套/冲突的交互（点击/拖拽/返回滑动冲突）

### 亮色/暗色模式
- [ ] 主要文本对比度在亮色和暗色模式下均 >=4.5:1
- [ ] 次要文本对比度在亮色和暗色模式下均 >=3:1
- [ ] 分割线/边框和交互状态在两种模式下均可区分
- [ ] 模态框/抽屉的遮罩不透明度足够强，保持前景可读性（通常 40-60% 黑色）
- [ ] 交付前测试两个主题（不要从单个主题推断）

### 布局
- [ ] 头部、标签栏和底部 CTA 栏均尊重安全区域
- [ ] 滚动内容未隐藏在固定/粘性栏后方
- [ ] 在小屏手机、大屏手机和平板（竖屏 + 横屏）上验证
- [ ] 水平内边距/边距根据设备尺寸和方向正确适配
- [ ] 在组件、分区和页面级别保持一致 4/8dp 间距韵律
- [ ] 长文本宽度在大屏设备上保持可读（无边缘到边缘的段落）

### 无障碍
- [ ] 所有有意义的图片/图标都有无障碍标签
- [ ] 表单字段有标签、提示和清晰的错误信息
- [ ] 颜色不是唯一的指示符
- [ ] 支持 reduced motion 和动态文本大小，不影响布局
- [ ] 无障碍特征/角色/状态（selected、disabled、expanded）正确播报
