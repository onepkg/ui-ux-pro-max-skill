## 何时使用

当任务涉及 **UI 结构、视觉设计决策、交互模式或用户体验质量控制** 时，应使用此 Skill。

### 必须使用

在以下情况必须调用此 Skill：

- 设计新的页面（Landing Page、Dashboard、Admin、SaaS、Mobile App）
- 创建或重构 UI 组件（按钮、弹窗、表单、表格、图表等）
- 选择配色方案、字体系统、间距规范或布局体系
- 审查 UI 代码的用户体验、可访问性或视觉一致性
- 实现导航结构、动效或响应式行为
- 做产品层级的设计决策（风格、信息层级、品牌表达）
- 提升界面的感知质量、清晰度或可用性

### 建议使用

在以下情况建议使用此 Skill：

- UI 看起来"不够专业"，但原因不明确
- 收到可用性或体验方面的反馈
- 准备上线前的 UI 质量优化
- 需要对齐跨平台设计（Web / iOS / Android）
- 构建设计系统或可复用组件库

### 无需使用

在以下情况无需使用此 Skill：

- 纯后端逻辑开发
- 仅涉及 API 或数据库设计
- 与界面无关的性能优化
- 基础设施或 DevOps 工作
- 非视觉类脚本或自动化任务

**判断准则**：如果任务会改变某个功能 **看起来如何、使用起来如何、如何运动或如何被交互**，就应该使用此 Skill。

## 按优先级分类的规则

*供人工/AI 查阅：按 1→10 决定先关注哪类规则；需要细则时用 `--domain <Domain>` 查询。脚本不读取本表。*

| 优先级 | 类别 | 影响程度 | 领域 | 关键检查项（必须满足） | 反模式（避免） |
|----------|----------|--------|--------|------------------------|------------------------|
| 1 | 无障碍 | CRITICAL | `ux` | 对比度 4.5:1、替代文本、键盘导航、ARIA 标签 | 移除焦点环、仅图标按钮无标签 |
| 2 | 触摸与交互 | CRITICAL | `ux` | 最小尺寸 44×44px、8px+ 间距、加载反馈 | 仅依赖悬停、瞬间状态变化（0ms）|
| 3 | 性能 | HIGH | `ux` | WebP/AVIF、懒加载、预留空间（CLS &lt; 0.1）| 布局抖动、累积布局偏移 |
| 4 | 风格选择 | HIGH | `style`, `product` | 匹配产品类型、一致性、SVG 图标（不使用 emoji）| 随机混搭扁平与拟物风格、用 emoji 当图标 |
| 5 | 布局与响应式 | HIGH | `ux` | 移动优先断点、Viewport meta、无水平滚动 | 水平滚动、固定 px 容器宽度、禁用缩放 |
| 6 | 排版与色彩 | MEDIUM | `typography`, `color` | 基准 16px、行高 1.5、语义化色彩 Token | 正文小于 12px、灰底灰字、组件中使用原始 hex |
| 7 | 动画 | MEDIUM | `ux` | 时长 150–300ms、动效传达含义、空间连续性 | 纯装饰性动画、对宽/高做动画、不支持 reduced-motion |
| 8 | 表单与反馈 | MEDIUM | `ux` | 可见标签、字段旁错误提示、辅助文本、渐进式展示 | 仅占位符作标签、错误仅在顶部、一次性展示过多信息 |
| 9 | 导航模式 | HIGH | `ux` | 可预测的返回、底部导航≤5个、深度链接 | 导航过载、返回行为异常、无深度链接 |
| 10 | 图表与数据 | LOW | `chart` | 图例、工具提示、无障碍色彩 | 仅依靠颜色传达信息 |

## 快速参考

### 1. 无障碍（关键）

