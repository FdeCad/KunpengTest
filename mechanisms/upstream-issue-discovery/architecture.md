# 上游问题发现机制 · 架构设计

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-DISC-ARCH-001 |
| 版本 | V1.0（整理自 `architecture-4plus1.md` v2.0，2026-11-18） |
| 日期 | 2026-12-15 |
| 视图体系 | 4+1：用例视图（+1）、逻辑视图、开发视图、部署视图、运行视图 |
| 配图 | 原始图见 `docs/上游看板用例.svg`、`组件图.svg`、`Autopilot.svg`、`自动升级组件图.svg`、`组件时序图.svg`、`自动升级时序图.svg`、`部署视图.svg`、`CI.svg` |
| 关联 | [机制说明](README.md) · [需求分析](requirements.md) · [实测机制架构](../kunpeng-runtime-testing/architecture.md) |

> 本文在原始设计稿基础上做两件事：① 按「发现 → 判定 → 跟踪」主线重组 4+1 视图；② 补充上游问题进入人工跟踪后的视图（原始 4+1 稿未覆盖）。字段级契约的完整定义仍以 [architecture-4plus1.md](../../docs/architecture-4plus1.md) 为准。

---

## 1. 系统上下文

三个系统、一个外部上游生态、三个交接物：

```mermaid
flowchart LR
    U[上游软件仓库 / 发布页 / 包仓库 / 镜像仓库] -- 取证 --> A
    A[A 看板 upstream-dashboard<br/>采集证据·触发实测·摄入报告·判级·展示·通知]
    B[B 自动升级系统<br/>生成 Dockerfile/test.sh/资产·校验修复·提 PR]
    C[C CI 流水线<br/>构建镜像·功能测试·回传报告·合入推送]
    R[镜像资产仓库<br/>openeuler/openeuler-docker-images]
    T[报告仓库 upstream-dashboard@KunpengTest<br/>openeuler-docker-images-test/]
    CP[C2 conda 流水线<br/>conda-ecopkgs/scripts/check.sh]

    A -- C1 test_request.json --> B
    B -- C2 gitcode commit / PR --> R
    R -- 触发 check / push --> C
    C -- C3 报告 --> T
    CP -- conda 报告 install_method=conda --> T
    T -- 拉取报告 --> A
    A -- 问题工作项 --> H
    H -- 上游 issue / PR --> U
```

| 系统 | 职责 | 明确不做 |
|---|---|---|
| A 看板 | 采集上游证据、导出证据包、触发实测、摄入报告、判定声明/实测/当前等级、展示、通知、问题跟踪 | 不生成镜像资产；不执行构建测试；不判断 CI 内部结论 |
| B 自动升级系统 | 按证据包生成 Dockerfile / `test.sh` / image-info / 文档，自验证与修复后提 PR | 不直接改仓库；验证不通过不出 PR |
| C CI | 对 PR 构建镜像、执行功能测试、归因、生成并回传报告；合入后推送镜像 | 不判断支持等级；结果推送失败不影响门禁 |

**跨系统只有三个交接物**（C2 是仓库约定，不是接口）：

| 编号 | 交接物 | 方向 | 内容 |
|---|---|---|---|
| `C1` | `test_request.json` | A → B | 软件、版本、上游证据、L3 镜像证据、安装候选 |
| `C2` | GitCode commit / PR | B → 镜像资产仓库 | 一个版本的一套资产变更；标题带安装标记 |
| `C3` | 测试报告（schema `0.6`，兼容 `0.5`） | C / conda CI → A | 构建/安装与测试结论、上游判定、失败原因、硬件/OS；写入 `KunpengTest` 分支 `openeuler-docker-images-test/`（单一分支；check 与 `-merged` 均在此） |

---

## 2. 用例视图（+1）

| 系统 | 参与者 | 关键用例 |
|---|---|---|
| A 看板 | 看板维护者、看板读者、CI、自动升级系统 | 维护软件采集配置；人工调整等级；触发实测；查看支持状态（含获取状态明细 = 证据链展开）；采集新版本证据（含判定支持等级）；摄入测试报告（含判定支持等级）；导出可执行证据包（含上游证据解析） |
| B 自动升级系统 | 看板、Agent、镜像资产仓库 | 生成镜像资产变更：生成 Dockerfile、生成测试用例、更新 image-info / meta.yml、校验并提交 PR；看板只是输入方 |
| C CI | 自动升级系统、看板、评审人 | 构建镜像、执行功能测试、生成测试报告、回传报告（唯一面向看板的出站动作） |
| 上游问题跟踪 | 维护人员、支持人员、负责人、管理员 | 查看阶段与依据、确认上游不支持并录入 PR、标记误判并修正报告、通知维护人员、同步 PR、通知支持人员、导出周报、审计查询 |

