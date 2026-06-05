# 资产组织指南

在结构化、可搜索的系统中组织营销资产的指南。

## 目录结构

```
project-root/
├── .assets/                          # Git 追踪的元数据
│   ├── manifest.json                 # 中央资产注册表
│   ├── tags.json                     # 标签系统
│   ├── versions/                     # 版本历史
│   │   └── {asset-id}/
│   │       └── v{n}.json
│   └── metadata/                     # 类型特定的元数据
│       ├── designs.json
│       ├── banners.json
│       ├── logos.json
│       └── videos.json
├── assets/                           # 原始文件
│   ├── designs/
│   │   ├── campaigns/                # 活动特定的设计
│   │   ├── web/                      # 网站图形
│   │   └── print/                    # 印刷材料
│   ├── banners/
│   │   ├── social-media/             # 平台横幅
│   │   ├── email-headers/            # 邮件模板头部
│   │   └── landing-pages/            # 首页/区域图片
│   ├── logos/
│   │   ├── full-horizontal/          # 带文字商标的完整标志
│   │   ├── icon-only/                # 仅图标
│   │   ├── monochrome/               # 单色版本
│   │   └── variations/               # 特殊版本
│   ├── videos/
│   │   ├── ads/                      # 宣传视频
│   │   ├── tutorials/                # 教程内容
│   │   └── testimonials/             # 客户视频
│   ├── infographics/                 # 数据可视化
│   └── generated/                    # AI 生成的资产
│       └── {YYYYMMDD}/               # 按日期组织
```

## 命名规范

### 格式
```
{type}_{campaign}_{description}_{timestamp}_{variant}.{ext}
```

### 组件
| 组件 | 格式 | 必需 | 示例 |
|-----------|--------|----------|----------|
| type | lowercase | 是 | banner, logo, design, video |
| campaign | kebab-case | 是* | claude-launch, q1-promo, evergreen |
| description | kebab-case | 是 | hero-image, email-header |
| timestamp | YYYYMMDD | 是 | 20251209 |
| variant | kebab-case | 否 | dark-mode, 1x1, mobile |

*非活动资产使用 "evergreen"

### 示例
```
banner_claude-launch_hero-image_20251209_16-9.png
logo_brand-refresh_horizontal-full-color_20251209.svg
design_holiday-campaign_email-hero_20251209_dark-mode.psd
video_product-demo_feature-walkthrough_20251209.mp4
infographic_evergreen_pricing-comparison_20251209.png
```

## 元数据模式

### 资产条目 (manifest.json)
```json
{
  "id": "uuid-v4",
  "name": "Campaign Hero Banner",
  "type": "banner",
  "path": "assets/banners/landing-pages/banner_claude-launch_hero-image_20251209.png",
  "dimensions": { "width": 1920, "height": 1080 },
  "fileSize": 245760,
  "mimeType": "image/png",
  "tags": ["campaign", "hero", "launch"],
  "status": "approved",
  "source": {
    "model": "imagen-4",
    "prompt": "...",
    "createdAt": "2025-12-09T10:30:00Z"
  },
  "version": 2,
  "createdBy": "agent:content-creator",
  "approvedBy": "user:john",
  "approvedAt": "2025-12-09T14:00:00Z"
}
```

### 版本条目 (versions/{id}/v{n}.json)
```json
{
  "version": 2,
  "previousVersion": 1,
  "path": "assets/banners/landing-pages/banner_claude-launch_hero-image_20251209_v2.png",
  "changes": "Updated CTA button color to match brand refresh",
  "createdAt": "2025-12-09T12:00:00Z",
  "createdBy": "agent:ui-designer"
}
```

## 标签系统

### 标准标签
| 类别 | 值 |
|----------|--------|
| status | draft, review, approved, archived |
| platform | instagram, twitter, linkedin, facebook, youtube, email, web |
| content-type | promotional, educational, brand, product, testimonial |
| format | 1x1, 4x5, 9x16, 16x9, story, reel, banner |
| source | imagen-4, veo-3, user-upload, canva, figma |

### 标签使用
- 每个资产应包含：status + platform + content-type
- 可选：format、source、campaign

## 文件组织最佳实践

1. **每个变体一个文件** - 不要将深色/浅色合并到一个文件中
2. **源文件分离** - 在相同结构中保留 .psd/.fig 文件
3. **AI 资产添加时间戳** - 按生成日期自动组织
4. **归档而非删除** - 移动到 `archived/` 并加上日期前缀
5. **大文件外部存储** - 超过 100MB 的视频使用云存储链接

## 搜索模式

### 按类型
```bash
# 查找所有横幅
ls assets/banners/**/*
```

### 按活动
```bash
# 查找特定活动的所有资产
grep -l "claude-launch" .assets/manifest.json
```

### 按状态
```bash
# 仅查找已批准的资产
jq '.assets[] | select(.status == "approved")' .assets/manifest.json
```

## 清理工作流程

1. 在新资产上运行 `extract-colors.cjs`
2. 根据品牌指南进行验证
3. 使用新条目更新 manifest.json
4. 正确添加标签
5. 移除重复/过时的版本
