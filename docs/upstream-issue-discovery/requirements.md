# 上游问题发现机制 · 需求分析

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-DISC-RD-001 |
| 版本 | V1.0 |
| 日期 | 2026-12-15 |
| 状态 | 整理稿（待评审） |
| 范围 | 看板 A、自动升级 B、上游问题跟踪页；不含 C 侧流水线内部实现（见实测机制需求） |
| 关联 | [机制说明](README.md) · [架构设计](architecture.md) · [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md) |

> 本文回答「上游问题发现机制要做什么、做到什么程度算完成」。怎么拆分组件、怎么部署见 [architecture.md](architecture.md)。

---

## 1. 背景与问题

### 1.1 背景

鲲鹏生态需要持续回答两个问题：哪些上游软件支持 aarch64、哪些只是「声明支持」。过去依赖人工看 README、翻 release、跑容器，结论不可复用，也缺少「声明 vs 实测」的分层。

现有体系已有三块能力：看板（采集证据、判级、展示、通知）、自动升级系统（生成镜像资产并提 PR）、CI（构建、功能测试、回传报告）。本机制负责把它们串成闭环，并从中发现上游问题。

### 1.2 现状问题

| 编号 | 问题 | 影响 |
|---|---|---|
| D-P01 | 上游「支持 ARM」的声明口径不一（文档、发布包、CI），缺少统一证据模型 | 结论不可比、不可追溯 |
| D-P02 | 声明支持不等于在鲲鹏 + openEuler 上可运行 | 支持等级虚高，用户踩坑 |
| D-P03 | 本地打补丁才能构建的镜像被当成「支持」 | 上游问题被掩盖，升级后再次失败 |
| D-P04 | 新版本发现、镜像升级、实测、报告分散在多个系统 | 周期长，问题发现滞后 |
| D-P05 | 发现问题后没有统一的判定、通知、上游 PR 跟踪 | 问题长期挂起或产生无效上游 issue |
| D-P06 | 机械规则（源码修改、功能失败）会误判 | 需要人工复核与留痕机制 |
| D-P07 | 缺少覆盖率与缺口视角（无测试脚本、无报告） | 「没测」被误当成「通过」或「不支持」 |

### 1.3 目标

| 目标 | 衡量方式 | 目标值 |
|---|---|---|
| 新版本可发现、可判级 | 新版本事件到声明等级落库的时长 | 建议 ≤ 24h（待基线确认） |
| 声明与实测一致 | 主环境有 merged 报告的版本中，声明/实测冲突可被识别并展示 | 100% 识别 |
| 等级可解释 | 任意当前等级可展开到证据链（check_id、source_url、checked_at） | 100% 可回溯 |
| 上游问题可跟踪 | 进入 `triage` 的问题都有处理人、时效与状态 | 100% |
| 误判可纠正 | 人工修正保留原值、新值、原因、操作人、时间 | 100% 留痕 |
| 无效上游 issue 受控 | 提上游前具备最小证据四项 | 100% |

### 1.4 非目标

- 不替代 CI 做构建与测试（由实测机制负责）；
- 不做性能测试、不做多 OS 全量矩阵（当前只覆盖构建 job 对应 OS，主环境为 `oe2403sp4`）；
- 不做存量镜像的批量回填自动化（存量用手工参数化触发）；
- 不自动向上游提交 issue / PR（由维护人员确认后人工提交或通过 B 的 PR 流程），系统只负责发现、判定、通知、跟踪；
- 不重新定义长期支持等级的业务含义，只负责采集证据、合成三个值。

---

## 2. 范围与角色

### 2.1 范围内

1. 软件清单与采集配置、版本巡检；
2. 上游证据采集（L1–L3，L4 人工，L5 空集）、证据存储与证据链；
3. 声明支持判级与人工覆盖；
4. 触发实测任务、证据包导出（C1）；
5. 自动升级资产生成与 PR 提交（C2）；
6. 报告摄入（C3）、实测状态判定、当前等级合成；
7. 分歧识别、人工改判 / `not_applicable`、通知；
8. 上游问题分类、上游支持判定（报告字段）、不支持规则码；
9. 上游问题跟踪工作项（triage / pr / closed）、审计。

### 2.2 角色

| 角色 | 关注点 | 主要操作 |
|---|---|---|
| 看板维护者 | 采集是否正常、等级是否合理 | 维护采集配置、人工调整等级、触发实测、处理报告缺失 |
| 维护人员 | 自己维护软件的上游判定 | 查看证据链、确认真不支持、标记误判、录入上游 PR、通知支持人员 |
| 支持人员 | 分配给自己的上游 PR | 更新跟踪备注、接收催办 |
| 管理员 | 规则、绑定、审计 | 维护者绑定、白名单、全量导出、查看审计 |
| 自动升级系统（B） | 资产生成与验证 | 消费 C1，产出 C2 |
| CI（C） | 构建、测试、回传 | 产出 C3，不判等级 |
| 上游维护者 | 上游问题确认与修复 | 接收带证据的 issue / PR |

