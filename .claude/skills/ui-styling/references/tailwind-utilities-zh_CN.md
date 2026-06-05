# Tailwind CSS 实用工具参考

用于布局、间距、排版、颜色、边框和阴影的核心实用工具类。

## 布局实用工具

### 显示模式

```html
<div class="block">块级</div>
<div class="inline-block">行内块级</div>
<div class="inline">行内</div>
<div class="flex">弹性盒子</div>
<div class="inline-flex">行内弹性</div>
<div class="grid">网格</div>
<div class="inline-grid">行内网格</div>
<div class="hidden">隐藏</div>
```

### 弹性盒子

**容器：**
```html
<div class="flex flex-row">行（默认）</div>
<div class="flex flex-col">列</div>
<div class="flex flex-row-reverse">反向行</div>
<div class="flex flex-col-reverse">反向列</div>
```

**对齐（主轴）：**
```html
<div class="flex justify-start">起始</div>
<div class="flex justify-center">居中</div>
<div class="flex justify-end">末尾</div>
<div class="flex justify-between">两端对齐</div>
<div class="flex justify-around">均匀分布（环绕）</div>
<div class="flex justify-evenly">均匀分布（等距）</div>
```

**对齐（交叉轴）：**
```html
<div class="flex items-start">起始</div>
<div class="flex items-center">居中</div>
<div class="flex items-end">末尾</div>
<div class="flex items-baseline">基线</div>
<div class="flex items-stretch">拉伸</div>
```

**间距：**
```html
<div class="flex gap-4">所有方向</div>
<div class="flex gap-x-6 gap-y-2">X 和 Y 方向</div>
```

**换行：**
```html
<div class="flex flex-wrap">换行</div>
<div class="flex flex-nowrap">不换行</div>
```

### 网格

**列：**
```html
<div class="grid grid-cols-1">1 列</div>
<div class="grid grid-cols-2">2 列</div>
<div class="grid grid-cols-3">3 列</div>
<div class="grid grid-cols-4">4 列</div>
<div class="grid grid-cols-12">12 列</div>
<div class="grid grid-cols-[1fr_500px_2fr]">自定义</div>
```

**行：**
```html
<div class="grid grid-rows-3">3 行</div>
<div class="grid grid-rows-[auto_1fr_auto]">自定义</div>
```

**跨列/跨行：**
```html
<div class="col-span-2">跨 2 列</div>
<div class="row-span-3">跨 3 行</div>
```

**间距：**
```html
<div class="grid gap-4">所有方向</div>
<div class="grid gap-x-8 gap-y-4">X 和 Y 方向</div>
```

### 定位

```html
<div class="static">静态（默认）</div>
<div class="relative">相对定位</div>
<div class="absolute">绝对定位</div>
<div class="fixed">固定定位</div>
<div class="sticky">粘性定位</div>

<!-- 位置值 -->
<div class="absolute top-0 right-0">右上角</div>
<div class="absolute inset-0">所有方向为 0</div>
<div class="absolute inset-x-4">左/右为 4</div>
<div class="absolute inset-y-8">上/下为 8</div>
```

### 层叠顺序

```html
<div class="z-0">z-index: 0</div>
<div class="z-10">z-index: 10</div>
<div class="z-20">z-index: 20</div>
<div class="z-50">z-index: 50</div>
```

## 间距实用工具

### 内边距

```html
<div class="p-4">所有方向</div>
<div class="px-6">左右</div>
<div class="py-3">上下</div>
<div class="pt-8">上</div>
<div class="pr-4">右</div>
<div class="pb-2">下</div>
<div class="pl-6">左</div>
```

### 外边距

```html
<div class="m-4">所有方向</div>
<div class="mx-auto">水平居中</div>
<div class="my-6">上下</div>
<div class="mt-8">上</div>
<div class="-mt-4">负值（上）</div>
<div class="ml-auto">推到右侧</div>
```

### 元素间距

```html
<div class="space-x-4">水平间距</div>
<div class="space-y-6">垂直间距</div>
```

