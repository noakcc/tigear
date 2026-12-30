---
name: tigear
description: tigear 项目（001.html / 002.html / 004.html / 004-1.html 装箱单与集成码打印工具）的硬性约束、工程约定、记忆加载规则与协作习惯。打开本项目或编辑、生成、打印校验这些 HTML 页面时必须加载本技能；不用于其他项目。
---

# tigear 项目技能

本技能由项目内只读源 `.trae/rules/project-memory.md` 与 `.trae/memory/project_memory.md` 复刻、学习并适配到 `.workbuddy/` 体系；原始规则与项目记忆逐字节保存在 `references/project-rules.md`、`references/project-memory-source.md`，归档见 `.workbuddy/memory/archive/`。`.trae/` 为只读来源，任何任务都不得修改。

## 1. 记忆加载（强制，每次任务开始先做）

- 本项目上下文与记忆的唯一权威位置是 `.workbuddy/memory/`，随项目纳入版本管理；每次会话先读 `.workbuddy/rules/project_rules.md`、`.workbuddy/memory/MEMORY.md`、`.workbuddy/memory/project_memory.md`，再读最近日期的 `.workbuddy/memory/<YYYY-MM-DD>.md`（过程记忆，append-only）。原始 topics/session 逐字节档案见 `.workbuddy/memory/archive/<YYYYMMDD>/`。
- 不得依赖或读取工具全局记忆目录中的本项目副本（如 `%USERPROFILE%\.trae-cn\memory\projects\...` 或云端全局副本）；全局 `user_profile.md` 不放置本项目记忆位置指引；加载入口为项目规则 `.workbuddy/rules/project_rules.md`。
- 若全局记忆目录又被运行时自动生成了本项目内容，必须先与项目内文件逐条比对：把缺失的约束、摘要、会话明细按时间顺序合并进 `.workbuddy/memory/`，校验无误后再删除全局副本，禁止未合并直接丢弃。
- 记忆分工：过程流水（进度、现象、排查过程、结论）写 `.workbuddy/memory/<YYYY-MM-DD>.md`；长期规则与边界写 `.workbuddy/memory/project_memory.md`；可复用的干货归技能三层，三者不混写。新增/更新记忆先读后增量追加（append-only），不整篇覆盖。

## 2. 硬约束（必须遵守，逐条复刻自源 `project_memory.md`）

- **R1** 004-1.html 打印页必须使用横版 A4 格式。
- **R2** 004-1.html 所有打印内容不得超出对应格子边界。

## 3. 工程约定（逐条复刻自源 `project_memory.md`）

- **C1** 004-1.html 垛码格式固定为 `TJPD` + 8位年月日 + `_` + 4位垛号，垛号由用户手动设置。
- **C2** 004-1.html 箱数按每箱20个自动计算，不足一箱按一箱统计。
- **C3** 004-1.html 二维码按单码最大可承载容量自动分段，装满才生成新码。
- **C4** 004-1.html 二维码容量策略经评估后维持现状：M级纠错 + 换行分隔、模块上限117（约62个IMEI/码、0.45mm模块），**不改为100个/码**；后续如需调整容量必须由用户明确提出。
- **C5** 004-1.html 二维码下方标签统一使用「集成码 n/m」格式，大字体清晰显示。
- **C6** 004-1.html IMEI 输入支持满15位自动换行，默认开启去重；IMEI合法性校验（15位数字 + Luhn校验位）为独立选项，默认不勾选，仅勾选时实时提示并拦截生成/打印（001、004 同规则，001 仅 IMEI 装箱单模式生效）。
- **C7** 004-1.html 顶部无原有004的箱号小二维码与汇总二维码，仅保留左侧信息区 + 右侧垛码及对应二维码。

## 4. 页面与功能地图（从项目历史记忆习得）

| 页面 | 职责与已验证要点 |
| --- | --- |
| `001.html` | IMEI / SN 双模式装箱单；IMEI 模式下上限30，IMEI 合法性校验开关仅在该模式生效，切到 SN 模式自动跳过校验 |
| `004.html` | 纯 IMEI 装箱单；上限20；横版 A4 打印，条码为 CODE128 一维码，固定4等分行距、顶部对齐，箱号格式 `TJP` + 年月日 + 4位序号；右上角汇总二维码及其左侧箱号小二维码 |
| `004-1.html` | 集成码生成工具2026(康护全)；字段含厂商名称、品牌、品名、型号、颜色、箱数、总数量；垛码 + 集成码分段；其余规则见第 2、3 节 |
| `002.html` | 项目既有页面，修改前先读源码确认现状 |

改任一页面的 IMEI 输入、去重、Luhn 校验规则时，须横向排查 `001.html`、`004.html`、`004-1.html` 三处保持同口径（001 仅 IMEI 装箱单模式适用）。

## 5. 协作与验证习惯（从历史会话习得）

- 简体中文；结论先行，定位到具体文件与行号；只做要求内的改动，不做无关重构。
- 打印类改动必须实际渲染验证：横版 A4 一页内、内容不溢出格子、字号清晰、行距固定；二维码改动用无头 Chrome 渲染 + jsQR 解码验证内容正确。
- 原始文件只读边界严格尊重；`.trae/` 全程只读，不得写入或删除。

## 6. 更新本技能（仅在用户显式要求时）

- 禁止在任务过程中自动新增或修改任何技能文件（含 `SKILL.md` 与 `references/`）；发现的干货只作为候选，先列出拟新增/修改/删除清单及理由，取得用户明确确认后再写入。
- 本项目仅保留 `.workbuddy/` 一套规则、技能与记忆体系；`.trae/` 源文件只读，永不回写。

## 7. 参考文件索引

- `references/project-rules.md`：`.trae/rules/project-memory.md` 逐字节原文（记忆加载与全局目录清理规则）。
- `references/project-memory-source.md`：`.trae/memory/project_memory.md` 逐字节原文（硬约束与工程约定源清单）。
- `.workbuddy/memory/project_memory.md`：适配 `.workbuddy/` 口径后的长期约束清单。
- `.workbuddy/memory/archive/`：`.trae/memory/` 原始 topics / session_memory 逐字节归档。
