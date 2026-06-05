---
name: ui-ux-pro-max
description: "面向 Web 和移动端的 UI/UX 设计智能工具。包含 50+ 种风格、161 个调色板、57 种字体配对、161 种产品类型、99 条 UX 指南以及覆盖 10 个技术栈（React、Next.js、Vue、Svelte、SwiftUI、React Native、Flutter、Tailwind、shadcn/ui 和 HTML/CSS）的 25 种图表类型。操作：规划、构建、创建、设计、实现、审查、修复、改进、优化、增强、重构和检查 UI/UX 代码。项目：网站、落地页、仪表盘、管理后台、电子商务、SaaS、作品集、博客和移动应用。元素：按钮、模态框、导航栏、侧边栏、卡片、表格、表单和图表。风格：玻璃拟态、黏土拟态、极简主义、粗野主义、新拟态、Bento 网格、深色模式、响应式、拟物化和扁平设计。主题：色彩系统、无障碍、动画、布局、排版、字体配对、间距、交互状态、阴影和渐变。集成：shadcn/ui MCP 用于组件搜索和示例。"
---

# UI/UX Pro Max - 设计智能

面向 Web 和移动应用的全面设计指南。包含 50+ 种风格、161 个调色板、57 种字体配对、161 种产品类型及推理规则、99 条 UX 指南以及覆盖 10 个技术栈的 25 种图表类型。支持基于优先级的可搜索数据库推荐。

## 何时应用

当任务涉及 **UI 结构、视觉设计决策、交互模式或用户体验质量控制** 时，应使用本技能。

### 必须使用

在以下情况下必须调用本技能：

- 设计新页面（落地页、仪表盘、管理后台、SaaS、移动应用）
- 创建或重构 UI 组件（按钮、模态框、表单、表格、图表等）
- 选择配色方案、排版系统、间距标准或布局系统
- 审查 UI 代码的用户体验、无障碍性或视觉一致性
- 实现导航结构、动画或响应式行为
- 进行产品级设计决策（风格、信息层级、品牌表达）
- 提升界面的感知质量、清晰度或可用性

### 推荐使用

在以下情况下推荐使用本技能：

- UI 看起来"不够专业"但原因不明
- 收到关于可用性或体验的反馈
- 发布前的 UI 质量优化
- 跨平台设计对齐（Web / iOS / Android）
- 构建设计系统或可复用组件库

### 跳过

在以下情况下不需要使用本技能：

- 纯后端逻辑开发
- 仅涉及 API 或数据库设计
- 与界面无关的性能优化
- 基础设施或 DevOps 工作
- 非视觉脚本或自动化任务

**决策标准**：如果任务将改变某个功能的 **外观、感觉、动效或交互方式**，则应使用本技能。

## 按优先级的规则分类

*供人类/AI 参考：按优先级 1→10 决定首先关注哪个规则类别；需要时使用 `--domain <Domain>` 查询详情。脚本不读取此表。*

| 优先级 | 类别 | 影响 | 域 | 关键检查项（必须满足） | 反模式（避免） |
|----------|----------|--------|--------|------------------------|------------------------|
| 1 | 无障碍 | 关键 | `ux` | 对比度 4.5:1、替代文本、键盘导航、Aria 标签 | 移除焦点环、无标签的纯图标按钮 |
| 2 | 触摸与交互 | 关键 | `ux` | 最小尺寸 44×44px、8px+ 间距、加载反馈 | 仅依赖悬停、即时状态变化（0ms） |
| 3 | 性能 | 高 | `ux` | WebP/AVIF、懒加载、预留空间（CLS < 0.1） | 布局抖动、累积布局偏移 |
| 4 | 风格选择 | 高 | `style`、`product` | 匹配产品类型、一致性、SVG 图标（不使用 emoji） | 随机混搭扁平与拟物化风格、使用 emoji 作为图标 |
| 5 | 布局与响应式 | 高 | `ux` | 移动优先断点、视口 meta、无水平滚动 | 水平滚动、固定 px 容器宽度、禁用缩放 |
| 6 | 排版与色彩 | 中 | `typography`、`color` | 基础 16px、行高 1.5、语义化颜色令牌 | 正文 < 12px、灰底灰字、组件中使用原始十六进制颜色 |
| 7 | 动画 | 中 | `ux` | 时长 150-300ms、动效传达含义、空间连续性 | 纯装饰性动画、动画改变宽度/高度、无 reduced-motion 适配 |
| 8 | 表单与反馈 | 中 | `ux` | 可见标签、错误靠近字段、帮助文本、渐进式披露 | 仅占位符作为标签、仅顶部显示错误、一次性展示过多信息 |
| 9 | 导航模式 | 高 | `ux` | 可预测的返回、底部导航 ≤5、深度链接 | 导航过载、返回行为异常、无深度链接 |
| 10 | 图表与数据 | 低 | `chart` | 图例、工具提示、无障碍颜色 | 仅依靠颜色传达信息 |

## 快速参考

### 1. 无障碍（关键）

- `color-contrast` - 普通文本最低 4.5:1 对比度（大文本 3:1）；Material Design
- `focus-states` - 交互元素上的可见焦点环（2-4px；Apple HIG、MD）
- `alt-text` - 为有意义的图像提供描述性替代文本
- `aria-labels` - 纯图标按钮使用 aria-label；原生应用中使用 accessibilityLabel（Apple HIG）
- `keyboard-nav` - Tab 顺序与视觉顺序一致；完整键盘支持（Apple HIG）
- `form-labels` - 使用 label 标签配合 for 属性
- `skip-links` - 为键盘用户提供跳转到主要内容的链接
- `heading-hierarchy` - 按顺序 h1→h6，不跳过层级
- `color-not-only` - 不要仅靠颜色传达信息（添加图标/文本）
- `dynamic-type` - 支持系统文本缩放；避免文字增大时截断（Apple Dynamic Type、MD）
- `reduced-motion` - 遵循 prefers-reduced-motion；按需减少/禁用动画（Apple Reduced Motion API、MD）
- `voiceover-sr` - 有意义的 accessibilityLabel/accessibilityHint；VoiceOver/屏幕阅读器的逻辑阅读顺序（Apple HIG、MD）
- `escape-routes` - 在模态框和多步骤流程中提供取消/返回（Apple HIG）
- `keyboard-shortcuts` - 保留系统和无障碍快捷键；为拖放操作提供键盘替代方案（Apple HIG）

