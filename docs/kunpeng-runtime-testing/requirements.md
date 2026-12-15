# 软件在鲲鹏上的实测机制 · 需求分析

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-TEST-RD-001 |
| 版本 | V1.0 |
| 日期 | 2026-12-15 |
| 状态 | 整理稿（待评审） |
| 范围 | CI（C 侧）：触发、aarch64 构建与功能测试、报告生成与发布、门禁、合入重跑、归因 |
| 关联 | [机制说明](README.md) · [架构设计](architecture.md) · [上游问题发现需求](../upstream-issue-discovery/requirements.md) · 原始设计：[design-kunpeng-functional-test-v0.5.md](../design-kunpeng-functional-test-v0.5.md) |

> 本文回答「实测机制要做什么、做到什么程度算完成」。流水线组件、分支与部署见 [architecture.md](architecture.md)。

---

## 1. 背景与问题

### 1.1 背景

`openeuler/openeuler-docker-images` 的 PR 需要在 aarch64（鲲鹏 920 / 950）与 x86_64 上都能构建并运行。过去 aarch64 子 job 只负责构建与推送，没有统一的运行时功能测试：

- 镜像能构建不等于能运行；
- 测试用例散落在各仓库，格式与结论不可比；
- 测试结果没有统一契约，看板无法消费；
- PR 合入后缺少一次「合入态」的复测。

v0.5 方案把测试嵌入 aarch64 构建 job，测试脚本随 PR 走，结果无条件落库，并作为 CI 门禁。

### 1.2 现状问题

| 编号 | 问题 | 影响 |
|---|---|---|
| T-P01 | 只有构建门禁，没有统一的运行功能门禁 | 构建成功但运行失败的镜像可合入 |
| T-P02 | 缺少统一的测试脚本入口与契约 | 每个软件各测各的，无法复用与比较 |
| T-P03 | 测试结果格式不统一、无 schema | 看板无法自动摄入，只能人工看日志 |
| T-P04 | 测试失败时结果丢失 | 无法分析失败分布与归因 |
| T-P05 | 执行 PR 提供的脚本带来凭据泄露风险 | 构建节点上同时存在 registry 写凭据与不可信脚本 |
| T-P06 | 上游归因靠人工 | 失败原因归属不清，容易误提上游 issue |
| T-P07 | 未测试 / 无脚本被混同为通过或失败 | 覆盖率缺口不可见 |

### 1.3 目标

| 目标 | 衡量方式 | 目标值 |
|---|---|---|
| 每个 PR 都有可执行的统一测试入口 | 提供或回退到 `test.sh` 的 PR 占比 | 持续提升，缺口可统计 |
| 测试成为门禁 | 测试失败 → aarch64 job FAILURE → CI 阻塞 | 100% |
| 结果统一、可消费 | 所有运行都产出符合 schema `0.6` 的结果并推送（除发布失败） | 100% |
| 测试不阻塞构建链路 | 构建成功后进入 test stage 的延迟 | ≤ 1 分钟 |
| 结果可回溯 | 每条结果含 `job_url`、脚本来源与 sha、用例明细 | 100% |
| 门禁不被结果推送故障影响 | 推送失败时门禁结论不变 | 100% |
| 凭据不泄露给 PR 脚本 | 测试前完成凭据清理；测试节点无写凭据 | 每次运行可验证 |

### 1.4 非目标

- 存量镜像批量回填（本期只做 PR 与合入两条路径，存量用参数化手工触发）；
- 性能测试（schema 预留 `performance` 分类与 `metrics`/`thresholds`，本期不强制）；
- 多 OS 全量矩阵（只覆盖该构建 job 对应的 OS）；
- 结果在看板以外的二次消费（门禁只认 CI 结论）；
- 评判上游支持等级（CI 只写 `upstream_supported`，等级由看板合成）。

---

## 2. 范围与角色

### 2.1 范围内

