# 项目上下文与记忆加载规则

## 记忆位置（唯一权威）
- 本项目全部上下文与记忆文件存放在项目内 `.trae/memory/` 目录，不依赖任何全局记忆目录。
- 目录结构（V1.0 统一规范）：
  - `.trae/memory/project_memory.md`：项目硬性约束与工程约定。
  - `.trae/memory/sessions/YYYYMMDD/topics.md`：当日话题摘要（固定文件名）。
  - `.trae/memory/sessions/YYYYMMDD/session_memory_<session_id>.jsonl`：当日会话明细。

## 会话加载
- 每次开启新会话，必须先读取 `.trae/memory/project_memory.md` 与最近 `sessions/YYYYMMDD/` 目录下的 `topics.md`，再开展本项目工作。
- 需要追溯历史时，再按日期目录读取对应的 `session_memory_*.jsonl`。

## 写入与清理
- 新增的项目过程记忆（进度、现象、排查过程、结论）一律写入本项目 `.trae/memory/`，不得写入全局 `~/.trae-cn/memory` 下的项目目录。
- 全局记忆目录中不得保留本项目的任何记忆副本。若发现全局目录又自动生成本项目内容（如 `~/.trae-cn/memory/projects/-d-noak-cc-html-tigear-*/`），必须先与项目内文件比对：把缺失的 `project_memory.md` 条目、`topics.md` 摘要、`session_memory_*.jsonl` 记录按时间顺序合并进 `.trae/memory/`，校验无误后再删除全局副本，禁止未合并直接删除。
- 全局 `user_profile.md` 只保留跨项目的习惯与偏好，不再放置本项目的记忆位置指引（包括「所有项目记忆放项目内」这类泛指条款）。

## 记忆目录结构规范 V1.0（2026-12-30 锁定；结构变更必须经用户确认并升版本号）

- 记忆唯一根目录 `.trae/memory/`，固定结构：
  - `project_memory.md`：长期记忆唯一文件；
  - `sessions/<YYYYMMDD>/`：过程记忆，日期目录只能位于此层；目录内固定为 `topics.md`（当日主题索引，必有）与 `session_memory_<session_id>.jsonl`（平台生成的过程记忆，可多个）；
  - `registry/`：仅总部 AI.BOSS管家 使用（`projects.md`、`tasks.md`），其他项目不得自建；
  - `archive/`：只读历史冷备，不参与加载。
- 禁止在 `memory/` 根下直接创建日期目录（旧格式已统一迁入 `sessions/`）；禁止新增其他目录类型、更改固定文件名；任何结构或命名调整须用户明确确认并升版本号，智能体不得自行改结构。
- 写入规则：过程信息（进度、现象、排查）写当日 `sessions/<YYYYMMDD>/`；长期有效结论提炼进 `project_memory.md`；先读后追加、增量写入，不整篇覆盖；禁止写回全局 `~/.trae-cn/memory/projects/`。
- 技能固定在 `.trae/skills/<技能名>/{SKILL.md,references/,scripts/,assets/}`；技能文件中禁止出现 `.workbuddy`/WorkBuddy 路径名，从 `.workbuddy` 同步技能时必须先适配为 `.trae` 路径再落盘（技能修改仍须先列清单经用户确认）。

## 同步指令入口限定（2026-12-30 用户确立）

- 「从 `.workbuddy` 同步技能/记忆」「全部项目同步分析」等**以 `.workbuddy` 为源的跨工具同步指令，禁止在本项目窗口发起或执行**；唯一入口是总部 AI.BOSS管家 项目（`.trae/memory/registry/projects.md` 为项目台账）。由总部统一只读盘点、出具《失步补齐清单》、经用户确认后再落盘。
- 本项目会话收到此类同步请求时，**不复制、不合并、不移动、不写入任何技能或记忆文件**，只做只读查看与情况说明，并提示用户转到总部 AI.BOSS管家 发起。
- 边界：基于本项目实际开发、由用户明确提出的技能更新（仍须先列清单经确认）不受本条限制；本条仅限定"以 `.workbuddy` 为源的跨工具同步"。
- 总部执行同步时遵守统一口径：技能文件不得出现 `.workbuddy` 路径名；补齐失步进 `.trae` 活结构而非拷贝封存；V1.0 目录结构不变；不 commit、不删除 `.workbuddy` 文件。