### 2. 触摸与交互（关键）

- `touch-target-size` - 最小 44×44pt（Apple）/ 48×48dp（Material）；必要时在可视边界外扩展点击区域
- `touch-spacing` - 触摸目标之间至少 8px/8dp 间距（Apple HIG、MD）
- `hover-vs-tap` - 主要交互使用点击/触摸；不要仅依赖悬停
- `loading-buttons` - 异步操作期间禁用按钮；显示加载中动画或进度条
- `error-feedback` - 在问题附近显示清晰的错误消息
- `cursor-pointer` - 为可点击元素添加 cursor-pointer（Web）
- `gesture-conflicts` - 避免在主要内容上使用水平滑动；优先使用垂直滚动
- `tap-delay` - 使用 touch-action: manipulation 减少 300ms 延迟（Web）
- `standard-gestures` - 一致使用平台标准手势；不重新定义（例如滑动返回、捏合缩放）（Apple HIG）
- `system-gestures` - 不要阻止系统手势（控制中心、返回滑动等）（Apple HIG）
- `press-feedback` - 按下时提供视觉反馈（波纹/高亮；MD 状态层）
- `haptic-feedback` - 对确认和重要操作使用触觉反馈；避免过度使用（Apple HIG）
- `gesture-alternative` - 不要依赖纯手势交互；始终为关键操作提供可见控件
- `safe-area-awareness` - 保持主要触摸目标远离刘海屏、灵动岛、手势条和屏幕边缘
- `no-precision-required` - 避免要求在小图标或细边缘上进行精确点击
- `swipe-clarity` - 滑动操作必须显示清晰的提示（箭头、标签、教程）
- `drag-threshold` - 在开始拖拽前使用移动阈值以避免意外拖拽

### 3. 性能（高）

- `image-optimization` - 使用 WebP/AVIF、响应式图片（srcset/sizes）、懒加载非关键资源
- `image-dimension` - 声明宽高或使用 aspect-ratio 防止布局偏移（Core Web Vitals：CLS）
- `font-loading` - 使用 font-display: swap/optional 避免不可见文本（FOIT）；预留空间以减少布局偏移（MD）
- `font-preload` - 仅预加载关键字体；避免过度预加载所有变体
- `critical-css` - 优先处理首屏 CSS（内联关键 CSS 或尽早加载样式表）
- `lazy-loading` - 通过动态导入/路由级拆分懒加载非首屏组件
- `bundle-splitting` - 按路由/功能拆分代码（React Suspense / Next.js dynamic）以减少初始加载和 TTI
- `third-party-scripts` - 异步/延迟加载第三方脚本；审计并移除不必要的脚本（MD）
- `reduce-reflows` - 避免频繁的布局读/写；批量执行 DOM 读操作后再写操作
- `content-jumping` - 为异步内容预留空间以避免布局跳动（Core Web Vitals：CLS）
- `lazy-load-below-fold` - 对首屏以下的图片和大型媒体使用 loading="lazy"
- `virtualize-lists` - 对 50+ 项的列表进行虚拟化，提高内存效率和滚动性能
- `main-thread-budget` - 保持每帧工作负载在 ~16ms 以下以实现 60fps；将繁重任务移出主线程（HIG、MD）
- `progressive-loading` - 对 >1s 的操作使用骨架屏/ shimmer 替代长时间阻塞的加载动画（Apple HIG）
- `input-latency` - 保持点击/滚动的输入延迟在 ~100ms 以下（Material 响应性标准）
- `tap-feedback-speed` - 在点击后 100ms 内提供视觉反馈（Apple HIG）
- `debounce-throttle` - 对高频事件（滚动、调整大小、输入）使用防抖/节流
- `offline-support` - 提供离线状态消息和基本降级方案（PWA / 移动端）
- `network-fallback` - 为慢速网络提供降级模式（低分辨率图片、更少动画）

### 4. 风格选择（高）

- `style-match` - 将风格匹配到产品类型（使用 `--design-system` 获取推荐）
- `consistency` - 在所有页面使用相同的风格
- `no-emoji-icons` - 使用 SVG 图标（Heroicons、Lucide），而非 emoji
- `color-palette-from-product` - 根据产品/行业选择调色板（搜索 `--domain color`）
- `effects-match-style` - 阴影、模糊、圆角与所选风格对齐（玻璃/扁平/黏土等）
- `platform-adaptive` - 尊重平台习惯（iOS HIG vs Material）：导航、控件、排版、动效
- `state-clarity` - 使悬停/按下/禁用状态在保持风格一致的同时视觉上可区分（Material 状态层）
- `elevation-consistent` - 对卡片、面板、模态框使用一致的层级/阴影比例；避免随机阴影值
- `dark-mode-pairing` - 同时设计亮色/深色变体以保持品牌、对比度和风格一致
- `icon-style-consistent` - 在整个产品中使用同一套图标/视觉语言（描边宽度、圆角）
- `system-controls` - 优先使用原生/系统控件而非完全自定义控件；仅在品牌需要时才自定义（Apple HIG）
- `blur-purpose` - 使用模糊来指示背景可关闭（模态框、面板），而非作为装饰（Apple HIG）
- `primary-action` - 每个屏幕应只有一个主要 CTA；次要操作在视觉上从属（Apple HIG）

