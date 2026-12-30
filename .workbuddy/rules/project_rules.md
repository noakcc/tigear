# 项目规则

## 记忆文件位置（强制）

- 本项目的上下文与记忆文件唯一权威存放位置：`.workbuddy/memory/`
  - 项目规则与约束：`.workbuddy/rules/project_rules.md`、`.workbuddy/memory/MEMORY.md`
  - 项目长期约束清单：`.workbuddy/memory/project_memory.md`
  - 过程记忆：`.workbuddy/memory/<YYYY-MM-DD>.md`（append-only，按日期）
  - 原始会话记忆：`.workbuddy/memory/archive/sessions/<YYYYMMDD>/topics.md` 与 `session_memory_<session_id>.jsonl`（由 `.trae/memory/` 逐字节复刻归档）
  - 只读源逐字节归档：`.workbuddy/memory/archive/project_memory.md`、`.workbuddy/memory/archive/source-exact/rules/project-memory.md`
- 每次开启会话都必须从 `.workbuddy/memory/` 加载记忆并加载项目技能，不得依赖或读取工具全局记忆目录（如 `%USERPROFILE%\.trae-cn\memory\projects\...` 或云端全局副本）中的本项目内容；以本仓库内文件为唯一准绳。`.trae/` 为只读来源，任何任务不得修改其中文件。
- 新增或更新记忆只写入 `.workbuddy/memory/`，写入前先读该文件已有内容，做增量补充（append-only），不整篇覆盖。
- 若运行环境重新生成全局记忆目录，一律以 `.workbuddy/memory/` 为准：先将其中的新内容合并进本仓库，再删除全局目录下的副本，避免两份分叉。
- 记忆文件随项目一起纳入版本管理，用于防止跨设备、跨会话丢失。

## 技能自动加载（强制）

- 打开本项目即必须加载技能 `tigear`：
  1. 先读 `.workbuddy/skills/tigear/SKILL.md`（项目硬约束、工程约定、记忆加载与协作习惯）；
  2. 再读 `references/project-rules.md` 与 `references/project-memory-source.md`（由只读源 `.trae/rules/project-memory.md`、`.trae/memory/project_memory.md` 逐字节复刻）；其余按索引定点读取；
- 技能文件禁止自动更新；仅当用户显式要求更新技能时，先列出拟改动清单并取得确认后再修改。

## 记忆目录结构规范 V1.0（2026-12-30 锁定；结构变更必须经用户确认并升版本号）

- 记忆唯一根目录 `.workbuddy/memory/`，固定结构（对齐 `.trae/memory/` V1.0，仅保留 WorkBuddy 平台必需的入口文件）：
  - `MEMORY.md`：WorkBuddy 打开项目自动加载的项目指令（平台强制入口）；
  - `project_memory.md`：长期记忆唯一文件（定位、规则、约束、结论、教训）；
  - `YYYY-MM-DD.md`：当日过程记忆（append-only，WorkBuddy 平台写入格式，与 `.trae` 的 `sessions/` 互不混用）；
  - `registry/`：仅总部 AI.BOSS管家 使用（`projects.md`、`tasks.md`），其他项目不得自建；
  - `archive/`：只读来源冷备，不参与会话加载，固定子结构：
    - `project_memory.md`、`registry/`、`sessions/<YYYYMMDD>/`、`archive/<legacy>/`：均为 `.trae/memory/` 对应文件的逐字节副本；
    - `sessions/<YYYYMMDD>/` 内固定为 `topics.md`（当日主题索引，必有）与 `session_memory_<session_id>.jsonl`（平台生成，可多个）；日期目录**只能**位于 `sessions/` 层；
    - `source-exact/{rules,skills}/`：规则或技能改动前 `.trae` 原件的逐字节副本，沿用源文件名。
- 禁止在 `memory/` 根下直接创建 `YYYYMMDD/` 日期目录，禁止在 `archive/` 根下直接创建 `YYYYMMDD/` 日期目录；禁止新增其他目录类型、更改固定文件名；任何结构或命名调整须用户明确确认并升版本号，智能体不得自行改结构。
- 写入规则：过程信息（进度、现象、排查）写当日 `YYYY-MM-DD.md`；长期有效结论提炼进 `project_memory.md`；先读后追加、增量写入，不整篇覆盖；禁止写回全局记忆目录。
- 技能固定在 `.workbuddy/skills/<技能名>/{SKILL.md,references/,scripts/,assets/}`；技能文件中禁止出现 `.trae`/Trae 路径名，从 `.trae` 同步技能时必须先适配为 `.workbuddy` 路径再落盘（技能修改仍须先列清单经用户确认）。
