# SQL Query Writer Agent Skill

[English](README.md)

`sql-query-writer` 是一套面向 AI Agent 的可复用 SQL 指令包，用于编写、重构、审查和优化分析型 SQL。它会引导 Agent 生成粒度清晰、过滤前置、JOIN 安全、聚合简洁、并且对 BigQuery 扫描成本有意识的 SQL。

## 功能

- 将分析取数问题转换成简洁 SQL。
- 将冗长 SQL 重构为更易维护的写法。
- 审查 SQL 中的粒度错误、JOIN 放大、NULL 处理、比率计算和性能风险。
- 鼓励使用条件聚合、窗口函数、反连接、分区过滤等高效模式。
- 使用通用示例，不绑定任何具体业务、项目 schema 或 Agent 框架。

## 仓库结构

```text
sql-query-writer-skill/
├── README.md
├── README.zh-CN.md
└── sql-query-writer/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── sql-style-rules.md
```

## 安装

### 项目内安装

对于兼容 Codex 项目 Skill 的环境，将 Skill 目录复制到项目的 skill 目录：

```bash
mkdir -p .agents/skills
cp -R sql-query-writer .agents/skills/
```

适合希望这套指令跟随某个项目仓库一起维护和分发的场景。

### Codex 兼容的全局安装

对于 Codex，将 Skill 目录复制到全局 skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R sql-query-writer ~/.codex/skills/
```

适合希望在多个 Codex 项目中复用该 Skill 的场景。

### 其他 Agent 框架

对于其他 Agent，可以把本仓库作为通用指令包使用：

- 将 `sql-query-writer/SKILL.md` 作为主工作流说明。
- 当任务涉及较复杂的 SQL 生成、审查或优化时，加载 `sql-query-writer/references/sql-style-rules.md`。
- `agents/openai.yaml` 只是兼容宿主的 UI 元数据，不影响 SQL 规则本身。

## 使用示例

当 Agent 支持 Skill 路由时，可以显式调用：

```text
Use $sql-query-writer to write a query that returns daily paid order count and revenue.
```

```text
Use $sql-query-writer to review this SQL for join inflation and performance issues.
```

```text
Use $sql-query-writer to rewrite this query in BigQuery Standard SQL.
```

中文也可以这样说：

```text
使用 $sql-query-writer 帮我写一段查询每日付费订单数和收入的 SQL。
```

```text
使用 $sql-query-writer 检查这段 SQL 是否存在 JOIN 放大和性能问题。
```

## Skill 行为

该 Skill 会引导 AI Agent：

- 先定义结果粒度，再组织 SQL。
- 尽早过滤分区和日期范围，只选择必要字段。
- 控制 CTE 数量，并使用语义清楚的命名。
- 对同源指标优先使用条件聚合。
- 对 TopN、去重、首末次记录、相邻记录优先使用窗口函数。
- 反连接优先使用 `NOT EXISTS`。
- 比率计算使用安全除法。
- 除非明确需要非加权均值，否则不直接平均比率。
- 执行 BigQuery 前先 dry run，并报告预计扫描量。

## 文件说明

- `sql-query-writer/SKILL.md`：Skill 的触发描述、工作流、输出约束和 reference 路由。
- `sql-query-writer/references/sql-style-rules.md`：详细 SQL 风格规则和通用示例。
- `sql-query-writer/agents/openai.yaml`：兼容宿主可选使用的 UI 元数据。

## 说明

该指令包有意避免包含项目专属 schema、表名或业务假设。如果需要叠加某个项目的 SQL 规范，建议放在项目规则文件、系统提示词或单独的 reference 文件中。

## License

暂未指定开源许可证。在添加许可证前，默认保留所有权利。
