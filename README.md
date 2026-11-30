# leanflow

A lean, explicit-invocation workflow plugin for Claude Code.

告诉 leanflow 你要什么结果。**开发场景决定从哪儿做起，`--level` 决定交付证据，`--goal` 决定原方案未达标时要不要自己换办法继续。** 不选参数也能直接开发。

```text
/leanflow:execute 修复订单导出金额不一致
/leanflow:execute --level poc --goal 用这两份账单生成月度汇总，两个总额都要与原账单一致
/leanflow:plan --level strict 为已有订单导出增加日期筛选
/leanflow:execute
```

`plan` 只保存方案，开启目标模式也不会自动实施。`execute` 可以从新需求开始，也可以用任务 id 或记录绝对路径续跑。不带参数时续跑当前明确的未完成任务；多个候选才问，不重开已完成的任务。

## 选你需要的证据

| 档位 | 什么时候用 | 你会拿到什么 |
|---|---|---|
| `general` 默认 | 不想选流程，只想把这件事做好 | 能直接证明本次改动的最小检查。没有具体风险就不例行派 reviewer |
| `poc` | 时间或资源紧，先交付核心能力 | 能实际使用的核心路径、一个代表性样例、复跑方法，以及会影响使用的取舍。默认不独审 |
| `reviewed` | 日常交付，希望有人独立看过 | 本次行为的基本快测和独立 Review，修后只复核相关问题 |
| `strict` | 改错代价高，还要知道哪些旧行为没坏 | 独立 Review，受影响的异常、边界和回归证据 |

PoC 也可以是生产功能。比如今天要把筛选后的订单导出给运营，可以不做自定义列，但不能为了赶时间导出全部订单。

新任务不继承项目旧默认或上一个任务的档位。「用 leanflow 的 PoC 档」也算显式选择。续跑同一个任务则沿用已保存的约定。**历史 low/medium/high/xhigh/max 可原样恢复或显式导入，不自动映射。** 比如旧 high 仍要独立 tester，而新 strict 不会仅因档位启动浏览器。

各新档位都按验收问题选测试层：金额算得对不对，用已知账单核对；点击后浏览器有没有真的下载文件，才跑相关浏览器路径。有效证据复用，不让实现者、协调者和 reviewer 依次重跑。修 bug、重构、性能优化等常见任务的取证例子见[开发做法](references/practices.md)。

## 需要 Agent 追到结果时，用 `--goal`

在账单例子中，导入代码已写完、单测全绿，但第二份总额不对，就继续定位差额、调整实现、用原账单复测。两份都对上就停，不顺手做仪表盘。只有改变产品取舍、缺少授权或环境、预算不足或反复尝试没有新证据，才带着缺口暂停。

目标与档位独立。可观察的达标条件随任务保存，中断从差距续跑。它不授权后台运行、发布或代替用户通过人工验收。日常使用不要求打分或填反馈表；先依据实际使用中反馈的问题调整规则。

## 命令与本地记录

| 命令 | 作用 |
|---|---|
| `/leanflow:plan`、`/leanflow:execute` | 只做方案，或直接实施/续跑；均支持显式 `--level` 与 `--goal` |
| `/leanflow:review`、`/leanflow:debug` | 独立审查指定任务或 diff；复现故障、定位并验证修复 |
| `/leanflow:verify`、`/leanflow:finish` | 只核对验证缺口；沿用现有证据补交付与 UAT |
| `/leanflow:memory` | 列任务、查看、迁移存储或导出精选快照 |

每个需求只写一份 `tasks/<id>.md`。Git 项目存于 Git common dir 下的 `leanflow/`，不进 Git 索引。多个 worktree 可读同一记录，但恢复时要核对代码是否也已转移。非 Git 项目用根目录的 `.leanflow/`；以后 git init，在暂存前用 `/leanflow:memory migrate` 原样迁入 Git 管理目录。历史 `project.md` 保留笔记，不再用于选档。

```text
/leanflow:memory list
/leanflow:memory show monthly-bills
/leanflow:memory export monthly-bills --to docs/leanflow/monthly-bills.md
```

交付记录保存验证、Review、E2E、用户验收（UAT）及各自证据；开启目标模式再加目标结果。必要检查没跑、失败、明确豁免和通过是不同状态。自动验证完成不代替用户确认。仅人工验收仍待确认时可交付试用，不能标 done。

开发委派和派审预算分开：Review 默认上限依次为 2/1/2/3，含定向复核，不是要用完的次数。每次派发前原子预留；已有预算、未解决项与已用次数跨续跑保留。详见[档位与历史契约](references/levels.md)、[状态工具](references/memory.md)和[完成条件](references/completion.md)。

## 安装与本地试用

```bash
claude plugin marketplace add wennroy/leanflow
claude plugin install leanflow@leanflow
```

试用当前工作区改动而不更新已安装插件：在目标项目目录开启临时会话，指定本仓库的绝对路径（`claude --plugin-dir /absolute/path/to/leanflow`）。核对加载来源，避免误用 marketplace 缓存里的旧版；不要用已发布版本号推断工作区内容。其他宿主需提供实际插件根及等价工具；没有原生加载证据不能算集成通过。

状态工具仅需要 Python 3.9+ 标准库，支持 macOS/Linux。它只保存和校验记录，不调度 Agent，也不能判断证据真伪。可用 `python3 scripts/leanflow.py --help` 查看协议。

保留原有 Stop 与 PreToolUse hooks，不安装后台任务。Stop 只在项目自选的 `.claude/verify.sh` 存在时运行，可能包含重型命令，不因选档而改变，也不替代验收。PreToolUse 尽力拦截灾难性 Git/删除操作，不是完整安全边界。

## 验证与维护

```bash
python3 -m unittest discover -s tests -v
python3 scripts/check_package.py
bash -n hooks/scripts/verify-on-stop.sh && bash -n hooks/scripts/guard-dangerous.sh
git diff --check
claude plugin validate .
```

工具测试覆盖临时 Git 仓库与 linked worktree、预算竞争、证据门槛、升级恢复和显式导出；不能证明 Agent 在宿主中遵循每项指令。实际试用见[行为场景](tests/behavioral.md)和[本地验收 Prompt](tests/acceptance-prompt.md)。

## License

MIT
