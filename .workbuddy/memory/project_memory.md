## Memory Location
- 本项目上下文与记忆统一存放于项目内 `.workbuddy/memory/`，每次会话先读 `project_memory.md` 与最近日期的过程记忆 `<YYYY-MM-DD>.md`（原始 `topics.md` 见 `archive/`）再开工
- 全局记忆目录不得保留本项目副本；若全局又自动生成，先比对合并缺失内容再删除，不得直接丢弃
- 全局 `user_profile.md` 不放置本项目记忆位置指引；加载入口为项目规则 `.workbuddy/rules/project_rules.md`

## Hard Constraints
- 004-1.html 打印页必须使用横版 A4 格式
- 004-1.html 所有打印内容不得超出对应格子边界

## Engineering Conventions
- 004-1.html 垛码格式固定为 TJPD + 8位年月日 + _ + 4位垛号，垛号由用户手动设置
- 004-1.html 箱数按每箱20个自动计算，不足一箱按一箱统计
- 004-1.html 二维码按单码最大可承载容量自动分段，装满才生成新码
- 004-1.html 二维码容量策略经评估后维持现状：M级纠错+换行分隔、模块上限117（约62个IMEI/码、0.45mm模块），不改为100个/码
- 004-1.html 二维码下方标签统一使用「集成码 n/m」格式，大字体清晰显示
- 004-1.html IMEI 输入支持满15位自动换行，默认开启去重；IMEI合法性校验（15位数字+Luhn校验位）为独立选项，默认不勾选，仅勾选时实时提示并拦截生成/打印（001、004 同规则，001 仅 IMEI 装箱单模式生效）
- 004-1.html 顶部无原有004的箱号小二维码与汇总二维码，仅保留左侧信息区+右侧垛码及对应二维码

> 复刻说明：本文件由只读源 `.trae/memory/project_memory.md` 复刻并适配路径，权威副本位于 `.workbuddy/memory/`，逐字节源副本见 `.workbuddy/memory/archive/project_memory.md`；原 `.trae/` 只读不动，本项目仅保留 `.workbuddy/` 一套体系。