1. PR 触发到 aarch64 子 job 的现有链路（trigger job 不改）；
2. 构建推送后的凭据清理、测试脚本解析、功能测试执行、归因、归档与发布；
3. 测试脚本契约与可选 `test-report.json`；
4. 结果 schema `0.6`、校验脚本、结果仓库分支与保留策略；
5. 门禁语义、失败处理、合入后重跑；
6. 安全隔离与审计字段。

### 2.2 角色

| 角色 | 关注点 | 主要操作 |
|---|---|---|
| PR 作者 | 我的 PR 为什么失败 | 提供 / 修改 `test.sh`、Dockerfile，按评论修复 |
| 评审人 | 改动是否可信、测试是否充分 | 审核 PR 中的镜像资产与测试脚本 |
| CI 维护者 | 流水线、schema、结果仓库稳定 | 维护 trigger / 发布 job、triage 规则、校验脚本；处理缺失 merged 报告 |
| 看板（数据使用方） | 报告可解析、口径一致 | 只消费 canonical 结果与 PR 状态，不反向修改报告 |
| 上游维护者 | 上游问题有证据 | 接收带最小证据的 issue / PR |

权限：trigger 与发布 job 使用 Jenkins 凭据；测试 stage 使用专用非特权系统用户；PR 作者无流水线配置权限。

---

## 3. 业务流程

```mermaid
flowchart TD
    PR[GitCode PR 打开/更新] --> TR[trigger job<br/>abort 旧构建 · 打 label · ACL]
    TR --> CM[comment job]
    TR --> X86[x86 构建 job]
    TR --> ARM[aarch64 构建 job]
    ARM --> BP[Build / Push 镜像]
    BP --> CL[Cleanup Credentials]
    CL --> RS[Resolve Test Script<br/>PR → 目标分支 → NOT_APPLICABLE]
    RS --> RT[Run Functional Test<br/>容器内执行 test.sh]
    RT --> TG[Triage 归因]
    TG --> PUB[Archive + Publish<br/>异步到独立发布 job]
    PUB --> PRB[KunpengTest-pr 分支]
    RT --> GATE{测试通过?}
    GATE -- 否 --> FAIL[job FAILURE → CI 阻塞]
    GATE -- 是 --> OK[CI 通过]
    PR --> MG[PR 合入触发 push]
    MG --> MR[合入后重跑同一条 test stage]
    MR --> MC[KunpengTest 分支 canonical + merged 报告]
```

### 3.1 关键状态

| 结局 | `run_status` | `CI_passed` | `PR_merged` | 落库分支 |
|---|---|---|---|---|
| PR 测试通过 | `completed` | `true` | `false` | `KunpengTest-pr` |
| PR 测试失败 | `completed` | `false` | `false` | `KunpengTest-pr` |
| PR 无测试脚本 | `completed` | `true` + `skip_reason`（设计稿口径） | `false` | `KunpengTest-pr` |
| 脚本超时 / 环境异常 | `error` | `false` | `false` | `KunpengTest-pr` |
| 构建失败 | `error` | `false` | `false` | `KunpengTest-pr`（若已生成） |
| `arch` 不支持当前架构 | `aborted` | — | `false` | 记录原因，不阻塞 |
| 合入后重跑通过 | `completed` | `true` | `true` | `KunpengTest` |
| 合入后重跑失败 | `completed` / `error` | `false` | `true` | `KunpengTest` |

### 3.2 典型用例

