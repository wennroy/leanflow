---
description: 单独核对任务的分档验证证据与验收缺口，不触发完整开发流程
argument-hint: "[任务 id/路径或改动范围]"
---

# /leanflow:verify

先确定 `<plugin-root>`：使用宿主给出的实际安装目录，或从本入口源文件/迁移 Skill 的祖先目录
查找 `.claude-plugin/plugin.json`（name=leanflow）与 `scripts/leanflow.py`。同会话核实后复用；
后文占位符替换成该绝对路径，不依赖 shell 中存在 `CLAUDE_PLUGIN_ROOT`。定位失败报告入口缺口，
不从其他源码目录猜测，不全盘搜索。

按 references/memory.md 定位已有任务，读取 references/completion.md 的「验证」；
路径相对 `<plugin-root>`。无任务时直接核对明确的改动范围，不强制建 plan。
有任务时遵循保存的 level，已有证据有效就复用，只补缺失/失效检查；用户明确重跑时遵从。

报告通过、失败、未验证、不适用、待人工确认及依据。按 `references/levels.md` 的实际契约检查：新档位只在低层不能说明关键行为时运行相关旅程；旧任务保留原 tester/Review 要求。无任务、未指定契约时用 general。

有任务时核对交付摘要及 delivery 缺口。开启 goal 时拿真实结果对照保存的条件；缺口不写成已达成。派发次数和 awaiting_uat 阶段都不能证明通过。不自动转成完整开发、复审或发布，修改代码遵从已有授权。
