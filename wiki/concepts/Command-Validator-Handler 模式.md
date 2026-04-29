---
type: concept
title: "Command-Validator-Handler 模式"
complexity: intermediate
domain: "architecture"
created: 2026-04-29
updated: 2026-04-29
tags: [concept, architecture, pattern]
status: developing
sources:
  - "[[开发指导手册]]"
related:
  - "[[CQRS 架构]]"
  - "[[DDD 领域驱动设计]]"
---

# Command-Validator-Handler 模式

AWMS+ 核心编码模式，每个业务操作遵循三段式结构。

## 职责分离

| 角色 | 职责 | 约束 |
|------|------|------|
| **Factory** | 构建命令对象 + 注入依赖 | 外部调用的唯一入口 |
| **Validator** | 校验输入 + 回填运行期数据 | 规则顺序贴合业务步骤，`CascadeMode.Stop` |
| **Handler** | 处理已验证数据 + 落库 | 不包含校验逻辑 |

## 编写规范

- 命令对象优先经 Factory 构建，不在 Visitor/Handler 中直接手工拼装
- Validator 规则排列顺序 = 业务执行顺序
- 当前作业专用的校验逻辑直接写在对应 Validator 中，不为一次性场景提前抽取 helper
- Handler 返回 DTO 时，优先调用 DTO 的静态工厂或转换方法

## Visitor 类型

| 类型 | 基类 | 用途 |
|------|------|------|
| CommandVm | `CommandBaseVisitor` | 命令型业务节点 |
| QueryVm | `QueryBaseVisitor` / `QueryMongoBaseVisitor` | 查询节点 |
| ReportVm | `SetReturnValueBaseVisitor` | 报表节点 |
| ManageVm | - | 管理型节点 |

## 目录约定

```
Commands/{Project}/
├── DTO/                  # Data Transfer Objects
├── Helper/               # 共享函数
├── Services/             # 内外部服务实现
├── AutoMapper/           # 映射配置
├── {Name}Command.cs      # 命令对象
├── {Name}Handler.cs      # 处理逻辑
└── {Name}Validator.cs    # 校验逻辑
```
