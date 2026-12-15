# 软件在鲲鹏上的实测机制 · 架构设计

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-TEST-ARCH-001 |
| 版本 | V1.0（整理自 `design-kunpeng-functional-test-v0.5.md` 与 `architecture-4plus1.md` 的 C 侧） |
| 日期 | 2026-12-15 |
| 关联 | [机制说明](README.md) · [需求分析](requirements.md) · [发现机制架构](../upstream-issue-discovery/architecture.md) · 原始图：`docs/CI.svg`、`docs/EulerPublisher PR Validation Pipeline-2026-10-28-093825.svg` |

> 本文描述实测机制在 CI 侧的组件划分、运行流程、部署与信任边界、数据布局。契约字段以 [schema/test-result.schema.json](../../schema/test-result.schema.json) 为准。

---

## 1. 上下文与边界

```mermaid
flowchart LR
    PR[GitCode PR<br/>Dockerfile + test.sh] --> TR[trigger job]
    TR --> CM[comment job<br/>PR 评论]
    TR --> X86[x86_64 构建 job<br/>旧流程·仅门禁]
    TR --> ARM[aarch64 构建 job<br/>构建·测试·归因·归档]
    ARM --> REG[镜像 registry<br/>arm64 manifest]
    ARM -. post always .-> PUB[结果发布 job<br/>可信·串行]
    PUB --> B1[(KunpengTest-pr<br/>openeuler-docker-images-test-pr/)]
    PUB --> B2[(KunpengTest<br/>openeuler-docker-images-test/)]
    B1 --> DB[看板报告摄入器]
    B2 --> DB
    MG[PR 合入 push] --> ARM2[合入构建流水线<br/>同上 test stage]
    ARM2 --> PUB
```

| 边界内 | 边界外 |
|---|---|
| trigger、comment、x86/aarch64 构建 job、测试 stage、triage、结果发布 job、结果分支 | 看板（消费报告并判级）、自动升级系统（产生 PR）、上游仓库（被测对象）、GitCode PR 流程 |

CI 不判断支持等级，只产出：门禁结论、测试报告、归因结果。看板只消费 canonical（合入）报告做判级，PR 阶段报告仅用于「已测未合入」状态展示与排查。

---

## 2. 逻辑视图（组件）

### 2.1 流水线组件

| 组件 | 运行位置 | 职责 | 关键实现约束 |
|---|---|---|---|
| trigger job | Jenkins 控制节点 | abort 同 PR 旧构建；打 `ci_processing` label；`ac.py` ACL；fan-out | **本期不变** |
| comment job | Jenkins | 聚合 PR 评论：区分构建失败 / 功能测试失败 / 无测试脚本 | 需能读到 aarch64 job 的 FAILURE |
| x86 构建 job | x86 节点 | 旧流程：发布到 `openeulertest` 后 `app check` | 只出门禁结论，不产出报告 |
| aarch64 构建 job | 鲲鹏构建节点 | Build/Push 镜像 → Cleanup Credentials → Resolve Test Script → Run Functional Test → Triage → Archive；post always 投递发布 job | 现有构建逻辑不改；新增 stage 串行执行 |
| 凭据清理 | aarch64 job 内 | `docker logout`、清理临时 `DOCKER_CONFIG`、`unset` 密码型环境变量 | 必须在推送之后、测试之前 |
| 脚本解析器 | aarch64 job 内 | PR head `test.sh` → 目标分支 `test.sh` → `NOT_APPLICABLE` | 回退用 `git show origin/<target>:test.sh`；记录 source 与 sha |
| 测试执行器 | 专用非特权系统用户 | 固定容器参数运行镜像并执行 `test.sh`；收集 `result.log` 与可选 `test-report.json`；双层超时 | 默认无网络，`NETWORK=1` 放开；工作目录仅 `WORKDIR` 可写 |
| 归因（Triage） | aarch64 job 内 | 按 `rules/triage.yaml` 计算 verdict / confidence / rule_id | 失败也执行；不改变 `CI_passed`；异常写 `undetermined` |
| 结果生成器 | aarch64 job 内 | 组装 `result.json`（schema `0.6`）；判断 `upstream_supported`；生成 `test_cases` | 结果只依赖本 job 数据，不依赖外部状态 |
| 归档（Artifact） | aarch64 job | 保留 `result.json`、`result.log` 等 artifact | post always，供发布 job 重放 |
| 结果发布 job | 可信节点（串行） | 拉取 artifact，写入 `KunpengTest-pr` 或 `KunpengTest` 分支，处理去重、rebase 重试 | 凭据只在这里；`wait:false`、`always`；失败不阻塞门禁 |