| 编号 | 场景 | 主流程 | 结果 |
|---|---|---|---|
| UC-T01 | PR 自带测试脚本 | PR 含 `test.sh` → 解析为 `source=pr` → 执行 | 报告记录脚本 sha，PR 评论显示结论 |
| UC-T02 | PR 删除脚本但目标分支有 | 回退 `git show origin/<target>:test.sh` | `source=repo`，防止绕过 |
| UC-T03 | 无测试脚本 | 两处都没有 | `NOT_APPLICABLE`，不阻塞，计入覆盖率缺口 |
| UC-T04 | 测试失败 | 脚本退出码非 0 | `CI_passed=false`，job FAILURE，结果仍推送 |
| UC-T05 | 测试超时 | 超过 30 分钟 | 强制清理容器，`run_status=error`，job FAILURE |
| UC-T06 | PR 合入 | 合入触发 push | 重跑测试，写 `KunpengTest` 的 `-merged.json` |
| UC-T07 | 合入时无 check 报告 | push 找不到对应 `prid` | 不生成 merged，告警，P2 |
| UC-T08 | 结果推送失败 | 发布 job 异常 | 门禁结论不变，告警并保留 artifact |
| UC-T09 | 脚本试图访问网络 | 默认无网络 | 除非声明 `NETWORK=1`，否则失败 |

---

## 4. 功能需求

优先级：**P0** 必须；**P1** 应做；**P2** 后续。

### 4.1 触发与流水线编排

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-01 | trigger job 保持不变：abort 同 PR 旧构建、打 `ci_processing` label、ACL 校验，fan-out 到 comment / x86 / aarch64 | P0 | PR 正常触发门禁；trigger 代码无改动 |
| FR-T-02 | aarch64 构建 job 在现有 Build / Push 后串入测试 stage，不引入新事件接收端与调度服务 | P0 | 构建成功后 1 分钟内进入 test stage |
| FR-T-03 | 支持同一 PR 多次运行：新构建中止旧构建；发布 job 串行执行，冲突 rebase 重试 3 次 | P0 | 不出现交错损坏的结果文件 |
| FR-T-04 | 支持合入（push）触发同一条流水线，在推送 manifest 后执行同一 test stage | P0 | 与 PR 路径复用同一测试定义 |
| FR-T-05 | 支持参数化手工触发（用于存量 / 补跑），可指定软件、版本、硬件、OS、超时 | P1 | 手工触发结果与流水线结果同契约，记录操作人 |
| FR-T-06 | 超时控制：Jenkins `timeout` + 容器硬超时，默认 30 分钟，可用 job 参数覆盖 | P0 | 超时后容器被清理，报告 `run_status=error` |

### 4.2 凭据与执行隔离

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-07 | 必须在镜像推送之后、执行 PR 脚本之前清理凭据：`docker logout`、清理临时 `DOCKER_CONFIG`、`unset` 密码型环境变量 | P0 | 测试 stage 开始前无 registry 写凭据 |
| FR-T-08 | 测试 stage 使用专用非特权系统用户执行，不读取 Jenkins workspace 之外路径，不挂载凭据文件 | P0 | 越权读取测试被拒绝 |
| FR-T-09 | 固定容器参数：`--rm`、`--pids-limit`、`--memory`、`--cpus`、`--security-opt no-new-privileges` | P0 | 参数在流水线中固化，不可被 PR 覆盖 |
| FR-T-10 | 默认禁用容器网络；仅当测试脚本显式声明 `NETWORK=1` 时放开 | P0 | 无声明访问网络失败；声明后按预期联网 |
| FR-T-11 | 结果推送使用独立可信 job，推送凭据不落到测试节点 | P0 | 测试节点无推送凭据；发布 job 单独持有 |
| FR-T-12 | 运行时隔离：aarch64 测试节点无内网访问、无持久化凭据、可重建；脚本的 Docker 权限等价 root 作为已接受残余风险需记录 | P0 | 节点配置核查通过 |

### 4.3 测试脚本解析

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-13 | 固定脚本路径 `<repo>/test.sh`，与 `README.md` 同级 | P0 | 文件名与路径不随软件变化（是否允许别名见 T-Q03） |
| FR-T-14 | 解析顺序：PR head 的 `test.sh` → 目标分支 `origin/<target>:test.sh` → `NOT_APPLICABLE` | P0 | 三种来源在结果中分别标记 `pr` / `repo` / `none` |
| FR-T-15 | 回退必须取目标分支版本，防止删除脚本绕过测试 | P0 | PR 删除脚本时仍执行目标分支脚本 |
| FR-T-16 | 结果记录 `test_script_source` 与 `test_script_sha`（sha256 前 12 位） | P0 | 可从报告追溯到具体脚本版本 |
| FR-T-17 | 注入环境变量：`IMAGE`、`DIGEST`、`APP`、`VERSION`、`OS`、`ARCH`、`HARDWARE`、`WORKDIR` | P0 | 脚本可直接使用；文档化 |