### 5. 布局与响应式（高）

- `viewport-meta` - width=device-width initial-scale=1（绝不禁用缩放）
- `mobile-first` - 移动优先设计，然后向上扩展到平板和桌面
- `breakpoint-consistency` - 使用系统化的断点（例如 375 / 768 / 1024 / 1440）
- `readable-font-size` - 移动端最小 16px 正文字体（避免 iOS 自动缩放）
- `line-length-control` - 移动端每行 35-60 字符；桌面端 60-75 字符
- `horizontal-scroll` - 移动端无水平滚动；确保内容适合视口宽度
- `spacing-scale` - 使用 4pt/8dp 增量间距系统（Material Design）
- `touch-density` - 保持组件间距适合触摸：不拥挤，不造成误触
- `container-width` - 桌面端一致的最大宽度（max-w-6xl / 7xl）
- `z-index-management` - 定义分层 z-index 比例（例如 0 / 10 / 20 / 40 / 100 / 1000）
- `fixed-element-offset` - 固定导航栏/底部栏必须为下方内容保留安全内边距
- `scroll-behavior` - 避免嵌套滚动区域干扰主滚动体验
- `viewport-units` - 移动端优先使用 min-h-dvh 而非 100vh
- `orientation-support` - 保持布局在横屏模式下可读和可操作
- `content-priority` - 在移动端优先显示核心内容；折叠或隐藏次要内容
- `visual-hierarchy` - 通过大小、间距、对比度建立视觉层次——而非仅靠颜色

### 6. 排版与色彩（中）

- `line-height` - 正文字体行高使用 1.5-1.75
- `line-length` - 每行限制在 65-75 字符
- `font-pairing` - 匹配标题/正文字体的风格个性
- `font-scale` - 一致的字体比例（例如 12 14 16 18 24 32）
- `contrast-readability` - 浅色背景上使用深色文字（例如白色背景上的 slate-900）
- `text-styles-system` - 使用平台字体系统：iOS 11 Dynamic Type 样式 / Material 5 种类型角色（display、headline、title、body、label）（HIG、MD）
- `weight-hierarchy` - 使用字重强化层次结构：粗体标题（600-700）、常规正文（400）、中粗标签（500）（MD）
- `color-semantic` - 定义语义化颜色令牌（primary、secondary、error、surface、on-surface），不在组件中使用原始十六进制颜色（Material 色彩系统）
- `color-dark-mode` - 深色模式使用去饱和/较浅色调变体，而非反转颜色；分别测试对比度（HIG、MD）
- `color-accessible-pairs` - 前景/背景颜色对必须满足 4.5:1（AA）或 7:1（AAA）；使用工具验证（WCAG、MD）
- `color-not-decorative-only` - 功能性颜色（错误红、成功绿）必须包含图标/文本；避免仅靠颜色传达含义（HIG、MD）
- `truncation-strategy` - 优先使用换行而非截断；截断时使用省略号并通过工具提示/展开提供完整文本（Apple HIG）
- `letter-spacing` - 遵循各平台默认字间距；避免正文中使用紧凑字间距（HIG、MD）
- `number-tabular` - 数据列、价格和计时器使用等宽数字以防止布局偏移
- `whitespace-balance` - 有意使用空白区域来分组相关项和分隔不同部分；避免视觉杂乱（Apple HIG）

### 7. 动画（中）

- `duration-timing` - 微交互使用 150-300ms；复杂过渡 ≤400ms；避免 >500ms（MD）
- `transform-performance` - 仅使用 transform/opacity；避免动画化 width/height/top/left
- `loading-states` - 加载超过 300ms 时显示骨架屏或进度指示器
- `excessive-motion` - 每视图最多动画化 1-2 个关键元素
- `easing` - 进入使用 ease-out，退出使用 ease-in；避免 UI 过渡使用 linear
- `motion-meaning` - 每个动画必须表达因果关系，而不仅仅是装饰性的（Apple HIG）
- `state-transition` - 状态变化（悬停/激活/展开/折叠/模态框）应平滑过渡，不应跳跃
- `continuity` - 页面/屏幕过渡应保持空间连续性（共享元素、定向滑动）（Apple HIG）
- `parallax-subtle` - 谨慎使用视差效果；必须遵循 reduced-motion 且不应引起方向感迷失（Apple HIG）
- `spring-physics` - 优先使用弹簧/物理曲线而非 linear 或 cubic-bezier 以获得自然感受（Apple HIG 流畅动画）
- `exit-faster-than-enter` - 退出动画比进入动画短（约为进入时长的 60-70%），以保持响应感（MD 动效）
- `stagger-sequence` - 列表/网格项逐个进入时每项间隔 30-50ms；避免同时出现或过慢显示（MD）
- `shared-element-transition` - 使用共享元素/英雄过渡实现屏幕间的视觉连续性（MD、HIG）
- `interruptible` - 动画必须可中断；用户点击/手势立即取消正在进行的动画（Apple HIG）
- `no-blocking-animation` - 动画期间绝不能阻止用户输入；UI 必须保持可交互（Apple HIG）
- `fade-crossfade` - 同一容器内的内容替换使用交叉淡入淡出（MD）
- `scale-feedback` - 可点击卡片/按钮按下时轻微缩放（0.95-1.05）；释放时恢复（HIG、MD）
- `gesture-feedback` - 拖拽、滑动和捏合必须提供跟随手指的实时视觉响应（MD Motion）
- `hierarchy-motion` - 使用平移/缩放方向表达层级：从下方进入 = 更深层，向上退出 = 返回（MD）
- `motion-consistency` - 全局统一时长/缓动令牌；所有动画共享相同的节奏和感受
- `opacity-threshold` - 淡出元素不应停留在透明度 0.2 以下；要么完全消失，要么保持可见
- `modal-motion` - 模态框/面板应从其触发源动画进入（缩放+淡入或滑入）以提供空间上下文（HIG、MD）
- `navigation-direction` - 前进导航向左/向上动画；后退导航向右/向下动画——保持方向逻辑一致（HIG）
- `layout-shift-avoid` - 动画不得引起布局回流或 CLS；位置变化使用 transform

