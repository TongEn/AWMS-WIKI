---
type: module
title: "PurchaseIBnd Service"
path: "PurchaseIBndPNS (PlaceId: 00041)"
language: csharp
status: active
purpose: "公司级服务，管理单公司多仓的进货订单、预分表及验收流程"
maintainer: "tong"
last_updated: 2025-04-11
depends_on: ["Inventory Service", "Product Service"]
used_by: ["RF APP", "WMS UI"]
created: 2026-04-29
updated: 2026-04-29
tags: [module, service, inbound]
sources:
  - "[[公版开发文档]]"
related:
  - "[[Backend Services Index]]"
  - "[[Inventory Service]]"
  - "[[SalesOBnd Service]]"
---

# PurchaseIBnd Service — 进货服务

## 职责

公司级服务，管理进货全生命周期，支持两种进货类型：
- **库存型进货**: 供应商到货 → 验收 → 传统仓/立库上架
- **越库型进货**: 供应商到货 → 验收 → 人工分播 → 出货

## 核心数据结构

| 实体 | 说明 |
|------|------|
| `PurchaseOrder` | 进货订单单头 |
| `PurchaseOrderItem` | 进货订单明细 |
| `PurchasePreAllot` | 预分表单头（内部使用） |
| `PurchasePreAllotItem` | 预分表明细 |

## 业务流程

### 进货订单状态机
```
通知(5) → 部分到货(310) → 完成(999)
                       → 结案(315)
```

### 进货验收单状态机
```
码头报到 → 待验收(5) → 验收中(355) → 完成(999)
                                    → 未上架(361) → 上架中(365) → 已上架(999)
```

### 日清日结排程
- 时间: 00:00~00:11
- 当系统日期 > 单据有效日期，状态不为"完成"的单据自动改为"结案"
- 预分表同步结案