### 间距比例

- `0`: 0px
- `px`: 1px
- `0.5`: 0.125rem (2px)
- `1`: 0.25rem (4px)
- `2`: 0.5rem (8px)
- `3`: 0.75rem (12px)
- `4`: 1rem (16px)
- `6`: 1.5rem (24px)
- `8`: 2rem (32px)
- `12`: 3rem (48px)
- `16`: 4rem (64px)
- `24`: 6rem (96px)

## 排版

### 字体大小

```html
<p class="text-xs">极小 (12px)</p>
<p class="text-sm">小 (14px)</p>
<p class="text-base">基础 (16px)</p>
<p class="text-lg">大 (18px)</p>
<p class="text-xl">特大 (20px)</p>
<p class="text-2xl">2 倍特大 (24px)</p>
<p class="text-3xl">3 倍特大 (30px)</p>
<p class="text-4xl">4 倍特大 (36px)</p>
<p class="text-5xl">5 倍特大 (48px)</p>
```

### 字重

```html
<p class="font-thin">极细 (100)</p>
<p class="font-light">细体 (300)</p>
<p class="font-normal">常规 (400)</p>
<p class="font-medium">中等 (500)</p>
<p class="font-semibold">半粗 (600)</p>
<p class="font-bold">粗体 (700)</p>
<p class="font-black">极粗 (900)</p>
```

### 文本对齐

```html
<p class="text-left">左对齐</p>
<p class="text-center">居中对齐</p>
<p class="text-right">右对齐</p>
<p class="text-justify">两端对齐</p>
```

### 行高

```html
<p class="leading-none">1</p>
<p class="leading-tight">1.25</p>
<p class="leading-normal">1.5</p>
<p class="leading-relaxed">1.75</p>
<p class="leading-loose">2</p>
```

### 组合字体实用工具

```html
<h1 class="text-4xl/tight font-bold">
  4 倍特大字体配合紧凑行高
</h1>
```

### 文本转换

```html
<p class="uppercase">大写</p>
<p class="lowercase">小写</p>
<p class="capitalize">首字母大写</p>
<p class="normal-case">常规</p>
```

### 文本装饰

```html
<p class="underline">下划线</p>
<p class="line-through">删除线</p>
<p class="no-underline">无下划线</p>
```

### 文本溢出

```html
<p class="truncate">溢出显示省略号...</p>
<p class="line-clamp-3">限制 3 行...</p>
<p class="text-ellipsis overflow-hidden">省略号</p>
```

## 颜色

### 文本颜色

```html
<p class="text-black">黑色</p>
<p class="text-white">白色</p>
<p class="text-gray-500">灰色 500</p>
<p class="text-red-600">红色 600</p>
<p class="text-blue-500">蓝色 500</p>
<p class="text-green-600">绿色 600</p>
```

### 背景颜色

```html
<div class="bg-white">白色</div>
<div class="bg-gray-100">灰色 100</div>
<div class="bg-blue-500">蓝色 500</div>
<div class="bg-red-600">红色 600</div>
```

### 颜色比例

每种颜色有 11 个色阶（50-950）：
- `50`: 最浅
- `100-400`: 浅色变体
- `500`: 基础颜色
- `600-800`: 深色变体
- `950`: 最深

### 不透明度修饰符

```html
<div class="bg-black/75">75% 不透明度</div>
<div class="text-blue-500/30">30% 不透明度</div>
<div class="bg-purple-500/[0.87]">87% 不透明度</div>
```

### 渐变

```html
<div class="bg-gradient-to-r from-blue-500 to-purple-600">
  从左到右渐变
</div>
<div class="bg-gradient-to-br from-pink-500 via-red-500 to-yellow-500">
  使用中间色
</div>
```

方向：`to-t | to-tr | to-r | to-br | to-b | to-bl | to-l | to-tl`

## 边框

### 边框宽度

