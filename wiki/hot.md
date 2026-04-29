---
type: meta
title: "Hot Cache"
updated: 2026-04-29
tags: [meta, hot-cache]
status: developing
---

# Recent Context

## Last Updated
2026-04-29. 首轮粗粒度摄入完成。

## Key Recent Facts
- AWMS+ = .NET 6 微服务 + Akka.NET Petri 网工作流引擎 + DDD/CQRS
- 14 个后端微服务（5 位 PlaceId 编号）
- 核心技术: PetriNetSupervisor（Place → Transition/Vm → Token）
- 核心模式: Command/Validator/Handler 三段式
- 数据存储: MongoDB（持久化）+ Redis（缓存/Stream/锁）
- 通讯: Akka.NET Actor（内部）+ Redis Stream Pub/Sub（服务间）
- 团队: tong (技术负责人), mia (需求/专案负责人), 师攀 (测试)

## Recent Changes
- Created: 17 个 wiki 页面（3 domain + 12 module + 4 concept + 2 source）
- Updated: 3 domain 骨架页面填充为完整内容

## Active Threads
- 后续可继续摄入: 各微服务详细 API 文档、前端 UI 文档、缓存方案细节、RuleLibs/Domains/Commands 知识管理库