### 8. 表单与反馈（中）

- `input-labels` - 每个输入框配有可见标签（不仅是占位符）
- `error-placement` - 在相关字段下方显示错误
- `submit-feedback` - 提交时依次显示加载中、成功/失败状态
- `required-indicators` - 标记必填字段（例如星号）
- `empty-states` - 无内容时显示有帮助的消息和操作
- `toast-dismiss` - 3-5 秒自动关闭通知提示
- `confirmation-dialogs` - 执行破坏性操作前进行确认
- `input-helper-text` - 在复杂输入框下方提供持续的帮助文本，而不仅仅是占位符（Material Design）
- `disabled-states` - 禁用元素使用降低的不透明度（0.38-0.5）+ 光标变化 + 语义属性（MD）
- `progressive-disclosure` - 渐进式展示复杂选项；不要一开始就让用户感到不知所措（Apple HIG）
- `inline-validation` - 在失焦时验证（而非按键时）；仅在用户完成输入后显示错误（MD）
- `input-type-keyboard` - 使用语义化输入类型（email、tel、number）以触发正确的移动键盘（HIG、MD）
- `password-toggle` - 密码字段提供显示/隐藏切换按钮（MD）
- `autofill-support` - 使用 autocomplete / textContentType 属性以便系统自动填充（HIG、MD）
- `undo-support` - 允许撤销破坏性操作或批量操作（例如"撤销删除"通知）（Apple HIG）
- `success-feedback` - 通过简短的视觉反馈（勾号、通知、颜色闪烁）确认完成的操作（MD）
- `error-recovery` - 错误消息必须包含清晰的恢复路径（重试、编辑、帮助链接）（HIG、MD）
- `multi-step-progress` - 多步骤流程显示步骤指示器或进度条；允许返回导航（MD）
- `form-autosave` - 长表单应自动保存草稿，防止意外关闭导致数据丢失（Apple HIG）
- `sheet-dismiss-confirm` - 关闭含有未保存更改的面板/模态框时进行确认（Apple HIG）
- `error-clarity` - 错误消息必须说明原因 + 如何修复（不仅仅是"输入无效"）（HIG、MD）
- `field-grouping` - 逻辑分组相关字段（fieldset/legend 或视觉分组）（MD）
- `read-only-distinction` - 只读状态应在视觉和语义上与禁用状态不同（MD）
- `focus-management` - 提交错误后，自动聚焦第一个无效字段（WCAG、MD）
- `error-summary` - 多个错误时，在顶部显示汇总信息并链接到每个字段（WCAG）
- `touch-friendly-input` - 移动端输入框高度 ≥44px 以满足触摸目标要求（Apple HIG）
- `destructive-emphasis` - 破坏性操作使用语义化危险颜色（红色）并与主要操作视觉分离（HIG、MD）
- `toast-accessibility` - 通知提示不得抢夺焦点；使用 aria-live="polite" 供屏幕阅读器播报（WCAG）
- `aria-live-errors` - 表单错误使用 aria-live 区域或 role="alert" 通知屏幕阅读器（WCAG）
- `contrast-feedback` - 错误和成功状态颜色必须满足 4.5:1 对比度（WCAG、MD）
- `timeout-feedback` - 请求超时需显示清晰反馈并提供重试选项（MD）

### 9. 导航模式（高）

- `bottom-nav-limit` - 底部导航最多 5 项；使用带图标的标签（Material Design）
- `drawer-usage` - 使用抽屉/侧边栏作为次要导航，而非主要操作（Material Design）
- `back-behavior` - 返回导航必须可预测且一致；保留滚动位置/状态（Apple HIG、MD）
- `deep-linking` - 所有关键屏幕必须可通过深度链接/URL 访问以便分享和通知（Apple HIG、MD）
- `tab-bar-ios` - iOS：底部标签栏用于顶层导航（Apple HIG）
- `top-app-bar-android` - Android：顶部应用栏配合导航图标用于主要结构（Material Design）
- `nav-label-icon` - 导航项必须同时具有图标和文本标签；纯图标导航损害可发现性（MD）
- `nav-state-active` - 当前位置必须在导航中视觉高亮（颜色、字重、指示器）（HIG、MD）
- `nav-hierarchy` - 主导航（标签页/底部栏）与次要导航（抽屉/设置）必须清晰分离（MD）
- `modal-escape` - 模态框和面板必须提供清晰的关闭/取消操作；移动端支持向下滑动关闭（Apple HIG）
- `search-accessible` - 搜索必须易于访问（顶部栏或标签页）；提供最近/建议搜索词（MD）
- `breadcrumb-web` - Web：三级及以上层级使用面包屑导航辅助定位（MD）
- `state-preservation` - 返回时必须恢复先前的滚动位置、筛选状态和输入内容（HIG、MD）
- `gesture-nav-support` - 支持系统手势导航（iOS 滑动返回、Android 预测性返回）且不冲突（HIG、MD）
- `tab-badge` - 谨慎使用导航项徽章指示未读/待处理；用户访问后清除（HIG、MD）
- `overflow-menu` - 当操作超出可用空间时，使用溢出/更多菜单而非强行塞入（MD）
- `bottom-nav-top-level` - 底部导航仅用于顶层屏幕；绝不在其中嵌套子导航（MD）
- `adaptive-navigation` - 大屏幕（≥1024px）优先使用侧边栏；小屏幕使用底部/顶部导航（Material Adaptive）
- `back-stack-integrity` - 绝不静默重置导航栈或意外跳转回首页（HIG、MD）
- `navigation-consistency` - 导航位置在所有页面保持一致；不因页面类型改变
- `avoid-mixed-patterns` - 不在同一层级混用标签页 + 侧边栏 + 底部导航
- `modal-vs-navigation` - 模态框不得用于主要导航流程；它会打断用户路径（HIG）
- `focus-on-route-change` - 页面过渡后，将焦点移至主要内容区域供屏幕阅读器用户使用（WCAG）
- `persistent-nav` - 核心导航必须从深层页面也可访问；不在子流程中完全隐藏（HIG、MD）
- `destructive-nav-separation` - 危险操作（删除账户、退出登录）必须在视觉和空间上与普通导航项分离（HIG、MD）
- `empty-nav-state` - 当导航目标不可用时，解释原因而非静默隐藏（MD）

