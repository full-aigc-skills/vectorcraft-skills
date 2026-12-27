---
name: vectorcraft-cli-setup
description: 当需要首次安装、摘要校验、版本检查与缺失运行时排障时使用 VectorCraft。配套执行技能提供首次安装和公开 CLI 入口。适合核对平台架构、运行目录与版本锁，尤其要避免把缓存目录存在当安装成功。
license: Apache-2.0
---

# VectorCraft CLI 安装诊断

## 快速开始

- “看一下当前机器能不能运行固定版矢量工具，别替换旧版。”
- “只检查矢量工具诊断所需的平台架构、运行目录与版本锁，先给我缺项清单。”
- “帮我复核矢量工具诊断，重点排查是否把缓存目录存在当安装成功，按证据逐项说明。”

## 能力边界说明

矢量设计师什么时候用本技能？需要矢量工具诊断时，个人直接说目标。团队可补充偏好（是否仅诊断）、保留项和复核人代号。

- **擅长**　检查平台架构、制定矢量工具诊断步骤、复核版本锁。
- **需补材料**　平台架构不明时给样本或说明；运行目录有歧义时给范围；版本锁未定时先给方案。
- **不适用**　判定商标权属，请由权利人确认素材许可与使用范围。不绕过版本校验，改查来源；不替换未知旧目录，改用独立目录。

**禁止行为与隐私**　最小权限。授权原稿、隐藏图层和客户标识用代号替换。不上传日志原文，去掉本机绝对路径、凭据和私有文件名。禁止猜测数据或编造成功。

## 工作流

### Step 1　确认意图
核对宿主加载路径和锁定版本，先给可执行项与待确认项。
### Step 2　检查输入
核对目标画板、对象标识和坐标单位。信息不足先按只读假设列方案，再问会改变结果的缺项。
### Step 3　安排顺序
多项任务先保全未选择的对象与原画板，再处理影响判断的输入，最后调整偏好。
### Step 4　按下文操作
先只读核实运行位置和状态，获准后仅处理已确定的缺项。
### Step 5　验证结果
只读请求只汇报观测。实际执行后，逐项回读状态，区分工具可用、实际调用和产物验收。说明判断依据，缺证据标待核。

## 具体操作

本技能负责首次安装、摘要校验、版本检查与缺失运行时排障。与同包技能按名称交接，单独安装可查阅本技能，执行时还需要 `vectorcraft-harness`，按名称加载，不读取兄弟目录。调用固定官方 vectorcraft-cli，保留原生编辑工程。

## 输入与交付

输入为用户已确认的任务、素材、工程或对象、输出目录与修改范围；需要现有工程时先核对摘要。返回实际 CLI 结果、保存后的原生工程、需要的派生输出与核验记录。安装成功、命令目录存在与创作任务完成分别报告。

## 首次使用与公共入口

定位当前 SKILL.md 的真实目录。当前支持 macOS arm64、Python 3.11+；固定 CLI 安装到用户数据目录。已有任务授权覆盖必要依赖时通过实际加载的 Harness 执行安装器，不另造批准流程。

将 `SKILL_DIR` 设置为宿主实际加载的本 `SKILL.md` 所在目录（绝对路径）。用户级安装可能位于 `~/.agents/skills/vectorcraft-cli-setup`，项目级可能位于 `.agents/skills/vectorcraft-cli-setup`，插件可能位于其 `skills/vectorcraft-cli-setup` 或宿主缓存目录；以实际加载路径为准，不按当前工作目录猜测，也不搜索后随意选择重复版本。技能目录与 CLI 的用户数据安装目录是两个独立位置。

执行实现收敛在内置的 **vectorcraft-harness** 技能（随插件捆绑安装；单独安装用 `npx skills add full-aigc-skills/vectorcraft-skills --skill vectorcraft-harness`）。将 `HARNESS_DIR` 设置为该技能实际加载目录（绝对路径）；本技能的 `SKILL_DIR` 只用于读取自身的 `examples/` 与 `references/`。

```bash
: "${SKILL_DIR:?请先设置为本 SKILL.md 的实际所在目录}"
: "${HARNESS_DIR:?请先定位已加载的 vectorcraft-harness 目录}"
python3 -I -B "$HARNESS_DIR/scripts/bootstrap.py"
python3 -I -B "$HARNESS_DIR/scripts/cli.py" -- --version
python3 -I -B "$HARNESS_DIR/scripts/cli.py" -- commands
```

CLI argv 在 `--` 后，原生子命令必须放首位。安装参数放分隔符前；`--runtime-home` 可隔离缓存。锁定制品摘要失败、损坏安装或不支持平台时停止；不改 PATH、不执行浮动升级。原生帮助入口是 `help`；launcher 自身 `--help` 只说明启动参数。

## 场景操作

先读取系统/架构、Python 版本及用户已有授权；运行本技能 bootstrap.py。核对 JSON 回执中的可执行路径、摘要与版本；不依赖 shell PATH。重复调用复用固定安装，失败停止并记录具体错误。

`commands` 返回 JSON 参数目录；`run --in <工程> --cmd <id> --params <JSON> ... --export <新工程.vectorcraft>`，同批次解析对象 ID；convert 按扩展名输出。

不修改 PATH、不使用 sudo；版本损坏保留并报错，不自动升级。

原生组合与源工程修订使用 vectorcraft-harness 技能的 `scripts/workflow.py`；读取 [工作流合同](references/workflow.md)，模板在本技能 examples 内。只修改授权对象，原生工程和依赖素材保留，派生格式损失读取 [交换报告](references/exchange-loss.md)。