- `color-contrast` - 普通文本最低 4.5:1 对比度（大文本 3:1）；参考 Material Design
- `focus-states` - 交互元素上可见的焦点环（2–4px；参考 Apple HIG、MD）
- `alt-text` - 为有意义的图片提供描述性替代文本
- `aria-labels` - 图标按钮使用 aria-label；原生应用使用 accessibilityLabel（Apple HIG）
- `keyboard-nav` - Tab 顺序与视觉顺序一致；完整键盘支持（Apple HIG）
- `form-labels` - 使用带 for 属性的 label 标签
- `skip-links` - 为键盘用户提供跳转到主要内容的链接
- `heading-hierarchy` - 顺序使用 h1→h6，不跳级
- `color-not-only` - 不要仅靠颜色传递信息（添加图标/文字）
- `dynamic-type` - 支持系统文本缩放；文本增长时避免截断（Apple Dynamic Type、MD）
- `reduced-motion` - 尊重 prefers-reduced-motion；在用户要求时减少/禁用动画（Apple Reduced Motion API、MD）
- `voiceover-sr` - 有意义的 accessibilityLabel/accessibilityHint；为 VoiceOver/屏幕阅读器提供合逻辑的阅读顺序（Apple HIG、MD）
- `escape-routes` - 在弹窗和多步骤流程中提供取消/返回（Apple HIG）
- `keyboard-shortcuts` - 保留系统和无障碍快捷键；为拖放操作提供键盘替代方案（Apple HIG）

### 2. 触摸与交互（关键）

- `touch-target-size` - 最小 44×44pt（Apple）/ 48×48dp（Material）；必要时将点击区域扩展到视觉边界之外
- `touch-spacing` - 触摸目标之间至少 8px/8dp 间距（Apple HIG、MD）
- `hover-vs-tap` - 主要交互使用点击/触摸；不要仅依赖悬停
- `loading-buttons` - 异步操作期间禁用按钮；显示旋转指示器或进度条
- `error-feedback` - 在问题附近显示清晰的错误信息
- `cursor-pointer` - 为可点击元素添加 cursor-pointer（Web）
- `gesture-conflicts` - 避免在主内容上使用水平滑动；优先使用垂直滚动
- `tap-delay` - 使用 touch-action: manipulation 减少 300ms 延迟（Web）
- `standard-gestures` - 一致地使用平台标准手势；不要重新定义（例如返回滑动、双指缩放）（Apple HIG）
- `system-gestures` - 不要阻止系统手势（控制中心、返回滑动等）（Apple HIG）
- `press-feedback` - 按下时提供视觉反馈（波纹/高亮；MD 状态层）
- `haptic-feedback` - 在确认和重要操作时使用触觉反馈；避免过度使用（Apple HIG）
- `gesture-alternative` - 不要仅依赖手势交互；关键操作始终提供可见控件
- `safe-area-awareness` - 将主要触摸目标远离刘海、灵动岛、手势条和屏幕边缘
- `no-precision-required` - 避免要求在小图标或细边缘上精确点击
- `swipe-clarity` - 滑动操作必须显示清晰的示意或提示（箭头、标签、教程）
- `drag-threshold` - 使用移动阈值再开始拖拽，避免意外拖拽

### 3. 性能（高）

- `image-optimization` - 使用 WebP/AVIF、响应式图片（srcset/sizes）、懒加载非关键资源
- `image-dimension` - 声明 width/height 或使用 aspect-ratio 防止布局偏移（Core Web Vitals：CLS）
- `font-loading` - 使用 font-display: swap/optional 避免不可见文本（FOIT）；预留空间减少布局偏移（MD）
- `font-preload` - 仅预加载关键字体；避免在每个变体上过度使用 preload
- `critical-css` - 优先加载首屏 CSS（内联关键 CSS 或提前加载的样式表）
- `lazy-loading` - 通过动态导入/路由级拆分懒加载非首屏组件
- `bundle-splitting` - 按路由/功能拆分代码（React Suspense / Next.js dynamic），减少初始加载和 TTI
- `third-party-scripts` - 异步/延迟加载第三方脚本；审计并移除不必要的脚本（MD）
- `reduce-reflows` - 避免频繁布局读写；批量执行 DOM 读取再写入
- `content-jumping` - 为异步内容预留空间以避免布局跳动（Core Web Vitals：CLS）
- `lazy-load-below-fold` - 对首屏下方的图片和重型媒体使用 loading="lazy"
- `virtualize-lists` - 对 50 项以上的列表进行虚拟化，提高内存效率和滚动性能
- `main-thread-budget` - 每帧工作保持在 ~16ms 以下以实现 60fps；将重任务移出主线程（HIG、MD）
- `progressive-loading` - 对于超过 1s 的操作，使用骨架屏/闪烁占位符替代长时间阻塞的旋转器（Apple HIG）
- `input-latency` - 点击/滚动的输入延迟保持在 ~100ms 以下（Material 响应标准）
- `tap-feedback-speed` - 在点击后 100ms 内提供视觉反馈（Apple HIG）
- `debounce-throttle` - 对高频事件使用防抖/节流（滚动、调整大小、输入）
- `offline-support` - 提供离线状态提示和基本降级方案（PWA / 移动端）
- `network-fallback` - 为慢速网络提供降级模式（低分辨率图片、更少动画）