### 10. 图表与数据（低）

- `chart-type` - 匹配图表类型到数据类型（趋势→折线图、对比→柱状图、比例→饼图/环形图）
- `color-guidance` - 使用无障碍调色板；避免仅为色盲用户使用红/绿组合（WCAG、MD）
- `data-table` - 提供表格替代方案以支持无障碍；仅图表本身对屏幕阅读器不友好（WCAG）
- `pattern-texture` - 用图案、纹理或形状补充颜色，使数据无需颜色即可区分（WCAG、MD）
- `legend-visible` - 始终显示图例；放置在图表附近，而非分离在滚动下方（MD）
- `tooltip-on-interact` - 在悬停（Web）或点击（移动端）时提供工具提示/数据标签显示精确值（HIG、MD）
- `axis-labels` - 为坐标轴标注单位和可读刻度；避免移动端截断或旋转标签
- `responsive-chart` - 图表必须在小型屏幕上重新排列或简化（例如水平柱状图替代垂直柱状图、减少刻度）
- `empty-data-state` - 无数据时显示有意义的空状态（"暂无数据"+ 引导），而非空白图表（MD）
- `loading-chart` - 图表数据加载时使用骨架屏或 shimmer 占位；不显示空坐标轴框架
- `animation-optional` - 图表进入动画必须遵循 prefers-reduced-motion；数据应立即可读（HIG）
- `large-dataset` - 对 1000+ 数据点进行聚合或采样；提供向下钻取查看详情而非全部渲染（MD）
- `number-formatting` - 对坐标轴和标签上的数字、日期、货币使用区分区域设置的格式（HIG、MD）
- `touch-target-chart` - 交互式图表元素（数据点、扇区）必须有 ≥44pt 点击区域或触摸时扩展（Apple HIG）
- `no-pie-overuse` - 超过 5 个类别时避免使用饼图/环形图；改用柱状图提高清晰度
- `contrast-data` - 数据线/柱与背景对比度 ≥3:1；数据文本标签 ≥4.5:1（WCAG）
- `legend-interactive` - 图例应可点击以切换系列可见性（MD）
- `direct-labeling` - 对于小数据集，直接在图表上标注数值以减少视线移动
- `tooltip-keyboard` - 工具提示内容必须可通过键盘访问，而非仅依赖悬停（WCAG）
- `sortable-table` - 数据表必须支持排序，使用 aria-sort 指示当前排序状态（WCAG）
- `axis-readability` - 坐标轴刻度不得拥挤；保持可读间距，小屏幕自动跳过
- `data-density` - 限制每个图表的信息密度以避免认知过载；必要时拆分为多个图表
- `trend-emphasis` - 强调数据趋势而非装饰；避免遮盖数据的厚重渐变/阴影
- `gridline-subtle` - 网格线应为低对比度（例如 gray-200），不与数据竞争
- `focusable-elements` - 交互式图表元素（数据点、柱、扇区）必须可通过键盘导航（WCAG）
- `screen-reader-summary` - 为屏幕阅读器提供描述图表关键洞察的文本摘要或 aria-label（WCAG）
- `error-state-chart` - 数据加载失败必须显示错误消息并提供重试操作，而非显示损坏/空图表
- `export-option` - 数据密集型产品提供图表数据的 CSV/图片导出
- `drill-down-consistency` - 向下钻取交互必须保持清晰的返回路径和层级面包屑
- `time-scale-clarity` - 时间序列图表必须清晰标注时间粒度（天/周/月）并允许切换

## 如何使用

使用下方的 CLI 工具搜索特定域。

---

## 前置条件

检查是否安装了 Python：

```bash
python3 --version || python --version
```

如果未安装 Python，请根据用户操作系统安装：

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

当用户请求以下任何内容时使用本技能：

| 场景 | 触发示例 | 从何处开始 |
|----------|-----------------|------------|
| **新项目 / 新页面** | "构建一个落地页"、"构建一个仪表盘" | 步骤 1 → 步骤 2（设计系统） |
| **新组件** | "创建一个定价卡片"、"添加一个模态框" | 步骤 3（域搜索：style、ux） |
| **选择风格 / 颜色 / 字体** | "什么风格适合金融科技应用？"、"推荐调色板" | 步骤 2（设计系统） |
| **审查现有 UI** | "审查此页面的 UX 问题"、"检查无障碍性" | 上方快速参考清单 |
| **修复 UI 错误** | "按钮悬停失效"、"加载时布局偏移" | 快速参考 → 相关章节 |
| **改进 / 优化** | "让这个更快"、"改善移动体验" | 步骤 3（域搜索：ux、react） |
| **实现深色模式** | "添加深色模式支持" | 步骤 3（域：style "dark mode"） |
| **添加图表 / 数据可视化** | "添加分析仪表盘图表" | 步骤 3（域：chart） |
| **技术栈最佳实践** | "React 性能优化"、"SwiftUI 导航" | 步骤 4（技术栈搜索） |

