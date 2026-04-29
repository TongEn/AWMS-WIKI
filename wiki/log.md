---
type: meta
title: "Operation Log"
created: 2026-04-29
updated: 2026-04-29
tags: [meta, log]
status: developing
---

# Operation Log

## 2026-04-29 | batch ingest | awms+公版开发文档 + awms+开发指导手册
- Source: `.raw/awms+公版开发文档/`, `.raw/awms+开发指导手册/`
- Summary: [[公版开发文档]], [[开发指导手册]]
- Pages created: [[Backend Services Index]], [[Auth Service]], [[Party Service]], [[Product Service]], [[Inventory Service]], [[PurchaseIBnd Service]], [[SalesOBnd Service]], [[Misc Service]], [[Process Service]], [[ReturnIBnd Service]], [[StockTaking Service]], [[Charge Service]], [[Config Service]], [[PetriNet 工作流引擎]], [[DDD 领域驱动设计]], [[CQRS 架构]], [[Command-Validator-Handler 模式]]
- Updated: [[AWMS System Overview]], [[Architecture Overview]], [[Tech Stack]]
- Key insight: AWMS+ 是基于 .NET 6 + Akka.NET Petri 网工作流引擎 + DDD/CQRS 的微服务 WMS 系统，共 14 个后端服务，核心技术特征为 Actor 模型驱动的 Petri 网状态机编排。

## 2026-04-29
- **Scaffold**: Vault 初始化。Mode B (Repository/Architecture) + 实体/概念层。