权限矩阵与页面级权限见 [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md) 第 4 节；本机制新增的「触发实测」「人工调整等级」「查看全量审计」仅对看板维护者 / 管理员开放。

---

## 3. 业务流程与状态

### 3.1 端到端流程

```mermaid
flowchart LR
    A[版本巡检] -->|新版本事件| B[证据采集 L1-L3]
    B --> C[证据存储]
    C --> D[声明支持判级]
    D --> E[触发实测任务]
    E -->|C1 test_request.json| F[自动升级 B]
    F -->|C2 PR| G[CI 构建与测试 C]
    G -->|C3 check / merged 报告 · upstream-dashboard@KunpengTest| H[报告摄入]
    CP[conda 流水线报告<br/>install_method=conda] --> H
    H --> I[实测状态判定]
    I --> J[当前等级合成]
    J -->|分歧/不通过| K[问题分类与跟踪]
    K --> L[通知维护人员/支持人员]
    L --> M[上游 PR]
    M -->|下个版本验证| G
```

### 3.2 实测状态迁移（概念）

```mermaid
stateDiagram-v2
    [*] --> not_found: 无报告 / 仅 PR 报告
    not_found --> supported: merged 报告通过且未改上游源码
    not_found --> not_access: merged 报告 CI_passed=false 或修改上游源码
    not_found --> blocked: aborted / error / missing / 版本硬件不匹配
    not_found --> not_applicable: 无测试脚本（现行表现为测试失败）或人工标记
    supported --> not_access: 新报告失败
    supported --> not_applicable: 人工标记
    not_access --> supported: 修复后新报告通过
    not_access --> not_applicable: 人工标记
    blocked --> supported: 重跑通过
    not_applicable --> [*]: 解除标记按最新报告重算
```

状态由最新主环境报告（及人工标记）派生，不做跨版本继承。

### 3.3 典型用例

| 编号 | 场景 | 主流程 | 结果 |
|---|---|---|---|
| UC-D01 | 新版本发现 | 巡检发现上游新版本 → 采集证据 → 判声明等级 → 触发实测 | 生成 C1，B 开始生成资产 |
| UC-D02 | 声明支持且实测通过 | 合并报告 `CI_passed=true, PR_merged=true`，未改上游源码 | T=`supported`，C = D ∪ {L1} |
| UC-D03 | 声明支持但实测不通过 | 报告失败或依赖本地补丁 | T=`not_access`，C 去掉 L1；通知维护人员；进入 `triage` |
| UC-D04 | 依赖本地补丁 | Dockerfile 中 `aarch64.patch`/源码修改等阻塞类补丁（现行 0.6 按补丁内容分类） | `upstream_supported=false`，原因写明补丁类别与证据；不算原生支持 |
| UC-D05 | 机械误判 | 维护人员核对后认为补丁属于部署/测试适配或上游已合入 | 新分类可直接判 `true`（注记原因）；仍可写 override：`corrected=true`、stage=closed、保留原值 |
| UC-D06 | 真不支持 | 维护人员确认 | 录入上游 PR，指定支持人员，进入 `pr`；催办、同步；下个版本验证闭环 |
| UC-D07 | 无测试脚本 | 三处均无 `test.sh` | 跳过测试、`CI_passed=false`、不阻塞、原因「功能测试未通过」，计入覆盖率缺口 |
| UC-D08 | 缺 merged 报告 | 合入时找不到 check 报告 | 告警，P2，24h 内补跑或人工补录 |
| UC-D09 | 报告仓库不可达 | 拉取失败 | 保持上一轮结论，告警，不误降级 |
| UC-D10 | 人工改判 | 管理员/维护者调整等级或 `not_applicable` | 记录前后值、原因、操作人、时间 |

---

## 4. 功能需求

优先级：**P0** 必须；**P1** 应做；**P2** 后续增强。

### 4.1 软件清单与版本发现

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-01 | 维护软件清单与采集配置（上游仓库、关注版本、领域、硬件/OS 范围） | P0 | 新增/停用软件后，下一轮巡检生效 |
| FR-D-02 | 版本巡检：定时发现上游新版本并产生新版本事件，区分 `latest_release` 与 `watched` | P0 | 同一版本不重复产生事件；事件含软件、版本、上游仓库 |
| FR-D-03 | 采集调度按配置驱动采集 Agent，支持滚动调度与失败重试 | P0 | 调度失败可在看板看到；重试不产生重复证据 |
| FR-D-04 | 支持手动触发采集 / 实测 | P0 | 手动触发记录操作人；与自动任务共用幂等机制 |