### 4.4 功能测试执行

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-18 | 测试脚本退出码 `0` = 通过，非 `0` = 失败并阻塞 CI | P0 | 失败 → job FAILURE → CI 阻塞 |
| FR-T-19 | 收集 stdout/stderr 到 `result.log`，作为 artifact 保留 | P0 | 任意结局都可在 job 中下载日志 |
| FR-T-20 | 支持可选 `$WORKDIR/test-report.json`（`{"cases":[{name,result,message}]}`），存在则并入 `test_cases`，否则整体记一条 `functional` | P0 | 两种模式均生成合法 schema 结果 |
| FR-T-21 | 用例结果枚举：`pass / fail / skip / blocked / error`；`error` 表示测试基础设施异常，`fail` 表示产品或功能不符合预期 | P0 | 写入值在枚举内 |
| FR-T-22 | 执行过程不依赖缓存状态；同一脚本重复执行结果可复现（环境异常除外） | P1 | 重跑对比通过 |

### 4.5 结果生成

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-23 | 无论测试通过、失败或超时，都生成结果文件并推送（仅发布 job 本身故障例外） | P0 | 失败 PR 在 `KunpengTest-pr` 可查到报告 |
| FR-T-24 | 结果符合 [schema `0.6`](../../schema/test-result.schema.json)：顶层字段、必填项、枚举、目录与文件名一致 | P0 | `python scripts/validate_examples.py` 同类校验 0 error |
| FR-T-25 | 文件名 `<hardware>-<os>-<YYYYMMDDTHHMMSSZ>[-merged].json`；`test_time` 取运行开始时间（UTC），`finished_at` 取结束时间 | P0 | 文件名与字段一致 |
| FR-T-26 | 路径 `<A-Z>/<software>/<version>/`；分片 = 应用名首字母大写，非字母归 `0-9`；`software` 小写 | P0 | 目录与字段一致 |
| FR-T-27 | 记录 `prid`（PR 编号）与 `job_url`；PR 阶段与合入阶段都写入 | P0 | 看板可按 `prid` 对齐 |
| FR-T-28 | 从 PR 标题提取安装方式：标题以 `【自动升级】` 开头且含 `[kunpeng-install:(source\|binary)]` → 写入 `install_method`；缺失或非法记 `unknown`，不阻塞 | P0 | 与 C1 选中候选一致；非法不失败 |
| FR-T-29 | `upstream_supported` 与 `unsupported_reasons` 按判定矩阵生成并满足一致性约束 | P0 | `false` 至少一条；`true` 为 `[]` |
| FR-T-30 | 归因结果写入结果（`failure_attribution` / `attribution_confidence` / `attribution_rule_id`）与 PR 评论；不改变 `CI_passed` | P0 | 归因失败写 `undetermined` |
| FR-T-31 | 支持 `extensions` 扩展字段；新增字段优先放扩展或升级次版本，不破坏旧消费者 | P1 | 旧版解析器可忽略新字段 |
| FR-T-32 | 结果契约升级到 `0.6`（新增 `install_method`）时，看板、校验脚本、schema 同步更新 | P0 | 三处字段一致 |

