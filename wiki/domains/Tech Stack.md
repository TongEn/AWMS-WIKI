---
type: domain
title: "Tech Stack"
created: 2026-04-29
updated: 2026-04-29
tags: [domain, tech-stack]
status: developing
subdomain_of: ""
related:
  - "[[Architecture Overview]]"
  - "[[Backend Services Index]]"
sources:
  - "[[公版开发文档]]"
  - "[[开发指导手册]]"
---

# 技术栈

## 后端

| 技术 | 用途 |
|------|------|
| .NET 6 / C# | 主开发框架 |
| Akka.NET | Actor 模型分布式计算 + Petri 网工作流 |
| Redis | 缓存、UI 配置、Stream 消息队列、分布式锁 |
| MongoDB | 持久化存储（主要数据库） |
| MediatR | CQRS 命令/事件分发 |
| AutoMapper | 对象映射 |
| Docker | 容器化部署 |
| NLog | 日志 |
| Zipkin | 分布式追踪 |
| AgileConfig | 配置中心 |

## 前端

| 技术 | 用途 |
|------|------|
| WMS UI New2.0 | 主 WMS 功能界面 |
| 管理平台 | 独立的管理后台 |
| RF WebAPI | 手持终端接口 |
| Pool JS SDK | 前端公共 SDK |

## 开发工具

| 工具 | 用途 |
|------|------|
| Visual Studio 2022+ | IDE |
| Git | 版本控制 |
| Taiga | 项目管理 (wmsi.tongen.work:9000) |
| SynologyDoc (NAS) | 内网文档管理 |
| Docmost | 文档协作 |

## 基础设施

| 技术 | 用途 |
|------|------|
| Docker Stack | 服务编排 |
| Kafka | 消息队列（Zipkin 上报） |
| ETL | 数据抽取转换 |