### 4. 风格选择（高）

- `style-match` - 根据产品类型匹配风格（使用 `--design-system` 获取建议）
- `consistency` - 在所有页面使用相同风格
- `no-emoji-icons` - 使用 SVG 图标（Heroicons、Lucide），不要用 emoji
- `color-palette-from-product` - 根据产品/行业选择调色板（搜索 `--domain color`）
- `effects-match-style` - 阴影、模糊、圆角与所选风格一致（玻璃态/扁平/泥塑等）
- `platform-adaptive` - 尊重平台习惯（iOS HIG vs Material）：导航、控件、排版、动效
- `state-clarity` - 使悬停/按下/禁用状态在视觉上可区分，同时保持风格一致（Material 状态层）
- `elevation-consistent` - 对卡片、面板、弹窗使用一致的层级/阴影体系；避免随机阴影值
- `dark-mode-pairing` - 同时设计浅色/深色变体，保持品牌、对比度和风格一致
- `icon-style-consistent` - 在整个产品中使用同一套图标/视觉语言（描边宽度、圆角半径）
- `system-controls` - 优先使用原生/系统控件而非完全自定义；仅在品牌需要时自定义（Apple HIG）
- `blur-purpose` - 使用模糊表示背景可关闭（弹窗、面板），而非作为装饰（Apple HIG）
- `primary-action` - 每个屏幕应只有一个主要 CTA；次要操作在视觉上从属（Apple HIG）

### 5. 布局与响应式（高）

- `viewport-meta` - width=device-width initial-scale=1（绝不禁用缩放）
- `mobile-first` - 移动端优先设计，然后扩展至平板和桌面
- `breakpoint-consistency` - 使用系统化的断点（例如 375 / 768 / 1024 / 1440）
- `readable-font-size` - 移动端正文最小 16px（避免 iOS 自动缩放）
- `line-length-control` - 移动端每行 35–60 字符；桌面端 60–75 字符
- `horizontal-scroll` - 移动端无水平滚动；确保内容适配视口宽度
- `spacing-scale` - 使用 4pt/8dp 递增间距系统（Material Design）
- `touch-density` - 保持组件间距适合触摸：不拥挤，不导致误触
- `container-width` - 桌面端保持一致的最大宽度（max-w-6xl / 7xl）
- `z-index-management` - 定义分层 z-index 体系（例如 0 / 10 / 20 / 40 / 100 / 1000）
- `fixed-element-offset` - 固定导航栏/底部栏必须为下层内容预留安全内边距
- `scroll-behavior` - 避免嵌套滚动区域干扰主滚动体验
- `viewport-units` - 移动端优先使用 min-h-dvh 而非 100vh
- `orientation-support` - 确保布局在横屏模式下可读可操作
- `content-priority` - 移动端优先展示核心内容；折叠或隐藏次要内容
- `visual-hierarchy` - 通过大小、间距、对比度建立层级——而非仅靠颜色

### 6. 排版与色彩（中）

- `line-height` - 正文使用 1.5-1.75 行高
- `line-length` - 每行限制在 65-75 字符
- `font-pairing` - 匹配标题/正文字体风格
- `font-scale` - 一致的字体层级（例如 12 14 16 18 24 32）
- `contrast-readability` - 浅色背景上使用深色文本（例如白色背景上 slate-900）
- `text-styles-system` - 使用平台文字系统：iOS 11 Dynamic Type 样式 / Material 5 种文字角色（display、headline、title、body、label）（HIG、MD）
- `weight-hierarchy` - 使用字重加强层级：粗体标题（600–700）、常规正文（400）、中等标签（500）（MD）
- `color-semantic` - 定义语义化色彩 Token（primary、secondary、error、surface、on-surface），不在组件中使用原始 hex（Material 色彩系统）
- `color-dark-mode` - 深色模式使用去饱和/更浅的色调变体，而非反转颜色；单独测试对比度（HIG、MD）
- `color-accessible-pairs` - 前景/背景组合必须达到 4.5:1（AA）或 7:1（AAA）；使用工具验证（WCAG、MD）
- `color-not-decorative-only` - 功能性色彩（错误红、成功绿）必须包含图标/文字；避免仅靠颜色表达含义（HIG、MD）
- `truncation-strategy` - 优先换行而非截断；截断时使用省略号并通过工具提示/展开提供完整文本（Apple HIG）
- `letter-spacing` - 尊重各平台的默认字间距；避免正文文字过紧（HIG、MD）
- `number-tabular` - 在数据列、价格和计时器中使用表格/等宽数字，防止布局偏移
- `whitespace-balance` - 有意识地使用空白对相关项分组、分隔区块；避免视觉杂乱（Apple HIG）