### 4.6 结果发布与生命周期

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-33 | PR 阶段写 `KunpengTest-pr` 分支 `openeuler-docker-images-test-pr/`；合入后写 `KunpengTest` 分支 `openeuler-docker-images-test/` | P0 | 分支与目录不混用 |
| FR-T-34 | 去重键 `image_digest + hardware + test_script_sha + PR_merged`：命中覆盖原文件，不新增 | P0 | 重跑不产生重复文件 |
| FR-T-35 | 合入后生成 `-merged.json`：`PR_merged`、`CI_passed`、`display` 置 `true`，`run_status=completed`，`test_cases` 继承，`upstream_supported` 按合入 Dockerfile 重新判定 | P0 | 与设计稿一致 |
| FR-T-36 | `-merged` 报告优先于同 PR 的 check 报告；同一 PR 重复合入覆盖原 merged 报告，不影响其它报告 | P0 | 看板读取结果正确 |
| FR-T-37 | 保留策略：每个 `<app>/<version>/` 最多保留 3 个文件，超过时按时间删除最旧的非 merged 报告；merged 报告不被删除 | P0 | 清理脚本 / 任务可验证（名额口径见 T-Q04） |
| FR-T-38 | 推送失败不影响门禁：告警并保留 artifact，后续可重放 | P0 | 模拟发布 job 失败，PR 门禁结论不变 |
| FR-T-39 | 没有 `index.json` 与读写接口；看板 / 脚本通过遍历目录读取 | P0 | 新结果无需更新索引 |

### 4.7 门禁与 PR 反馈

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-40 | 测试失败时 aarch64 job 置 `FAILURE`（不用 `UNSTABLE`），确保下游聚合判失败 | P0 | CI 总状态为失败 |
| FR-T-41 | stage 名称固定 `Kunpeng Functional Test`；PR 评论区分「构建失败」「功能测试失败」「无测试脚本」 | P0 | 评论文案可区分，不误导 |
| FR-T-42 | 无测试脚本不阻塞，结果标 `CI_passed=true` + `skip_reason=no_test_script`，计入覆盖率缺口 | P0 | 与设计稿一致；现实现差异见 D-03 |
| FR-T-43 | 镜像构建失败时 `run_status=error`、阻塞 PR，不进入测试 stage；`meta.yml` 的 `arch` 不含当前架构时 `run_status=aborted`、不阻塞 | P0 | 两类场景报告不同 |
| FR-T-44 | x86_64 节点沿用旧流程（只产出门禁结论、不产出报告）；aarch64 走本地构建 + 镜像内 `test.sh` + 报告，且不在 aarch64 执行仓库格式检查 | P0 | 行为与文档一致 |

### 4.8 合入后重跑

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-45 | 合入触发同一条流水线，在推送 manifest 后执行相同 test stage；`PR_merged=true` | P0 | canonical 报告生成 |
| FR-T-46 | 合入构建不重新构建镜像（digest 不变）但重跑测试 | P0 | digest 与 PR 阶段一致 |
| FR-T-47 | 重跑失败不回滚合入，更新看板与告警 | P0 | 看板标红可查 |
| FR-T-48 | 合入时找不到该 PR 的 check 报告：不生成任何 merged 文件，只记录告警；补跑 check 后重触发 push | P0 | P2 告警可查，支持补录 |

### 4.9 上游判定、校验与审计

| 编号 | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| FR-T-49 | 源码修改识别（行级正则 + `COPY/ADD` / `sed -i` 指令解析）与功能测试结果合成 `upstream_supported` | P0 | 回归用例见发现机制需求 FR-D-37 |
| FR-T-50 | `unsupported_reasons` 使用 `{code, message, evidence?, checked_at?}` 对象结构（schema `0.6`），`false` 至少一条 | P0 | 校验脚本通过；现实现需对齐（D-02） |
| FR-T-51 | 仓库提供 `scripts/validate_examples.py` 与示例结果集；校验必填、枚举、路径、文件名、一致性 | P0 | 运行输出 PASS；纳入 CI 自检 |
| FR-T-52 | 结果写入时校验 schema，不合法结果不落库并告警 | P0 | 非法 JSON 被拒绝 |
| FR-T-53 | 每次运行的脚本来源、版本、digest、PR、job URL、时间可追溯 | P0 | 字段可在报告中查到 |
| FR-T-54 | 运行级日志：测试 stage 起止、超时、凭据清理结果、发布结果有日志 | P1 | 可按 job 排查 |

