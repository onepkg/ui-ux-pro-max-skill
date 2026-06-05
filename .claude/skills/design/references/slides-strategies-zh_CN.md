# 幻灯片策略

15 种经过验证的演示文稿结构，附带情感曲线。

## 策略选择

| 策略 | 幻灯片数 | 目标 | 受众 |
|----------|--------|------|----------|
| YC Seed Deck | 10-12 | 筹集种子轮资金 | 风险投资人 |
| Guy Kawasaki | 10 | 20 分钟演讲 | 投资人 |
| Series A | 12-15 | 筹集 A 轮融资 | 成长型风险投资人 |
| Product Demo | 5-8 | 展示价值 | 潜在客户 |
| Sales Pitch | 7-10 | 达成交易 | 合格线索 |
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

### YC Seed Deck (10 slides)
1. 标题/钩子
2. 问题
3. 解决方案
4. 牵引力
5. 市场
6. 产品
7. 商业模式
8. 团队
9. 财务数据
10. 募资请求

**情感曲线：** curiosity→frustration→hope→confidence→trust→urgency

### Sales Pitch (9 slides)
1. 个性化钩子
2. 他们的问题
3. 不作为的成本
4. 你的解决方案
5. 案例证明
6. 差异化优势
7. 定价/投资回报率
8. 异议处理
9. 行动号召 + 下一步

**情感曲线：** connection→frustration→fear→hope→trust→confidence→urgency

### Product Demo (6 slides)
1. 钩子/问题
2. 解决方案概述
3. 现场演示/截图
4. 关键功能
5. 优势/定价
6. 行动号召

**情感曲线：** curiosity→frustration→hope→confidence→urgency

## Duarte Sparkline 模式

在 "What Is"（当前痛点）和 "What Could Be"（更美好的未来）之间交替：

```
What Is → What Could Be → What Is → What Could Be → New Bliss
(pain)     (hope)         (pain)     (hope)         (resolution)
```

在 1/3 和 2/3 位置打破模式可创造参与度高峰。

## 搜索命令

```bash
# Find strategy by goal
python .claude/skills/design-system/scripts/search-slides.py "investor pitch" -d strategy

# Get emotion arc
python .claude/skills/design-system/scripts/search-slides.py "series a funding" -d strategy --json
```

## 策略与场景匹配

| 场景 | 推荐策略 |
|---------|---------------------|
| 融资 | YC Seed, Series A, Guy Kawasaki |
| 产品销售 | Sales Pitch, Product Demo |
| 内部更新 | QBR, All-Hands, Board Meeting |
| 公开演讲 | Conference Talk, Workshop |
| 价值证明 | Case Study, Competitive Analysis |
| 线索生成 | Webinar |
