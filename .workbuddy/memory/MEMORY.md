# tigear 项目指令（打开项目自动加载）

## 会话启动强制加载顺序
1. `.workbuddy/rules/project_rules.md`
2. `.workbuddy/skills/tigear/SKILL.md`；同时读 `references/project-rules.md` 与 `references/project-memory-source.md`（`.trae` 源规则与项目记忆逐字节原文）
3. `.workbuddy/memory/project_memory.md`（全部硬约束与工程约定）+ `.workbuddy/memory/<今天>.md`（过程记忆，append-only）；原始 topics/session 档案见 `.workbuddy/memory/archive/sessions/`，源规则逐字节归档见 `.workbuddy/memory/archive/source-exact/rules/project-memory.md`

## 记忆写入与同步
- 本项目记忆的唯一权威副本在仓库 `.workbuddy/memory/`，随项目纳入版本管理；禁止使用工具全局记忆目录中的本项目副本，若被自动生成则先合并回本仓库再删除全局副本。
- 新增/更新记忆先读后增量追加（append-only），不整篇覆盖；本项目仅保留 `.workbuddy/` 一套规则、技能与记忆体系，不建立其他智能体的镜像目录。
- 技能文件（SKILL.md 与 references/）禁止自动更新，仅当用户显式要求时先列清单取得确认再修改；过程流水写 `.workbuddy/memory/<YYYY-MM-DD>.md`，干货归入技能三层，长期规则写 `project_memory.md`。

## 核心硬约束（完整清单见 project_memory.md 与 SKILL.md）
- 本项目上下文与记忆统一存放于项目内 `.workbuddy/memory/`，每次会话先读 `project_memory.md` 与最近日期的过程记忆 `<YYYY-MM-DD>.md`（原始 `topics.md` 见 `archive/`）再开工
- 全局记忆目录不得保留本项目副本；若全局又自动生成，先比对合并缺失内容再删除，不得直接丢弃
- 全局 `user_profile.md` 不放置本项目记忆位置指引；加载入口为项目规则 `.workbuddy/rules/project_rules.md`
- `.trae/` 为只读原始来源，全部规则与记忆已复刻至 `.workbuddy/`，任何任务都不修改 `.trae/`
- 004-1.html 打印页必须使用横版 A4 格式
- 004-1.html 所有打印内容不得超出对应格子边界
- 004-1.html 垛码格式固定为 TJPD + 8位年月日 + _ + 4位垛号，垛号由用户手动设置
- 004-1.html 箱数按每箱20个自动计算，不足一箱按一箱统计
- 004-1.html 二维码按单码最大可承载容量自动分段，装满才生成新码
- 004-1.html 二维码容量策略经评估后维持现状：M级纠错+换行分隔、模块上限117（约62个IMEI/码、0.45mm模块），不改为100个/码
- 004-1.html 二维码下方标签统一使用「集成码 n/m」格式，大字体清晰显示
- 004-1.html IMEI 输入支持满15位自动换行，默认开启去重；IMEI合法性校验（15位数字+Luhn校验位）为独立选项，默认不勾选，仅勾选时实时提示并拦截生成/打印（001、004 同规则，001 仅 IMEI 装箱单模式生效）
- 004-1.html 顶部无原有004的箱号小二维码与汇总二维码，仅保留左侧信息区+右侧垛码及对应二维码