### 2.2 组件协作

```mermaid
flowchart TD
    subgraph aarch64job[aarch64 构建 job]
        BP[Build / Push] --> CL[Cleanup Credentials]
        CL --> RS[Resolve Test Script]
        RS --> RT[Run Functional Test]
        RT --> TG[Triage]
        TG --> RG[Result Generator]
        RG --> AR[Archive]
    end
    AR -- post always --> PJ[Result Publish Job]
    PJ --> DEDUP{Dedup Key 命中?}
    DEDUP -- 是 --> OW[覆盖原文件]
    DEDUP -- 否 --> NEW[新增文件]
    OW --> BR[push 分支]
    NEW --> BR
    RT -. 退出码 .-> GT[Gate: FAILURE / SUCCESS]
```

---

## 3. 运行视图

### 3.1 PR 阶段（check）时序

```mermaid
sequenceDiagram
    autonumber
    participant PR as GitCode PR
    participant TR as trigger job
    participant ARM as aarch64 构建 job
    participant REG as registry
    participant PJ as 发布 job
    participant B as KunpengTest-pr

    PR->>TR: 打开 / 更新
    TR->>TR: abort 同 PR 旧构建；打 ci_processing label；ACL
    TR->>ARM: downstream + comment + x86
    ARM->>ARM: Build aarch64 镜像
    ARM->>REG: docker push（arm64）
    ARM->>ARM: Cleanup Credentials
    ARM->>ARM: Resolve Test Script（pr / repo / NOT_APPLICABLE）
    ARM->>ARM: Run Functional Test（容器内 test.sh）
    ARM->>ARM: Triage（rules/triage.yaml）
    ARM->>ARM: 生成 result.json + 校验 schema
    ARM-->>PJ: post build（wait:false，always）
    ARM-->>PR: job 状态（通过 SUCCESS / 失败 FAILURE）
    PJ->>B: 写入 <A-Z>/<app>/<version>/<hardware>-<os>-<ts>.json
    PJ-->>TR: comment job 汇总评论
```

- 测试失败时 `CI_passed=false`，aarch64 job 置 `FAILURE`，评论与门禁都阻塞；
- 结果发布 job 的成败不计入门禁；
- 发布失败时 artifact 保留，可手动重放。

### 3.2 合入后（push）时序

```mermaid
sequenceDiagram
    autonumber
    participant R as 镜像资产仓库
    participant MG as 合入流水线
    participant REG as registry
    participant PJ as 发布 job
    participant B as KunpengTest
    participant DB as 看板

    R->>MG: PR 合入触发 push
    MG->>REG: 推送 manifest（不重新构建，digest 不变）
    MG->>MG: 执行与 PR 相同的 test stage（PR_merged=true）
    MG->>MG: 生成 merged 结果（PR_merged=true、CI_passed=true、display=true、run_status=completed）
    MG-->>PJ: post always
    PJ->>B: 写入 ...-merged.json（去重键含 PR_merged）
    DB->>B: 定时拉取 canonical 报告
    DB->>DB: 版本对齐 → 主环境筛选 → 实测状态 → 当前等级
```

- 合入时按 `prid` 查找该 PR 的 check 报告；找不到则不生成 merged 文件，仅告警；
- 同一 PR 重复合入覆盖原 merged 报告；
- 合入后重跑失败不回滚合入，只更新看板与告警。

