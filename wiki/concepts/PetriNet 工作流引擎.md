---
type: concept
title: "PetriNet 工作流引擎"
complexity: advanced
domain: "architecture"
created: 2026-04-29
updated: 2026-04-29
aliases: ["PetriNetSupervisor", "PNS"]
tags: [concept, architecture, workflow]
status: developing
sources:
  - "[[开发指导手册]]"
related:
  - "[[Architecture Overview]]"
  - "[[CQRS 架构]]"
---

# PetriNet 工作流引擎

AWMS+ 使用 **PetriNetSupervisor** 作为核心工作流引擎，基于 Akka.NET Actor 模型实现完整的 Petri 网监控系统。

## 核心三元素

| 元素 | 类 | 职责 |
|------|-----|------|
| **Place（库所）** | `Place` | 状态存储，持有 Token |
| **Transition（变迁）** | Vm Actor | 状态转换行为 |
| **Token（令牌）** | `NetToken` | 携带业务数据在 Place 间流动 |

## Token 属性

- `PlaceId`: 所在库所
- `TokenType`: 令牌类型
- `InstanceId`: 实例 ID，追踪流转
- `Data`: 业务数据

## 矩阵定义

- **InputMatrix**: 定义变迁触发条件（需要哪些 Place 的哪些 Token）
- **OutputMatrix**: 定义变迁执行结果（生成哪些 Token 到哪些 Place）

## 工作流程

1. **接收 Token** → `ReceiveOutsideTokens` / `ReceiveTransitionResultService`
2. **存储 Token** → `SetToken` 存入对应 Place
3. **触发检查** → `ModifiedPlaceService` 检查变迁条件
4. **触发变迁** → `Firing` 消费 Token，发送给 Vm Actor
5. **结果处理** → 接收 VmResultMessage，按 OutputMatrix 生成新 Token

## 状态生命周期

```
Initialization → Preprocessing → WaitingMessage
```

- **Initialization**: 加载配置、初始化组件、创建子 PNS
- **Preprocessing**: 处理自发送 Token（SelfSendingTokens）
- **WaitingMessage**: 正常运行，处理订阅消息和变迁结果

## 发布订阅

- **Subscriber**: `RediStreamSubscriber` — 批量获取 + `Parallel.ForEach` 并行处理 + 消息去重 + ACK 确认
- **Publisher**: `RediStreamPublisher` — Token → JSON → Redis Stream
- **订阅模式**: 单订阅者（默认）/ 多订阅者（按主题）

## 多实例负载均衡

非单例 Vm 按 `instanceId.GetHashCode() % poolSize` 分配到不同 Actor 实例。

## 分层架构

支持父子 Petri 网结构——父 PNS 按主题将消息路由到子 PNS，适用于复杂业务流程的模块化分解。