### 4.2 声明证据采集与判级

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-05 | 采集 L1 三个检查点：`kp.l1.arm_ci`、`kp.l1.doc_declared`、`kp.l1.release_artifact` | P0 | 每条证据含 check_id、result、artifact、source_url、checked_at |
| FR-D-06 | 采集 L2 / L3 检查点：`kp.l2.pypi`、`kp.l2.bioconda`、`kp.l2.bioconductor`、`kp.l3.openeuler_image`、`kp.l3.openeuler_rpm`、`kp.l3.openeuler_conda` | P0 | 与 schema / 看板展示一致 |
| FR-D-07 | ARM CI 证据必须可核验：`test_depth ∈ {build_only, smoke}`，`ci_workflows[]` 至少一条命中 ARM 的 job，结论取 job 自身 `conclusion` | P0 | 缺 job 记录的 `kp.l1.arm_ci` 不判 supported |
| FR-D-08 | 证据按版本存储，保留历次评估；每条证据有 `assessment_id` 与采集时间 | P0 | 可按版本查看证据链；重新采集不覆盖历史评估记录 |
| FR-D-09 | 声明支持判级：组内任一检查 `result ∈ {supported, arch_independent}` 该等级成立；都不成立为 `L5`；只按当前版本计算 | P0 | 等级为集合；L2/L3 都显示「中游支持」但保留原始等级 |
| FR-D-10 | 人工设置某等级时以人工值覆盖该等级自动结果，`computed_by=manual` | P0 | 记录操作人、时间、原因；可撤销并恢复自动结果 |
| FR-D-11 | `L4` 仅允许人工设置，采集不得产出 | P0 | 自动流程写入 L4 应被拒绝 |

### 4.3 证据包（C1）与自动升级（B）

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-12 | 导出 C1：L1 取 `supported` 中最易构建的一条（发布包 → 文档 → ARM CI 首个命中）；L3 镜像存在则带 `l3_evidence`；`L2` 不导出 | P0 | 每次只导出一条 L1；`artifact` 与 `source_url` 正确 |
| FR-D-13 | `install_candidates` 给出安装候选（`type: source\|binary`、`url`、`artifact`、`arch`） | P0 | 与 C2 PR 标题中的安装标记一致 |
| FR-D-14 | C1 幂等：`request_id` 全局唯一，重复投递按首次结果返回 | P0 | 相同 request_id 返回同一结果，不重复触发 |
| FR-D-15 | 触发实测任务：建任务、状态机、幂等派发、失败对账、超时处理 | P0 | 任务状态可查；卡住任务有告警与重试 |
| FR-D-16 | 自动升级生成资产：Dockerfile、`test.sh`、`image-info`、`meta.yml`、说明文档；已有资产走审计路径，不存在走新建路径 | P0 | 两条路径可区分；不覆盖已评审资产 |
| FR-D-17 | 自动升级自验证与修复闭环：x86_64 与 aarch64 双架构验证；失败回灌修复；容器内按行执行并保留现场修复；仅验证通过后提交 PR | P0 | 验证失败不得产生 PR；修复过程有日志可回溯 |
| FR-D-18 | C2 约定：分支 `kunpeng/<software>/<version>`；PR 标题以 `【自动升级】` 开头并带 `[kunpeng-install:source\|binary]`；commit 含软件与版本 | P0 | CI 能按正则提取安装方式；缺失记 `unknown` 不阻塞 |
| FR-D-19 | 构建经验沉淀为知识库，下次生成/升级时通过上下文注入 | P2 | 知识库仅保留可复用结论（坑与解法） |