### 3.3 状态机

```mermaid
stateDiagram-v2
    [*] --> resolving: 构建/推送成功
    resolving --> not_applicable: 无 test.sh（NOT_APPLICABLE）
    resolving --> running: 取到脚本（pr / repo）
    running --> passed: 退出码 0
    running --> failed: 退出码非 0
    running --> error: 超时 / 环境异常 / 拉镜像失败
    passed --> archived: 生成结果
    failed --> archived: 仍生成结果
    error --> archived: run_status=error
    not_applicable --> archived: CI_passed=true + skip_reason
    archived --> published: 发布 job 成功
    archived --> pending: 发布失败 → 告警 + artifact 保留
    pending --> published: 手动重放
```

### 3.4 结果生成逻辑（`Run Functional Test` → `Triage` → `Result`）

1. 解析脚本来源并计算 `test_script_sha`；
2. 执行脚本，记录起止 UTC 时间、退出码、输出；解析 `test-report.json` 或单条 `functional`；
3. 若脚本非 0 但输出中没有 `fail` 用例，把最后一条用例标记为 `fail`；
4. 解析 PR 标题中的安装标记：`^【自动升级】` + `[kunpeng-install:(source|binary)]`，缺失为 `unknown`；
5. 读取 Dockerfile / 构建上下文，按 `_judge_upstream_support` 判定 `upstream_supported` 与 `unsupported_reasons`；
6. 组装结果并校验（必填、枚举、一致性）；
7. 写入 artifact，post always 投递发布 job。

---

## 4. 部署视图与信任边界

```mermaid
flowchart LR
    subgraph Z[基础设施]
        direction LR
        J[Jenkins 控制节点<br/>trigger · comment]
        X[x86 构建节点]
        A[aarch64 构建节点<br/>构建 + 不可信 PR 脚本执行<br/>专用测试用户]
        P[可信发布节点<br/>结果推送凭据<br/>串行发布]
        R[(镜像 registry)]
        G[(GitCode 结果仓库<br/>KunpengTest / KunpengTest-pr)]
    end
    J --> X
    J --> A
    A -- push --> R
    A -. artifact .-> P
    P --> G
```

| 节点 | 可信级别 | 持有凭据 | 关键控制 |
|---|---|---|---|
| Jenkins 控制节点 | 可信 | Jenkins 配置 / ACL | trigger 不变；仅负责编排 |
| x86 构建节点 | 可信（构建） | 旧流程凭据 | 仅旧流程门禁 |
| aarch64 构建节点 | **被测 PR 脚本在此执行，视为半可信 / 不可信** | 构建期有推送凭据，**测试前必须清理** | 专用非特权用户；容器固定安全参数；默认无网络；无内网访问；可重建；不挂载 workspace 之外路径 |
| 可信发布节点 | 可信 | 结果仓库写凭据 | 只接收 artifact，不执行 PR 脚本；`disableConcurrentBuilds`；rebase 重试 3 次 |

**信任边界说明：**

1. PR 脚本是不可信代码，执行节点必须与构建凭据隔离；
2. 脚本享有 Docker 权限即等价 root，这是本方案接受的残余风险，控制手段是节点隔离而不是容器内沙箱；
3. 结果推送凭据不上测试节点；归档由 post 步骤投递到发布 job；
4. 禁止从 PR 读取任何凭据文件；测试容器不挂载 Jenkins workspace 之外的路径。

> 待确认（T-Q01/T-Q02）：aarch64 子 job 所在节点是否为专用鲲鹏机器、能否同时覆盖 920/950。若不是专用节点，须先完成节点改造再上线测试 stage。

---

## 5. 数据架构

### 5.1 结果仓库布局

```text
KunpengTest-pr（PR 阶段）
└── openeuler-docker-images-test-pr/
    └── <A-Z>/<app>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>.json

KunpengTest（合入后）
└── openeuler-docker-images-test/
    └── <A-Z>/<app>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>-merged.json
```

