---
type: overview
title: "AWMS Wiki Overview"
created: 2026-04-29
updated: 2026-04-29
tags: [overview]
status: seed
---

# AWMS 知识库概览

本 wiki 服务于 **AWMS 系统的架构与开发**，记录系统模块、组件、架构决策、数据流及外部依赖。

> [!gap] 内容待填充
> 目前 vault 刚完成 scaffold。请通过 `/claude-obsidian:wiki-ingest` 摄入源代码、设计文档、API 规范等原始资料以开始构建知识库。

## 知识库结构

| 目录 | 用途 |
|------|------|
| `wiki/modules/` | AWMS 各主要模块/服务 |
| `wiki/components/` | 可复用的功能组件 |
| `wiki/decisions/` | 架构决策记录 (ADR) |
| `wiki/dependencies/` | 外部依赖、版本、风险评估 |
| `wiki/flows/` | 数据流、请求路径、认证流程 |
| `wiki/entities/` | 人员、团队、外部系统 |
| `wiki/concepts/` | 设计模式、框架概念 |
| `wiki/sources/` | 原始文档摘要 |
| `wiki/questions/` | 问答记录 |
| `wiki/meta/` | 仪表盘、lint 报告 |