### 4.4 报告摄入与实测判定

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-20 | 从 `upstream-dashboard` 仓库 `KunpengTest` 分支的 `openeuler-docker-images-test/` 拉取报告（单一分支；check 与 merged 都在此目录；含 Docker 与 `install_method=conda` 两类），兼容 `0.6` / `0.5`，按版本对齐 | P0 | 非法 / 不兼容报告被丢弃并告警，不影响当前值 |
| FR-D-21 | 版本对齐按核心版本段相等（构建戳后缀不参与）；对齐失败按 `blocked`，不做降级推断 | P0 | 版本 `1.2.3+build5` 与 `1.2.3` 视为同核心段 |
| FR-D-22 | check 报告（`PR_merged=false, display=false`）只记录「已测、未合入」，不参与等级合成；merged 报告（`-merged.json` / `PR_merged=true`）用于合成实测结论 | P0 | 仅 check 报告通过时 T 仍为 `not_found` |
| FR-D-23 | 实测状态判定：`supported / not_access / blocked / not_found / not_applicable`，按「人工 not_applicable → 版本对齐 → 构建结果 → 测试结果 → 合入状态 → 是否修改上游源码」顺序；`run_status ∈ {aborted, error, missing}` 归 `blocked` | P0 | 各状态判定与状态表一致 |
| FR-D-24 | 主环境固定为 `aarch64 + openEuler 24.03 LTS SP4 + kunpeng920`；只有主环境报告决定实测状态，其它硬件/OS 只展示 | P0 | 非主环境报告改动不改变 T |
| FR-D-25 | 报告优先级：merged 报告优先于 check 报告；同一「硬件 × OS」取 `test_time` 最新；同目录下 conda 报告与 Docker 报告按 `install_method` 区分并按需选用 | P0 | 多份报告时选择可解释 |
| FR-D-26 | 容错：主环境无报告 → `not_found`；结果仓库不可达 → 保持上一轮；解析失败 → 丢弃该报告；报告字段与 schema 偏差（字符串原因、空 `install_method`、`conda`、小写分片）需容错解析 | P0 | 故障演练与线上样本回归符合预期 |
| FR-D-27 | 人工 `not_applicable` 优先于报告；标记后报告仍展示；解除后按最新报告重算，不追溯历史版本 | P0 | 标记/解除均有审计 |

### 4.5 等级合成与人工处理

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-28 | 声明支持、鲲鹏实测、当前等级三个值分开存储，按「软件 + 版本」保存 | P0 | 数据表可分别查询；接口返回三值 |
| FR-D-29 | 当前等级按公式合成：`supported → D ∪ {L1}`；`not_access → D − {L1}`（空则 `L5`）；其余 `→ D` | P0 | 单元测试覆盖所有 D/T 组合 |
| FR-D-30 | 列表、详情、筛选、统计只读保存值，不在查询时重复推导 | P0 | 相同数据在列表与详情展示一致 |
| FR-D-31 | 分歧识别：声明 L1 且实测 not_access；声明 L5 且实测 supported；人工改判与实测相反 | P0 | 详情页标出分歧，进入统计与通知 |
| FR-D-32 | 人工改判必须填写原因，记录操作人、时间、前后值；支持人工标记 / 解除 `not_applicable` | P0 | 审计可查；不允许无原因改判 |
| FR-D-33 | 看板展示支持状态、等级、证据链；证据链可点到 `source_url` 与报告 | P0 | 无报告时不显示默认硬件标签（修复已知问题） |
| FR-D-34 | 通知：实测失败必发维护人员通知；当前等级下降时另发等级下降通知；通知带证据与处理入口 | P0 | 通知记录可查；未绑定维护者路由管理员 |
| FR-D-35 | 通知去重：同一工作项同一类型 24h 内不重复发送，手动再次发送需显式确认 | P1 | 去重命中提示上次发送时间 |

### 4.6 上游支持判定与规则

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-36 | 正确解析报告中的 `upstream_supported` 与 `unsupported_reasons`（现行产出为字符串数组；`true` 时可能带非阻塞注记；`false` 时可能为空（conda）），看板按实际语义展示并标注偏差 | P0 | 线上样本解析 0 丢失；schema 与数据对齐（D-02、D-05） |
| FR-D-37 | 上游支持判定（现行在 CI 侧）：功能测试失败或存在阻塞类补丁（`arch-port`/`build-fix`/`source-replace`/`source-modify`/`unknown`）→ `false`；无阻塞类补丁 → `true`，非阻塞类（`hardware-port`/`runtime-config`/`test-only`/`upstream-backport`/`wrapper`）作为注记；判定需结合补丁内容分类与行级源码修改识别 | P0 | 与 `classify_dockerfile` 一致；回归用例覆盖已知误报与漏报 |
| FR-D-38 | 规则版本化：记录规则版本（如 `kp-2026.10.2`）与证据；规则变更需评审并回归抽样；CI 侧补丁分类规则变更同步评审 | P0 | 历史判定可按当时规则追溯 |
| FR-D-39 | 不支持规则码：稳定 `code`（大写蛇形）、`message` 模板生成、`evidence` 链接、`checked_at`；多命中全部输出并按 `code` 排序（现行未启用，属规划） | P1 | 统计只按 `code` 聚合（启用后） |
| FR-D-40 | 规则白名单：管理员可将某软件已知构建补丁标记为不影响上游支持 | P2 | 白名单命中仍展示原规则依据 |
| FR-D-41 | 问题分类：上游不支持 / 上游缺陷 / 镜像构建 / 测试脚本 / 基础设施；仅排除后三类后才归因上游；CI 侧的补丁分类（阻塞 / 非阻塞）与看板问题分类建立映射 | P0 | 报告与工作项能区分类别；类别统计可查 |
| FR-D-42 | 最小证据校验：升级上游前检查镜像 tag、硬件、OS、复现命令、关键日志、上游链接四项 | P1 | 缺项时只能标「待确认」并提示补充 |

