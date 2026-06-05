# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在本仓库中处理代码时提供指导。

## 项目概述

Antigravity Kit 是一个由 AI 驱动的设计智能工具包，提供可搜索的 UI 样式、调色板、字体搭配、图表类型和 UX 指南数据库。它作为 AI 编码助手（Claude Code、Windsurf、Cursor 等）的技能/工作流运行。

## 搜索命令

```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain> [-n <max_results>]
```

**Domain 搜索：**
- `product` - 产品类型推荐（SaaS、电子商务、作品集）
- `style` - UI 样式（glassmorphism、minimalism、brutalism）+ AI 提示词和 CSS 关键词
- `typography` - 字体搭配（含 Google Fonts 导入）
- `color` - 按产品类型的调色板
- `landing` - 页面结构和 CTA 策略
- `chart` - 图表类型和库推荐
- `ux` - 最佳实践和反模式

**Stack 搜索：**
```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --stack <stack>
```
可用 stacks：`html-tailwind`（默认）、`react`、`nextjs`、`astro`、`vue`、`nuxtjs`、`nuxt-ui`、`svelte`、`swiftui`、`react-native`、`flutter`、`shadcn`、`jetpack-compose`

## 架构

```
src/ui-ux-pro-max/                # 数据源
├── data/                         # 规范 CSV 数据库
│   ├── products.csv, styles.csv, colors.csv, typography.csv, ...
│   └── stacks/                   # 特定 Stack 指南
├── scripts/
│   ├── search.py                 # CLI 入口
│   ├── core.py                   # BM25 + 正则表达式混合搜索引擎
│   └── design_system.py          # 设计系统生成
└── templates/
    ├── base/                     # 基础模板（skill-content.md、quick-reference.md）
    └── platforms/                # 平台配置（claude.json、cursor.json、...）

cli/                              # CLI 安装器（npm 上的 uipro-cli）
├── src/
│   ├── commands/init.ts          # 安装命令（含模板生成）
│   └── utils/template.ts         # 模板渲染引擎
└── assets/                       # 打包资源（约 564KB）
    ├── data/                     # 复制自 src/ui-ux-pro-max/data/
    ├── scripts/                  # 复制自 src/ui-ux-pro-max/scripts/
    └── templates/                # 复制自 src/ui-ux-pro-max/templates/

.claude/skills/ui-ux-pro-max/     # Claude Code 技能（符号链接指向 src/）
.factory/skills/ui-ux-pro-max/   # Droid (Factory) 技能（符号链接指向 src/）
.shared/ui-ux-pro-max/            # 符号链接指向 src/ui-ux-pro-max/
.claude-plugin/                   # Claude Marketplace 发布
```

搜索引擎使用 BM25 排序结合正则表达式匹配。当省略 `--domain` 时可自动检测领域。

## 同步规则

**数据源：** `src/ui-ux-pro-max/`

修改文件时：

1. **数据和脚本** - 在 `src/ui-ux-pro-max/` 中编辑：
   - `data/*.csv` 和 `data/stacks/*.csv`
   - `scripts/*.py`
   - 更改通过 `.claude/`、`.factory/`、`.shared/` 中的符号链接自动生效

2. **模板** - 在 `src/ui-ux-pro-max/templates/` 中编辑：
   - `base/skill-content.md` - 通用 SKILL.md 内容
   - `base/quick-reference.md` - 快速参考部分（仅 Claude）
   - `platforms/*.json` - 特定平台配置

3. **CLI 资源** - 发布前运行同步：
   ```bash
   cp -r src/ui-ux-pro-max/data/* cli/assets/data/
   cp -r src/ui-ux-pro-max/scripts/* cli/assets/scripts/
   cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/
   ```

4. **参考文件夹** - 无需手动同步。CLI 在 `uipro init` 期间从模板生成这些文件夹。

## 前置条件

Python 3.x（无需外部依赖）

## Git 工作流程

切勿直接推送到 `main`。始终：

1. 创建新分支：`git checkout -b feat/...` 或 `fix/...`
2. 提交更改
3. 推送分支：`git push -u origin <branch>`
4. 创建 PR：`gh pr create`
