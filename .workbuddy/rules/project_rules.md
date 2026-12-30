# 项目规则

## 记忆文件位置（强制）

- 本项目的上下文与记忆文件唯一权威存放位置：`.workbuddy/memory/`
  - 项目规则与约束：`.workbuddy/rules/project_rules.md`、`.workbuddy/memory/MEMORY.md`
  - 项目长期约束清单：`.workbuddy/memory/project_memory.md`
  - 过程记忆：`.workbuddy/memory/<YYYY-MM-DD>.md`（append-only，按日期）
  - 原始会话记忆：`.workbuddy/memory/archive/<YYYYMMDD>/topics.md` 与 `session_memory_<session_id>.jsonl`（由 `.trae/memory/` 逐字节复刻归档）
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