### 4.7 上游问题跟踪（页面 BFF）

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-43 | 报告解析为问题工作项，按规则进入 `triage`；`upstream_supported=false` 且原因为空时标「待人工复核」且不自动发邮件；conda 报告（`upstream_supported=false` 且原因空）不得直接判为「上游不支持」 | P0 | 工作项可由报告 ID 追溯 |
| FR-D-44 | 工作项状态机：`upgrade / ci / triage / pr / closed`，`blocked` 为风险标记 | P0 | 状态迁移仅由系统规则或人工动作触发 |
| FR-D-45 | 人工动作：通知维护人员、确认上游不支持并录入 PR、标记误判并修正报告、同步 PR、通知支持人员 | P0 | 详见 [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md) FR-36～42 |
| FR-D-46 | 误判修正写 override，不修改原始 CI 报告；保留原值、新值、原因、备注、操作人、时间 | P0 | 原始报告与修正记录同时可查 |
| FR-D-47 | 上游 PR 合入后不立即闭环；等下一版本 CI 验证 `upstream_supported=true` 再关闭；PR 关闭未修复则回到 `triage` | P0 | 状态与时间线正确 |
| FR-D-48 | 周报导出与阶段 / 流程指标 | P1 | 指标口径在页面注明，见总览 D 清单与需求文档 Q-02 |

### 4.8 审计与可观测

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-D-49 | 审计事件：判定修正、通知发送、PR 录入与状态变更、人工改级、`not_applicable` 标记/解除、触发实测、自动升级失败与重试 | P0 | 审计只追加、不可由普通用户删除 |
| FR-D-50 | 审计可按工作项、操作人、时间、事件类型查询，支持导出 | P1 | 查询结果与详情时间线一致 |
| FR-D-51 | 监控：巡检延迟、采集成功率、任务积压、报告摄入失败、等级下降次数 | P1 | 有看板与告警 |
| FR-D-52 | 报告仓库 / 上游 API 故障时页面与已有判定保持可用，写操作明确报错 | P0 | 故障注入演练 |

---

## 5. 非功能需求

| 编号 | 类别 | 要求 |
|---|---|---|
| NFR-D-01 | 准确性 | 判级规则可回归；`COPY/ADD`、`sed -i` 误报收窄有抽样验证记录；每次规则变更附回归结果 |
| NFR-D-02 | 可追溯 | 每条证据可回溯到 `source_url`、`checked_at`、`assessment_id`；每次判级可按规则版本复现 |
| NFR-D-03 | 幂等性 | C1 以 `request_id` 幂等；C2 以分支 + PR 约定幂等；C3 以 merged 每版本 1 份 + 水位保护（仅更新的 check 可替换）+ check 报告按目录上限裁剪实现幂等 |
| NFR-D-04 | 时效性 | 证据与报告为准实时：报告摄入周期、PR 同步周期可配置，页面展示「最后同步时间」 |
| NFR-D-05 | 容错性 | 上游 API 限流 / 不可达、报告仓库不可达、schema 不兼容时降级为保持上一轮并告警，不产生错误降级 |
| NFR-D-06 | 一致性 | 三值以服务端写入时计算结果为准；页面与接口读同一份数据；报告与人工修正并存不覆盖 |
| NFR-D-07 | 安全 | 采集只读、凭据不落被测节点；页面鉴权与 RBAC 后端校验；防 XSS / CSRF；邮件内容转义 |
| NFR-D-08 | 性能 | 列表与判级接口 P95 ≤ 500ms（单域万级历史版本）；首屏可交互 ≤ 2s |
| NFR-D-09 | 可维护性 | 检查点、规则码、安装标记、SLA、白名单配置化；规则与模板版本化 |
| NFR-D-10 | 可观测性 | 任务、采集、摄入、通知全链路有日志与指标；失败可定位到任务与报告 |
| NFR-D-11 | 兼容性 | 契约版本 `主.次`：主版本不一致拒收，次版本向后兼容；未知字段忽略；枚举只增不改 |
| NFR-D-12 | 可访问性 | 页面满足键盘操作、对比度 AA（详见上游问题跟踪需求文档 NFR） |

---

## 6. 关键数据与接口（需求视角）

### 6.1 C1 `test_request.json`（A → B）