| 规则 | 说明 |
|---|---|
| 分片 | 应用名首字母大写；非字母开头归入 `0-9` |
| OS 简写 | `oe2403sp4`、`ub2604` 等；OS 信息在 JSON 与文件名中，不占目录层级 |
| 单文件语义 | 一个文件 = 一次运行；无索引目录、无读写接口，直接遍历读取 |
| 去重键 | `image_digest + hardware + test_script_sha + PR_merged`；命中覆盖原文件 |
| 保留策略 | 每个 `<app>/<version>/` 最多保留 3 个文件，超过时删除最旧的非 merged 报告；merged 报告不删除 |
| 合入覆盖 | 同一 PR 重复合入覆盖其原 merged 报告，不影响其它报告 |
| 历史数据 | `force_merged`、`PR_merged=true` 的旧报告只保留、不再产生；清理口径待统一（D-07） |

### 5.2 契约模型（schema `0.6`）

```text
TestResult
├── 标识/版本: schema_version, software, version, hardware, os, test_time, finished_at?
├── 运行结论: run_status?, display, CI_passed, PR_merged, prid?, job_url?
├── 上游判定: upstream_supported, unsupported_reasons[Reason]
│                Reason{code, message, evidence[]?, checked_at?}
├── 测试用例: test_cases[TestCase]
│                TestCase{name, description, category, result, test_time,
│                         id?, duration_ms?, message?, log_url?, metrics?, thresholds?}
├── 安装方式: install_method?
└── 扩展: extensions?
```

- `schema_version` 固定 `"0.6"`；破坏性变更升 major，新增可选字段升 minor；
- 一致性规则（JSON Schema `allOf`）：`upstream_supported=false` → `unsupported_reasons` ≥ 1；`true` → 必须为空；
- 约定枚举：`result ∈ {pass, fail, skip, blocked, error}`，`category ∈ {functional, performance}`，`run_status ∈ {completed, aborted, error, force_merged}`，`install_method ∈ {source, binary, unknown}`。

### 5.3 校验与示例数据

- 契约文件：`schema/test-result.schema.json`；
- 示例：`examples/results/`（145 个文件、45 个软件版本）；
- 校验：`python scripts/validate_examples.py`（无第三方依赖，当前 `PASS`，0 error / 0 warning）；
- 校验范围：必填与枚举、未知字段、目录 / 文件名与字段一致、时间顺序、用例唯一性与时间、`upstream_supported` 一致性、`metrics`/`thresholds` 类型；
- 仅告警：`CI_passed=true` 但 `run_status!=completed`、空用例、存在 `fail/error` 用例；
- **未覆盖**：`display` 与 `CI_passed && PR_merged` 的一致性（示例数据存在 135/145 不一致）。

### 5.4 看板消费方式

| 报告 | 消费方式 |
|---|---|
| `KunpengTest-pr` check 报告 | 记录「已测、未合入」（实测 `not_found`），不参与等级合成；用于展示 PR 阶段结论与排查 |
| `KunpengTest` merged 报告 | 版本对齐 → 主环境筛选（`aarch64 + oe2403sp4 + kunpeng920`）→ 实测证据合成 `kp.rt.runtime_verified` → 等级引擎合成当前等级 |
| 其它硬件 / OS | 只展示，不参与主环境判定 |
| PR 映射 | 按报告的 `prid` 与 PR 编号关联；合入时按 `prid` 定位 check 报告 |

---

## 6. 失败处理与降级

