---
type: module
title: "Inventory Service"
path: "InventoryAccountPNS (PlaceId: 00199)"
language: csharp
status: active
purpose: "公司级服务，管理单公司多仓的库存账、日结、商品库存属性、作业参数、资产、储位分区、储位及相关绩效和报表"
maintainer: "tong"
last_updated: 2026-04-14
depends_on: ["MongoDB", "Redis"]
used_by: ["所有作业服务"]
created: 2026-04-29
updated: 2026-04-29
tags: [module, service, inventory]
sources:
  - "[[公版开发文档]]"
related:
  - "[[Backend Services Index]]"
  - "[[PurchaseIBnd Service]]"
  - "[[SalesOBnd Service]]"
---

# Inventory Service — 仓库及库存服务

## 职责

- 单一职责：只提供业务基础数据支撑
- 不允许产生负库存（bark + 企业微信告警）
- 库存数据只存放在 MongoDB
- 作业过程中单据保存前库存更新增加 try 机制
- 不定重非箱均重品无库存但有剩余重量时保留库存记录

## 核心数据结构

| 实体 | 说明 |
|------|------|
| `InventoryAccount` | 库存记录 |
| `InventoryAccountLog` | 库存量异动记录 (1:m) |
| `DailyBalance` | 日结主档 |
| `InventoryAttribute` | 库存属性主档 |
| `SpaceCategory` | 储位分区主档 |
| `Space` | 储位主档 |
| `Dock` | 码头主档 |
| `PDADevice` | PDA 设备 |
| `ParameterDefine` | 作业参数 |
| `ContainerLabelSetting` | 标签编号设定 |
| `ContainerSetting` | 容器编号设定 |
| `Container` | 容器主档 |

## 关键内部接口

| 接口 | TokenType | 说明 |
|------|-----------|------|
| `SpaceQuery` | 0219 | 储位批量查询 |
| `InventoryQuery` | 1535 | 批量查询库存账 |
| `Sku` | 0115 | 获取/新增库存属性 |
| `InventoryUpdate` | 1539 | 统一库存更新入口 |
| `DailyBalanceReceive` | 0700 | 日结作业数据 |
| `AssignSpace` | 1501/1503/1511 | 储位指派/校验 |
| `Dock` | 0239 | 码头状态变更 |

## 库存异动类型

共 30 种异动类型（30101-90112），覆盖进货验收/上架、出货拣货/补货、退货验收/上架/退厂、储位调整、属性调整、报废、杂收/杂发、加工、盘点等全部作业场景。
