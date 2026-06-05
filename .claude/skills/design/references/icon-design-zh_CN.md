# 图标设计参考

AI 驱动的 SVG 图标生成，使用 Gemini 3.1 Pro Preview。15 种样式，12 个类别，支持多尺寸导出。

## 脚本

| 脚本 | 用途 |
|--------|---------|
| `scripts/icon/generate.py` | 使用 Gemini 3.1 Pro Preview 生成 SVG 图标 |

## 命令

### 生成单个图标

```bash
python3 ~/.claude/skills/design/scripts/icon/generate.py --prompt "settings gear" --style outlined
python3 ~/.claude/skills/design/scripts/icon/generate.py --prompt "shopping cart" --style filled --color "#6366F1"
python3 ~/.claude/skills/design/scripts/icon/generate.py --name "dashboard" --category navigation --style duotone
```

### 批量生成变体

```bash
python3 ~/.claude/skills/design/scripts/icon/generate.py --prompt "cloud upload" --batch 4 --output-dir ./icons
python3 ~/.claude/skills/design/scripts/icon/generate.py --prompt "notification bell" --batch 6 --style outlined --output-dir ./icons
```

### 生成多种尺寸

```bash
python3 ~/.claude/skills/design/scripts/icon/generate.py --prompt "user profile" --sizes "16,24,32,48" --output-dir ./icons
```

### 列出样式/类别

```bash
python3 ~/.claude/skills/design/scripts/icon/generate.py --list-styles
python3 ~/.claude/skills/design/scripts/icon/generate.py --list-categories
```

## CLI 选项

| 选项 | 描述 | 默认值 |
|--------|-------------|---------|
| `--prompt, -p` | 图标描述 | 必填 |
| `--name, -n` | 图标名称（用于文件名） | - |
| `--style, -s` | 图标样式（15 种选项） | - |
| `--category, -c` | 图标类别（用于上下文） | - |
| `--color` | 主色十六进制颜色值 | currentColor |
| `--size` | 显示尺寸（px） | 24 |
| `--viewbox` | SVG viewBox 尺寸 | 24 |
| `--output, -o` | 输出文件路径 | auto |
| `--output-dir` | 输出目录（批量） | ./icons |
| `--batch` | 变体数量 | - |
| `--sizes` | 逗号分隔的尺寸列表 | - |

## 可用样式

| 样式 | 描边 | 填充 | 适用场景 |
|-------|--------|------|----------|
| outlined | 2px | 无 | UI 界面、Web 应用 |
| filled | 0 | 实心 | 移动应用、导航栏 |
| duotone | 0 | 双色 | 营销、落地页 |
| thin | 1-1.5px | 无 | 奢侈品牌、编辑类 |
| bold | 3px | 无 | 标题、英雄区域 |
| rounded | 2px | 无 | 友好型应用、健康类 |
| sharp | 2px | 无 | 科技、金融科技、企业级 |
| flat | 0 | 实心 | Material Design、Google 风格 |
| gradient | 0 | 渐变 | 现代品牌、SaaS |
| glassmorphism | 1px | 半透明 | 现代 UI、覆盖层 |
| pixel | 0 | 实心 | 游戏、复古 |
| hand-drawn | 可变 | 无 | 手工、创意类 |
| isometric | 1-2px | 部分 | 技术文档、信息图 |
| glyph | 0 | 实心 | 系统 UI、紧凑型 |
| animated-ready | 2px | 可变 | 交互式 UI、新手引导 |

## 图标类别

| 类别 | 图标 |
|----------|-------|
| navigation | 箭头、菜单、首页、V 形符号 |
| action | 编辑、删除、保存、下载、上传 |
| communication | 邮件、聊天、电话、通知 |
| media | 播放、暂停、音量、相机 |
| file | 文档、文件夹、归档、云 |
| user | 个人、群组、资料、设置 |
| commerce | 购物车、包袋、钱包、信用卡 |
| data | 图表、图形、分析、仪表盘 |
| development | 代码、终端、Bug、Git、API |
| social | 心形、星形、书签、奖杯 |
| weather | 太阳、月亮、云、雨 |
| map | 图钉、位置、指南针、地球 |

## SVG 最佳实践

- **ViewBox**：使用 `0 0 24 24`（标准）或 `0 0 16 16`（紧凑型）
- **Colors**：使用 `currentColor` 实现 CSS 继承，避免硬编码颜色值
- **Accessibility**：始终包含 `<title>` 元素
- **Optimization**：最小化路径节点，不嵌入字体或位图图像
- **Sizing**：以 24px 设计，在 16px 和 48px 下测试清晰度
- **Stroke**：对于 outlined 样式使用 `stroke-linecap="round"` 和 `stroke-linejoin="round"`

## 模型

- **gemini-3.1-pro-preview**：最佳思考能力、Token 效率、事实一致性
- 纯文本输出（SVG 为 XML 文本）——无需图像生成 API
- 支持结构化输出以保证一致的 SVG 格式

## 工作流程

1. 描述图标 → `--prompt "settings gear"`
2. 选择样式 → `--style outlined`
3. 生成 → 脚本输出 .svg 文件
4. 可选批量生成 → `--batch 4` 生成多个变体
5. 多尺寸导出 → `--sizes "16,24,32,48"`

## 设置

```bash
export GEMINI_API_KEY="your-key"
pip install google-genai
```