### 7. 动画（中）

- `duration-timing` - 微交互使用 150–300ms；复杂过渡 ≤400ms；避免超过 500ms（MD）
- `transform-performance` - 仅使用 transform/opacity；避免对 width/height/top/left 做动画
- `loading-states` - 加载超过 300ms 时显示骨架屏或进度指示器
- `excessive-motion` - 每个视图最多对 1-2 个关键元素做动画
- `easing` - 进入使用 ease-out，退出使用 ease-in；UI 过渡避免使用 linear
- `motion-meaning` - 每个动画必须体现因果关联，而非仅为装饰（Apple HIG）
- `state-transition` - 状态变化（悬停/激活/展开/折叠/弹窗）应平滑动画，而非突然切换
- `continuity` - 页面/屏幕过渡应保持空间连续性（共享元素、定向滑动）（Apple HIG）
- `parallax-subtle` - 谨慎使用视差效果；必须尊重 reduced-motion 并不引起迷失方向（Apple HIG）
- `spring-physics` - 优先使用弹簧/物理曲线而非 linear 或 cubic-bezier 以获得自然感（Apple HIG 流畅动画）
- `exit-faster-than-enter` - 退出动画比进入更短（约为进入时长的 60–70%），以营造响应感（MD 动效）
- `stagger-sequence` - 列表/网格项入场错开 30–50ms；避免同时显示或过慢展现（MD）
- `shared-element-transition` - 使用共享元素/英雄过渡实现屏幕间的视觉连续性（MD、HIG）
- `interruptible` - 动画必须可中断；用户的点击/手势应立即取消正在进行的动画（Apple HIG）
- `no-blocking-animation` - 动画期间绝不要阻塞用户输入；UI 必须保持交互（Apple HIG）
- `fade-crossfade` - 同一容器内的内容替换使用交叉淡入淡出（MD）
- `scale-feedback` - 可点击的卡片/按钮按下时轻微缩放（0.95–1.05）；释放时恢复（HIG、MD）
- `gesture-feedback` - 拖拽、滑动和双指操作必须提供跟踪手指的实时视觉响应（MD Motion）
- `hierarchy-motion` - 使用平移/缩放方向表达层级：从下方进入=更深层，向上退出=返回（MD）
- `motion-consistency` - 全局统一时长/缓动 Token；所有动画共享相同的节奏和感觉
- `opacity-threshold` - 淡出元素不应在不透明度 0.2 以下徘徊；要么完全淡出，要么保持可见
- `modal-motion` - 弹窗/面板应从触发源处动画出现（缩放+淡入或滑入），以保留空间上下文（HIG、MD）
- `navigation-direction` - 前进导航向左/上动画；后退向右/下动画——保持方向逻辑一致（HIG）
- `layout-shift-avoid` - 动画不得引起布局回流或 CLS；位置变化使用 transform

### 8. 表单与反馈（中）