必需内容：

| 字段 | 说明 |
|---|---|
| `schema_version`、`request_id` | 版本与幂等键 |
| `software{name, repo_url}`、`version{value, type}` | 软件与版本 |
| `upstream_evidence{support_level, evaluated_at, computed_by, evidence}` | 单条 L1 证据 |
| `l3_evidence` / null | L3 镜像证据（可选） |
| `install_candidates[]` | `type`、`url`、`artifact`、`arch` |

`evidence` 包含 `check_id`、`result`、`artifact`、`source_url`、`checked_at`、`test_depth`、`ci_workflows[]`、`assessment_id`；`ci_workflows[].runs[].jobs[]` 含 `name`、`conclusion`、`job_url`。

### 6.2 C2 仓库约定（B → 镜像资产仓库）

- 分支 `kunpeng/<software>/<version>`；
- 提交内容：Dockerfile、`test.sh`（现行 CI 查找位置为 `{app}/tests/test.sh`、`{app}/test.sh` 或与 Dockerfile 同级；自动升级写出的位置需与此一致）、`image-info`、`meta.yml`、实测说明；
- PR 标题：`【自动升级】[kunpeng-install:source|binary] <software> <version>`（CI 实际只按正则提取 `[kunpeng-install:(source|binary)]`，未强制前缀）；
- 安装方式必须与 C1 中被选中的候选一致；缺失时现行 CI 写 `""`（目标应写 `unknown`）且不阻塞。

### 6.3 C3 测试报告（CI → A）

字段见 [test-result.schema.json](../../schema/test-result.schema.json) 与 [实测机制需求](../kunpeng-runtime-testing/requirements.md)。本机制消费的关键字段：`software`、`version`、`hardware`、`os`、`test_time`、`run_status`（含 `missing`）、`CI_passed`、`PR_merged`、`display`、`upstream_supported`、`unsupported_reasons`（实际为字符串数组）、`test_cases`、`prid`、`install_method`（`source`/`binary`/`""`/`conda`）、`schema_version`（`0.6`/`0.5`）；`skip_reason` 现行未实现。

### 6.4 看板内部存储（逻辑）

| 实体 | 关键字段 |
|---|---|
| 软件 / 版本 | 软件、版本、上游仓库、领域、关注配置 |
| 证据 | 版本、check_id、result、artifact、source_url、checked_at、test_depth、assessment_id、computed_by |
| 实测任务 | request_id、状态、重试次数、C2 PR 链接、对账时间 |
| 报告 | 报告路径（`upstream-dashboard@KunpengTest` / `openeuler-docker-images-test/` 或旧 `openeuler-conda-test/`）、schema_version（0.6/0.5）、解析状态、硬件、OS、test_time、prid、install_method（区分 Docker/conda） |
| 等级三值 | 声明支持集合、实测状态、当前等级、计算时间、规则版本 |
| 问题工作项 | Case 字段（见上游问题跟踪需求文档第 7 节） |
| 审计 | 事件类型、对象、操作人、前后值、原因、时间 |

---

## 7. 异常与边界

| 编号 | 场景 | 期望行为 |
|---|---|---|
| D-EX-01 | 上游 API 限流 / 超时 | 本次采集标失败并重试；保留旧证据；告警，不产生空证据覆盖 |
| D-EX-02 | 采集结果冲突（多次评估不一致） | 保留历次评估，按最新评估计算；差异记录可查 |
| D-EX-03 | B 生成或验证失败 | 不发 PR；记录失败原因；可重试；不进入 C |
| D-EX-04 | C1 重复投递 | 按 `request_id` 返回首次结果 |
| D-EX-05 | PR 标题缺少安装标记 | 现行 CI 写 `install_method=""`；要求规范化为 `unknown`，不阻塞 |
| D-EX-06 | 合入时无 check 报告 | 不生成 merged 报告，告警，P2，24h 内补跑；push 阶段复用 check 报告，不重跑测试 |
| D-EX-07 | 报告 schema 主版本不兼容 / 解析失败 | 丢弃该报告，保持当前值，告警 |
| D-EX-08 | 结果仓库不可达 | 保持上一轮结论 |
| D-EX-09 | 版本对齐失败 | 实测按 `blocked`，不降级推断 |
| D-EX-10 | 只有非主环境报告 | 展示报告，但不改变主环境实测状态；T 仍按主环境（无则 `not_found`） |
| D-EX-11 | 无测试脚本 | 现行：跳过测试、`CI_passed=false`、原因「功能测试未通过」、不阻塞、仍推送报告；计入覆盖率缺口；语义待统一（D-03） |
| D-EX-12 | 人工改判与实测相反 | 标为分歧，必须填原因并审计 |
| D-EX-13 | 清除 `not_applicable` 标记 | 按最新报告重算，不追溯历史版本 |
| D-EX-14 | 规则误判（如 Maven 脚手架被当作源码修改） | 通过 override 修正；修复规则并回归；历史案例进入规则库 |
| D-EX-15 | 上游声明不支持但实测可运行 | 声明 `L5` + 实测 `supported` 记为分歧，当前等级按公式为 `{L1}`，供人工复核 |
| D-EX-16 | 历史 `0.5` 报告与 `0.6` 共存、字段为字符串原因/空 `install_method`/`missing` | 看板按 `schema_version` 与字段实际形态容错解析；不得因 schema 严格校验丢弃全部历史数据 |
| D-EX-17 | 同版本目录存在 Docker 与 conda 两类报告 | 按 `install_method` 区分；conda 报告 `upstream_supported=false` 且原因为空不得触发「上游不支持」通知 |