用例驱动并验证其余四个视图：每个用例至少映射到逻辑组件（第 3 章）与一条运行消息（第 6 章）。

---

## 3. 逻辑视图

### 3.1 A 看板（10 个组件 + 4 个外部系统）

| 组件 | 职责 | 关键约束 |
|---|---|---|
| 版本巡检 | 定时发现上游新版本，产生新版本事件 | 事件按软件 + 版本去重 |
| 触发实测任务 | 建任务、状态机、幂等派发、对账；向证据导出器发起导出请求 | 以 `request_id` 幂等 |
| 证据导出器 | 读证据存储，把声明证据归一化为 `test_request.json`（C1） | 只导出一条 L1 + 可选一条 L3 |
| 采集调度 | 驱动采集 Agent 滚动调度 | 失败重试，不重复写证据 |
| 采集 Agent | 采集 L1–L3 九个检查点证据 | 只读上游；输出来源可回溯 |
| 证据存储 | 按版本存放证据链与报告 | 保留历次评估，带 `assessment_id` |
| 报告摄入器 | 从 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/` 拉取报告、校验/兼容解析（0.6/0.5、字符串原因、`conda`）、对齐版本 | `PR_merged=false` 的 check 报告只记录，不判级 |
| 实测证据合成 | 报告 → `kp.rt.runtime_verified`（实测状态） | 只认主环境 merged 报告 |
| 等级引擎 | 读全部证据，合成声明 / 实测 / 当前三个值 | 写入时计算，查询只读 |
| 数据库 | 存软件、版本、三值、任务、工作项、审计 | 三值分开存 |

**跨边界的接口**：证据导出器提供 C1；`upstream-dashboard@KunpengTest` 分支的 `openeuler-docker-images-test/` 提供 C3（Docker + conda 报告）。

### 3.2 B 自动升级系统（7 个组件）

| 组件 | 职责 |
|---|---|
| 证据解析 | 接收 C1，解析为生成上下文（安装候选、`test_depth`、L3 基础镜像） |
| 生成编排 | 组装上下文、调用生成/校验/修复、汇总资产包；已有资产走「审计」，否则走「新建」 |
| 模板库 | 资产骨架、仓库约定、基础镜像白名单、参考样例 |
| 生成（Agent） | 调用 LLM 生成 Dockerfile、测试脚本、文档；在容器内按行执行命令并现场修复 |
| 校验组件 | 在 x86_64 与 aarch64 上同时构建镜像并测试 |
| 修复 | 校验失败时回灌错误并重新生成 / 修复；成功后反推 Dockerfile |
| PR 提交器 | 通过 C2 提交 GitCode commit / PR；生成带 `[kunpeng-install:source\|binary]` 的标题 |

### 3.3 C CI

现行由两条独立流水线提供 C3：Docker 镜像 CI（`eulerpublisher@arm-report-index`，AtomGit）与 conda 生态包 CI（`conda-ecopkgs/scripts/check.sh`，GitCode fork），均写入 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/`。详细组件、运行视图、信任边界与数据布局见 [实测机制架构](../kunpeng-runtime-testing/architecture.md)。

- 现行实现中，报告由 Jenkins job 在同一流程内直接推送（无独立发布 job）；PR 脚本执行前无显式凭据清理/禁网/超时封装（设计目标，待整改）。

### 3.4 上游问题跟踪（A 的延伸）

```mermaid
flowchart LR
    R[报告 / 人工修正] --> W[工作项 Case<br/>stage: upgrade/ci/triage/pr/closed]
    W --> Q[判定查询与筛选]
    W --> N[通知服务<br/>维护人员 / 支持人员]
    W --> O[override 复核记录<br/>原值→新值·原因·操作人]
    W --> P[上游 PR 跟踪<br/>状态·checks·lastSync]
    P --> S[PR 同步任务<br/>GitHub / GitCode API]
    W --> L[时间线 / 审计]
    Q --> UI[上游问题跟踪页]
    N --> L
    O --> L
```

