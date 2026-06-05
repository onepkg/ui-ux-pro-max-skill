Update brand colors, typography, and style - automatically syncs to all design system files.

<args>$ARGUMENTS</args>

## 概述

此命令会系统地更新：
1. `docs/brand-guidelines.md` - 人工可读的品牌文档
2. `assets/design-tokens.json` - Token 数据源
3. `assets/design-tokens.css` - 生成的 CSS 变量

## 工作流程

### 第 1 步：收集品牌输入

使用 `AskUserQuestion` 收集：

**主题选择：**
- 主题名称（例如："Ocean Professional"、"Electric Creative"、"Forest Calm"）

**主色：**
- 颜色名称（例如："Ocean Blue"、"Coral"、"Forest Green"）
- 十六进制代码（例如：#3B82F6）

**辅色：**
- 颜色名称（例如："Golden Amber"、"Electric Purple"）
- 十六进制代码

**强调色：**
- 颜色名称（例如："Emerald"、"Neon Mint"）
- 十六进制代码

**品牌氛围（用于 AI 图像生成）：**
- 氛围关键词（例如："professional, trustworthy, premium" 或 "bold, creative, energetic"）

### 第 2 步：更新品牌指南

编辑 `docs/brand-guidelines.md`：

1. **快速参考表** - 更新颜色名称和十六进制代码
2. **品牌概念部分** - 更新主题名称和描述
3. **调色板部分** - 更新主色、辅色、强调色及其色调
4. **AI 图像生成部分** - 更新基础提示词、关键词、氛围描述词

### 第 3 步：同步到 Design Tokens

运行同步脚本：
```bash
node .claude/skills/brand/scripts/sync-brand-to-tokens.cjs
```

此操作将：
- 使用新的颜色名称和数值更新 `assets/design-tokens.json`
- 使用正确的 CSS 变量重新生成 `assets/design-tokens.css`

### 第 4 步：验证同步

确认所有文件已更新：
```bash
# Check brand context extraction
node .claude/skills/brand/scripts/inject-brand-context.cjs --json | head -30

# Check CSS variables
grep "primary" assets/design-tokens.css | head -5
```

### 第 5 步：报告

输出摘要：
- 主题：[name]
- 主色：[name] ([hex])
- 辅色：[name] ([hex])
- 强调色：[name] ([hex])
- 已更新文件：brand-guidelines.md, design-tokens.json, design-tokens.css

## 修改的文件

| 文件 | 用途 |
|------|------|
| `docs/brand-guidelines.md` | 人工可读的品牌文档 |
| `assets/design-tokens.json` | Token 定义（primitive→semantic→component） |
| `assets/design-tokens.css` | UI 组件的 CSS 变量 |

## 使用的技能

- `brand` - 品牌上下文提取与同步
- `design-system` - Token 生成

## 示例

```bash
# Interactive mode
/brand:update

# With theme hint
/brand:update "Ocean Professional"

# Quick preset
/brand:update "midnight purple"
```

## 颜色预设

如果用户指定了预设名称，使用以下默认值：

| 预设 | 主色 | 辅色 | 强调色 |
|--------|---------|-----------|--------|
| ocean-professional | #3B82F6 Ocean Blue | #F59E0B Golden Amber | #10B981 Emerald |
| electric-creative | #FF6B6B Coral | #9B5DE5 Electric Purple | #00F5D4 Neon Mint |
| forest-calm | #059669 Forest Green | #92400E Warm Brown | #FBBF24 Sunlight |
| midnight-purple | #7C3AED Violet | #EC4899 Pink | #06B6D4 Cyan |
| sunset-warm | #F97316 Orange | #DC2626 Red | #FACC15 Yellow |

## 重要事项

- **始终同步所有三个文件** - 切勿仅更新 brand-guidelines.md
- **验证提取** - 更新后运行 inject-brand-context.cjs 进行确认
- **测试图像生成** - 可选生成测试图像以验证品牌应用