- `input-labels` - 每个输入框有可见标签（不仅靠占位符）
- `error-placement` - 在相关字段下方显示错误
- `submit-feedback` - 提交时显示加载，随后显示成功/失败状态
- `required-indicators` - 标记必填字段（例如星号）
- `empty-states` - 无内容时显示有用提示和操作
- `toast-dismiss` - 提示 3-5 秒后自动消失
- `confirmation-dialogs` - 破坏性操作前需确认
- `input-helper-text` - 在复杂输入框下方提供持续显示的辅助文本，而非仅占位符（Material Design）
- `disabled-states` - 禁用元素使用降低的不透明度（0.38–0.5）+ 光标变化 + 语义属性（MD）
- `progressive-disclosure` - 逐步展示复杂选项；不要一次性让用户不知所措（Apple HIG）
- `inline-validation` - 在失焦时验证（而非按键时）；仅在用户完成输入后显示错误（MD）
- `input-type-keyboard` - 使用语义化输入类型（email、tel、number）以触发正确的移动键盘（HIG、MD）
- `password-toggle` - 为密码字段提供显示/隐藏切换（MD）
- `autofill-support` - 使用 autocomplete / textContentType 属性，让系统能够自动填充（HIG、MD）
- `undo-support` - 允许撤销破坏性或批量操作（例如"撤销删除"提示）（Apple HIG）
- `success-feedback` - 用简短的视觉反馈确认操作完成（勾选标记、提示、颜色闪烁）（MD）
- `error-recovery` - 错误信息必须包含清晰的恢复路径（重试、编辑、帮助链接）（HIG、MD）
- `multi-step-progress` - 多步骤流程显示步骤指示器或进度条；允许返回导航（MD）
- `form-autosave` - 长表单应自动保存草稿，防止意外关闭导致数据丢失（Apple HIG）
- `sheet-dismiss-confirm` - 在关闭包含未保存更改的面板/弹窗前需确认（Apple HIG）
- `error-clarity` - 错误信息必须说明原因+如何修复（而不仅仅是"无效输入"）（HIG、MD）
- `field-grouping` - 按逻辑对相关字段分组（fieldset/legend 或视觉分组）（MD）
- `read-only-distinction` - 只读状态应在视觉和语义上与禁用状态有所区分（MD）
- `focus-management` - 提交错误后，自动聚焦到第一个无效字段（WCAG、MD）
- `error-summary` - 多个错误时，在顶部显示摘要并提供锚点链接到每个字段（WCAG）
- `touch-friendly-input` - 移动端输入框高度 ≥44px 以满足触摸目标要求（Apple HIG）
- `destructive-emphasis` - 破坏性操作使用语义化危险色（红色）并在视觉上与主要操作区分（HIG、MD）
- `toast-accessibility` - 提示不得抢走焦点；使用 aria-live="polite" 供屏幕阅读器播报（WCAG）
- `aria-live-errors` - 表单错误使用 aria-live 区域或 role="alert" 通知屏幕阅读器（WCAG）
- `contrast-feedback` - 错误和成功状态颜色必须达到 4.5:1 对比度（WCAG、MD）
- `timeout-feedback` - 请求超时必须显示清晰反馈并提供重试选项（MD）

### 9. 导航模式（高）

- `bottom-nav-limit` - 底部导航最多 5 项；使用带图标的标签（Material Design）
- `drawer-usage` - 使用抽屉/侧边栏承载次级导航，而非主要操作（Material Design）
- `back-behavior` - 返回导航必须可预测且一致；保留滚动位置/状态（Apple HIG、MD）
- `deep-linking` - 所有关键屏幕必须可通过深度链接/URL 访问，以实现分享和通知（Apple HIG、MD）
- `tab-bar-ios` - iOS：使用底部 Tab Bar 作为顶层导航（Apple HIG）
- `top-app-bar-android` - Android：使用带导航图标的 Top App Bar 作为主要结构（Material Design）
- `nav-label-icon` - 导航项必须同时包含图标和文字标签；仅图标导航损害可发现性（MD）
- `nav-state-active` - 当前位置必须在导航中视觉高亮（颜色、字重、指示器）（HIG、MD）
- `nav-hierarchy` - 主导航（标签/底部栏）与次级导航（抽屉/设置）必须清晰分离（MD）
- `modal-escape` - 弹窗和面板必须提供清晰的关闭示意；移动端可下滑关闭（Apple HIG）
- `search-accessible` - 搜索必须易于访问（顶部栏或标签）；提供最近/建议查询（MD）
- `breadcrumb-web` - Web：对 3 级以上深层层级使用面包屑导航，帮助用户定位（MD）
- `state-preservation` - 返回导航必须恢复之前的滚动位置、筛选状态和输入内容（HIG、MD）
- `gesture-nav-support` - 支持系统手势导航（iOS 返回滑动、Android 预测性返回），不产生冲突（HIG、MD）
- `tab-badge` - 谨慎在导航项上使用徽章表示未读/待处理；用户访问后清除（HIG、MD）
- `overflow-menu` - 当操作超出可用空间时，使用溢出/更多菜单而非挤在一起（MD）
- `bottom-nav-top-level` - 底部导航仅用于顶层屏幕；切勿在其中嵌套子导航（MD）
- `adaptive-navigation` - 大屏幕（≥1024px）优先使用侧边栏；小屏幕使用底部/顶部导航（Material Adaptive）
- `back-stack-integrity` - 切勿静默重置导航栈或意外跳转到首页（HIG、MD）
- `navigation-consistency` - 导航位置在所有页面必须保持一致；不要随页面类型改变
- `avoid-mixed-patterns` - 不要在同一层级混用 Tab + 侧边栏 + 底部导航
- `modal-vs-navigation` - 弹窗不得用于主要导航流程；它们会打断用户路径（HIG）
- `focus-on-route-change` - 页面切换后，将焦点移至主要内容区域，方便屏幕阅读器用户（WCAG）
- `persistent-nav` - 核心导航必须从深层页面也可到达；不要在子流程中完全隐藏（HIG、MD）
- `destructive-nav-separation` - 危险操作（删除账号、退出登录）必须在视觉和空间上与普通导航项区分开来（HIG、MD）
- `empty-nav-state` - 当导航目标不可用时，解释原因而非静默隐藏（MD）