- 工作项由服务端从报告与动作派生 `stage / risk / sla / resolution`，页面不自行拼流程；
- 人工修正写独立 override，不覆盖原始报告；
- 通知、同步、修正都写时间线与审计；
- 页面需求与接口见 [上游问题跟踪需求文档](../../上游问题跟踪需求文档.md)。

---

## 4. 开发视图

### 4.1 构建模型

| 系统 | 构建方式 | 交付物 |
|---|---|---|
| A 看板 | 根目录 `Dockerfile` 构建看板镜像 | 看板服务（含采集、证据包、判级、页面） |
| B 自动升级 | 不进入镜像构建链 | 资产文件 + PR |
| C CI（Docker） | Jenkins 流水线：`openeuler-docker-images`（aarch64/x86）；check 入口 `eulerpublisher/update/container/app/build.sh`，合入入口 `push.sh` | 被测镜像、测试报告、PR 评论 |
| C CI（conda） | Jenkins 流水线：`conda-ecopkgs`（aarch64/x86）；入口 `scripts/check.sh` → `update.py` / `verify.sh` / `test-runner.py` | 安装/测试结果、报告、PR 评论 |
| 报告仓库 | Git 分支 `KunpengTest`（唯一现行分支） | `openeuler-docker-images-test/`（现行，Docker + conda）；`openeuler-conda-test/`（旧版 conda 历史） |

### 4.2 契约通用约定

| 约定 | 规则 |
|---|---|
| 版本 | `schema_version` 取 `主.次`；主版本不一致拒收，次版本向后兼容 |
| 未知字段 | 读方必须忽略；写方只可新增可选字段，不得改已有字段语义 |
| 枚举 | 只增不改；新增枚举值升级次版本 |
| 幂等 | `request_id` 全局唯一，重复投递按首次结果返回 |
| 编码 | UTF-8；时间 RFC 3339；校验和 SHA-256；架构取 `uname -m`（`aarch64` / `x86_64`） |
| 证据 | 上游证据只导出一条 L1；L3 镜像有则另带一条 |

### 4.3 C1 核心结构

```json
{
  "schema_version": "1.1",
  "request_id": "Alluxio:2.9.6:20261116045301",
  "software": { "name": "Alluxio", "repo_url": "https://github.com/Alluxio/alluxio", "raw_category": "大数据 鲲鹏" },
  "version": { "value": "2.9.6", "type": "latest_release" },
  "upstream_evidence": {
    "support_level": "L1",
    "computed_by": "kp-2026.10.2",
    "evaluated_at": "2026-11-16T04:53:01",
    "evidence": {
      "check_id": "kp.l1.doc_declared",
      "result": "supported",
      "artifact": "docs/en/deploy/Requirements.md",
      "source_url": "https://github.com/...",
      "checked_at": "2026-11-16T04:42:08Z",
      "test_depth": null,
      "ci_workflows": [],
      "assessment_id": "Alluxio:2.9.6:20261116045301"
    }
  },
  "l3_evidence": null,
  "install_candidates": [
    { "type": "source", "url": "https://github.com/Alluxio/alluxio/tree/v2.9.6", "artifact": "v2.9.6" }
  ]
}
```

完整字段（含 `ci_workflows[].runs[].jobs[]`、`l3_evidence`）与 Mongoose 示例见 [architecture-4plus1.md 第 5.2 节](../../docs/architecture-4plus1.md)。

### 4.4 C2 仓库约定

| 项 | 约定 |
|---|---|
| 接口 | GitCode API（镜像资产仓库）；PR 提交器调用 |
| 分支 | `kunpeng/<software>/<version>` |
| 提交内容 | Dockerfile、`test.sh`、`image-info`、`meta.yml`、实测说明 |
| 标题 | `【自动升级】[kunpeng-install:source\|binary] <software> <version>` |
| 触发 | PR 打开触发 check；合入触发 push 与 merged 报告 |

### 4.5 C3 测试报告