按以下工作流程操作：

### 步骤 1：分析用户需求

从用户请求中提取关键信息：
- **产品类型**：娱乐（社交、视频、音乐、游戏）、工具（扫描仪、编辑器、转换器）、生产力（任务管理器、备忘录、日历）或混合型
- **目标受众**：C 端消费者用户；考虑年龄组、使用场景（通勤、休闲、工作）
- **风格关键词**：趣味、活力、极简、深色模式、内容优先、沉浸式等
- **技术栈**：React Native（此项目唯一技术栈）

### 步骤 2：生成设计系统（必需）

**始终以 `--design-system` 开始**，获取带有推理的全面推荐：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "Project Name"]
```

此命令：
1. 并行搜索多个域（product、style、color、landing、typography）
2. 应用 `ui-reasoning.csv` 中的推理规则选择最佳匹配
3. 返回完整设计系统：模式、风格、颜色、排版、效果
4. 包含应避免的反模式

**示例：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 步骤 2b：持久化设计系统（主文件 + 覆盖模式）

要保存设计系统以便 **跨会话分层检索**，添加 `--persist`：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name"
```

这将创建：
- `design-system/MASTER.md` — 包含所有设计规则的全局真相源
- `design-system/pages/` — 存储页面特定覆盖的文件夹

**带页面特定覆盖：**
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" --page "dashboard"
```

这还将创建：
- `design-system/pages/dashboard.md` — 页面特定与主文件的偏差

**分层检索的工作方式：**
1. 构建特定页面时（例如"结账"），首先检查 `design-system/pages/checkout.md`
2. 如果页面文件存在，其规则 **覆盖** 主文件
3. 如果不存在，则仅使用 `design-system/MASTER.md`

**上下文感知的检索提示：**
```
我正在构建 [页面名称] 页面。请读取 design-system/MASTER.md。
同时检查 design-system/pages/[page-name].md 是否存在。
如果页面文件存在，优先使用其规则。
如果不存在，则仅使用主规则。
现在，生成代码...
```

### 步骤 3：补充详细搜索（按需）

获得设计系统后，使用域搜索获取额外详情：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
```

**何时使用详细搜索：**

| 需求 | 域 | 示例 |
|------|--------|---------|
| 产品类型模式 | `product` | `--domain product "entertainment social"` |
| 更多风格选项 | `style` | `--domain style "glassmorphism dark"` |
| 调色板 | `color` | `--domain color "entertainment vibrant"` |
| 字体配对 | `typography` | `--domain typography "playful modern"` |
| 图表推荐 | `chart` | `--domain chart "real-time dashboard"` |
| UX 最佳实践 | `ux` | `--domain ux "animation accessibility"` |
| 替代字体 | `typography` | `--domain typography "elegant luxury"` |
| 单个 Google 字体 | `google-fonts` | `--domain google-fonts "sans serif popular variable"` |
| 落地页结构 | `landing` | `--domain landing "hero social-proof"` |
| React Native 性能 | `react` | `--domain react "rerender memo list"` |
| 应用界面无障碍 | `web` | `--domain web "accessibilityLabel touch safe-areas"` |
| AI 提示 / CSS 关键词 | `prompt` | `--domain prompt "minimalism"` |

### 步骤 4：技术栈指南（React Native）

获取 React Native 实现相关的特定最佳实践：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack react-native
```

---

## 搜索参考

### 可用域

| 域 | 用途 | 示例关键词 |
|--------|---------|------------------|
| `product` | 产品类型推荐 | SaaS、电子商务、作品集、医疗健康、美容、服务 |
| `style` | UI 风格、颜色、效果 | 玻璃拟态、极简主义、深色模式、粗野主义 |
| `typography` | 字体配对、Google 字体 | 优雅、趣味、专业、现代 |
| `color` | 按产品类型的调色板 | saas、ecommerce、healthcare、beauty、fintech、service |
| `landing` | 页面结构、CTA 策略 | 首屏、首屏中心型、用户评价、定价、社交证明 |
| `chart` | 图表类型、库推荐 | 趋势、对比、时间线、漏斗、饼图 |
| `ux` | 最佳实践、反模式 | 动画、无障碍、z-index、加载 |
| `google-fonts` | 单个 Google 字体查询 | 无衬线、等宽、日文、可变字体、热门 |
| `react` | React/Next.js 性能 | 瀑布流、打包、Suspense、memo、重渲染、缓存 |
| `web` | 应用界面指南（iOS/Android/React Native） | accessibilityLabel、触摸目标、安全区域、Dynamic Type |
| `prompt` | AI 提示、CSS 关键词 | （风格名称） |

### 可用技术栈

| 技术栈 | 重点 |
|-------|-------|
| `react-native` | 组件、导航、列表 |

---

## 示例工作流程

**用户请求：** "制作一个 AI 搜索首页。"

### 步骤 1：分析需求
- 产品类型：工具（AI 搜索引擎）
- 目标受众：寻求快速、智能搜索的 C 端用户
- 风格关键词：现代、极简、内容优先、深色模式
- 技术栈：React Native

### 步骤 2：生成设计系统（必需）

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "AI search tool modern minimal" --design-system -p "AI Search"
```

**输出：** 包含模式、风格、颜色、排版、效果和反模式的完整设计系统。

### 步骤 3：补充详细搜索（按需）

