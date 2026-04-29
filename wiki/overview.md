---
type: overview
title: "AWMS Wiki Overview"
created: 2026-04-29
updated: 2026-04-29
tags: [overview]
status: developing
---

# AWMS 知识库概览

本 wiki 服务于 **AWMS+ 系统的架构与开发**。

## 当前状态

- **总页面**: 20+
- **已完成摄入**: 2 个源目录（公版开发文档 + 开发指导手册）
- **待摄入**: 各微服务详细 API、前端 UI 规范、缓存方案细节

## 知识库结构

| 目录 | 已填充 | 用途 |
|------|--------|------|
| `wiki/domains/` | 3 pages | AWMS 总览、架构、技术栈 |
| `wiki/modules/` | 13 pages | 14 个后端微服务 |
| `wiki/concepts/` | 4 pages | PetriNet、DDD、CQRS、Command 模式 |
| `wiki/sources/` | 2 pages | 源文档摘要 |
| `wiki/decisions/` | 待填充 | 架构决策记录 |
| `wiki/flows/` | 待填充 | 数据流/业务流程 |
| `wiki/entities/` | 待填充 | 人员、外部系统 |
| `wiki/meta/` | dashboard | 仪表盘、lint 报告 |

## 系统速览

```
AWMS+ 架构:
.NET 6 微服务 x14
    ├── 基础服务: Auth, Party, Product, Config
    ├── 仓储核心: Inventory
    ├── 作业服务: PurchaseIBnd, SalesOBnd, ReturnIBnd, Misc, Process, StockTaking
    └── 辅助服务: Event, TM, Charge, UiWebSocket

每服务 = Akka.NET Petri 网 (Place → Transition → Token)
       + DDD 分层 (Application → Domain → Infrastructure)
       + CQRS (Command/Handler/Validator + Query/Visitor)
       + MongoDB 持久化 + Redis 缓存/Stream
```