## 核验与恢复

命令非零退出不算完成；需要查看真实保存工程、导出、尺寸及媒体解码。超时结果标 unknown，先检查原任务/工程，不能自动重放编辑。现有原生工作流支持另存修订；对应项目摘要不符时拒绝覆盖。

## 按需参考与交接

- [实际命令证据](references/commands.json)：固定版本观察，仅作为路由与参数参考；实时结果优先，禁用项不执行。
- [工作流合同](references/workflow.md)：组合操作、原生保存、依赖收集与修订。
- 安装/诊断需要时交给 **vectorcraft-cli-setup**，完整任务路由交给 **vectorcraft-use**；缺少技能时使用 `npx skills add full-aigc-skills/vectorcraft-skills --skill <skill-name>`。不通过相邻文件路径加载其他技能。

本技能不提供虚构的登录接口；本地 headless 不要求云账户。完整 GUI、跨编辑器保真与创作质量按实际证据陈述。

当前运行时为基于官方 `v0.2.0` 的维护版 `0.2.0-craft.2`，由 `full-aigc-skills/vectorcraft-skills` 发布；安装记录明确区分维护版来源。SVG 工作流按原生绘制边界隔离画板，保守保留群组、裁切和未知范围依赖。

PDF 工作流绑定工程创建日期；缺少创建日期时保留首次导出日期记录。`pdf-export-date.json` 的摘要写入交付清单，返工时校验该记录；原生工程日期与修订历史保持可追溯。

## 完整原生命令使用

当前技能自带完整目录的参数说明与同会话入口，不受创作模板白名单限制。读取 [完整使用指南](references/command-usage.md)，按需查询 [命令参考](references/command-reference.md)；每条指令有技能路由、前置观察及验收状态。

```bash
python3 -I -B "$HARNESS_DIR/scripts/commands.py" list --filter QUERY
python3 -I -B "$HARNESS_DIR/scripts/commands.py" describe COMMAND_ID
python3 -I -B "$HARNESS_DIR/scripts/commands.py" run "$SKILL_DIR/examples/commands-advanced.json" --output /absolute/new-command-result
```

新入口执行前检查真实注册表与当前可执行状态，保留返回值引用和逐步回执；语义错误或超时不冒充成功。目录覆盖与直接原生使用不等于所有指令、GUI、交付或 Art 编排已验收。

完整工作流命令网关见 [使用说明](references/native-workflow.md)。固定 CLI 的版本与制品摘要以 vectorcraft-harness 技能自带的 `scripts/runtime.lock.json` 为准；技能包版本以对应发布标签为准。独立安装复验与全量逐命令验收分别记录，不以发布替代验收。

原生渐变、全局色板联动、多重填色与明确活动行场景，使用本技能的[可执行创建／返工说明](references/appearance-gradient.md)。

GUI任务可先使用本技能中的 [固定桌面安装](references/desktop-install.md)；安装、启动与实际GUI编辑分别核验。

业务任务从 [场景操作手册](references/business-scenes.md) 开始，按输入检查、模板适配、原生交付、局部返工和结果核验执行。

安装失败时读取 [首次使用诊断](references/first-use-failures.md)，按回执定位当前技能自身的 setup 入口；安装失败与原生调用失败分别处理。

相关创作任务读取 [对象选择与变换场景](references/object-selection-scene.md)，核对原生参数、对象上下文、局部返工与交付边界。

## 同目标执行保护

调用公开工作流前阅读本技能的 [执行登记与中断处理](references/output-execution.md)。竞争或未知状态不得删除登记、自动重放或换目标绕过核对。

## 操作合同与路由策略

按需读取本技能的[输入、前置状态、副作用、结果、恢复与验收合同](references/operation-contract.json)。合同引用的示例分为创建与返工，使用前绑定当前源工程和真实回执；普通工作流与完整命令计划格式分别处理。支持调用策略的宿主默认由 **vectorcraft-use** 路由，专项技能可显式调用；其他宿主依实际能力派发。

## Gotchas（常见误区）

1. **范围不清**　先答“暂按只读处理，缺少平台架构，请给脱敏样本或可访问位置”。不要只贴报错。
2. **把缓存目录存在当安装成功**　从实际入口读取版本，校验制品并保留旧目录。
3. **只按路径中心线判断可见边界**　同时检查描边、变换和裁切后的范围。
4. **中途断开**　保留现场，先核对安装目录、版本与回执，无法定位时标记未知。
5. **只看成功提示**　先核实版本锁，再给环境、已核操作和未决步骤。

## FAQ

**哪些信息必须先定？** 先确认平台架构、运行目录与版本锁。只要建议时可用虚构例子。
**能改默认值吗？** 可以指定是否仅诊断，和原要求冲突时先并列差异。
**最容易错在哪？** 把缓存目录存在当安装成功。从实际入口读取版本，校验制品并保留旧目录。
**如何独立检查？** 同时检查描边、变换和裁切后的范围。
**超时能再来一次吗？** 保留现场，先核对安装目录、版本与回执，无法定位时标记未知。
**团队交接看什么？** 交付环境、已核操作和未决步骤。本例逐项核对是否满足“执行入口、版本和摘要三者一致，不支持的平台单列”。

遇到误用读[反例与修正](references/anti-patterns.md)，遇到缺项、冲突或交接读[进阶问答](references/faq-deep.md)。