---

## 5. 非功能需求

| 编号 | 类别 | 要求 |
|---|---|---|
| NFR-T-01 | 时效 | 构建并推送成功后 1 分钟内进入 test stage；测试超时默认 30 分钟可配置 |
| NFR-T-02 | 性能 | 测试容器不显著拖慢构建 job（与构建串行，测试阶段独立计时）；推送 job 串行不阻塞 PR 门禁 |
| NFR-T-03 | 可靠性 | 推送失败不影响门禁；发布 job 冲突自动 rebase 重试 3 次；拉镜像失败重试 3 次 |
| NFR-T-04 | 幂等性 | 同一 `digest + hardware + test_script_sha + PR_merged` 不产生重复结果文件 |
| NFR-T-05 | 可追溯 | 每条结果可追溯到：PR、commit、digest、脚本来源与 sha、job URL、硬件、OS、时间 |
| NFR-T-06 | 安全 | 凭据清理在测试之前；测试节点无写凭据、无内网、可重建；容器固定安全参数；默认无网络；PR 不能读取凭据文件 |
| NFR-T-07 | 隔离性 | 不可信 PR 脚本与可信发布 job 在不同节点执行；构建凭据与测试执行分离 |
| NFR-T-08 | 兼容性 | schema 主版本不一致拒收、次版本向后兼容；未知字段忽略；枚举只增不改 |
| NFR-T-09 | 一致性 | 报告字段、目录、文件名、示例数据、校验脚本、看板解析口径一致；差异进入待对齐清单 |
| NFR-T-10 | 可维护性 | triage 规则版本化（`rules/triage.yaml`）；容器参数、超时、网络开关集中配置；流水线复用同一 test stage |
| NFR-T-11 | 可观测性 | job 状态、阶段耗时、失败原因、推送结果、覆盖率缺口（无脚本 / 无报告）有记录与告警 |
| NFR-T-12 | 可重复性 | 同一镜像 digest + 同一脚本在相同环境重跑结论一致 |

---

## 6. 数据契约（需求摘要）

完整字段见 [schema/test-result.schema.json](../../schema/test-result.schema.json)。需求侧必须保证的字段分组：

| 分组 | 字段 | 要求 |
|---|---|---|
| 标识与版本 | `schema_version`、`software`、`version`、`hardware`、`os`、`test_time`、`finished_at` | 与目录、文件名一致；UTC |
| 运行结论 | `run_status`、`CI_passed`、`PR_merged`、`display`、`prid`、`job_url` | `CI_passed` 是门禁依据；三者一致性见 D-06 |
| 测试内容 | `test_cases[]`（`name`、`description`、`category`、`result`、`test_time`；可选 `id`、`duration_ms`、`message`、`log_url`、`metrics`、`thresholds`） | 同文件 `name` 唯一 |
| 上游判定 | `upstream_supported`、`unsupported_reasons[]`（`code`、`message`、`evidence`、`checked_at`） | 一致性约束；`code` 稳定 |
| 安装与扩展 | `install_method`、`extensions` | 可选；安装方式从 PR 标题提取 |

契约外、设计稿中出现但 schema `0.6` 尚未收录的字段（需在后续版本补齐或确认不落库）：`image_digest`、`image_tag`、`test_script_source`、`test_script_sha`、`skip_reason`、`pr`、`commit`、`failure_attribution`、`attribution_confidence`、`attribution_rule_id`。

---

## 7. 异常与边界