```bash
# 获取现代工具产品的风格选项
python3 skills/ui-ux-pro-max/scripts/search.py "minimalism dark mode" --domain style

# 获取搜索交互和加载的 UX 最佳实践
python3 skills/ui-ux-pro-max/scripts/search.py "search loading animation" --domain ux
```

### 步骤 4：技术栈指南

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "list performance navigation" --stack react-native
```

**然后：** 综合设计系统 + 详细搜索并实现设计。

---

## 输出格式

`--design-system` 标志支持两种输出格式：

```bash
# ASCII 框（默认）- 最适合终端显示
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system

# Markdown - 最适合文档
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system -f markdown
```

---

## 获取更好结果的技巧

### 查询策略

- 使用 **多维度关键词**——组合产品 + 行业 + 调性 + 密度：`"entertainment social vibrant content-dense"` 而不仅仅是 `"app"`
- 为同一需求尝试不同关键词：`"playful neon"` → `"vibrant dark"` → `"content-first minimal"`
- 先使用 `--design-system` 获取完整推荐，再使用 `--domain` 深入探索任何不确定的维度
- 始终添加 `--stack react-native` 获取实现特定指导

### 常见卡点

| 问题 | 解决方法 |
|---------|------------|
| 无法决定风格/颜色 | 使用不同关键词重新运行 `--design-system` |
| 深色模式对比度问题 | 快速参考 §6：`color-dark-mode` + `color-accessible-pairs` |
| 动画感觉不自然 | 快速参考 §7：`spring-physics` + `easing` + `exit-faster-than-enter` |
| 表单 UX 较差 | 快速参考 §8：`inline-validation` + `error-clarity` + `focus-management` |
| 导航感觉混乱 | 快速参考 §9：`nav-hierarchy` + `bottom-nav-limit` + `back-behavior` |
| 布局在小屏幕上断裂 | 快速参考 §5：`mobile-first` + `breakpoint-consistency` |
| 性能 / 卡顿 | 快速参考 §3：`virtualize-lists` + `main-thread-budget` + `debounce-throttle` |

### 交付前检查清单

- 实现前运行 `--domain ux "animation accessibility z-index loading"` 作为 UX 验证
- 最后审查时过一遍快速参考 **§1-§3**（关键 + 高优先级）
- 在 375px（小屏手机）和横屏方向下测试
- 在启用 **reduced-motion** 和 **Dynamic Type** 最大尺寸下验证行为
- 独立检查深色模式对比度（不要假设亮色模式的值适用）
- 确认所有触摸目标 ≥44pt 且没有内容隐藏在安全区域后面

---

## 专业 UI 通用规则

以下是被忽略的常见问题，导致 UI 看起来不专业：
范围声明：以下规则适用于应用 UI（iOS/Android/React Native/Flutter），而非桌面 Web 交互模式。

### 图标与视觉元素

| 规则 | 标准 | 避免 | 为什么重要 |
|------|----------|--------|----------------|
| **不使用 Emoji 作为结构性图标** | 使用矢量图标（例如 Lucide、react-native-vector-icons、@expo/vector-icons）。 | 使用 emoji（🎨 🚀 ⚙️）用于导航、设置或系统控件。 | Emoji 依赖字体、跨平台不一致，且无法通过设计令牌控制。 |
| **仅使用矢量资源** | 使用 SVG 或平台矢量图标，可清晰缩放并支持主题化。 | 会模糊或像素化的光栅 PNG 图标。 | 确保可扩展性、清晰渲染以及深色/亮色模式适配。 |
| **稳定的交互状态** | 按下状态使用颜色、透明度或层级变化，不改变布局边界。 | 改变布局的变换导致周围内容移动或引起视觉抖动。 | 防止不稳定交互，保持移动端的流畅动效和感知质量。 |
| **正确的品牌标志** | 使用官方品牌资源并遵循其使用指南（间距、颜色、留白空间）。 | 猜测标志路径、非官方重新着色或修改比例。 | 防止品牌误用，确保法律/平台合规。 |
| **一致的图标尺寸** | 将图标大小定义为设计令牌（例如 icon-sm、icon-md = 24pt、icon-lg）。 | 混用随意值如 20pt / 24pt / 28pt。 | 保持界面的节奏感和视觉层次。 |
| **描边一致性** | 在同一视觉层内使用一致的描边宽度（例如 1.5px 或 2px）。 | 随意混用粗细不同的描边风格。 | 不一致的描边降低感知精致度和整体协调性。 |
| **填充与轮廓规范** | 每个层级级别使用一种图标风格。 | 在同一层级级别混用填充和轮廓图标。 | 保持语义清晰和风格连贯。 |
| **触摸目标最小值** | 最小 44×44pt 交互区域（图标更小时使用 hitSlop）。 | 小图标未扩展点击区域。 | 满足无障碍和平台可用性标准。 |
| **图标对齐** | 将图标与文本基线对齐并保持一致的内边距。 | 图标不对齐或周围间距不一致。 | 防止微妙视觉不平衡，降低感知质量。 |
| **图标对比度** | 遵循 WCAG 对比度标准：小元素 4.5:1，较大 UI 图形最低 3:1。 | 低对比度图标与背景融合。 | 确保亮色和深色模式下的无障碍性。 |


### 交互（应用）

| 规则 | 应该 | 不应该 |
|------|----|----- |
| **点击反馈** | 在 80-150ms 内提供清晰的按下反馈（波纹/透明度/层级变化） | 点击时无视觉响应 |
| **动画时机** | 微交互保持在 150-300ms 左右，使用平台原生缓动函数 | 瞬间过渡或慢速动画（>500ms） |
| **无障碍焦点** | 确保屏幕阅读器焦点顺序与视觉顺序一致，标签具有描述性 | 未标记的控件或混乱的焦点遍历 |
| **禁用状态清晰度** | 使用禁用语义（`disabled`/原生禁用属性）、降低视觉强调、无点击操作 | 看起来可点击但无反应的控件 |
| **触摸目标最小值** | 点击区域 >=44x44pt（iOS）或 >=48x48dp（Android），图标较小时扩展点击区域 | 微小触摸目标或无内边距的纯图标点击区域 |
| **手势冲突预防** | 每区域保留一个主要手势，避免嵌套点击/拖拽冲突 | 手势重叠导致误操作 |
| **语义化原生控件** | 优先使用原生交互原语（`Button`、`Pressable`、平台等效组件）并带有适当的无障碍角色 | 不使用语义的通用容器作为主要控件 |

### 亮色/深色模式对比度

| 规则 | 应该 | 不应该 |
|------|----|----- |
| **表面可读性（亮色）** | 保持卡片/表面与背景清晰分离，使用足够的透明度/层级 | 过于透明的表面模糊了层次结构 |
| **文本对比度（亮色）** | 保持正文文本对比度 >=4.5:1，相对于浅色表面 | 低对比度的灰色正文文本 |
| **文本对比度（深色）** | 保持主要文本对比度 >=4.5:1，次要文本 >=3:1，基于深色表面 | 深色模式文本与背景融合 |
| **边框和分隔线可见性** | 确保分隔线在两种主题下均可见（不只亮色模式） | 特定主题的边框在一种模式下消失 |
| **状态对比度一致性** | 使按下/聚焦/禁用状态在亮色和深色主题下同样可区分 | 仅为一个主题定义交互状态 |
| **令牌驱动主题化** | 使用语义化颜色令牌跨应用表面/文本/图标映射到各主题 | 每个屏幕硬编码的十六进制值 |
| **遮罩和模态框可读性** | 使用足够强的模态遮罩来隔离前景内容（通常 40-60% 黑色） | 遮罩太弱，背景视觉上与前景竞争 |

### 布局与间距

| 规则 | 应该 | 不应该 |
|------|----|----- |
| **安全区域合规** | 为所有固定头部、标签栏和 CTA 栏尊重顶部/底部安全区域 | 将固定 UI 放置在刘海、状态栏或手势区域下 |
| **系统栏间距** | 为状态/导航栏和手势 Home 指示器添加间距 | 让可点击内容与操作系统 UI 元素碰撞 |
| **一致的内容宽度** | 按设备类别（手机/平板）保持可预测的内容宽度 | 屏幕之间混用随意宽度 |
| **8dp 间距节奏** | 使用一致的 4/8dp 间距系统用于内边距/间距/区块间距 | 无节奏的随机间距增量 |
| **可读文本度量** | 在大屏设备上保持长文本可读（避免平板上边缘到边缘的段落） | 全宽长文本损害可读性 |
| **区块间距层级** | 按层级定义清晰的垂直节奏层级（例如 16/24/32/48） | 相似 UI 层级使用不一致的间距 |
| **按断点自适应边距** | 在更宽的宽度和横屏模式下增加水平内边距 | 所有设备尺寸/方向使用相同的窄边距 |
| **滚动与固定元素共存** | 添加底部/顶部内容内边距，使列表不被固定栏遮挡 | 滚动内容被粘性头部/底部遮挡 |

---

## 交付前检查清单

在交付 UI 代码前，验证以下项目：
范围声明：此清单适用于应用 UI（iOS/Android/React Native/Flutter）。

### 视觉质量
- [ ] 未使用 emoji 作为图标（使用 SVG 替代）
- [ ] 所有图标来自一致的图标族和风格
- [ ] 使用官方品牌资源，比例和留白空间正确
- [ ] 按下状态视觉效果不改变布局边界或引起抖动
- [ ] 语义化主题令牌使用一致（无临时的每屏幕硬编码颜色）

### 交互
- [ ] 所有可点击元素提供清晰的按下反馈（波纹/透明度/层级变化）
- [ ] 触摸目标满足最小尺寸（>=44x44pt iOS、>=48x48dp Android）
- [ ] 微交互时机保持在 150-300ms 范围内，使用原生感受的缓动函数
- [ ] 禁用状态视觉清晰且不可交互
- [ ] 屏幕阅读器焦点顺序与视觉顺序一致，交互标签具有描述性
- [ ] 手势区域避免嵌套/冲突交互（点击/拖拽/返回滑动冲突）

### 亮色/深色模式
- [ ] 主要文本对比度 >=4.5:1，亮色和深色模式下均满足
- [ ] 次要文本对比度 >=3:1，亮色和深色模式下均满足
- [ ] 分隔线/边框和交互状态在两种模式下均可区分
- [ ] 模态框/抽屉遮罩透明度足够强以保持前景可读性（通常 40-60% 黑色）
- [ ] 交付前两种主题均已测试（而非从单一主题推断）

### 布局
- [ ] 头部、标签栏和底部 CTA 栏尊重安全区域
- [ ] 滚动内容未被固定/粘性栏遮挡
- [ ] 在小型手机、大型手机和平板（竖屏 + 横屏）上验证
- [ ] 水平内边距/边距根据设备尺寸和方向正确适配
- [ ] 组件、区块和页面层级均保持 4/8dp 间距节奏
- [ ] 大屏设备上长文本度量保持可读（无边缘到边缘段落）

### 无障碍
- [ ] 所有有意义的图像/图标具有无障碍标签
- [ ] 表单字段有标签、提示和清晰的错误消息
- [ ] 颜色不是唯一指示器
- [ ] 支持 reduced motion 和动态文本大小，布局不损坏
- [ ] 无障碍特征/角色/状态（selected、disabled、expanded）正确播报