### 10. 图表与数据（低）

- `chart-type` - 根据数据类型匹配图表类型（趋势→折线图、比较→柱状图、比例→饼图/环形图）
- `color-guidance` - 使用无障碍调色板；避免仅使用红绿色配对，照顾色盲用户（WCAG、MD）
- `data-table` - 提供表格替代方案以满足无障碍要求；仅图表对屏幕阅读器不友好（WCAG）
- `pattern-texture` - 用图案、纹理或形状补充颜色，使数据在无色情况下也可区分（WCAG、MD）
- `legend-visible` - 始终显示图例；放置在图表附近，而非在滚动折叠下方脱离（MD）
- `tooltip-on-interact` - 在悬停（Web）或点击（移动端）时提供工具提示/数据标签，显示精确数值（HIG、MD）
- `axis-labels` - 为坐标轴标注单位和可读刻度；移动端避免截断或旋转标签
- `responsive-chart` - 图表在小屏幕上必须重排或简化（例如水平柱状图替代垂直、更少刻度）
- `empty-data-state` - 无数据时显示有意义的空状态（"暂无数据" + 引导说明），而非空白图表（MD）
- `loading-chart` - 图表数据加载时使用骨架屏或闪烁占位符；不要显示空坐标轴框架
- `animation-optional` - 图表入场动画必须尊重 prefers-reduced-motion；数据应立即可读（HIG）
- `large-dataset` - 对于 1000+ 数据点，进行聚合或采样；提供下钻查看详情而非全部渲染（MD）
- `number-formatting` - 在坐标轴和标签上使用本地化格式处理数字、日期、货币（HIG、MD）
- `touch-target-chart` - 可交互的图表元素（数据点、扇区）必须有 ≥44pt 的点击区域或在触摸时扩展（Apple HIG）
- `no-pie-overuse` - 超过 5 个类别时避免使用饼图/环形图；切换为柱状图以提升清晰度
- `contrast-data` - 数据线/柱与背景对比度 ≥3:1；数据文本标签 ≥4.5:1（WCAG）
- `legend-interactive` - 图例应可点击以切换序列可见性（MD）
- `direct-labeling` - 对于小型数据集，直接在图表上标注数值，减少视线移动
- `tooltip-keyboard` - 工具提示内容必须可通过键盘到达，不能仅依赖悬停（WCAG）
- `sortable-table` - 数据表格必须支持排序，并用 aria-sort 指示当前排序状态（WCAG）
- `axis-readability` - 坐标轴刻度不能太挤；保持可读间距，在小屏幕上自动跳过
- `data-density` - 限制每张图表的信息密度以避免认知过载；必要时拆分为多张图表
- `trend-emphasis` - 强调数据趋势而非装饰；避免使用掩盖数据的重度渐变/阴影
- `gridline-subtle` - 网格线应为低对比度（例如 gray-200），避免与数据竞争视觉权重
- `focusable-elements` - 可交互的图表元素（数据点、柱、切片）必须可通过键盘导航（WCAG）
- `screen-reader-summary` - 为屏幕阅读器提供文本摘要或 aria-label 描述图表的关键洞察（WCAG）
- `error-state-chart` - 数据加载失败必须显示错误信息并带重试操作，而非损坏/空白图表
- `export-option` - 对数据密集型产品，提供图表数据的 CSV/图片导出
- `drill-down-consistency` - 下钻交互必须保持清晰的返回路径和层级面包屑导航
- `time-scale-clarity` - 时间序列图表必须清晰标注时间粒度（日/周/月）并允许切换

## 使用方法

使用以下 CLI 工具搜索特定领域。

---
