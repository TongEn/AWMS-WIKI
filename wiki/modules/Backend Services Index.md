---
type: meta
title: "Backend Services Index"
created: 2026-04-29
updated: 2026-04-29
tags: [meta, index, modules, services]
status: developing
---

# 后端微服务索引

AWMS+ 共 14 个微服务，按 5 位 PlaceId 编号。

## 基础服务

| PlaceId | PNS | 服务 |
|---------|-----|------|
| 00009 | AuthPNS | [[Auth Service]] — 认证授权 |
| 00010 | PartyPNS | [[Party Service]] — 组织及公司 |
| 00020 | ProductPNS | [[Product Service]] — 商品 |
| 00120 | ConfigPNS | [[Config Service]] — UI 配置 |

## 仓储核心

| PlaceId | PNS | 服务 |
|---------|-----|------|
| 00199 | InventoryPNS | [[Inventory Service]] — 仓库及库存 |

## 作业服务

| PlaceId | PNS | 服务 |
|---------|-----|------|
| 00041 | PurchaseIBndPNS | [[PurchaseIBnd Service]] — 进货 |
| 00051 | SalesOBndPNS | [[SalesOBnd Service]] — 出货 |
| 00068 | MiscPNS | [[Misc Service]] — 调整 |
| 00081 | ProcessPNS | [[Process Service]] — 加工 |
| 00101 | ReturnIBndPNS | [[ReturnIBnd Service]] — 退货 |
| 00110 | StockTakingPNS | [[StockTaking Service]] — 盘点 |

## 辅助服务

| PlaceId | PNS | 服务 |
|---------|-----|------|
| 00004 | EventPNS | Event Service — 系统事件 |
| 00090 | TMPNS | TM Service — 运输 |
| 00200 | ChargePNS | [[Charge Service]] — 应收计价 |
| 00070 | UiWebSocket+Op | 前后端代理 |
