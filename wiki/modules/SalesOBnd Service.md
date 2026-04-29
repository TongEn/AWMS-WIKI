---
type: module
title: "SalesOBnd Service"
path: "SalesOBndPNS (PlaceId: 00051)"
language: csharp
status: active
purpose: "公司级服务，管理单公司多仓的出货订单和出货流程"
maintainer: "tong"
last_updated: 2025-04-07
depends_on: ["Inventory Service", "Product Service"]
used_by: ["RF APP", "WMS UI"]
created: 2026-04-29
updated: 2026-04-29
tags: [module, service, outbound]
sources:
  - "[[公版开发文档]]"
related:
  - "[[Backend Services Index]]"
  - "[[Inventory Service]]"
  - "[[PurchaseIBnd Service]]"
---

# SalesOBnd Service — 出货服务

## 职责

公司级服务，管理出货订单全生命周期。

## 核心数据结构

| 实体 | 说明 |
|------|------|
| `ErpSalesOrder` | ERP 出货订单单头 |
| `SalesOrder` | WMS 出货订单单头 |
| `SalesOrderItem` | 出货订单明细 |
| `OBndBatch` | 截单批次 |
| `OBndOrder` | 物流出货单 |
| `OBndSupplement` | 截单补货单 |
| `OBndPick` | 一般拣货单 |
| `OBndSeed` | 播种单 |

## 业务流程

### 出货订单状态机
```
通知(5) → 试算 → 已试算(41030) → 已确认(41035) → 截单
→ 处理中(41040) → 待检验(41045)/待出货(41060) → 已出货(41090)
```

特殊状态: 取消(0), 库存不足(41020), 无库存(41010), 基本资料不符(41005), 停出(41070)

### 拣货单四种模式
1. 少货取消 + 有播种 + 有补货
2. 少货取消 + 有播种 + 无补货
3. 少货取消 + 无播种 + 有补货
4. 少货取消 + 无播种 + 无补货

## 内部服务接口

| 接口 | TokenType | 说明 |
|------|-----------|------|
| `Seed` | 1366 | 播种单生成（进货验收触发） |
| `Seed` | 1396 | 播种单取消（验收还原触发） |
