# 上游问题发现机制

> 配套文档：[需求分析](requirements.md) · [架构设计](architecture.md) · [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md) · 原始设计：[architecture-4plus1.md](../architecture-4plus1.md)、[upstream-issue-handling.md](../upstream-issue-handling.md)

## 1. 机制定位

上游问题发现机制要解决的核心矛盾是：

- 上游 README 写了「支持 ARM」，不等于在鲲鹏 + openEuler 上真的能按上游方式跑通；
- 把失败全部归因给上游，会产生无效 issue；把失败全部留给自己，问题会长期无人跟进。

因此本机制把「上游官方声明」「看板采集的证据」「在鲲鹏上的实测结果」三件事分开记录、交叉验证，**发现两者之间的缺口**，并把缺口变成可跟踪的上游问题。

它发现的对象有两类：

| 类型 | 说明 | 典型结果 |
|---|---|---|
| 机会型 | 新软件、新版本出现，需要判断是否纳入并验证 | 新版本事件、触发实测 |
| 风险型 | 声明支持但实测不通过、依赖本地补丁、上游源码在 aarch64 上有缺陷、上游明确不支持 | 上游问题工作项、通知、上游 issue / PR |

## 2. 问题从哪里来

```text
① 版本巡检 ──▶ ② 声明证据采集 ──▶ ③ 声明支持判级 ──▶ ④ 触发实测
                                                          │
                                                          ▼
⑧ 当前等级合成 ◀── ⑦ 实测判定 ◀── ⑥ 报告摄入 ◀── ⑤ CI 在鲲鹏上构建与测试
       │
       ├─▶ 声明与实测一致 ──▶ 更新展示，结束
       └─▶ 分歧 / 不通过 ──▶ ⑨ 问题分类与归因 ──▶ ⑩ 通知 / 上游问题跟踪 / 上游 PR ──▶ 新版本验证闭环
```

### 2.1 版本巡检

- 定时发现上游新版本，产生「新版本事件」，来源分为 `latest_release`（最新发布）与 `watched`（关注列表）。
- 版本事件驱动实测任务；同一版本重复触发由任务层幂等处理。

### 2.2 声明证据采集（L1–L5）

看板维护软件与采集配置，采集调度驱动采集 Agent 对上游仓库做检查，证据按版本存放在证据存储中，每条证据带 `check_id`、`result`、`artifact`、`source_url`、`checked_at`、`assessment_id`。

| 等级 | 页面文案 | 检查点 `check_id` | 说明 |
|---|---|---|---|
| `L1` | 上游支持 | `kp.l1.arm_ci`、`kp.l1.doc_declared`、`kp.l1.release_artifact` | 上游自己的 ARM CI、文档声明、发布制品 |
| `L2` | 中游支持 | `kp.l2.pypi`、`kp.l2.bioconda`、`kp.l2.bioconductor` | 中游包仓库是否有 aarch64 包 |
| `L3` | 中游支持 | `kp.l3.openeuler_image`、`kp.l3.openeuler_rpm`、`kp.l3.openeuler_conda` | openEuler 中游镜像 / RPM / conda |
| `L4` | 下游支持 | 无自动检查点 | 只能人工设置 |
| `L5` | 不支持 | 无 | 所有等级都不成立时的空集 |

**ARM CI 的验证深度 `test_depth`**（仅 `kp.l1.arm_ci`）：

| 值 | 含义 | 对自动升级/实测的意义 |
|---|---|---|
| `build_only` | 只在 ARM 上构建成功 | 必须补完整功能测试 |
| `smoke` | 构建后跑了基础用例 | 只需补覆盖 |
| `null` | 文档或发布包检查，不适用 | 从功能测试做起 |

