# AWMS-WIKI: LLM Wiki

Mode: B (Repository/Architecture) + 实体/概念层
Purpose: AWMS 系统的架构与开发知识库 — 模块、组件、架构决策、数据流及外部依赖
Owner: Tong
Created: 2026-04-29

## Structure

```
wiki/
├── index.md            # 总目录
├── log.md              # 操作日志（append-only，新条目在顶部）
├── hot.md              # 热缓存（~500 words，会话上下文）
├── overview.md         # 知识库概览
├── modules/            # AWMS 各主要模块/服务
│   └── _index.md
├── components/         # 可复用功能组件
│   └── _index.md
├── decisions/          # 架构决策记录 (ADR)
│   └── _index.md
├── dependencies/       # 外部依赖、版本、风险评估
│   └── _index.md
├── flows/              # 数据流、请求路径、认证流程
│   └── _index.md
├── entities/           # 人员、团队、外部系统
│   └── _index.md
├── concepts/           # 设计模式、框架概念
│   └── _index.md
├── domains/            # 顶层域页面
│   └── _index.md
├── sources/            # 原始文档摘要
│   └── _index.md
├── comparisons/        # 对比分析
│   └── _index.md
├── questions/          # 问答记录
│   └── _index.md
└── meta/               # 仪表盘、lint 报告
    └── dashboard.md
```

## Conventions

- All notes use YAML frontmatter: type, status, created, updated, tags (minimum)
- Wikilinks use [[Note Name]] format: filenames are unique, no paths needed
- `.raw/` contains source documents: never modify them
- `wiki/index.md` is the master catalog: update on every ingest
- `wiki/log.md` is append-only: never edit past entries
- New log entries go at the TOP of the file
- 默认输出中文

## Operations

- Ingest: drop source in `.raw/`, say "ingest [filename]"
- Query: ask any question: Claude reads index first, then drills in
- Lint: say "lint the wiki" to run a health check
- Archive: move cold sources to `.archive/` to keep `.raw/` clean
