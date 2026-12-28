# 项目上下文与记忆加载规则

## 记忆位置（唯一权威）
- 本项目全部上下文与记忆文件存放在项目内 `.trae/memory/` 目录，不依赖任何全局记忆目录。
- 目录结构：
  - `.trae/memory/project_memory.md`：项目硬性约束与工程约定。
  - `.trae/memory/YYYYMMDD/topics.md`：当日话题摘要。
  - `.trae/memory/YYYYMMDD/session_memory_<session_id>.jsonl`：当日会话明细。

## 会话加载
- 每次开启新会话，必须先读取 `.trae/memory/project_memory.md` 与最近日期目录下的 `topics.md`，再开展本项目工作。
- 需要追溯历史时，再按日期目录读取对应的 `session_memory_*.jsonl`。

## 写入与清理
- 新增的项目过程记忆（进度、现象、排查过程、结论）一律写入本项目 `.trae/memory/`，不得写入全局 `~/.trae-cn/memory` 下的项目目录。
- 全局记忆目录中不得保留本项目的任何记忆副本。若发现全局目录又自动生成本项目内容（如 `~/.trae-cn/memory/projects/-d-noak-cc-html-tigear-*/`），必须先与项目内文件比对：把缺失的 `project_memory.md` 条目、`topics.md` 摘要、`session_memory_*.jsonl` 记录按时间顺序合并进 `.trae/memory/`，校验无误后再删除全局副本，禁止未合并直接删除。
- 全局 `user_profile.md` 只保留跨项目的习惯与偏好，不再放置本项目的记忆位置指引（包括「所有项目记忆放项目内」这类泛指条款）。