约束：`kp.l1.arm_ci` 命中时 `ci_workflows[]` 至少带一条命中 ARM 的 job 记录（`job_url`、`conclusion`），且 `conclusion` 取该 ARM job 自身结论，不取整个 workflow run 的结论（例如 Mongoose 7.23 整次 run 因其它平台失败，但 ARM job 成功，仍视为 supported）。

### 2.3 声明支持判级

- 每个等级组内任一检查 `result ∈ {supported, arch_independent}`，该等级成立；
- 人工直接设置某等级时覆盖该等级的自动结果（`computed_by = manual`）；
- 所有等级组都不成立 → `L5`；
- 声明只按当前版本计算，不继承上一版本；
- 声明支持是一个**集合**（例如同时 `L1` 与 `L3`），`L5` 不与其它等级共存。

### 2.4 证据包导出（C1）与自动升级

看板触发实测时，证据导出器只导出容易用于构建的一条 L1 证据（**发布包 → 文档声明 → ARM CI** 取第一个命中），若该版本在 openEuler 镜像仓库已存在，再附带一条 `l3_evidence`；`L2` 不导出。

| 情况 | 导出证据 | L3 镜像 | 测法 |
|---|---|---|---|
| 发布包命中 | `kp.l1.release_artifact`，`artifact` 即 ARM 制品 | 有则带 | 直接取用发布包 |
| 发布包未命中、文档命中（如 Alluxio 2.9.6） | `kp.l1.doc_declared` | 有则带 | 从上游源码构建 |
| 前二者未命中、ARM CI 命中（如 Mongoose 7.23） | `kp.l1.arm_ci`，附 `ci_workflows` 与 `test_depth` | `7.23-oe2403sp4` 已有镜像 | 从上游源码构建；L3 镜像可作基础镜像 |

自动升级系统（B）拿到证据包后：

1. 生成 Dockerfile、`test.sh`、`image-info`、`meta.yml`、说明文档；
2. 在 x86_64 与 aarch64 上构建并测试；失败时把错误日志回灌给修复能力，**在容器内按行执行安装命令、失败当场修复**，通过后再反推 Dockerfile（见 [`工程经验总结v1.md`](../../工程经验总结v1.md)）；
3. 仅当验证通过后，以 `kunpeng/<software>/<version>` 分支提交 GitCode PR，标题形如 `【自动升级】[kunpeng-install:source] Mongoose 7.23`。

### 2.5 报告摄入与实测判定

CI 在 PR 阶段与合入后各跑一次测试，结果写入结果仓库（详见[鲲鹏实测机制](../kunpeng-runtime-testing/README.md)）。看板报告摄入器的处理：

- 从 `KunpengTest-pr` / `KunpengTest` 分支拉取报告，校验 schema，按版本对齐；
- PR 阶段 check 报告只记录「已测、未合入」（实测 `not_found`），**不参与等级合成**；
- 合入后的 merged 报告用于合成 `kp.rt.runtime_verified` 实测结论。

**实测状态（T）判定：**

| 实测状态 | 判定条件 |
|---|---|
| `supported` | `CI_passed=true`、`PR_merged=true`，且 Dockerfile 未修改上游源码 |
| `not_access` | `CI_passed=false`，或 Dockerfile 修改了上游源码 |
| `blocked` | `run_status ∈ {aborted, error}`，或版本 / 硬件不匹配 |
| `not_found` | 无报告，或 `CI_passed=true` 但 `PR_merged=false` |
| `not_applicable` | 无测试脚本（`skip_reason=no_test_script`），或人工标记 |

判定顺序：**人工 `not_applicable` → 版本对齐 → 构建结果 → 测试结果 → 合入状态 → 是否修改上游源码**。

