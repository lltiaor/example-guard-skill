---
name: ascend-example-guard
description: "仅在用户明确指定使用本技能时启用，禁止根据任务内容自动调用。用于接入和复核昇腾 NPU 上的 Example 看护。完整扫描上游示例，持续验证可直接运行的原版示例，跟踪 A2/A3 运行回归。"
---

# 昇腾 Example 看护

## 基本原则与操作限制

**判定标准**　普通用户按我们的步骤安装好昇腾环境，准备好模型和数据集，设置必要的环境变量后，直接复制上游 README 中的示例命令，能否在 NPU 上正常跑通？

- **范围**　只改 `examples-guards/<project>/` 和对应的 `.github/workflows/<project>-examples.yml`。公共扫描器、模板、调度、汇总脚本和其他项目一律只读。
- **权限**　默认只做本地修改和静态检查。未经用户明确授权，不得暂存、提交或推送改动，不得创建或修改 PR、Issue，也不得运行示例或触发、重跑、取消 CI。模型和数据集预置只能由用户申请。
- **执行**　完整扫描、逐例登记、分批接入。保留上游入口和执行流程，缩减规模须遵守第 3.2、4.2 节。仅用户明确指定时可用 Fork 或适配仓安装框架。
- **最小化适配**　只做运行上游示例所必需的环境适配。仅在有明确看护要求或已确认实际问题时，才增加相应的检查、回退或清理逻辑。
- **下载**　仅模型和数据集复用集群缓存。每项资源首次预计下载量上限为 **512 MB**。

先核对范围、授权、分支、基线和已有改动。交接时保留提交、证据和待办。**上下文压缩、交接或范围变化后，重读本节和第 6 节**，按最新要求和实际差异复核进度。

## 1. 确定版本和扫描范围

`target_ref` 默认留空。每轮取上游最新正式 release，无正式版时取最新 `main`。没有 `main` 时将 `default_branch` 设为实际默认分支。查询失败须报告，不沿用旧版本。

配置 `examples_repo` 时，示例取该仓库默认分支的最新提交。扫描和 A2/A3 使用同一版示例。分别记录示例和框架的仓库及提交 SHA，不固定被测项目版本，第三方依赖可固定。

从上游目录树盘点入口，检查根目录、Notebook、无后缀文件和排除目录。路径相对示例仓库根目录，区分大小写。

- `scan.root` 递归扫描一个或多个目录，`''` 表示仓库根。`scan.include_extensions` 覆盖实际入口的全部后缀，不添加未使用的后缀。
- `scan.paths` 补充目录外或后缀未覆盖的文件。合并去重后，`scan.exclude` 只排除非独立文件和等价包装。目录覆盖全部子路径，慎用整目录排除。
- **同类示例**　验证目标和执行路径等价时，优先选上游提供的 CI 配置或最小完整配置。模型架构、并行策略、算子、显存优化或规模相关问题有独立验证价值时分别看护，不因模型大或耗时长而排除。

## 2. 示例分类与分批接入

首轮完整登记所有独立示例。按当前上游 README 和实际调用链判断，不能仅凭 `cuda`、`npu` 关键词或框架整体能力分类。

**分批接入**　首批接入数量不限，优先选择依赖简单、资源就绪、能覆盖核心流程的示例。先在 A2/A3 上验证共用环境，跑通后再按依赖和验证目标逐批扩展。已有项目保留原有看护，分批接入新增示例。

- **`supported`**　已纳入看护且原版入口有直接运行依据的示例，包括框架自动识别 NPU 或安装指定适配框架后可用的情况。核实命令、资源和成功判据。已实现 setup 和 run 但未实测的记为待验证。
- **`unsupported`**　登记两类独立示例，用路径上方的一行注释区分。
  - **待适配**　尚未接入的示例用 `# [待适配]` 注明待办。每批复核，补齐 setup 和 run 后移入 `supported`，注释改为示例用途。若确认不支持，去掉标记并写明原因。
  - **确认不支持**　在当前昇腾环境、硬件资源及允许的适配范围内无法直接完成验证，写明原因。文档或源码足以确认时无需试跑。

下例展示 `examples_manifest.yaml` 的写法，尖括号内填实际 Runner 标签和镜像。