| 故障 | 传播范围 | 降级策略 |
|---|---|---|
| 测试失败 | 门禁阻塞；结果照常发布 | PR 作者修复后重跑 |
| 测试超时 | `run_status=error`，门禁阻塞 | 强制清理容器；可调大超时重跑 |
| 拉镜像失败 | 重试 3 次 → `error`，门禁阻塞 | 检查 registry / digest |
| triage 异常 | 不影响门禁与发布 | 写 `undetermined` |
| 结果发布失败 | 不影响门禁 | 告警 + 保留 artifact；手动重放；不产生重复文件 |
| 发布 job 并发冲突 | 发布串行化 | rebase 重试 3 次 |
| 合入重跑失败 | 不回滚合入 | 看板标红 + 告警 |
| 合入时缺 check 报告 | 不生成 merged 文件 | 告警，P2 24h 内补跑 check 后重触发 push；无法补跑则人工补录并复核 |
| 报告仓库不可达（看板侧） | 判级暂停 | 保持上一轮结论 |
| schema 不兼容 / 解析失败（看板侧） | 单条报告失效 | 丢弃该报告，不影响其他版本 |

---

## 7. 设计决策

| 编号 | 决策 | 理由 | 代价 / 风险 |
|---|---|---|---|
| TD-01 | 测试内嵌 aarch64 构建 job，不建独立测试 job 与 fan-out | trigger 不变、无新调度组件、测试随 PR 走 | 构建 job 变长；节点须隔离凭据 |
| TD-02 | 测试脚本由 PR 提供、缺失时回退目标分支 | 测试与软件特性同源；防止删脚本绕过 | 不可信代码执行风险 |
| TD-03 | 测试失败用 `FAILURE` 而非 `UNSTABLE` | 保证下游聚合判定失败 | 失败信息需依赖评论与报告区分类型 |
| TD-04 | 结果无条件发布，发布在独立可信 job | 失败样本可用于分析；凭据不落测试节点；发布故障不阻塞所有 PR | 发布链路复杂度增加 |
| TD-05 | 双分支：`KunpengTest-pr` / `KunpengTest` | PR 结果与合入结果隔离，判级只认 canonical | 分支与目录两套映射，文档需同步 |
| TD-06 | 合入后重跑而不是复用 PR 结果 | 合入态可能受其它变更影响，反映最终镜像 | 消耗额外测试资源 |
| TD-07 | 去重键 `digest + hardware + test_script_sha + PR_merged` | 幂等，避免重复文件 | 需保证 digest 与脚本 hash 稳定可得 |
| TD-08 | 默认禁网、仅 `NETWORK=1` 放开 | 降低不可信脚本外联风险 | 部分测试需显式声明 |
| TD-09 | 报告契约独立于 CI 实现（JSON Schema + 校验脚本） | 看板与 CI 解耦，可独立演进 | 契约升级需协调 |
| TD-10 | 归因只写结果不改门禁 | 归因是启发式，门禁必须确定化 | 人工需结合归因判断 |

---

## 8. 现状差距与演进方向

| 方向 | 说明 | 优先级 |
|---|---|---|
| 契约对齐 | schema 0.6 与 CI 输出、设计稿字段（`test_script_source` 等）、`skip_reason`、双分支说明统一 | P0 |
| 校验增强 | `display` 规则、`CI_passed` 与 `run_status`/用例结果约束；示例数据修正或标注 | P0 |
| 服务型镜像测试 | 先启动容器再执行用例，或镜像内自检；避免 `--entrypoint bash` 覆盖入口 | P1 |
| 用例输出约定 | 每条用例一行结果，辅助函数不输出结果行 | P1 |
| 历史数据处理 | `PR_merged=true` 旧报告的清理或继续保护；`force_merged` 归档 | P1 |
| 覆盖率指标 | 无脚本仓库统计、PR 与合入报告缺口 | P1 |
| 存量回填 | 参数化手工触发，按优先级分批 | P2 |
| 多 OS / 多硬件矩阵 | `ub2604`、`kunpeng950` 等结果目前仅展示，后续是否判级需与发现机制统一 | P2 |

原始设计见 [design-kunpeng-functional-test-v0.5.md](../design-kunpeng-functional-test-v0.5.md)；CI 用例图与流水线图见 `docs/CI.svg`、`docs/EulerPublisher PR Validation Pipeline-2026-10-28-093825.svg`。
