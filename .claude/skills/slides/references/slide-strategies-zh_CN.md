# 幻灯片策略

15种经过验证的幻灯片结构，附带情感曲线。

## 策略选择

| 策略 | 页数 | 目标 | 受众 |
|----------|--------|------|----------|
| YC Seed Deck | 10-12 | 种子轮融资 | 风险投资机构 |
| Guy Kawasaki | 10 | 20分钟路演 | 投资者 |
| Series A | 12-15 | A轮融资 | 成长型风险投资机构 |
| Product Demo | 5-8 | 展示价值 | 潜在客户 |
| Sales Pitch | 7-10 | 完成交易 | 合格线索 |
| Nancy Duarte Sparkline | 不定 | 转变视角 | 任何受众 |
| Problem-Solution-Benefit | 3-5 | 快速说服 | 时间紧迫者 |
| QBR | 10-15 | 更新利益相关者 | 领导层 |
| Team All-Hands | 8-12 | 凝聚团队 | 员工 |
| Conference Talk | 15-25 | 思想领导力 | 参会者 |
| Workshop | 20-40 | 传授技能 | 学习者 |
| Case Study | 8-12 | 证明价值 | 潜在客户 |
| Competitive Analysis | 6-10 | 战略决策 | 内部 |
| Board Meeting | 15-20 | 向董事会汇报 | 董事 |
| Webinar | 20-30 | 生成线索 | 注册者 |

## 常见结构

### YC Seed Deck (10页)
1. 标题/钩子
2. 问题
3. 解决方案
4. 运营数据
5. 市场
6. 产品
7. 商业模式
8. 团队
9. 财务数据
10. 融资需求

**情感曲线：** 好奇→挫败→希望→信心→信任→紧迫感

### Sales Pitch (9页)
1. 个性化钩子
2. 他们的问题
3. 不作为的成本
4. 你的解决方案
5. 证明/案例研究
6. 差异化优势
7. 定价/投资回报率
8. 异议处理
9. 行动号召 + 下一步

**情感曲线：** 连接→挫败→恐惧→希望→信任→信心→紧迫感

### Product Demo (6页)
1. 钩子/问题
2. 解决方案概述
3. 现场演示/截图
4. 关键功能
5. 优势/定价
6. 行动号召

**情感曲线：** 好奇→挫败→希望→信心→紧迫感

## Duarte Sparkline 模式

在"现状"（当前痛点）和"可能性"（更美好的未来）之间交替：

```
What Is → What Could Be → What Is → What Could Be → New Bliss
(pain)     (hope)         (pain)     (hope)         (resolution)
```

在1/3和2/3位置的模式切换创造了参与感高峰。

## 搜索命令

```bash
# Find strategy by goal
python .claude/skills/design-system/scripts/search-slides.py "investor pitch" -d strategy

# Get emotion arc
python .claude/skills/design-system/scripts/search-slides.py "series a funding" -d strategy --json
```

## 根据场景匹配策略

| 场景 | 推荐策略 |
|---------|---------------------|
| 融资 | YC Seed, Series A, Guy Kawasaki |
| 销售产品 | Sales Pitch, Product Demo |
| 内部汇报 | QBR, All-Hands, Board Meeting |
| 公开演讲 | Conference Talk, Workshop |
| 证明价值 | Case Study, Competitive Analysis |
| 线索生成 | Webinar |