```html
<div class="border">1px 所有边</div>
<div class="border-2">2px 所有边</div>
<div class="border-t">仅上边</div>
<div class="border-r-4">右边 4px</div>
<div class="border-b-2">下边 2px</div>
<div class="border-l">仅左边</div>
<div class="border-0">无边框</div>
```

### 边框颜色

```html
<div class="border border-gray-300">灰色</div>
<div class="border-2 border-blue-500">蓝色</div>
<div class="border border-red-600/50">红色（带不透明度）</div>
```

### 边框圆角

```html
<div class="rounded">0.25rem</div>
<div class="rounded-md">0.375rem</div>
<div class="rounded-lg">0.5rem</div>
<div class="rounded-xl">0.75rem</div>
<div class="rounded-2xl">1rem</div>
<div class="rounded-full">9999px</div>

<!-- 单个角 -->
<div class="rounded-t-lg">上边角</div>
<div class="rounded-br-xl">右下角</div>
```

### 边框样式

```html
<div class="border border-solid">实线</div>
<div class="border-2 border-dashed">虚线</div>
<div class="border border-dotted">点线</div>
```

## 阴影

```html
<div class="shadow-sm">小</div>
<div class="shadow">默认</div>
<div class="shadow-md">中</div>
<div class="shadow-lg">大</div>
<div class="shadow-xl">特大</div>
<div class="shadow-2xl">2 倍特大</div>
<div class="shadow-none">无阴影</div>
```

### 彩色阴影

```html
<div class="shadow-lg shadow-blue-500/50">蓝色阴影</div>
```

## 宽度 & 高度

### 宽度

```html
<div class="w-full">100%</div>
<div class="w-1/2">50%</div>
<div class="w-1/3">33.333%</div>
<div class="w-64">16rem</div>
<div class="w-[500px]">500px</div>
<div class="w-screen">100vw</div>

<!-- 最小/最大宽度 -->
<div class="min-w-0">min-width: 0</div>
<div class="max-w-md">max-width: 28rem</div>
<div class="max-w-screen-xl">max-width: 1280px</div>
```

### 高度

```html
<div class="h-full">100%</div>
<div class="h-screen">100vh</div>
<div class="h-64">16rem</div>
<div class="h-[500px]">500px</div>

<!-- 最小/最大高度 -->
<div class="min-h-screen">min-height: 100vh</div>
<div class="max-h-96">max-height: 24rem</div>
```

## 任意值

使用方括号定义自定义值：

```html
<!-- 间距 -->
<div class="p-[17px]">自定义内边距</div>
<div class="top-[117px]">自定义位置</div>

<!-- 颜色 -->
<div class="bg-[#bada55]">十六进制颜色</div>
<div class="text-[rgb(123,45,67)]">RGB</div>

<!-- 尺寸 -->
<div class="w-[500px]">自定义宽度</div>
<div class="text-[22px]">自定义字体大小</div>

<!-- CSS 变量 -->
<div class="bg-[var(--brand-color)]">CSS 变量</div>

<!-- 复杂值 -->
<div class="grid-cols-[1fr_500px_2fr]">自定义网格</div>
```

## 宽高比

```html
<div class="aspect-square">1:1</div>
<div class="aspect-video">16:9</div>
<div class="aspect-[4/3]">4:3</div>
```

## 溢出

```html
<div class="overflow-auto">自动滚动</div>
<div class="overflow-hidden">隐藏</div>
<div class="overflow-scroll">始终滚动</div>
<div class="overflow-x-auto">水平滚动</div>
<div class="overflow-y-hidden">无垂直滚动</div>
```

## 不透明度

```html
<div class="opacity-0">0%</div>
<div class="opacity-50">50%</div>
<div class="opacity-75">75%</div>
<div class="opacity-100">100%</div>
```

## 光标

```html
<div class="cursor-pointer">指针</div>
<div class="cursor-wait">等待</div>
<div class="cursor-not-allowed">不允许</div>
<div class="cursor-default">默认</div>
```

## 用户选择

```html
<div class="select-none">禁止选择</div>
<div class="select-text">可选择文本</div>
<div class="select-all">全选</div>
```
