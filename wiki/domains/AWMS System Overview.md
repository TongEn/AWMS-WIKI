---
type: domain
title: "AWMS System Overview"
created: 2026-04-29
updated: 2026-04-29
tags: [domain, awms, overview]
status: developing
subdomain_of: ""
related:
  - "[[Architecture Overview]]"
  - "[[Tech Stack]]"
  - "[[Backend Services Index]]"
sources:
  - "[[公版开发文档]]"
  - "[[开发指导手册]]"
---

# AWMS 系统总览

AWMS+ 是 **Moc I Intelligence Co., Ltd.** 开发的仓库管理系统 (WMS)，基于 .NET 6 微服务架构，采用 DDD/CQRS 模式，以 Akka.NET Actor 模型 + Petri 网工作流引擎为核心。

## 关键信息

- **业态标识**: DEFAULT
- **项目标识**: Default
- **公司编号**: DEFAULT
- **技术负责人**: tong
- **团队规模**: ~10 人（后端 2 + 前端 5 + 管理平台 3 + 测试 1）

## 核心能力

| 领域 | 说明 |
|------|------|
| 进货管理 | 供应商到货 → 验收 → 上架（库存型/越库型） |
| 出货管理 | 订单截单 → 补货 → 拣货 → 检验 → 出货确认 |
| 退货管理 | 退货验收 → 上架 / 退厂 |
| 库存管理 | 库存账、日结、储位、商品属性、异动追踪 |
| 加工管理 | 组合商品、加工单、批次加工 |
| 盘点管理 | 范围设定 → 人员指派 → 录入 → 审核 |
| 绩效管理 | 进出货达成率、库存周转、滞销/过期分析 |
| 应收计价 | 收费项目 → 货主合约 → 作业触发计价 |

## 开发原则

- 前后端均支持多仓
- 文档先行（功能清单思维导图 → 前后端接口文档 → 代码）
- 源代码合并申请审核流程
- 不允许产生负库存（bark + 企业微信告警）