- 版本对齐按核心段相等，构建戳后缀不参与比较；比较失败按 `blocked`，不做降级推断；
- **主环境**：`aarch64` + `openEuler 24.03 LTS SP4` + `kunpeng920`。只有主环境报告决定实测状态；其它硬件 / OS 报告只展示；
- 主环境多份报告：`KunpengTest` 的合入报告优先于 `KunpengTest-pr` 的 PR 报告；同一「硬件 × OS」取 `test_time` 最新一份；
- 主环境无报告 → `not_found`；结果仓库不可达 → 保持上一轮结论；schema 不兼容或解析失败 → 丢弃该报告，不改当前值；
- 人工标记 `not_applicable` 后报告不再覆盖实测状态，但报告仍展示；解除标记后按最新报告重算，不追溯历史版本。

### 2.6 当前等级合成（C）

```text
D = 声明支持（集合，空即 L5）
T = 主环境实测状态

T = supported                           → C = D ∪ {L1}；D 为空时 C = {L1}
T = not_access                          → C = D − {L1}；结果为空时 C = {L5}
T = blocked / not_found / not_applicable → C = D
```

**三个值分开存**（声明支持、鲲鹏实测、当前等级），按「软件 + 版本」保存，列表、详情、筛选、统计只读保存值，不在查询时重复推导。

> 注意：`upstream_supported`（测试报告里「上游是否原生支持 aarch64」）与软件列表的长期支持等级（L1–L5 声明/当前等级）不是同一个字段，页面与接口不得混用。

## 3. 上游问题如何判定

### 3.1 问题分类

| 类别 | 典型现象 | 归属 | 允许结论为「上游不支持」 |
|---|---|---|---|
| 上游不支持 | 上游没有 aarch64 产物；上游文档 / issue 明确声明不支持；已 EOL 或移除架构 | 上游 | 是 |
| 上游缺陷 | 未做本地修改，上游源码在 aarch64 上编译失败或运行崩溃 | 上游 | 是，需附证据 |
| 镜像构建问题 | Dockerfile 写错、基础镜像不存在、依赖安装失败、路径错误 | 本仓库 | 否 |
| 测试脚本问题 | `test.sh` 与服务启动方式不匹配、输出格式不符合解析约定、用例函数顺序与输出不一致 | 本仓库 | 否 |
| 基础设施问题 | 节点资源不足、网络超时、registry 不可用、docker daemon 异常 | CI 环境 | 否 |

**判定原则：只有排除「本仓库 / 测试脚本 / CI 环境」三类原因后，才允许在报告中写 `upstream_supported=false` 并把问题升级到上游。**

### 3.2 报告中的上游支持判定矩阵

由 CI 的 `_judge_upstream_support` 执行：

| Dockerfile 是否修改上游源码 | 功能测试 | `upstream_supported` | `unsupported_reasons` |
|---|---|---|---|
| 否 | 通过 | `true` | `[]` |
| 否 | 未通过 / 未执行 | `false` | 「功能测试未通过」 |
| 是 | 通过 | `false` | 「Dockerfile 修改了上游源码: line N: ...」 |
| 是 | 未通过 | `false` | 以上两条 |

**「修改上游源码」口径：只统计上游项目源码树内的实际改动**；改系统配置、测试配置、镜像内脚手架工程不算。核心规则：

- 行级：`git apply`、`patch -p<N>` / `patch < xxx.diff`、引用 `.patch`/`.diff`、`perl -i`；
- `COPY/ADD`：`--from=<stage>` 一律不算；源路径含 `src`/`source`/`patches` 路径段算；目标是绝对路径且位于 `/src/`、`/source/` 算；目标命中 `/src/main/`、`/src/test/` 不算（脚手架）；
- `sed -i`：目标是 `/etc/`、`conf/`、`.conf`/`.cfg`/`.yaml`/`.yml`/`.xml`/`.json` 等配置不算；`build.xml`、`pom.xml` 仍算；续行无法判断时保守算命中。

**规则效果（2026-11-02，1548 个 Dockerfile 中分层抽样 50 个）：**