```yaml
scan:
  root: examples
  include_extensions: ['.py', '.sh']
  exclude:
    # 数据加载工具，由训练入口导入。
    - examples/common/data.py

supported:
  # 使用上游 Trainer 完成监督微调。
  - path: examples/sft/train.py
    profile: sft_train
    runner: <A2_RUNNER>
    image: <A2_IMAGE>
    a3_runner: <A3_RUNNER>
    a3_image: <A3_IMAGE>
    timeout_minutes: 120

unsupported:
  # [待适配] 基础训练跑通后接入张量并行训练。
  - examples/sft/train_tp.sh
  # 启动器仅允许在指定的 A100 远程实例上运行。
  - examples/launch_a100.sh
```

每条上方用一行注释说明用途或分类原因。默认成对配置 `a3_runner` 和 `a3_image`。模型、参数和设备由脚本管理，不在 `overlay_args`、`npu_devices` 中重复设置。迁移旧字段前先查调用关系。

- **对账**　`upstream_examples` 统计去重、排除后的上游文件。与清单双向比对，漏登记的文件见 `missing_paths`，未匹配的登记路径见 `unmatched_paths`。核对仓库、版本、文件变动和扫描规则。
- **计数**　同一 `path` 只对账一次，不同配置用不同 `profile` 和任务名。`supported` 按配置去重，A2/A3 不重复计数。`source: project` 自写用例计入其中并单列 `self_examples`，查本地文件，不参与上游对账。禁止改来源规避检查。

## 3. 实现 setup 和 run

### 3.1 脚本组织与职责

看护代码只写在 `setup_example.sh` 和 `run_example.sh`。每个 `supported` 配置对应 `setup_<profile>()` 和 `run_<profile>()`，按 `profile` 分派。仅传路径时先映射，未知或歧义即报错。脚本内可共享函数，Python 内联执行。除第 3.2 节的原版副本外，不另建或生成脚本。

- **setup**　按例准备依赖、模型、数据和环境，优先复用镜像的 NPU 基础栈。默认从 `$TARGET_ROOT` 安装或加载本轮项目，从 `$EXAMPLES_ROOT` 读取示例，不重复查询版本或拉取源码。跨步骤用 CI 环境文件或作业私有文件传值。
- **run**　复用 setup 的环境和输入，在指定目录直接执行上游 README 的命令。未给出命令时核对上游启动脚本、配置或 Notebook。保留原有参数解析、阶段顺序及错误传播，确认主进程、子进程和回调加载的代码来源正确。

### 3.2 环境适配与规模调整

**保持验证目标不变。** 适配前根据上游 README、原版脚本和配置明确验证目标与核心执行路径。即使上游提供可选参数，也不得为跑通而切换算法、替换核心组件或关闭被验证功能。

- **环境**　可设置路径、端口、设备编号和官方支持的 NPU 后端，按上游要求转换权重。默认不得调整卡数。
- **训练规模**　只允许调小训练总轮数或总步数，优先用上游命令行参数、环境变量或配置项。模型、精度、并行策略、batch、序列长度、每轮采样量及评测和保存周期保持不变。
- **硬编码例外**　仅当训练总轮数或总步数写死且无覆盖接口时，按原相对路径在作业私有目录创建独立副本，只调小该数值。运行前核对差异并记录新旧值。目标参数须恰好匹配一处且无其他改动，否则报错退出。禁止通过软链接写回原仓。
- **Fork 或适配仓**　仅限用户指定的仓库，每轮优先取最新 `main`，无 `main` 时取默认分支。遵循官方构建和子模块要求，仅使用官方流程自带的框架补丁，仍执行原仓示例。
- **禁止**　修改原仓文件、框架或安装脚本，自写补丁、替换函数、拦截命令、改写调优流程、替换评测集或绕过报错。上游要求 `bash run.sh` 时，不得解析脚本重组参数后另行提交训练。

### 3.3 运行要求

- A2/A3 默认共用入口、模型、数据、规模和验收标准。记录环境差异和实际参与计算的卡数，资源暂时不足时报告受阻，不自行减卡。
- 直接执行上游命令，用 `set -euo pipefail` 或等效方式保留真实退出码。复用上游、公共模板和 Runner 已有的进程管理、超时、日志及清理机制。
- 验收以上游要求和自带检查为准。Agent 结合运行日志复核核心流程，不将复核项写成脚本的额外失败条件。

## 4. 集群资源、缓存与下载

### 4.1 查询集群配置

接入 Ascend/docs 时，按需查询官方资料。