| 编号 | 场景 | 期望行为 |
|---|---|---|
| T-EX-01 | 测试脚本不存在 | `NOT_APPLICABLE`，不阻塞，计入覆盖率缺口 |
| T-EX-02 | 测试脚本执行失败（非 0 退出） | 结果照常生成并推送，job FAILURE，CI 阻塞 |
| T-EX-03 | 测试脚本超时 | 强制清理容器，`run_status=error`，job FAILURE |
| T-EX-04 | 脚本试图访问网络 | 默认失败；声明 `NETWORK=1` 才放开 |
| T-EX-05 | 拉镜像失败 | 重试 3 次仍失败 → `error`，job FAILURE |
| T-EX-06 | triage 规则异常 | 写 `undetermined`，不影响门禁与推送 |
| T-EX-07 | 结果推送失败 | 告警 + 保留 artifact，门禁不变，可重放 |
| T-EX-08 | 合入后重跑失败 | 看板标红 + 告警，不回滚合入 |
| T-EX-09 | 合入时找不到 check 报告 | 不生成 merged，告警，P2，补跑后重触发 push |
| T-EX-10 | 同一 PR 重复合入 | 覆盖原 merged 报告，不影响其它报告 |
| T-EX-11 | PR 删除 `test.sh` | 回退到目标分支版本并标记 `source=repo` |
| T-EX-12 | PR 标题格式异常 | `install_method=unknown`，不阻塞 |
| T-EX-13 | 并发运行同一 PR | abort 旧构建；发布 job 串行 + rebase 重试 |
| T-EX-14 | `meta.yml` 的 `arch` 不含当前架构 | `run_status=aborted`、不阻塞，原因写 `unsupported_reasons` |
| T-EX-15 | 镜像构建失败 | `run_status=error`、阻塞，不进入测试 stage |
| T-EX-16 | 测试输出出现 `docker: command not found` 等环境错误文本 | 不得误判为通过（flannel 已知问题）；`error` 类结果不计为 pass |
| T-EX-17 | 用例输出与函数定义顺序错位 | 视为测试脚本问题，不归因上游；修复脚本 |

---

## 8. 验收标准

| 编号 | 验收项 | 预期 |
|---|---|---|
| AC-T01 | trigger job 无改动，PR 正常触发门禁 | 门禁链路正常 |
| AC-T02 | aarch64 构建成功后 1 分钟内进入 test stage，不依赖额外调度组件 | 计时达标 |
| AC-T03 | PR 提供 `test.sh` 使用 PR 版本；未提供时使用目标分支版本；两者来源与 sha 记录在结果中 | 字段可查 |
| AC-T04 | 测试通过 → PR 门禁通过；测试失败 → PR 阻塞，评论区分构建失败与测试失败 | PR 状态与评论正确 |
| AC-T05 | 无论通过或失败，结果都出现在 `KunpengTest-pr` 对应版本目录 | 文件存在且 schema 合法 |
| AC-T06 | 合入后自动重跑一次，结果写入 `KunpengTest` canonical 目录，文件名带 `-merged` | 文件存在且 `PR_merged=true` |
| AC-T07 | 同一 `digest + hardware + test_script_sha + PR_merged` 不产生重复文件 | 重跑不新增 |
| AC-T08 | 结果 JSON 通过 schema `0.6` 校验（含 `install_method`，保留 `CI_passed` / `PR_merged`） | 校验 0 error |
| AC-T09 | 推送 job 失败时 PR 门禁结论不变 | 故障注入通过 |
| AC-T10 | 测试前凭据清理完成，PR 脚本无法获取 registry 写凭据 | 安全测试通过 |
| AC-T11 | 无测试脚本不阻塞且可区分 | 结果字段与评论正确（按最终口径） |
| AC-T12 | 示例校验脚本对 `examples/results` 输出 `PASS` | 145 个文件 0 error |
| AC-T13 | 超时场景容器被清理，结果 `run_status=error` | 故障注入通过 |
| AC-T14 | 保留策略执行后，merged 报告不被删除，非 merged 最多保留规定数量 | 清理结果可复核 |

---

## 9. 风险、假设与待确认项