| 规则 | 抽样精确率（不含边界） | 说明 |
|---|---|---|
| `.patch` / `.diff` | 100% | 仅新增文档类补丁属于边界 |
| `sed -i` | 80% | 已收窄配置类目标 |
| `COPY/ADD` | 16.7%（收窄前）→ 消除该类误报 | `src/main/java` 误判已修复 |

收窄后全仓对比：101 个文件由命中变为不命中，0 个新增命中。已知漏报：源码树内写入（`echo/cat > .../src/...`）、删除后重新生成（`rm -rf src && swagger generate`）、格式化工具（`mvn spotless:apply`）、COPY 进去的脚本内间接执行 patch。

### 3.3 上游不支持规则码

`examples/unsupported-rules.md` 给出面向「上游官方明确不支持」的稳定规则码，统计只按 `code` 聚合，不解析 `message`：

`NO_UPSTREAM_AARCH64_BINARY`、`NO_UPSTREAM_AARCH64_WHEEL`、`NO_UPSTREAM_AARCH64_IMAGE`、`NO_UPSTREAM_OS_SUPPORT`、`NO_UPSTREAM_CUDA_AARCH64`、`UPSTREAM_EOL`、`UPSTREAM_DEPRECATED`、`UPSTREAM_ARCH_DROPPED`、`LICENSE_RESTRICTED`、`NO_UPSTREAM_RELEASE`。

一致性约束：`false` → 至少 1 条原因；`true` → 必须 `[]`；不得用 `upstream_supported=false` 掩盖测试环境问题。