| 要确认的事项 | 查询入口 |
|---|---|
| 仓库可用的 Runner 标签、资源与镜像要求 | [仓库标签](https://github.com/Ascend/docs/blob/main/.github/actionlint.yaml) · [Runner 接入指导](https://ascend-gha-runners.github.io/docs/user-manual-gha-zh/) |
| 可调度的集群及共享盘 | [Runner 路由表](https://github.com/ascend-gha-runners/sync-tools/blob/main/model-library/runner-map.json) · [共享盘与缓存路径](https://github.com/ascend-gha-runners/sync-tools/blob/main/model-library/RUNNERS.md) |
| 模型、数据集与版本 | [模型库](https://ascend-gha-runners.github.io/docs/Model-Library/) · [各集群台账](https://github.com/ascend-gha-runners/sync-tools/tree/main/model-library) |
| 软件包缓存与代理 | [缓存服务](https://ascend-gha-runners.github.io/docs/feature/) · [GitHub 代理](https://github.com/ascend-gha-runners/docs/blob/main/docs/action_test/self-hosted-validation-report.md) · [缓存审计策略](https://ascend-gha-runners.github.io/docs/cache-audit-strategy-zh/) |
| 排队、失联、网络或挂载异常 | [常见故障](https://ascend-gha-runners.github.io/docs/error-types-zh/) · [基础设施测试大盘](https://ascend-gha-runners.github.io/test/) |
| Job 容器的创建、挂载、执行、文件同步与清理 | [runner-container-hooks](https://github.com/opensourceways/runner-container-hooks) · [Kubernetes 实现](https://github.com/opensourceways/runner-container-hooks/tree/main/packages/k8s/src) |

在路由表的 `map_by_repo["Ascend/docs"]` 下按完整 Runner 标签查候选集群。同一标签可能调度到不同集群。实际挂载、可用空间、代理和网络表现以当前作业为准。

### 4.2 模型和数据集缓存

试跑前按第 4.1 节核对 A2/A3 预置情况。Ascend/docs 默认从 `$HOME/.cache/huggingface/hub` 和 `$HOME/.cache/modelscope/hub` 查询集群预置模型。挂载路径有差异时以 Runner 官方配置为准。

**共享缓存只读，不自行挂载或遍历其他目录。** setup 优先用 [Hugging Face](https://huggingface.co/docs/huggingface_hub/en/guides/download) 和 [ModelScope](https://github.com/modelscope/modelscope_hub) 原生 SDK 离线查询，核对版本和完整性后复用。仅对缺失或损坏的文件用 SDK 预估下载量，按第 4.3 节补齐到作业私有目录。

不自行替换模型。仅在不影响验证目标时裁剪上游指定的真实数据集，保留格式、字段、标签、任务类型和关键样本特征，保证完整 batch。不得挑选简单样本或裁剪要求全量评测的数据集。

### 4.3 下载限制

setup 下载前逐项核算。**每个 Job 内，每个模型、每个数据集和每项辅助材料的首次预计下载量上限均为 512 MB（512,000,000 字节）。**

- 模型和数据集只计算需补齐的文件，同一资源的分片合并计算。其他材料直接下载，不查缓存、不建缓存。
- 分段读取按各段合计，客户端限制读取量。下载整包后再抽样的，按整包计算。
- 任一项超限或无法确定上限时，下载前报错退出。模型和数据集按第 4.5 节处理。
- 不做多源测速。允许有限重试、续传或换源，重复传输不计入首次预估。

pip、uv 沿用集群索引和代理，必要时回退到公共镜像。GitHub 公共文件走集群 GitHub 代理。

### 4.4 临时目录与清理

setup 用 `mktemp -d "${GITHUB_WORKSPACE:?}/.example.XXXXXXXX"` 创建作业私有目录，存放大文件和软链接。资源只准备并校验一次，通过 `$GITHUB_ENV` 传递目录路径，供 run 和各 rank 复用。

Runner 会在脚本步骤间同步 `$RUNNER_TEMP`（通常为 `/__w/_temp`），不要在其中存放大文件或软链接。小型临时文件可用 `/tmp`。

`/__w` 默认使用 `emptyDir` 临时卷。Job Pod 删除时，卷内文件自动回收，无需为每个示例编写退出清理逻辑。**运行中仍需及时清理下载残片和不再使用的大文件。**

### 4.5 模型和数据集预置

**模型和数据集预置只能由用户申请。** Agent 仅可整理申请材料和提供入口，禁止代改申请文件、代提 PR 或 Issue、通过 API 或工作流触发同步，也不得将自动申请逻辑写入看护脚本。

模型或数据集预计下载量超限、大小未知、需要授权、空间不足或反复下载影响看护时，主动告知用户受影响的用例和原因。列出缺失证据、预计下载量、仓库、完整 Runner 标签、来源平台、资源 ID 及版本。数据集另注明配置和 split。请用户亲自按 [sync-tools 公开资源申请流程](https://github.com/ascend-gha-runners/sync-tools#入口一业务提-pr推荐fork-pr-一样生效管理员打标签放行)或[受限资源说明](https://github.com/ascend-gha-runners/sync-tools#需要-token-的模型私有gated)办理，材料中不包含凭证。

若 setup 发现必需资源尚待预置，打印原因并以非零状态退出，不进入 run。该用例保留在 `supported`，注明对应机型待验证，继续其他用例。预置完成后，在目标 Runner 上复核文件并按原标准验收。

## 5. 实机验证与回归处理

试跑前先做本地检查并核对授权。以上游 README、脚本及自带检查为准。无额外要求时，核心流程在 NPU 跑完且正常退出即可，不另加指标、日志或产物要求。

- **通过**　核对关键步骤和子进程，确认示例正常结束并满足上游要求。缩减后，评测、保存等必要阶段仍须按验证目标要求的次数执行，结果注明“缩减规模验证通过”。
- **未通过**　运行或上游检查失败、来源错误、违规修改、接管启动、跳过核心阶段或回退到 CPU。超时或主动中止不得判为通过。失败或存疑时查日志、产物及 `result.json`。
- **待验证**　`supported` 中未执行、setup 失败、仅复用历史结果或证据不足的任务。待适配项不计入实机任务数。

环境或看护故障、偶发 OOM、仅部分机型失败或原因未明时，保留 `supported` 并复测。排除这些情况后，若确认当前版本在所有目标机型上均无法按规范完成验证（如硬件容量不足导致 OOM 稳定复现），可移入 `unsupported` 并保留证据。

回归时保留历史通过记录，对比版本和日志，在允许范围内尝试修复。确认上游问题后，获用户授权再提交 Issue。版本更新时复核相关条目，恢复支持后重新纳入看护。

分类或路径变化后重新对账，移出时只清理该例专属的函数、分派、依赖和资源。不得为消除失败而缩小扫描、撤掉 A3 或移动条目，也不得将已接入的失败用例改标为待适配。

## 6. 最终验收与交付

交付前重读开头和本节。始终核对修改范围，其余按任务和最终差异检查。违规记为未通过，无法核实记为待验证。改动后重查受影响项。

### 6.1 本地验收

- [ ] 对照基线检查分支、暂存区、工作区和未跟踪文件，列出越界路径，保留用户改动。
- [ ] 版本和来源符合要求，未固定被测版本或自行换仓。
- [ ] 对照上游目录复核扫描范围、后缀、排除项和同类示例。`unsupported` 逐条注明不支持依据或用 `[待适配]` 标明待办。
- [ ] 复用 `scripts/examples_check.py`，目标项目 `status=success`、`missing=0`、`unmatched=0`。遇到 `error` 查 `detail`。
- [ ] 逐条核对 `path → profile → setup → run` 和 A2/A3 矩阵，无遗漏或残留。
- [ ] 仅用两个看护脚本直接调用上游入口，无自写补丁、命令拦截或启动流程重组。
- [ ] 遵循最小化适配原则，无重复的环境校验、进程管理、超时、日志或清理逻辑，无自定义验收条件。
- [ ] 核对卡数、单轮配置和数据裁剪。若使用副本，确认差异仅为训练总轮数或总步数，验证目标和核心路径不变。
- [ ] 共享缓存只读，逐项预估下载量并限制分段读取，预置由用户申请。
- [ ] 检查语法、跨步骤传值、超时、退出码和日志脱敏。

### 6.2 实机验收

按本轮提交的 `supported` 配置和机型确定预期任务，逐一按 `path + profile + 机型` 核对 Job，排除监控、发布和汇总。重试去重，注明轮次。A2/A3 分别核算，`预期数 = 通过数 + 未通过数 + 待验证数`。不拼接不同提交的结果，受改动影响的用例标为待复测。

### 6.3 交付要求

报告范围、提交、版本、规模差异和 `upstream_examples`、`self_examples`、`supported`、`unsupported` 数量。待适配项计入 `unsupported` 总数，按清单注释单列其中的待适配数量和下一批计划。

本地、A2、A3 分开汇报，合并通过项，异常和待验证项附原因及证据，未实测须明确说明。仅当本地验收和本轮预期任务全部通过时才能报告通过。仍有待适配项时，结论仅限已接入范围。

修改后只为本次改动提供由用户执行的暂存、提交和推送命令。