| 编号 | 事项 | 影响 | 建议 |
|---|---|---|---|
| T-Q01 | aarch64 子 job 所在节点是否为专用鲲鹏机器？若为共享构建节点，凭据残留与节点复用风险不可接受 | 安全边界 | 确认节点属性；共享则先改造隔离 |
| T-Q02 | 该节点能否同时覆盖 920 与 950？只覆盖一代时另一代需独立 job 或后续扩展 | 覆盖率 | 明确硬件矩阵与调度方式 |
| T-Q03 | 测试脚本是否固定 `test.sh`，还是允许按软件名（如 `redis-test.sh`） | 解析与回退逻辑 | 建议首期固定 `test.sh` |
| T-Q04 | 保留名额：merged 是否计入 3 个名额；历史 `PR_merged=true` 报告是一次性清理还是继续保护 | 数据生命周期 | 明确口径并写进清理任务 |
| T-Q05 | 合入构建如何识别（`gitcodeAction`、分支推送、`-op push` 参数） | 合入重跑实现 | 与 Jenkins 配置确认 |
| T-Q06 | 现成 `comment` job 的聚合逻辑是否能读到 aarch64 job FAILURE | PR 评论准确性 | 联调验证 |
| T-Q07 | `upstream_supported` 的权威声明放在 `meta.yml` 还是仓库根独立文件 | 判定输入 | 与发现机制 D-Q01 一并拍板 |
| T-Q08 | `schema_version` 升级到 0.6 后看板与校验脚本的维护归属；0.7 兼容策略 | 契约演进 | 明确 owner 与版本策略 |
| T-Q09 | `CI_passed` 与 `run_status` 的组合语义是否固化进 schema 校验（如 `error` 必须 `CI_passed=false`） | 数据质量 | 补充 `if/then` 约束与校验脚本 |
| T-Q10 | 无测试脚本的最终语义与字段（D-03） | 覆盖率口径 | 采纳 `skip_reason=no_test_script`、不阻塞 |
| T-Q11 | `unsupported_reasons` 对象化（D-02） | schema 校验 | CI 改造并补 `TEST_FAILED`、`LOCAL_SOURCE_PATCH` 等规则码 |
| T-Q12 | 示例数据 135/145 条 `display=true` 且 `PR_merged=false`（D-06） | 看板展示与判级 | 明确 `display` 语义并补校验 |

---

## 10. 里程碑建议

| 阶段 | 内容 | 产出 |
|---|---|---|
| M1 | 口径对齐：D-02/03/04/06/08，schema 与校验脚本同步 | 契约修订 |
| M2 | PR 路径：凭据清理、脚本解析、测试执行、triage、结果生成与发布 | `KunpengTest-pr` 有稳定数据 |
| M3 | 合入路径：重跑、merged 报告、保留策略、缺失报告告警与补录 | `KunpengTest` canonical 数据 |
| M4 | 安全加固与验收：节点隔离、网络开关、故障注入、监控 | 验收 AC-T01～AC-T14 |
| M5 | 增强：覆盖率看板、参数化回填、性能用例、服务型镜像测试改造 | 持续运营 |

---

## 11. 需求追踪

| 需求组 | 说明 | 主要验收 |
|---|---|---|
| FR-T-01～06 | 触发与编排 | AC-T01、AC-T02、AC-T13 |
| FR-T-07～12 | 凭据与隔离 | AC-T10 |
| FR-T-13～17 | 脚本解析 | AC-T03 |
| FR-T-18～22 | 测试执行 | AC-T04、AC-T13 |
| FR-T-23～32 | 结果生成 | AC-T05、AC-T08 |
| FR-T-33～39 | 发布与生命周期 | AC-T06、AC-T07、AC-T09 |
| FR-T-40～44 | 门禁与反馈 | AC-T04、AC-T11 |
| FR-T-45～48 | 合入重跑 | AC-T06 |
| FR-T-49～54 | 判定、校验、审计 | AC-T08、AC-T12 |
| NFR-T-01～12 | 非功能 | 压测 / 安全 / 故障演练 |
