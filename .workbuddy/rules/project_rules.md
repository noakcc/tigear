# 项目规则

## 记忆文件位置（强制）

- 本项目的上下文与记忆文件唯一权威存放位置：`.workbuddy/memory/`
  - 项目规则与约束：`.workbuddy/rules/project_rules.md`、`.workbuddy/memory/MEMORY.md`
  - 项目长期约束清单：`.workbuddy/memory/project_memory.md`
  - 过程记忆：`.workbuddy/memory/<YYYY-MM-DD>.md`（append-only，按日期）
  - 原始会话记忆：`.trae/memory/sessions/<YYYYMMDD>/topics.md` 与 `session_memory_<session_id>.jsonl`（由 `.trae/memory/` 逐字节复刻归档）
- 每次开启会话都必须从 `.workbuddy/memory/` 加载记忆并加载项目技能，不得依赖或读取工具全局记忆目录（如 `%USERPROFILE%\.trae-cn\memory\projects\...` 或云端全局副本）中的本项目内容；以本仓库内文件为唯一准绳。`.trae/` 为只读来源，任何任务不得修改其中文件。
- 新增或更新记忆只写入 `.workbuddy/memory/`，写入前先读该文件已有内容，做增量补充（append-only），不整篇覆盖。
- 若运行环境重新生成全局记忆目录，一律以 `.workbuddy/memory/` 为准：先将其中的新内容合并进本仓库，再删除全局目录下的副本，避免两份分叉。
- 记忆文件随项目一起纳入版本管理，用于防止跨设备、跨会话丢失。

## 技能自动加载（强制）

- 打开本项目即必须加载技能 `tigear`：
  1. 先读 `.workbuddy/skills/tigear/SKILL.md`（项目硬约束、工程约定、记忆加载与协作习惯）；
  2. 再读 `references/project-rules.md` 与 `references/project-memory-source.md`（由只读源 `.trae/rules/project-memory.md`、`.trae/memory/project_memory.md` 逐字节复刻）；其余按索引定点读取；
- 技能文件禁止自动更新；仅当用户显式要求更新技能时，先列出拟改动清单并取得确认后再修改。

## 记忆目录结构规范 V1.0（2026-12-30 正式第一版；结构变更必须经用户确认并升版本号）

- V1.0 正式第一版（2026-12-30 用户确立）：不设 `archive/` 逐字节冷备、不以冷备覆盖率验收，同步目标为活动层语义失步补齐；`.trae` 过程流水经清单确认后可恢复或提炼为活动层 `YYYY-MM-DD.md`（append-only，不覆盖既有日记）。
- 记忆唯一根目录 `.workbuddy/memory/`，固定结构（WorkBuddy 平台必需入口）：
  - `MEMORY.md`：打开项目自动加载的项目指令；
  - `project_memory.md`：长期记忆唯一文件（定位、规则、约束、结论、教训）；
  - `YYYY-MM-DD.md`：当日过程记忆（append-only，先读后追加，不整篇覆盖）；
  - `registry/`：仅总部 AI.BOSS管家 使用（`projects.md`、`tasks.md`），其他项目不得自建。
- 禁止在 `memory/` 根下直接创建 `YYYYMMDD/` 日期目录；禁止新增其他目录类型、更改固定文件名；任何结构或命名调整须用户明确确认并升版本号，智能体不得自行改结构。
- `.trae/` 为只读来源镜像，按需直接查阅，不写回、不封存、不复制 `sessions/` 目录结构；需要追溯原始会话时查 `.trae/memory/sessions/<YYYYMMDD>/topics.md` 与对应 `session_memory_*.jsonl`，经清单确认后可将其主题/过程恢复或提炼为活动层 `YYYY-MM-DD.md`。
- 同步口径（失步补齐）：从 `.trae` 同步时先归一化 `.trae`/`.workbuddy` 路径词、平台入口与行尾差异，只补齐活动层真正落后或矛盾的语义条目（新增知识补入、口径修订标「修正」、作废条目移除、纯路径/平台差与 WorkBuddy 独有内容不动）；不整篇覆盖活动记忆；`.trae` 过程流水按清单确认后可恢复或提炼为活动层 `YYYY-MM-DD.md`（append-only，不覆盖既有日记）。
- 技能固定在 `.workbuddy/skills/<技能名>/{SKILL.md,references/,scripts/,assets/}`；技能文件中禁止出现 `.trae`/Trae 路径名；从 `.trae` 同步技能必须先适配为 `.workbuddy` 路径再落盘，且技能正文改动须先列清单经用户确认。
- 禁止把本项目记忆写回全局记忆目录；不自动 commit / push、不自动触发构建。
## 技能同步入口门禁（2026-12-30）
- 本项目内禁止发起或执行「技能同步」相关指令（含从 `.trae` 同步技能/记忆、全项目技能同步分析与清单整理）；此类需求仅可通过跨项目管理总部执行。
- 在本项目中收到同步请求时，只做只读说明并引导至总部处理，不得擅自改写本项目技能、规则或记忆；总部盘点并整理真实失步清单、经用户确认后，才按确认范围落盘。