继承 KunpengTest 报告模型（现行代码写 schema `0.6`；线上 `0.6` 与 `0.5` 共存），字段与实际偏差见 [schema/test-result.schema.json](../../schema/test-result.schema.json)、[实测机制架构](../kunpeng-runtime-testing/architecture.md) 与 [总览 D 清单](../README.md#口径差异与待对齐清单按实际现状刷新)。

- 单一分支 `KunpengTest`，check 与 push 均直接写 `openeuler-docker-images-test/`；路径 `<首字母小写>/<app>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>[-merged].json`；
- check 报告 `PR_merged=false, display=false`；合入后 push 复用该 PR 最新 check 报告写 `-merged.json`（`PR_merged=true, CI_passed=true, display=true`，`test_time` 为合并时刻，`test_cases` 继承，`upstream_supported` 按合入 Dockerfile 重判）；
- conda 流水线写同一目录，`install_method=conda`，check 阶段 `PR_merged/display=false`，合入后由独立合入检测程序更新；
- 旧设计中的 `KunpengTest-pr` 分支与 `openeuler-docker-images-test-pr/` 目录**不存在于现行实现**。

---

## 5. 部署视图

一个 `«Zone» 基础设施`，四个部署节点：

| 节点 | 部署进程 | 说明 |
|---|---|---|
| 看板服务器 | 上游监控服务、证据包服务 | 定时巡检版本、导出证据包、判级、页面 |
| 自动升级服务器 | 解析服务（两处）、编排服务、生成服务、验证服务、修复服务 | 证据与资产解析、LLM 编排、生成、校验与修复 |
| Jenkins x86 节点（`openeuler-docker-images` / `conda-ecopkgs`） | 旧流程检查 / 仅安装验证 | 不产出报告（Docker x86 仅门禁；conda x86 仅安装验证） |
| Jenkins aarch64 节点（`openeuler-docker-images` / `conda-ecopkgs`） | 构建/安装、镜像内测试或 conda 容器验证、报告生成与推送 | 执行 PR 提供的脚本；当前直接持有并使用报告仓库 token（安全整改待办） |

- 看板服务器 ↔ 自动升级服务器：HTTP（C1）；
- Docker CI 代码每次由 `build.sh` / `push.sh` 从 AtomGit `m0_46560176/eulerpublisher@arm-report-index` 克隆安装；conda CI 由 `check.sh` 从 GitCode `m0_46560176/conda-ecopkgs` 克隆；报告写入 GitHub `opensourceways/upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/`；
- 验证服务向上连解析 / 编排服务，向下部署在两台验证节点（4+1 原始设计）；现行落地以 Jenkins job + 节点为准（见实测机制架构）；
- 被测镜像的 PR 标题安装标记由 CI 读取 GitCode PR API 提取。

> 已知待确认：aarch64 子 job 所在节点是否为专用鲲鹏机器、能否同时覆盖 920/950（见实测机制需求 T-Q01）。

---

## 6. 运行视图

### 6.1 端到端顺序

```mermaid
sequenceDiagram
    autonumber
    participant RM as 版本巡检 release_monitor
    participant EX as 证据导出器
    participant B as 自动升级系统
    participant R as openEuler-docker 仓库
    participant C as CI/CD
    participant T as upstream-dashboard@KunpengTest
    participant DB as 看板报告摄入/判级

    RM->>EX: 发现 app 新版本事件
    EX->>EX: 归集 L1–L3 证据，判声明等级
    EX->>B: C1 完整证据包
    B->>B: 生成 / 校验 / 修复（内部顺序见图 6.2）
    B->>R: C2 提交 PR
    R->>C: 触发 check
    C->>C: 构建镜像 + 镜像内 test.sh + 补丁分类判定 + 推送验证镜像
    C->>T: 直接写 check 报告 openeuler-docker-images-test/（display=false, PR_merged=false）
    T->>DB: 拉取 check 报告 → 仅记录「已测、未合入」
    R->>C: PR 合入触发 push
    C->>T: 复用该 PR 最新 check 报告写 -merged.json（display=true, PR_merged=true）
    T->>DB: 拉取 merged 报告 → 合成实测结论、重算当前等级
```

**判级只认合并报告**：check 报告通过但未合入时记 `not_found`，不参与等级合成，避免 PR 未合入就把等级升上去。conda 流水线独立地把 `install_method=conda` 报告写入同一目录，由看板按 `install_method` 区分处理。

### 6.2 自动升级内部顺序

生命线：证据解析器 → 编排器 → Agent（生成）→ 验证组件 → 修复 Agent → PR 提交器。

```mermaid
sequenceDiagram
    autonumber
    participant EX as 证据解析器
    participant OR as 编排器
    participant AG as Agent
    participant V as 验证组件
    participant FX as 修复 Agent
    participant PR as PR 提交器

    EX->>OR: 交付完整证据包（C1）
    alt 存在上游证据
        EX->>OR: 上游证据（文档 / ARM 制品 / ARM CI）+ app、版本
    else 无上游证据
        EX->>OR: 仅 app、版本
    end
    alt 存在该版本资产
        OR->>OR: 组装审计上下文
        OR->>AG: 执行审计 skill
    else 不存在资产
        OR->>OR: 组装新建上下文
        OR->>AG: 执行新建 skill
    end
    OR->>AG: 生成 Dockerfile、test.sh、文档
    AG-->>OR: 返回构建包
    OR->>V: 提交 Dockerfile、test.sh（x86_64 + aarch64）
    V-->>OR: 构建与测试结果
    opt 验证失败
        OR->>FX: 提交错误日志
        FX->>V: 修复后重新验证
        V-->>OR: 成功 / 失败
    end
    OR->>PR: 验证通过后交付资产包
    PR->>PR: 提交 PR（C2）
```

三条设计意图：两条生成路径（审计 / 新建）；修复是闭环；**只在验证通过后提交 PR**。

### 6.3 问题发现与跟踪顺序

```mermaid
sequenceDiagram
    autonumber
    participant C as CI
    participant T as 结果仓库
    participant A as 看板摄入/等级引擎
    participant N as 通知服务
    participant M as 维护人员
    participant P as 上游 PR / 支持人员

    C->>T: 写入 merged 报告
    A->>T: 拉取主环境报告
    A->>A: 判定实测状态 T；合成当前等级 C
    alt 实测失败或分歧
        A->>N: 失败通知 / 等级下降通知
        N->>M: 邮件
        A->>A: 建/更新问题工作项（triage）
        M->>A: 查看证据链与报告
        alt 确认上游不支持
            M->>A: 录入上游 PR、指定支持人员 → stage=pr
            A->>P: 通知支持人员催办
            P-->>A: PR 合入 / 关闭（定时或手动同步）
            A->>A: 下个版本验证通过后闭环
        else 判为机械误判
            M->>A: 标记误判 → 写 override、修正报告
            A->>A: stage=closed，保留原值
        end
    else 一致
        A->>A: 更新三值与展示
    end
```

### 6.4 报告摄入与判级的内部顺序

1. 轮询 `upstream-dashboard` 仓库 `KunpengTest` 分支的 `openeuler-docker-images-test/`（或由 CI 事件触发）；
2. 对每个文件校验 JSON；按 `schema_version` 兼容解析 `0.6` / `0.5`（字段偏差容错：字符串 `unsupported_reasons`、空/`conda` `install_method`、`run_status=missing`、小写分片）；
3. 解析 `software / version / hardware / os / test_time / run_status / CI_passed / PR_merged / display / upstream_supported / unsupported_reasons / install_method / prid`；
4. 按 `install_method` 区分生产方（Docker / conda）；版本对齐（核心段相等）；失败按 `blocked`；
5. 按合并状态（`-merged.json` / `PR_merged=true` 优先）+ 硬件 + OS + `test_time` 选出主环境最佳报告；
6. 实测证据合成：`kp.rt.runtime_verified = T`；
7. 等级引擎：读声明 D、实测 T、人工覆盖 → 写当前 C（三值按软件 + 版本保存）；
8. 差异检测：T 失败 / 等级下降 / 分歧 → 通知 + 工作项；
9. 记录判级规则版本 `computed_by` 与评估时间。

**降级规则**：仓库不可达 → 保持上一轮；schema 不兼容或解析失败 → 丢弃该报告；人工 `not_applicable` 优先于报告；conda 报告（`upstream_supported=false` 且原因为空）不得直接触发「上游不支持」判定。

---

## 7. 等级判定规则（业务规则，不属于任何视图）

| 维度 | 规则 |
|---|---|
| 声明支持 D | 每组检查任一 `supported` / `arch_independent` 成立；人工覆盖 `computed_by=manual`；都不成立为 `L5`；只在当前版本计算 |
| 实测 T | 顺序：人工 `not_applicable` → 版本对齐 → 构建结果 → 测试结果 → 合入状态 → 是否修改上游源码；主环境 `aarch64 + oe2403sp4 + kunpeng920`；merged 报告优先 |
| 当前 C | `T=supported → D∪{L1}`；`T=not_access → D−{L1}`（空则 `L5`）；其余 `T → D` |

完整定义见 [机制说明第 2 章](README.md#2-问题从哪里来) 与 [architecture-4plus1.md 第 8 章](../../docs/architecture-4plus1.md)。

---

## 8. 关键架构决策

| 编号 | 决策 | 理由 | 代价 / 风险 |
|---|---|---|---|
| AD-01 | 声明、实测、当前等级三值分开存 | 避免「上游声明」与「鲲鹏实测」互相覆盖；支持分歧分析 | 数据模型与页面展示更复杂 |
| AD-02 | 测试内嵌到 aarch64 构建 job，而不是独立 fan-out 测试系统 | 不引入新事件接收端与调度组件，测试脚本随 PR 走 | 构建 job 变长；节点必须隔离凭据 |
| AD-03 | 判定在写入时计算并保存，查询只读 | 多端一致，查询快 | 规则变更需要重算 / 回填 |
| AD-04 | 判级只认合入后的主环境报告 | 防止 PR 未合入就升级等级；控制硬件/OS 口径 | 其它硬件/OS 只展示不判级 |
| AD-05 | 人工修正写 override，不覆盖原始报告 | 审计可还原；报告可复现 | 展示需同时呈现原值与修正 |
| AD-06 | B 只在验证通过后提 PR；修复闭环 | 减少无效 PR，提高成功率 | B 侧生成耗时与算力成本 |
| AD-07 | AI 只做非确定性部分（生成命令、读错误、修复）；门禁与校验确定化 | 降低随机性，保证门禁可信 | 需要模板、规则与校验脚本持续维护 |
| AD-08 | 跨系统只有 C1/C2/C3 三个交接物 | 边界清晰，可独立演进 | 契约变更需协调 |
| AD-09 | 现行 C 侧只有单分支 `KunpengTest`，check 直接写正式目录（`display=false`），合入复用 check 报告写 `-merged`（`display=true`），不重跑测试 | 去掉索引/待定目录与第二分支，简化推送与看板拉取 | 合入态变化未被复测；设计稿的合入重跑未落地 |
| AD-10 | 现行上游判定改为补丁内容分类（阻塞/非阻塞），非阻塞注记写入 `unsupported_reasons` | 区分上游缺陷、环境适配与部署/测试适配，减少误判 | 与 schema `true→原因空`、`unsupported-rules.md` 不一致（D-02/D-05） |
| AD-11 | conda 流水线独立实现，报告与 Docker 共用 `openeuler-docker-images-test/`，用 `install_method=conda` 与避让/独立保留规则隔离 | 复用看板目录，不新建消费端 | conda 报告 `upstream_supported=false` 语义待定义（D-Q11） |
| AD-12 | 现行 Docker CI 代码放在 `eulerpublisher@arm-report-index`，conda CI 入口为 raw `check.sh` | 便于快速迭代测试与报告链路 | 与上游 EulerPublisher 主线分叉，需定期合并；安全基线未落地 |

---

## 9. 现状差距与演进方向

| 方向 | 说明 | 优先级 |
|---|---|---|
| 契约与数据对齐 | 按线上真实形态更新 schema/校验脚本/文档：字符串原因与非阻塞注记、`conda`/空 `install_method`、`run_status=missing`、`hardware=unknown`、小写分片、0.5/0.6 共存、时间格式（D-01～D-12） | P0 |
| 报告解析健壮性 | 兼容 0.5/0.6 与两种生产方；版本对齐、主环境选择、缺失/异常字段容错补单测；conda 报告不误入上游判定 | P0 |
| 问题跟踪页面接入 | 聚合接口、5 类写操作、override、审计（见跟踪需求文档） | P0 |
| CI 安全基线 | 测试前清理凭据、禁网、资源限制、超时、独立可信发布（见实测机制 T-Q02） | P0 |
| 规则回归与版本化 | 抽样集固化；补丁分类规则（阻塞/非阻塞/unknown）回归；每次规则变更记录结果与规则版本 | P1 |
| 语义补齐 | 无脚本可区分、`install_method` 缺省 `unknown`、conda `upstream_supported` 语义、合入是否重跑 | P1 |
| 历史数据治理 | 清理多 merged、`display` 不一致、0.5 旧报告与旧 `openeuler-conda-test/` 目录 | P1 |
| 白名单与知识库 | 减少重复误判、提升 B 生成成功率 | P2 |
| 主环境扩展 | 950 / Ubuntu 是否参与判级需产品确认 | P2 |
| 可观测 | 巡检、任务、摄入、判级的指标与告警 | P1 |

原始 4+1 视图与全部字段级契约见 [architecture-4plus1.md](../../docs/architecture-4plus1.md)；现行 CI 与报告仓库见 [总览运行入口](../README.md#现行运行入口实际) 与 [实测机制架构](../kunpeng-runtime-testing/architecture.md)。