> 口径提醒：规则码的语义是「上游官方是否支持」，而 `_judge_upstream_support` 会把「功能测试未通过」也写成 `false`。两者目前未完全对齐，见 [总览 D-05 / D-09](../README.md#口径差异与待对齐清单)。

### 3.4 分歧识别与人工改判

- 分歧包括：声明 `L1` 但实测 `not_access`；声明 `L5` 但实测 `supported`；人工改判与实测相反。
- 人工改判必须填写原因，记录操作人、时间、前后值；
- 支持人工标记 `not_applicable`，用于无测试脚本、明确不适用等场景；标记后当前等级回退声明。

### 3.5 最小证据要求

把问题归到上游前，至少具备：

1. 失败的镜像 tag、硬件型号（`kunpeng920` / `kunpeng950`）、OS 简写；
2. 可直接复现的命令（`docker run ...` 或构建命令）；
3. 关键日志片段（编译错误、崩溃栈、`ASSERT:` / `FAIL:` 行）；
4. 上游源码位置或 issue / release 链接。

缺少任一项时只能记为「待确认」，不能写 `upstream_supported=false` 并结束处理。

## 4. 分级、时限与动作

| 级别 | 场景 | 门禁 | 责任动作 | 时限 |
|---|---|---|---|---|
| P0 | 构建失败、用例断言失败 | 阻塞 | PR 作者修 Dockerfile / `test.sh` | 当次 PR 内 |
| P1 | 无测试脚本、`arch` 不支持 | 不阻塞 | 记录原因；维护者决定补脚本或声明不支持 | 下次迭代 |
| P2 | 合入时缺少 check 报告未生成 merged 报告，或历史 `force_merged` | 已合入 | CI 维护者补跑 check 后重触发 push；无法补跑则人工补录并复核 | 合入后 24 小时 |

## 5. 从发现到闭环

发现的问题（真实上游不支持 / 上游缺陷 / 机械误判）进入「上游问题跟踪」页面处理：

| 阶段 | 处理 | 结果 |
|---|---|---|
| 待维护判定（`triage`） | 看报告依据 → 确认真不支持 / 判为误判 | 真不支持 → 录入上游 PR；误判 → 写 override 修正报告并闭环 |
| 上游 PR 跟踪（`pr`） | 同步 PR 状态、通知支持人员催办 | 合入后等下一版本 CI 验证通过再闭环；PR 被关闭且未修复 → 回到 `triage` |
| 已闭环（`closed`） | 查看报告、复盘 | 原生支持 / 误判修正 / 上游合入并验证 |

- 通知对象：**维护人员**（判定通知，收件人为软件绑定维护者，未绑定则路由管理员 / 领域负责人）与 **支持人员**（PR 催办，`supportOwner`）；
- 修正原则：**不直接改原始 CI 报告 JSON**，写独立的人工复核 override（原值、新值、原因、备注、操作人、时间），报告同时展示原始判定与人工修正；
- 关闭条件：上游修复并在新版本验证通过，或上游明确声明不支持；两种情况都要更新对应报告并回填证据链接。

完整页面需求见 [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md)。

## 6. 角色与职责

| 角色 | 职责 |
|---|---|
| 看板维护者 | 维护软件采集配置、人工调整等级、触发实测、查看支持状态、处理报告缺失 |
| 看板读者 / 维护人员 | 查看等级与证据链；处理待判定工作项；决定误判修正或提交上游 PR |
| 支持人员 | 跟踪分配到的上游 PR，接收催办，更新状态 |
| 自动升级系统（B） | 按证据包生成镜像资产与测试脚本，自验证、修复并提 PR |
| CI（C） | 构建镜像、执行功能测试、归因、回传报告；不判断等级 |
| 上游维护者 / 社区 | 确认或修复上游缺陷；对「不支持 aarch64」给出明确结论 |
| 管理员 | 维护者绑定、规则白名单、全量导出、审计查看 |

## 7. 当前状态与已知限制

| 项 | 现状 | 影响 / 后续 |
|---|---|---|
| 证据与判定规则 | 已在看板运行；采集规则版本如 `kp-2026.10.2` | 规则变更需版本化并记录 `computed_by` |
| 源码修改识别 | 已收窄 `COPY/ADD`、`sed -i` 配置类误报 | 仍有树内写入、间接 patch 等漏报，遇到时人工判断 |
| 报告 `unsupported_reasons` | CI 当前写纯文本，schema `0.6` 要求对象，校验脚本按对象校验 | 需二选一：CI 改对象，或 schema 放宽 |
| 无测试脚本 | 设计稿与现实现语义不一致（见总览 D-03） | 统一字段与门禁语义 |
| 服务型镜像测试 | `--entrypoint bash` 覆盖入口导致服务未启动，测试必然失败；flannel 的 `docker: command not found` 可能被误判为通过 | 改为先启动容器再执行用例，或镜像内自检 |
| `PASS/FAIL` 用例对齐 | 辅助函数也打印结果时用例名错位（如 hertz `check_3…check_9`） | 约定每条用例只输出一行结果 |
| 看板默认硬件标签 | 「支持的 OS 与硬件」来自历史实测；实测为空时仍显示 `openEuler24.03:kunpeng920`，与「无报告不得显示默认硬件标签」冲突 | 看板侧修复 |
| 结果仓库数据 | `examples/results` 中 135/145 个文件 `display=true` 但 `PR_merged=false`，与 `display` 规则不一致 | 修正示例或明确展示口径，见 D-06 |

## 8. 关键设计原则

1. **声明、实测、当前等级分开存**：避免把「上游说支持」和「我们在鲲鹏上验证通过」混成一个布尔值。
2. **只有合入后的主环境报告才参与判级**：PR 通过但未合入记 `not_found`，避免未合入就升级等级。
3. **不在查询时重复推导**：判级是写入时计算的保存值，保证列表、详情、筛选、统计一致。
4. **证据可回溯**：每条证据有 `check_id` / `source_url` / `checked_at` / `assessment_id`，高等级结论可点到原始来源。
5. **人工与自动化分工**：采集、判级确定化；生成、修复等非确定性工作交给 AI/Agent；人工负责争议判定与上游沟通。
6. **问题升级前先排除自身原因**：本仓库、测试脚本、CI 环境三类原因未排除前，不向上游提 issue。