---

## 8. 验收标准

| 编号 | 场景 | 预期 |
|---|---|---|
| AC-D01 | 上游 release 无 ARM 制品，但文档声明支持（Alluxio 2.9.6 型） | C1 导出 `kp.l1.doc_declared`；`l3_evidence=null`；B 从源码构建 |
| AC-D02 | 仅 ARM CI 命中（Mongoose 7.23 型） | C1 导出 `kp.l1.arm_ci`，`test_depth=smoke`，附 job URL；`l3_evidence` 为已有镜像 |
| AC-D03 | 声明 L1，merged 报告通过且未改源码 | T=`supported`，C=D∪{L1}，页面显示 L1 |
| AC-D04 | 声明 L1，merged 报告 `CI_passed=false` | T=`not_access`，C=D−{L1}（空则 L5），触发失败通知，进入问题跟踪 |
| AC-D05 | 报告通过但 Dockerfile 含阻塞类补丁（如 `arch-port` 的 `aarch64.patch`） | `upstream_supported=false`，原因为补丁类别与证据；T=`not_access`（0.5 旧报告按旧口径解析） |
| AC-D06 | PR 报告通过但未合入 | T=`not_found`，当前等级只按声明 D 计算，不升 L1 |
| AC-D07 | 只有 `kunpeng950` 或 `ub2604` 报告 | 报告展示，但 T 仍由主环境决定（无主环境报告则 `not_found`） |
| AC-D08 | 报告仓库不可达 | 上一轮三值不变，页面提示数据可能过期 |
| AC-D09 | 人工改判 | 必须填原因；审计记录前值、后值、操作人、时间；三值同步更新 |
| AC-D10 | 机械误判修正 | 原报告保留；页面显示「误判已修正」；`upstream_supported=true`；工作项闭环 |
| AC-D11 | 上游 PR 合入 | 工作项不立即关闭；下一版本报告验证 `upstream_supported=true` 后闭环 |
| AC-D12 | `not_applicable` 标记与解除 | 标记后 T=`not_applicable`、C=D；解除后按最新报告重算 |
| AC-D13 | 规则回归 | 对 1548 个 Dockerfile 抽样集回归：已知误报不复发；补丁分类用例（阻塞/非阻塞/unknown）全部通过 |
| AC-D14 | 权限 | 非维护者 / 管理员不能触发实测、人工改级、配置采集；直接调接口返回 403 |
| AC-D15 | 现行数据兼容 | 用 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/` 全量样本（含 0.5/0.6、字符串原因、`conda`、空 `install_method`、`missing`、小写分片）执行导入与判级，无解析异常、无错误降级 |
| AC-D16 | 非阻塞注记 | `upstream_supported=true` 且原因为非阻塞注记（如 `runtime-config`）的报告：T 按 `supported` 处理，页面展示注记但不计为「不支持」 |

---

## 9. 风险、假设与待确认项

| 编号 | 事项 | 影响 | 建议 |
|---|---|---|---|
| D-Q01 | `upstream_supported` 语义冲突：现行 CI 已改为「补丁内容分类（阻塞/非阻塞）+ 测试失败」判定，旧文档/规则码仍按「官方支持」描述 | 统计、通知、规则码全部受影响 | 产品拍板；建议拆开「官方支持声明」「阻塞类补丁依赖」「非阻塞注记」「本次测试结果」四个维度 |
| D-Q02 | `unsupported_reasons` 对象 vs 纯文本（D-02）：线上 938 个非空原因全部是字符串；`true` 且原因非空 12 个 | 报告无法通过 schema 校验 | 二选一：更新 schema/校验脚本接受字符串与注记，或 CI 改为结构化对象并拆出注记字段 |
| D-Q03 | 无 `test.sh` 的字段与门禁语义（D-03）：现行 `CI_passed=false`、不阻塞、原因「功能测试未通过」 | 「无脚本」与「测试失败」不可区分 | 采用 `skip_reason=no_test_script` 并明确 `CI_passed` 取值；纳入覆盖率缺口统计 |
| D-Q04 | `display` 与 `PR_merged` 的关系（D-06） | 看板展示与判级口径 | 以 `display=true` 为展示开关；清洗 0.5 历史 129 个 `T/F/T` 与 51 个 `F/T/F`，补校验 |
| D-Q05 | 报告保留名额口径（D-07）：代码中 merged 计入 3 个名额 vs 分支 README FAQ「merged 不计入」；历史 337 个目录多份 merged | 目录文件数超 3、清理策略不一致 | 统一为「非 merged 最多 3 份、merged 每版本 1 份且不计入名额」，历史多 merged 一次性清理 |
| D-Q06 | 主环境只覆盖 `kunpeng920 + oe2403sp4` | `kunpeng950`、Ubuntu 结果不影响等级 | 后续扩展主环境矩阵时需重新定义合成规则 |
| D-Q07 | 存量软件 / 版本回填 | 大量历史版本无报告，等级偏低 | 参数化手工触发 + 按优先级分批 |
| D-Q08 | 上游证据采集的检查点扩展 | L2/L3 规则覆盖不足 | 按领域优先级补充检查点，规则版本化 |
| D-Q09 | `schema_version` 0.6 在 JSON Schema 中为 `const`，与「次版本向后兼容」约定存在张力；线上 0.5/0.6 共存 | 0.7 报告会被旧 schema 拒绝；旧报告被拒收 | 读方按 `主.次` 兼容解析，schema 明确可接受版本集合 |
| D-Q10 | 知识库沉淀范围与归属 | 生成质量提升依赖持续积累 | 明确知识库维护人与审核流程 |
| D-Q11 | `install_method` 空串、`conda` 不在 schema 枚举；conda `upstream_supported=false` 且原因为空；`run_status=missing`、`hardware=unknown`、时间格式不统一（D-10/D-11） | 看板解析与判级口径 | 更新 schema 与 CI 产出；conda 报告独立语义（不计入上游判定） |
| D-Q12 | 现行 CI 未落地设计稿的安全基线（凭据清理、独立发布 job、禁网、超时、资源限制） | 不可信 PR 脚本风险 | 列为首期整改；见实测机制 T-Q02 |
| D-Q13 | 现行 CI 合入后不重跑测试，直接继承 check 报告生成 merged | 合入态变化未复测 | 产品确认接受继承或实现合入重跑 |
| D-Q14 | 自动升级 B 写出的 `test.sh` 位置与 CI 查找位置（`{app}/tests/test.sh` 等）不一致 | 新 PR 可能不被执行测试 | 对齐 C2 输出路径与 CI 查找候选 |

---

## 10. 里程碑建议

| 阶段 | 内容 | 产出 |
|---|---|---|
| M1 | 口径统一：D-01～D-13 拍板，schema 0.6 / 校验脚本 / 分支 README / 示例与线上数据对齐 | 契约修订记录 |
| M2 | 发现链路补全：巡检、采集、判级、C1 导出、触发实测 | 只读可演示 |
| M3 | 报告摄入与三值合成：兼容 0.5/0.6 与 conda 报告、主环境判定、分歧识别、人工改判 | 三值落库、通知 |
| M4 | 上游问题跟踪闭环：工作项、override、上游 PR、催办、审计 | 上线验收 AC-D01～AC-D16 |
| M5 | 增强：规则码统计、白名单、知识库、监控告警；与 CI 侧安全整改联动 | 持续运营 |

---

## 11. 需求追踪

| 需求组 | 说明 | 主要验收 |
|---|---|---|
| FR-D-01～04 | 版本发现与任务 | AC-D01、AC-D02 |
| FR-D-05～11 | 证据采集与声明判级 | AC-D01、AC-D02 |
| FR-D-12～19 | C1 / 自动升级 / C2 | AC-D01、AC-D02 |
| FR-D-20～27 | 报告摄入与实测判定 | AC-D03～AC-D08 |
| FR-D-28～35 | 等级合成、人工处理与通知 | AC-D03、AC-D09、AC-D12 |
| FR-D-36～42 | 上游支持判定与规则 | AC-D05、AC-D13 |
| FR-D-43～48 | 上游问题跟踪 | AC-D10、AC-D11 |
| FR-D-49～52 | 审计与可观测 | AC-D09、AC-D14 |
| NFR-D-01～12 | 非功能 | 压测 / 安全 / 故障演练 |
