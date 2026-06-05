# 状态与变体

组件状态定义与变体模式。

## 交互状态

### 状态定义

| 状态 | 触发方式 | 视觉变化 |
|-------|---------|---------------|
| 默认 | 无 | 基础外观 |
| 悬停 | 鼠标悬停 | 轻微颜色变化 |
| 聚焦 | Tab/点击 | 聚焦环 |
| 激活 | 鼠标按下 | 最深颜色 |
| 禁用 | disabled 属性 | 降低透明度 |
| 加载中 | 异步操作 | 旋转器 + 透明度 |

### 状态优先级

当多个状态同时生效时，优先级（从高到低）：

1. 禁用
2. 加载中
3. 激活
4. 聚焦
5. 悬停
6. 默认

### 状态过渡

```css
/* 交互元素的标准过渡 */
.interactive {
  transition-property: color, background-color, border-color, box-shadow;
  transition-duration: var(--duration-fast);
  transition-timing-function: ease-in-out;
}
```

| 过渡类型 | 持续时间 | 缓动函数 |
|------------|----------|--------------|
| 颜色变化 | 150ms | ease-in-out |
| 背景 | 150ms | ease-in-out |
| 变换 | 200ms | ease-out |
| 透明度 | 150ms | ease |
| 阴影 | 200ms | ease-out |

## 聚焦状态

### 聚焦环规格

```css
/* 标准聚焦环 */
.focusable:focus-visible {
  outline: none;
  box-shadow: 0 0 0 var(--ring-offset) var(--color-background),
              0 0 0 calc(var(--ring-offset) + var(--ring-width)) var(--ring-color);
}
```

| 属性 | 值 |
|----------|-------|
| 环宽度 | 2px |
| 环偏移 | 2px |
| 环颜色 | 主色 (blue-500) |
| 偏移颜色 | 背景色 |

### 容器内聚焦

```css
/* 子元素聚焦时容器样式 */
.container:focus-within {
  border-color: var(--color-ring);
}
```

## 禁用状态

### 视觉处理

```css
.disabled {
  opacity: var(--opacity-disabled); /* 0.5 */
  pointer-events: none;
  cursor: not-allowed;
}
```

| 属性 | 禁用值 |
|----------|----------------|
| 透明度 | 50% |
| 指针事件 | 无 |
| 光标 | 不允许 |
| 背景 | 柔和色 |
| 颜色 | 柔和前景 |

### 无障碍

- 使用 `aria-disabled="true"` 表示语义上的禁用
- 在表单元素上使用 `disabled` 属性
- 保持足够的对比度（最低 3:1）

## 加载状态

### 旋转器位置

| 组件 | 旋转器位置 |
|-----------|------------------|
| 按钮 | 替换图标或居中 |
| 输入框 | 尾部位置 |
| 卡片 | 居中覆盖 |
| 页面 | 视口中央 |

### 加载处理

```css
.loading {
  position: relative;
  pointer-events: none;
}

.loading::after {
  content: '';
  /* 旋转器样式 */
}

.loading > * {
  opacity: 0.7;
}
```

## 错误状态

### 视觉指示器

```css
.error {
  border-color: var(--color-error);
  color: var(--color-error);
}

.error:focus-visible {
  box-shadow: 0 0 0 2px var(--color-background),
              0 0 0 4px var(--color-error);
}
```

| 元素 | 错误处理 |
|---------|-----------------|
| 输入边框 | red-500 |
| 输入聚焦环 | red/20% |
| 辅助文本 | red-600 |
| 图标 | red-500 |

### 错误消息

- 位于输入框下方
- 使用错误颜色
- 包含图标以支持无障碍
- 输入有效后清除

## 变体模式

### 颜色变体

```css
/* 颜色变体的模式 */
.component {
  --component-bg: var(--color-primary);
  --component-fg: var(--color-primary-foreground);
  background: var(--component-bg);
  color: var(--component-fg);
}

.component.secondary {
  --component-bg: var(--color-secondary);
  --component-fg: var(--color-secondary-foreground);
}

.component.destructive {
  --component-bg: var(--color-destructive);
  --component-fg: var(--color-destructive-foreground);
}
```

### 尺寸变体

```css
/* 尺寸变体的模式 */
.component {
  --component-height: 40px;
  --component-padding: var(--space-4);
  --component-font: var(--font-size-sm);
}

.component.sm {
  --component-height: 32px;
  --component-padding: var(--space-3);
  --component-font: var(--font-size-xs);
}

.component.lg {
  --component-height: 48px;
  --component-padding: var(--space-6);
  --component-font: var(--font-size-base);
}
```

## 无障碍要求

### 颜色对比度

| 元素 | 最低比例 |
|---------|---------------|
| 普通文本 | 4.5:1 |
| 大号文本 (18px+) | 3:1 |
| UI 组件 | 3:1 |
| 聚焦指示器 | 3:1 |

### 状态指示器

- 切勿仅依赖颜色
- 使用图标、文本或图案
- 确保聚焦可见
- 提供加载状态提示

### ARIA 状态

```html
<!-- 禁用 -->
<button disabled aria-disabled="true">提交</button>

<!-- 加载中 -->
<button aria-busy="true" aria-describedby="loading-text">
  <span id="loading-text" class="sr-only">加载中...</span>
</button>

<!-- 错误 -->
<input aria-invalid="true" aria-describedby="error-msg">
<span id="error-msg" role="alert">错误消息</span>
```
