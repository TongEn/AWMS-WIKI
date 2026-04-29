---
type: domain
title: "Architecture Overview"
created: 2026-04-29
updated: 2026-04-29
tags: [domain, architecture]
status: developing
subdomain_of: ""
related:
  - "[[AWMS System Overview]]"
  - "[[Tech Stack]]"
  - "[[PetriNet 工作流引擎]]"
  - "[[DDD 领域驱动设计]]"
  - "[[CQRS 架构]]"
sources:
  - "[[公版开发文档]]"
  - "[[开发指导手册]]"
---

# 架构总览

AWMS+ 采用 **微服务 + DDD + CQRS + Petri 网工作流** 的四层融合架构。

## 架构分层

```
┌─────────────────────────────────┐
│         Application Layer       │  ← 工作流控制，不含业务逻辑
├─────────────────────────────────┤
│           Domain Layer          │  ← 实体、值对象、事件（充血模型）
├─────────────────────────────────┤
│       Infrastructure Layer      │  ← 持久化、Bus、EventStore
├─────────────────────────────────┤
│      PetriNet Supervisor        │  ← Akka.NET Actor 工作流引擎
│      (Place → Transition → Token)│
└─────────────────────────────────┘
```

## 核心机制

### PetriNet 工作流引擎

所有业务流程由 Petri 网驱动：
- **Place（库所）**: 状态存储单元，持有 Token
- **Transition/Vm（变迁）**: 状态转换，由 Actor 执行
- **Token**: 携带业务数据在 Place 之间流动
- **InputMatrix/OutputMatrix**: 定义触发条件和执行结果

详见 [[PetriNet 工作流引擎]]。

### 通讯机制

- **内部通讯**: Akka.NET Actor 消息传递
- **服务间通讯**: Redis Stream 发布订阅（多订阅者模式）
- **消息去重**: 维护已处理消息集合，24h 过期

### 源代码目录结构（以 SalesOBndService 为例）

```
{ServiceName}/
├── Akka/            # 定时任务 Actor
├── Commands/        # Command/Handler/Validator + DTO + AutoMapper
├── Common/          # 常量和共享函数
├── Configuration/   # PNS 配置（Matrix/MemoryDB/VM配置）
├── Domain/          # 聚合模型、仓储接口、值对象
├── Events/          # 领域事件 + Handler
├── Infrastruct/     # 仓储实现、DbContext
├── Search/          # Mongo 查询
├── Visitors/        # CommandVm/QueryVm/ReportVm/ManageVm
├── Program.cs
└── Dockerfile
```

## 服务编号体系

5 位 PlaceId，总仓 00000~00999：
- 00009: Auth（认证授权）
- 00010: Party（组织及公司）
- 00020: Product（商品）
- 00041: PurchaseIBnd（进货）
- 00051: SalesOBnd（出货）
- 00068: Misc（调整）
- 00081: Process（加工）
- 00101: ReturnIBnd（退货）
- 00110: StockTaking（盘点）
- 00120: Config（UI 配置）
- 00199: Inventory（仓库及库存）
- 00200: Charge（计价）

详见 [[Backend Services Index]]。
