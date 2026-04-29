---
type: concept
title: "DDD 领域驱动设计"
complexity: advanced
domain: "architecture"
created: 2026-04-29
updated: 2026-04-29
tags: [concept, architecture, ddd]
status: developing
sources:
  - "[[开发指导手册]]"
related:
  - "[[Architecture Overview]]"
  - "[[CQRS 架构]]"
  - "[[Command-Validator-Handler 模式]]"
---

# DDD 领域驱动设计

AWMS+ 采用领域驱动设计作为核心架构理念。

## 核心思想

1. 把**业务知识**提炼成**模型**
2. 用**统一语言**描述模型
3. 让**模型与实现**深度绑定
4. **持续迭代**模型以应对业务变化

## 战略设计

| 概念 | 说明 |
|------|------|
| Domain（领域） | 组织所从事的业务范围 |
| Subdomain（子域） | 可独立进化的细分业务 |
| Core Domain（核心域） | 决定竞争力的子域 |
| Bounded Context（限界上下文） | 独立、内聚的语言与模型边界 |
| Context Map（上下文映射） | BC 之间协作关系总览 |

## 战术设计

| 模式 | 说明 | AWMS 对应 |
|------|------|-----------|
| Entity | 有身份、有状态变化 | InventoryAccount, PurchaseOrder |
| Value Object | 无身份、只关心属性 | QtyContent, PartyRoleSet |
| Aggregate | 一组关联对象的一致单元 | 各服务 Domain 聚合 |
| Domain Event | 业务关心的事实 | WmsiEvent, CommonEvent |
| Repository | 聚合持久化网关 | I{Xxx}Repository |
| Application Service | 用例编排（无业务规则） | Handler 层 |
| Factory | 复杂聚合创建 | CommandFactory |

## 分层落地

```
Application Layer  → Handler（编排，不含业务逻辑）
Domain Layer       → Entity, ValueObject, Aggregate, DomainService
Infrastructure     → Repository 实现, MongoDbContext, Bus
```
