---
type: concept
title: "CQRS 架构"
complexity: intermediate
domain: "architecture"
created: 2026-04-29
updated: 2026-04-29
tags: [concept, architecture, cqrs]
status: developing
sources:
  - "[[开发指导手册]]"
related:
  - "[[Architecture Overview]]"
  - "[[DDD 领域驱动设计]]"
  - "[[Command-Validator-Handler 模式]]"
---

# CQRS 架构

AWMS+ 使用 MediatR 实现 CQRS（命令查询职责分离）。

## 核心概念

- **Command（命令）**: 改变系统状态的操作，由 Handler + Validator 处理
- **Query（查询）**: 只读操作，不改变状态

## Command 处理管道

MediatR Pipeline Behaviors:
1. **LoggingBehavior** — 记录日志
2. **ValidatorBehavior** — 校验命令（CascadeMode.Stop）

## Command 组成

每个 Command 由三要素构成：

| 要素 | 文件 | 职责 |
|------|------|------|
| Command | `{Name}{Project}.cs` | 命令对象（DTO） |
| Handler | `{Name}{Project}Handler.cs` | 业务处理逻辑 |
| Validator | `{Name}{Project}Validator.cs` | 前置校验规则 |

## CommandFactory

- `ICommandFactory` — 工厂接口
- `_CommandFactory{Project}.cs` — 工厂实现
- Factory 负责构建与注入，Validator 负责校验和回填运行期数据，Handler 只处理已验证数据并落库

> 参见 [[Command-Validator-Handler 模式]]

## 查询

- Search 层独立：`ISearchService` → `MongoSearchService`
- 查询 Visitor：`QueryBaseVisitor`（JObject）/ `QueryMongoBaseVisitor`（Bson）
