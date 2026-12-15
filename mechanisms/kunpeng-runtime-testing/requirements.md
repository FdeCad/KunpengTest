# 软件在鲲鹏上的实测机制 · 需求分析

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-TEST-RD-001 |
| 版本 | V1.1 |
| 日期 | 2026-12-15 |
| 状态 | 整理稿（已按现行 CI 代码与报告数据刷新，待评审） |
| 范围 | CI（C 侧）：Docker 镜像流水线与 conda 生态包流水线的触发、构建/安装、功能测试、报告生成与发布、门禁、合入报告 |
| 关联 | [机制说明](README.md) · [架构设计](architecture.md) · [上游问题发现需求](../upstream-issue-discovery/requirements.md) · 现行代码：[eulerpublisher@arm-report-index](https://atomgit.com/m0_46560176/eulerpublisher/tree/arm-report-index)、[conda-ecopkgs/check.sh](https://raw.gitcode.com/m0_46560176/conda-ecopkgs/raw/master/scripts/check.sh) · 报告：[upstream-dashboard@KunpengTest](https://github.com/opensourceways/upstream-dashboard/tree/KunpengTest) |

> 本文回答「实测机制要做什么、做到什么程度算完成」。**需求条目描述目标行为，其中已实现 / 未实现的现状标注在各条的「现状」列与第 9 节**；架构见 [architecture.md](architecture.md)。

---

## 1. 背景与问题

### 1.1 背景

`openeuler/openeuler-docker-images` 的 PR 与 `openeuler/conda-ecopkgs` 的 PR 需要在 aarch64（鲲鹏 920 / 950）+ openEuler 上验证「能不能真正运行」。早期只有 x86 旧流程的门禁结论，没有统一的功能测试、没有结构化结果、看板无法消费。

目前两条流水线已落地：

- **Docker 镜像流水线**：代码在 AtomGit `m0_46560176/eulerpublisher` 的 `arm-report-index` 分支；aarch64 节点本地构建镜像、在镜像内执行仓库自带的 `test.sh`、生成并直接推送报告到 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/`；PR 合入后 push 阶段复用 check 报告生成 `-merged` 报告。
- **conda 生态包流水线**：入口为 GitCode `m0_46560176/conda-ecopkgs` 的 `scripts/check.sh`；在 `openeuler/conda:25.1.1-<os>` 容器内安装包并可选用例测试；报告写入同一 `openeuler-docker-images-test/` 目录，`install_method=conda`。

### 1.2 现状问题

| 编号 | 问题 | 影响 |
|---|---|---|
| T-P01 | 历史 x86 流程只有构建门禁，没有统一的运行功能门禁 | 构建成功但运行失败的镜像可合入 |
| T-P02 | 测试脚本位置、输出格式、是否必测没有统一约定 | 无脚本被静默放过，报告无法区分「没测」与「失败」 |
| T-P03 | 早期设计与现行实现分叉（双分支、发布 job、超时/隔离） | 文档与代码不一致，审计与上线评估失真 |
| T-P04 | 报告字段与 schema 不一致（原因字符串 vs 对象、`install_method` 空串/conda、`run_status=missing`、时间格式） | 严格 schema 校验失败，看板解析需容错 |
| T-P05 | PR 脚本在构建节点上执行，缺超时/禁网/资源限制与凭据清理 | 安全边界依赖节点隔离，挂死脚本可能拖住 job |
| T-P06 | 无脚本、构建失败、test-only 缺镜像等结局语义分散 | 看板与统计口径不统一 |
| T-P07 | conda 与 Docker 报告共用目录，存在覆盖/冲突风险 | 需要明确的避让与保留规则（已实现） |
| T-P08 | 合入后不重跑测试，直接继承 check 报告 | 合入态若受其他变更影响不会被发现 |

### 1.3 目标

| 目标 | 衡量方式 | 目标值 | 现状 |
|---|---|---|---|
| 每个 PR 都有可追踪的测试结局 | 报告数量 / PR 数量；无脚本、失败、缺失均可见 | 全部可见 | Docker：有报告；conda：仅测试包有报告 |
| 测试作为门禁 | 测试失败 / 构建失败 / 缺失镜像 → 阻塞 | 100% | 已实现（无脚本不阻塞） |
| 结果统一、可被看板消费 | 写入 `openeuler-docker-images-test/` 且可解析 | 100% | 已实现；契约存在偏差（第 6 节） |
| 双流水线共用一套报告 | Docker 与 conda 在同一目录互不覆盖 | 100% | 已实现（避让 + 各自保留） |
| 合入报告覆盖旧 check | 每版本 1 份 merged，由最新 check 生成 | 100% | 已实现（历史遗留多份） |
| 结果可回溯 | `prid`、`job_url`、`test_cases`、脚本输出 | 100% | 部分（缺脚本来源/sha、digest） |
| 凭据与不可信脚本隔离 | 测试前清理凭据、独立发布 job、禁网、超时 | 100% | **未实现**（设计目标） |
| 测试耗时可控 | 构建成功后立即测试；单脚本/单用例超时 | 构建后 ≤1 分钟进入测试；脚本默认 30 分钟 | 部分（conda 有单用例超时，Docker 脚本无 CI 超时） |

### 1.4 非目标

- 存量镜像/包的批量回填（Docker 存量可用参数化触发；conda 本地验证用 `update.py --local`）；
- 性能测试（schema 预留 `performance` 分类与 `metrics`/`thresholds`，非必测）；
- 多 OS 全量矩阵（Docker 按构建 job 对应 OS；conda 仅 `config/os-versions.txt` 声明的 OS）；
- 结果在看板以外的二次消费（门禁只认 CI 结论）；
- 判断支持等级（CI 只写 `upstream_supported`，等级由看板合成）；
- Distroless 镜像的本地测试与报告（现行只走发布检查）。

---

## 2. 范围与角色

### 2.1 范围内

1. Docker 镜像 CI：PR check（`update.py -op check`）、`test.sh` 查找与执行、test-only 流程、上游支持判定（补丁分类）、报告生成与推送、合入 push（发布 + merged 报告）、门禁与 PR 评论；
2. conda CI：`check.sh` 入口、`supported-versions.yml` 差异验证、`tests/` 变更验证、安装验证容器、`cases.yml` 用例执行、报告生成与推送、PR 评论；
3. 报告契约（schema `0.6`）、报告仓库 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/` 目录、保留与避让规则；
4. 安全隔离与可观测（目标与现状差距）。

### 2.2 角色

| 角色 | 关注点 | 主要操作 |
|---|---|---|
| PR 作者 | PR 为什么失败 / 没测 | 维护 Dockerfile、`test.sh`、`supported-versions.yml`、`cases.yml`；按评论修复 |
| 评审人 | 改动是否可信、测试是否充分 | 审核镜像资产、脚本与用例 |
| CI 维护者 | 流水线、报告仓库、schema 稳定 | 维护 `eulerpublisher@arm-report-index`、`conda-ecopkgs` 脚本、报告分支、校验脚本；补跑缺失 merged |
| 看板（数据使用方） | 报告可解析、口径一致 | 读取 `openeuler-docker-images-test/`（Docker + conda），按 `install_method` 区分，只认 `display=true` 做判级 |
| 上游维护者 | 上游问题有证据 | 接收带最小证据的 issue / PR |

权限：Jenkins 凭据仅注入 job；报告 token（`EP_TEST_REPORT_TOKEN` / `DASHBOARD_GIT_TOKEN`）通过临时 credential helper 注入；`GITCODE_API_TOKEN` 用于读 PR 与评论；PR 作者无流水线配置权限。

---

## 3. 业务流程

```mermaid
flowchart TD
    subgraph Docker[Docker 镜像流水线 eulerpublisher@arm-report-index]
      PR[GitCode PR<br/>openeuler-docker-images] --> CK[check: update.py -op check<br/>x86 / aarch64]
      CK --> X86[x86 旧流程: 发布 openeulertest + check<br/>仅门禁·无报告]
      CK --> ARM[aarch64 本地流程]
      ARM --> BA[本地构建镜像<br/>arch 不含 aarch64 → aborted]
      BA --> FS[查找 test.sh<br/>无脚本 → 跳过·不阻塞·CI_passed=false]
      FS --> RUN[镜像内执行 test.sh<br/>bash→sh 回退]
      RUN --> JR[解析用例 + 判定 upstream_supported]
      JR --> RP[写报告 openeuler-docker-images-test/<br/>直接写正式目录 display=false]
      PR --> TO{仅改 test.sh?}
      TO -- 是 --> TON[test-only: 拉官方镜像<br/>不存在→missing 阻塞]
      TON --> RP
      PR --> MG[PR 合入 state=merged]
      MG --> PS[push: 发布镜像 / test-only 只更新报告]
      PS --> MR[按 prid 找最新 check 报告<br/>写 -merged.json display=true]
    end
    subgraph Conda[conda 生态包流水线 conda-ecopkgs]
      CPR[PR: supported-versions.yml / tests/ 变更] --> CHK[check.sh → update.py]
      CHK --> VER[docker run openeuler/conda:25.1.1-oe2403sp4<br/>verify.sh 安装 + test-runner.py 用例]
      VER --> CR[生成报告 install_method=conda<br/>仅 aarch64 + 目标 OS + 有测试用例]
      CR --> CP[推送 openeuler-docker-images-test/<br/>有 Docker 用例报告则跳过]
    end
    RP --> STORE[(upstream-dashboard@KunpengTest<br/>openeuler-docker-images-test/)]
    MR --> STORE
    CP --> STORE
    STORE --> DASH[看板报告摄入与判级]
```

### 3.1 Docker 流程的关键结局

| 结局 | `run_status` | `CI_passed` | `PR_merged` | `display` | 门禁 | 报告 |
|---|---|---|---|---|---|---|
| 构建成功、测试通过 | `completed` | `true` | `false` | `false` | 通过 | 推送 check 报告 |
| 构建成功、测试失败 | `completed` | `false` | `false` | `false` | **阻塞** | 推送 check 报告 |
| 构建成功、无 `test.sh` | `completed` | `false` | `false` | `false` | 不阻塞 | 推送 check 报告（原因「功能测试未通过」） |
| `meta.yml` arch 不含 aarch64 | `aborted` | `false` | `false` | `false` | 不阻塞 | 推送 |
| 本地构建失败 | `error` | `false` | `false` | `false` | **阻塞** | 推送 |
| test-only 无官方镜像 | `missing` | `false` | `false` | `false` | **阻塞** | 推送 |
| test-only arch 排除 | `aborted` | `false` | `false` | `false` | 不阻塞 | 推送 |
| PR 合入（有 check 报告） | `completed` | `true` | `true` | `true` | — | 写入/覆盖 `-merged.json` |
| PR 合入（无 check 报告） | — | — | — | — | — | 不写，仅告警 |

### 3.2 conda 流程的关键结局

| 结局 | 报告 | 门禁 |
|---|---|---|
| 新增条目安装成功，非 ARM 或非目标 OS | 不生成（仅 PR 评论） | 通过 |
| 目标 OS + aarch64 + 有用例，安装与用例全部通过 | 生成（`CI_passed=true`，`test_cases` 非空） | 通过 |
| 安装失败 | 生成（`CI_passed=false`，`test_cases` 为空或已有用例结果）→ 推送（若满足条件） | **阻塞** |
| 任一用例 `fail`/`error` | 生成（`CI_passed=false`） | **阻塞** |
| 用例全 `skip`/`blocked` | 生成（`CI_passed=true`） | 通过 |
| 版本目录已有 Docker 带用例报告 | 跳过推送（告警） | 不影响 |
| 未配置 token / `DRY_RUN` | 跳过推送（告警/打印） | 不影响 |

### 3.3 典型用例

| 编号 | 场景 | 主流程 | 结果 |
|---|---|---|---|
| UC-T01 | PR 自带测试脚本 | 定位 `{app}/tests/test.sh` 等 → 镜像内执行 | 报告记录用例，PR 评论/门禁按退出码 |
| UC-T02 | 无测试脚本 | 三个位置都找不到 | 跳过测试、`CI_passed=false`、不阻塞、报告仍推送 |
| UC-T03 | 测试失败 | 脚本退出码非 0 | 若无用例 fail 则最后一条标 fail；阻塞 |
| UC-T04 | 仅改 `test.sh` 的 PR | pull 官方镜像 → 执行脚本 | 生成 check 报告；合入后只更新 merged 报告 |
| UC-T05 | 只改 Dockerfile 的自动升级 PR | 本地构建 → 测试 → 报告 | 通过则门禁通过并推镜像 |
| UC-T06 | PR 合入 | `state=merged` → push | 发布镜像，按 `prid` 找 check 报告写 `-merged.json` |
| UC-T07 | 合入时找不到 check 报告 | push 查找失败 | 不写 merged，告警 |
| UC-T08 | 报告推送失败 | token/网络/冲突重试失败 | 门禁不变，仅告警 |
| UC-T09 | 新 conda 版本条目 | 差异验证 → 容器内安装 → 用例 | 通过则出报告；否则阻塞 |
| UC-T10 | Docker 与 conda 同版本 | 两流水线先后写同一版本目录 | Docker 报告存在时 conda 跳过；Docker 不碰 conda 报告 |
| UC-T11 | 多次重跑同一 PR | 多次 check | check 报告按时间戳保留至上限；merged 仍只 1 份 |
| UC-T12 | 旧 PR 重跑晚于新 PR 合入 | push 时 check 报告比现有 merged 旧 | 不覆盖 merged（水位保护） |

---

## 4. 功能需求

优先级：**P0** 必须；**P1** 应做；**P2** 后续。现状：✅ 已实现 / ◐ 部分 / ❌ 未实现。

### 4.1 Docker：触发与流水线编排

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-01 | check 入口 `build.sh` 校验 `prid/repo/scodeurl/branch`，克隆 `eulerpublisher@arm-report-index` 并执行 `update.py -op check` | P0 | ✅ | Jenkins aarch64/x86 均能触发 |
| FR-T-02 | 通过 GitCode API 取 PR 改动文件与 PR 标题；仅处理存在的 `Dockerfile` / `Distrofile` / `test.sh` | P0 | ✅ | 删除文件跳过；标题解析失败不失败 |
| FR-T-03 | aarch64 节点本地构建镜像一次（`openeulertest/<name>:<tag>-aarch64`），测试通过或无脚本时推送到 `openeulertest` 供 push 复用 | P0 | ✅ | push 阶段不重复构建 |
| FR-T-04 | x86_64 节点走旧流程：发布到 `openeulertest` 后 `container app check`，只出门禁结论、不产出报告 | P0 | ✅ | x86 无报告生成 |
| FR-T-05 | `Distrofile` 仅走发布检查（`openeulertest`），不进入本地测试与报告 | P0 | ✅ | 无 distroless 报告 |
| FR-T-06 | `meta.yml` 的 `arch` 不含 aarch64：报告 `run_status=aborted`、`upstream_supported=false`、原因写明 arch；不阻塞 | P0 | ✅ | 不构建、不测试，报告仍推送 |
| FR-T-07 | PR 发布规范检查（`check_code`）失败时评论 PR 并退出 1，不进入构建测试 | P0 | ✅ | 规范错误可见 |

### 4.2 Docker：test.sh 约定与执行

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-08 | 脚本查找顺序：`{app}/tests/test.sh` → `{app}/test.sh` → 与 Dockerfile 同目录 `test.sh`；命中即用，不做目标分支回退 | P0 | ✅ | 三个位置均能命中；均不存在则按 FR-T-12 |
| FR-T-09 | 在构建出的镜像内执行脚本：`docker run --rm --entrypoint bash -v <脚本目录>:/tmp/eptest:ro -w /tmp/eptest -e EXPECTED_VERSION -e DOCKER_NAMESPACE=openeulertest -e DOCKER_PACKAGE -e DOCKER_TAG -e DOCKER_IMAGE <image> /tmp/eptest/test.sh` | P0 | ✅ | 环境变量与挂载正确 |
| FR-T-10 | 镜像无 `bash` 时自动改用 `sh` 重试；stdout+stderr 合并管道 | P0 | ✅ | slim/distroless 镜像可执行 |
| FR-T-11 | 支持两种输出约定：① `PASS:`/`FAIL:`/`FATAL:` 行按 `test_xxx()` 定义顺序对齐（多余行 `check_N`）；② shUnit2 `testXxx` 独占行 + `ASSERT:` 判失败 | P0 | ✅ | 两类脚本均能解析出 `test_cases` |
| FR-T-12 | 找不到脚本：跳过测试，`CI_passed=false`、`run_status=completed`、原因含「功能测试未通过」、**不阻塞**；仍推送镜像并生成/推送报告 | P0 | ✅（语义待定，见 D-03） | 报告存在且 PR 不被阻塞 |
| FR-T-13 | 退出码 `0` 通过；非 `0` 失败并阻塞 CI；输出中无 `fail` 用例时把最后一条用例标为 `fail` | P0 | ✅ | 门禁与用例一致 |
| FR-T-14 | 脚本以镜像内方式运行，需自行启动服务、自行控制超时；CI 侧提供超时与资源限制作为安全基线 | P0 / P1 | ❌（设计目标未实现） | 挂死脚本不拖垮 job；容器不越权 |

### 4.3 Docker：test-only 流程

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-15 | 判定 test-only：改动文件含 `test.sh` 且不含 `Dockerfile` / `Distrofile`；仅 aarch64 执行，x86 跳过 | P0 | ✅ | x86 不重复测试 |
| FR-T-16 | 候选目标：脚本与 Dockerfile 同级时只测该镜像；在 `{app}/tests/` 或 `{app}/` 下时取该应用全部 `version/os/Dockerfile`，按语义版本与 OS 版本倒序，只保留最新版本 | P0 | ✅ | 目标选择可解释 |
| FR-T-17 | 依次 `docker pull docker.io/openeuler/<name>:<tag>` 探测官方镜像：全部 arch 排除 → `aborted` 不阻塞；全部不存在 → `run_status=missing`、原因「官方镜像不存在: …」、阻塞；存在 → 在拉取的镜像内执行脚本 | P0 | ✅ | 三种结局报告正确 |
| FR-T-18 | 无对应 Dockerfile 或 `meta.yml` 解析异常 → 生成 `run_status=error` 报告并阻塞（不静默中断整个运行） | P0 | ✅ | 畸形 PR 有报告 |
| FR-T-19 | test-only PR 合入：不发布镜像；按最新版本目标调用 `_update_report_after_merge` 生成 merged 报告（成功一次即止） | P0 | ✅ | merged 报告生成 |

### 4.4 Docker：上游支持判定

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-20 | 补丁内容分类：`hardware-port` / `arch-port` / `upstream-backport` / `runtime-config` / `test-only` / `build-fix` / `source-replace` / `source-modify` / `unknown` / `wrapper`，区分 blocking 与非 blocking | P0 | ✅ | 分类结果写入日志与报告原因 |
| FR-T-21 | 判定规则：测试失败 → `false`（原因 `["功能测试未通过"] + blocking`）；测试通过且有 blocking → `false`（blocking 原因）；测试通过且无 blocking → `true`（`unsupported_reasons` 放非 blocking 注记）；Dockerfile 不存在 → `false` | P0 | ✅ | 与代码 `_judge_upstream_support` 一致 |
| FR-T-22 | 补丁来源：heredoc 内联补丁、本地引用文件、`.patch.tar/.tgz/.tar.gz` 包内首个补丁、远程 URL；同一文件名共享内容；不可读 → `unknown`（阻塞） | P0 | ✅ | 各类来源可归因 |
| FR-T-23 | 无补丁文件的逐行识别：`git apply` / `patch` / `.patch/.diff` / `perl -i`；`COPY/ADD` 源/目标规则与脚手架例外；`sed -i` 配置类例外、构建文件仍算、续行保守算命中 | P0 | ✅ | 回归样本通过 |
| FR-T-24 | `unsupported_reasons` 为字符串数组，`true` 时可为非阻塞注记 | P0 | ✅（与 schema 冲突，D-02/D-05） | 看板能正确解析并展示注记 |
| FR-T-25 | 旧 `0.5` 报告按旧口径（未改上游源码且测试通过）解析，不重新判定历史文件 | P0 | ✅ | 历史数据可读 |

### 4.5 Docker：报告生成

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-26 | 无论通过、失败、无脚本、arch 排除、构建失败、缺失镜像，都生成并推送报告（仅报告推送自身故障例外） | P0 | ✅ | 各结局均有报告 |
| FR-T-27 | 报告顶层字段符合 schema `0.6` 语义：`schema_version`、`software`、`version`、`hardware`、`os`、`install_method`、`test_time`、`finished_at`、`run_status`、`display`、`CI_passed`、`PR_merged`、`upstream_supported`、`unsupported_reasons`、`test_cases`、`prid`，可选 `job_url` | P0 | ◐（schema 未同步实际形态，D-02/D-10/D-11） | 看板可严格解析 |
| FR-T-28 | `install_method` 从 PR 标题提取 `[kunpeng-install:source\|binary]`（忽略大小写）；缺失或非法写 `unknown` | P0 | ◐（缺失写 `""`） | 不出现空串 |
| FR-T-29 | `test_time`/`finished_at` 统一 RFC 3339 UTC；`hardware` 取 `EP_HARDWARE`（缺省不得写不在枚举内的值或 schema 同步支持） | P0 | ◐（紧凑格式；未设置为 `unknown`） | 与 schema 一致 |
| FR-T-30 | `os` 短名转换：`24.03-lts-sp4`→`oe2403sp4`，`ubuntu-26.04`→`ub2604`；已以 `oe/ub/ct/de` 开头的直接使用 | P0 | ✅ | 覆盖各 OS 目录名 |
| FR-T-31 | `prid` 字符串写入；`job_url` 取 `EP_TEST_LOG_URL`，否则 `BUILD_URL`，均为空不写字段 | P0 | ✅ | 可按 prid 关联 PR |
| FR-T-32 | 记录 `image_digest`、`test_script_source`、`test_script_sha`、`skip_reason` 等可追溯字段（可选或进 `extensions`） | P1 | ❌ | 报告可定位具体镜像与脚本 |
| FR-T-33 | 归因结果（`failure_attribution` / 置信度 / 规则 id）写入报告或 PR 评论，不改变 `CI_passed` | P1 | ❌（现行代码未实现 triage） | 归因失败写 `undetermined` |

### 4.6 Docker：报告仓库、推送与生命周期

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-34 | 目标仓库/分支/目录由 `EP_TEST_REPORT_REPO` / `EP_TEST_REPORT_BRANCH` / `EP_TEST_REPORT_DIR` 配置；**只有单分支 `KunpengTest`**；check 与 push 使用相同配置 | P0 | ✅ | 实际：`upstream-dashboard@KunpengTest` 下 `openeuler-docker-images-test/` |
| FR-T-35 | 路径 `<report_dir>/<首字母小写>/<software>/<version>/<hardware>-<os>-<test_time compact>[-merged].json`；首字母非字母归数字目录（如 `3`） | P0 | ✅（schema/示例仍写大写，D-08） | 与线上数据一致 |
| FR-T-36 | check 报告直接写入正式目录，不建索引/待定目录；`PR_merged=false`、`display=false` | P0 | ✅ | 无 `_pending`、无 `KunpengTest-pr` |
| FR-T-37 | 写入后在该版本目录裁剪：`len(entries) > 3` 时删除最旧的非 merged；merged 永不删除 | P0 | ✅（口径待统一，D-07） | 目录不会因 check 无限增长 |
| FR-T-38 | 合入报告 `-merged.json`：以该 `prid` 最新非 merged check 报告为底稿，`PR_merged=true`、`CI_passed=true`、`run_status=completed`、`display=true`，`test_time`/`finished_at` 置为合入写入时刻，`test_cases` 继承，重新判定 `upstream_supported` | P0 | ✅ | 合入报告字段正确 |
| FR-T-39 | 每版本目录只保留一份 merged：写新 merged 时删除旧 merged；仅当本次 check 报告比现有 merged 新才替换（同一 PR 重跑始终允许；check 已被裁剪时用 PR 号比较） | P0 | ✅ | 旧 PR 重跑不覆盖新 merged |
| FR-T-40 | 合入时按 `prid` 找不到 check 报告：不生成 merged，只告警；不生成其他文件 | P0 | ✅ | 符合「找不到就不写」 |
| FR-T-41 | 推送失败（clone/push）不影响门禁，仅记录告警/日志；推送被拒时 `git pull --rebase` 重试 3 次 | P0 | ✅ | 故障注入门禁不变 |
| FR-T-42 | 报告 token 通过临时 credential helper 提供，不出现在 URL、命令行参数与 `.git/config`；日志脱敏仓库 URL | P0 | ✅ | 日志与配置无 token |
| FR-T-43 | 报告仓库不手工改字段语义；仅允许清理误写数据与批量修正 `schema_version` | P0 | ✅（约定） | 运维可审计 |

### 4.7 Docker：push（合入）与门禁反馈

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-44 | `push.sh` 仅在 `state=merged` 时执行；构建失败/测试失败 → aarch64 job `FAILURE` → CI 阻塞 | P0 | ✅ | 失败 PR 不可合入 |
| FR-T-45 | 合入阶段：`Dockerfile` 发布镜像（复用 check 推送到 `openeulertest` 的 `-<arch>` 镜像）成功后更新 merged 报告；`README.md` 推送镜像 README；以上结果以 PR 评论表返回，任一失败退出 1 | P0 | ✅ | 发布与报告一致 |
| FR-T-46 | PR 评论区分构建失败 / 功能测试失败 / 无测试脚本 / 缺失镜像（评论聚合逻辑由 Jenkins comment job 承担） | P0 | ◐（依赖 Jenkins 配置，需联调确认） | 评论文案不误导 |
| FR-T-47 | 无脚本不阻塞 CI 但在报告中可区分（如 `skip_reason`）并计入覆盖率缺口 | P1 | ❌ | 可统计无脚本仓库 |
| FR-T-48 | **合入后重跑一次测试**（设计稿 v0.5 目标）或明确接受「继承 check 报告」；若保留继承则评估合入态变化风险 | P1 | ❌（现行为继承，不合入重跑） | 产品拍板 |

### 4.8 conda：触发、验证与测试

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-49 | 入口 `check.sh`：准备 python/docker，清理缓存，克隆代码仓库（`CI_CODE_REPO_SLUG`/`CI_CODE_BRANCH`，缺省 `m0_46560176/conda-ecopkgs`/`master`），执行 `update.py -pr -sr -br` 后清理 | P0 | ✅ | 可从 raw check.sh 直接运行 |
| FR-T-50 | `supported-versions.yml` 变更：与 origin 对比只验证新增的 `OS × 版本 × 架构` 条目，已支持条目不重复验证 | P0 | ✅ | 差异逻辑正确 |
| FR-T-51 | `packages/{pkg}/tests/` 变更：不看 origin，对目标 OS 上该包支持的最新版本执行「安装 + 测试」并出报告；本轮已覆盖则跳过重复 | P0 | ✅ | tests-only PR 可触发出报告 |
| FR-T-52 | 仅 `aarch64`（`TEST_ARCH`）且 OS ∈ `config/os-versions.txt` 时执行用例并产出报告；其他节点/其他 OS 仅安装验证、只评论不出报告 | P0 | ✅ | x86 与旧 OS 不产生报告 |
| FR-T-53 | 验证容器固定 `openeuler/conda:25.1.1-<os_short>`，执行 `verify.sh`：创建隔离 conda 环境、添加依赖 channel、`conda install -c <channel> <pkg>=<version>` 最多重试 3 次（间隔 5 秒） | P0 | ✅ | 安装结果可靠 |
| FR-T-54 | `verify.sh` 优先取 PR head 版本，未改则用目标分支版本 | P0 | ✅ | 脚本协议与 update.py 一致 |
| FR-T-55 | 用例声明 `packages/{pkg}/tests/cases.yml`：`name`、`description`、`category`、`cmd`、`timeout`（缺省 120s）、可选 `skip`/`blocked`；`tests/` 挂载到 `/tests`；注入 `PKG_VERSION`/`OS_VERSION`/`ARCH` | P0 | ✅ | 用例字段完整 |
| FR-T-56 | `test-runner.py` 在已激活 conda 环境中执行用例：退出码 0→`pass`，非 0→`fail`，超时/异常→`error`，`skip`→`skip`/`blocked`；写 `/results/test-results.json`；任一 `fail`/`error` 退出 1 → CI 失败（阻塞） | P0 | ✅ | 结果与门禁一致 |
| FR-T-57 | 无用例（无 `cases.yml` 或为空）退化为纯安装验证，不生成报告 | P0 | ✅ | 不产生空用例报告 |
| FR-T-58 | 验证容器挂载与权限参数可收敛（如 `--privileged`、sudo 使用范围） | P1 | ◐（现状 `--privileged` + sudo） | 安全评审通过 |

### 4.9 conda：报告、推送与保留

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-59 | 仅 `tested=true` 且 `tests` 非空的验证结果生成报告；字段：`schema_version=0.6`、`software`、`version`、`hardware`（`HARDWARE` 缺省 `kunpeng920`）、`os`、`test_time`/`finished_at`（ISO 8601 UTC）、`run_status=completed`、`display=false`、`CI_passed`、`PR_merged=false`、`upstream_supported=false`、`unsupported_reasons=[]`、`test_cases`、`install_method=conda`、可选 `prid`/`job_url` | P0 | ✅（`upstream_supported=false` 与原因空、`conda` 枚举、时间格式与 schema 冲突） | 报告可被看板消费，schema 对齐（D-02/D-10/D-11） |
| FR-T-60 | 文件名 `<hardware>-<os>-<去分隔符 test_time>.json`，路径 `openeuler-docker-images-test/<首字母小写>/<pkg>/<version>/`（与 Docker 共用目录） | P0 | ✅ | 与线上一致 |
| FR-T-61 | 推送前避让：若版本目录已存在**非 conda 且 `test_cases` 非空**的报告（Docker 测试报告），跳过该版本推送并告警，不失败；仅有 Docker 仅安装验证报告或仅 conda 旧报告时照常推送 | P0 | ✅ | 不覆盖/混入 Docker 结果 |
| FR-T-62 | 保留策略只作用于 conda 报告：每版本目录最多保留 3 份最新未合入报告（按文件名时间戳删除最旧），`PR_merged=true` 的 conda 报告永不删除；Docker 报告不统计、不触碰 | P0 | ✅ | 保留规则可验证 |
| FR-T-63 | 推送目标由 `DASHBOARD_REPO_URL`（缺省官方 upstream-dashboard）/`DASHBOARD_BRANCH`（缺省 `KunpengTest`）/`DASHBOARD_RESULTS_DIR`（缺省 `openeuler-docker-images-test`）配置；token `DASHBOARD_GIT_TOKEN` 通过临时 credential helper 注入；缺 token/`DRY_RUN` 时告警跳过不影响 CI；推送失败 rebase 重试 3 次 | P0 | ✅ | 环境变量缺省与文档一致 |
| FR-T-64 | PR 评论：通过 GitCode API 将验证结果摘要表写入 PR；`DRY_RUN` 时只打印 | P0 | ✅ | 评论含各包/版本结论 |
| FR-T-65 | 合入后由独立合入检测程序把该 PR 的 conda 报告更新为 `PR_merged=true`、`display=true`（或生成 merged 版本） | P0 | ◐（程序不在本仓库脚本内；线上已有 215 个 merged conda 报告） | 合入后报告可被判级 |
| FR-T-66 | conda 报告的 `upstream_supported` 语义明确（建议不适用或单独字段），不得以 `false` + 空原因形式出现 | P1 | ❌ | 看板不误判 |

### 4.10 契约、校验与可观测

| 编号 | 需求 | 优先级 | 现状 | 验收要点 |
|---|---|---|---|---|
| FR-T-67 | 契约 `schema/test-result.schema.json` 与 `validate_examples.py` 和现行产出保持一致（字段、枚举、时间、路径、原因类型、`conda` 等） | P0 | ❌（D-02/D-08/D-10/D-11） | 用线上样本校验通过 |
| FR-T-68 | 结果写入前做 schema 校验，不合法不落库并告警（或写结构化告警日志） | P0 | ❌ | 非法 JSON 被拒绝 |
| FR-T-69 | 运行可观测：各阶段耗时、失败原因、报告推送结果、覆盖率缺口（无脚本/无报告/缺 merged）可检索与告警 | P1 | ◐（有 job 日志与报告摘要日志） | 可按 job/PR 排查 |
| FR-T-70 | `KunpengTest` 分支 README 与仓库根 README/示例同步现行口径（`0.6`、字符串原因、小写分片、`install_method` 等） | P1 | ❌ | 文档与数据一致 |

---

## 5. 非功能需求

| 编号 | 类别 | 要求 | 现状 |
|---|---|---|---|
| NFR-T-01 | 时效 | 构建成功后立即进入测试；conda 单用例超时缺省 120s；Docker 测试脚本总超时需可控（建议默认 30 分钟） | ◐ |
| NFR-T-02 | 性能 | 报告生成与推送不显著拖慢门禁；推送 job 冲突自动 rebase 重试 | ✅ |
| NFR-T-03 | 可靠性 | 报告推送失败不影响门禁结论；构建失败/测试失败/缺失镜像明确阻塞；推送被拒重试 3 次 | ✅ |
| NFR-T-04 | 幂等性 | merged 每版本 1 份且仅由更新 check 替换（水位保护）；同 PR 重跑覆盖自身 merged | ✅ |
| NFR-T-05 | 可追溯 | 报告含 `prid`、`job_url`、`test_cases`；待补 `image_digest`、脚本来源/sha、`skip_reason` | ◐ |
| NFR-T-06 | 安全 | PR 脚本视为不可信：测试前清理凭据、独立发布 job、非特权用户、禁网、资源限制、双层超时 | ❌（现状见机制说明 §5） |
| NFR-T-07 | 隔离性 | 不可信 PR 脚本与可信发布凭据分离；报告 token 仅通过临时 credential helper 注入 | ◐ |
| NFR-T-08 | 兼容性 | 0.6 与 0.5 报告共存可读；未知字段忽略；枚举只增不改 | ◐（看板兼容，schema 未同步） |
| NFR-T-09 | 一致性 | 两条流水线共用 `openeuler-docker-images-test/` 的路径、文件名、字段规范；`install_method` 区分生产方 | ◐ |
| NFR-T-10 | 可维护性 | 流水线代码集中在 `eulerpublisher/update/container/app` 与 `conda-ecopkgs/scripts`；环境变量与缺省集中文档化 | ✅ |
| NFR-T-11 | 可观测性 | 每次运行记录报告摘要日志（`CI_passed/run_status/hardware/cases/failed/upstream_supported/blocking/report_pushed`）、阶段日志 | ✅ |
| NFR-T-12 | 可重复性 | 同一镜像/包版本 + 同一脚本 + 相同环境结论一致 | 依赖测试脚本 |

---

## 6. 数据契约（需求摘要与现状偏差）

目标字段见 [schema/test-result.schema.json](../../schema/test-result.schema.json)。**现行产出与 schema 的偏差**：

| 项 | schema / 仓库文档 | 现行产出（线上） | 处理 |
|---|---|---|---|
| `schema_version` | `0.6`（示例/校验只认 0.6） | 0.6 与 0.5 共存 | 看板兼容读取；0.5 不再新增 |
| `unsupported_reasons` | 对象数组 `{code,message,evidence?,checked_at?}`；`true` 时为空 | 字符串数组，全部为纯文本；`true` 时可为非阻塞注记（线上 12 个）；conda 恒 `[]` 且 `false` | 更新 schema 或改造写入方（D-02/D-05） |
| `install_method` | `source` / `binary` / `unknown` | `source` / `binary` / `""`（411 个）/ `conda`（489 个）；0.5 无该字段 | schema 增 `conda`；缺失写 `unknown`（D-10） |
| `run_status` | `completed` / `aborted` / `error` / `force_merged` | 另有 `missing`（2 个） | schema 增 `missing` 或统一映射（D-11） |
| `hardware` | `kunpeng920` / `kunpeng950` | 另有 `unknown`（1 个） | 上线配置 `EP_HARDWARE`；schema 兼容历史 |
| 时间 | `date-time`（RFC 3339） | Docker 紧凑 `YYYYMMDDTHHMMSSZ`；conda ISO 带冒号 | 统一格式或 schema 放宽（D-11） |
| 路径分片 | `<A-Z>` 大写在 schema 描述与校验脚本中 | 线上统一小写（`a`–`z`、`3`） | 更新 schema / 校验脚本 / 示例（D-08） |
| 交叉约束 | `display == CI_passed && PR_merged` | 主流满足；历史 129 个 `T/F/T`、51 个 `F/T/F` | 看板以 `display` 为准；清洗历史（D-06） |
| 可选字段 | schema 无 `extensions` 之外的追溯字段 | 无 `image_digest`、`test_script_*`、`skip_reason`、`failure_attribution` | 后续版本补充 |

契约外、设计稿中出现但 schema `0.6` 尚未收录的字段：`image_digest`、`image_tag`、`test_script_source`、`test_script_sha`、`skip_reason`、`pr`、`commit`、`failure_attribution`、`attribution_confidence`、`attribution_rule_id`。

---

## 7. 异常与边界

| 编号 | 场景 | 期望行为（现行） |
|---|---|---|
| T-EX-01 | 找不到 `test.sh`（三个位置都没有） | 跳过测试、`CI_passed=false`、不阻塞、仍推送报告；镜像仍推 `openeulertest` 供 push 复用 |
| T-EX-02 | 脚本退出码非 0 | 报告 `CI_passed=false`，无用例 fail 则最后一条标 fail；推送报告；job FAILURE 阻塞 |
| T-EX-03 | 镜像无 `bash` | 自动用 `sh` 重试 |
| T-EX-04 | 本地构建失败 | `run_status=error`、阻塞、推送报告 |
| T-EX-05 | `meta.yml` arch 不含 aarch64 | `run_status=aborted`、不阻塞、推送报告 |
| T-EX-06 | test-only 无官方镜像 | `run_status=missing`、阻塞、推送报告 |
| T-EX-07 | test-only 无对应 Dockerfile / `meta.yml` 解析异常 | `run_status=error`、阻塞、推送 error 报告 |
| T-EX-08 | `Distrofile` 改动 | 仅 distroless 发布检查；不产出报告 |
| T-EX-09 | 报告仓库未配置 / 无 token（Docker） | 跳过推送并告警；门禁不变 |
| T-EX-10 | 报告推送冲突 | `pull --rebase` 重试 3 次；仍失败告警，门禁不变 |
| T-EX-11 | 合入时找不到该 PR 的 check 报告 | 不写 merged，仅告警 |
| T-EX-12 | 旧 PR 合入晚于新 PR | 水位保护，不覆盖已有 merged |
| T-EX-13 | 同一 PR 重复合入 | 覆盖自身 merged（删除旧 merged 文件） |
| T-EX-14 | 报告仓库不可达（看板侧） | 保持上一轮判级结论（发现机制侧） |
| T-EX-15 | conda 改动不涉及 `supported-versions.yml` 或 `tests/` | 不验证、不出报告，更新结果为空视为成功 |
| T-EX-16 | conda 版本目录已有 Docker 带用例报告 | 跳过 conda 推送并告警，CI 结果不变 |
| T-EX-17 | conda 缺 `DASHBOARD_GIT_TOKEN` / `DRY_RUN` | 跳过推送；评论仍按 `DRY_RUN` 规则处理 |
| T-EX-18 | conda 用例超时 / 异常 | 结果 `error`，CI 阻塞 |
| T-EX-19 | conda 安装失败 | `CI_passed=false`、阻塞；有 runner 结果则保留用例明细 |
| T-EX-20 | Docker 测试脚本挂死 | 现状无 CI 超时保护，会占用 job；需脚本自控（待补流水线超时） |

---

## 8. 验收标准

| 编号 | 验收项 | 预期 |
|---|---|---|
| AC-T01 | GitCode PR 触发 check，`build.sh` 能从 AtomGit `arm-report-index` 安装并运行 | 门禁链路正常 |
| AC-T02 | aarch64 节点本地构建后查找并执行 `test.sh`（三个位置任一） | 用例解析到 `test_cases` |
| AC-T03 | 测试通过 → PR 门禁通过；失败 → 阻塞；无脚本 → 不阻塞但 `CI_passed=false` | 与 §3.1 表一致 |
| AC-T04 | 通过/失败/无脚本/构建失败/arch 排除/test-only 缺镜像 均生成报告并写入 `upstream-dashboard@KunpengTest` 的 `openeuler-docker-images-test/<lower>/<software>/<version>/` | 文件存在，字段正确 |
| AC-T05 | 合入后按 `prid` 找到 check 报告写入 `-merged.json`：`PR_merged/CI_passed/display=true`、`run_status=completed`、`test_time` 为合入时刻、`test_cases` 继承、`upstream_supported` 重判 | 文件与字段正确 |
| AC-T06 | 每版本目录只保留 1 份 merged；旧 check 不覆盖新 merged；同 PR 重跑可覆盖自身 | 水位逻辑通过 |
| AC-T07 | check 报告超过上限时删除最旧非 merged，merged 不被删除 | 保留策略通过 |
| AC-T08 | 报告仓库 token 仅通过 credential helper 注入；推送失败门禁不变 | 安全与故障注入通过 |
| AC-T09 | 补丁分类：`arch-port/build-fix/source-replace/source-modify/unknown` → `false`；`hardware-port/runtime-config/test-only/upstream-backport/wrapper` → `true` 且注记；测试失败一律 `false` | 与 3.5 节一致 |
| AC-T10 | conda：PR 修改 `supported-versions.yml` 新增条目 → 容器验证；新增 `tests/` → 最新版本安装+测试；x86/非目标 OS 不出报告 | 评论与报告正确 |
| AC-T11 | conda：任一用例 `fail`/`error` 或安装失败 → 阻塞；全 pass/skip/blocked → 通过 | 门禁一致 |
| AC-T12 | conda：版本目录已有 Docker 带用例报告时跳过推送；仅对 conda 未合入保留 3 份；merged conda 不删 | 目录内容验证 |
| AC-T13 | conda：报告 `install_method=conda`、路径在 `openeuler-docker-images-test/<lower>/...`、`display/PR_merged=false`（check 阶段） | 报告存在 |
| AC-T14 | 用线上真实形态样本运行 schema 校验（目标：更新后的 schema 与校验脚本 0 error） | 契约对齐验收 |
| AC-T15 | `examples/results` 校验脚本输出 `PASS`（本仓库既有 145 个示例） | 现有脚本不回归 |

---

## 9. 风险、假设与待确认项

| 编号 | 事项 | 影响 | 建议 |
|---|---|---|---|
| T-Q01 | aarch64 节点是否为专用鲲鹏机器、能否同时覆盖 920/950 | 安全隔离与覆盖率 | 确认节点属性与 `EP_HARDWARE` 设置；共享节点需先改造 |
| T-Q02 | 现行实现没有设计稿的凭据清理、独立发布 job、禁网、资源限制、超时 | 不可信脚本风险 | 列为首期安全整改项（优先级高于新功能） |
| T-Q03 | `upstream_supported` 新语义（补丁分类）与旧文档/schema `true→原因空` 冲突 | 看板/统计 | 与发现机制 D-Q01 一起拍板；schema 增加注记字段或放宽 |
| T-Q04 | 无 `test.sh` 不阻塞且 `CI_passed=false`，报告原因写「功能测试未通过」 | 统计与看板误判 | 加 `skip_reason` 或明确状态；统计无脚本覆盖率 |
| T-Q05 | 自动升级 B 产出的 `test.sh` 路径与 CI 查找路径（`{app}/tests/test.sh` 等）是否一致 | 新 PR 可能不被测试 | 核对 B 侧 C2 输出路径并统一 |
| T-Q06 | `install_method` 空串/`conda`、`run_status=missing`、`hardware=unknown`、时间格式、分片大小写 | schema 校验失败、看板解析 | 更新 schema 与校验脚本（D-02/D-08/D-10/D-11） |
| T-Q07 | 合入后不重跑测试（设计稿要求重跑） | 合入态变化未复测 | 产品确认：接受继承 check 报告，或实现合入重跑 |
| T-Q08 | 每版本 3 份保留与 merged 名额口径（代码 vs 分支 README） | 目录文件数超 3 | 统一口径并清理历史多 merged（D-07） |
| T-Q09 | conda `upstream_supported=false` 且原因为空 | 看板误判「上游不支持」 | 定义 conda 专属语义（不适用/不产出该字段） |
| T-Q10 | conda merged 更新依赖仓库外的「独立合入检测程序」 | 链路不完整、不可维护 | 明确程序归属、代码位置、SLA 与失败补偿 |
| T-Q11 | `Distrofile` 未接入测试报告 | 覆盖缺口 | 排期补齐或明确不在范围 |
| T-Q12 | 报告仓库 README 仍写 `0.5`、旧判定与旧字段；本仓库示例与校验脚本过时 | 读者与校验误判 | 同步更新文档/示例/校验脚本（D-01/D-12） |
| T-Q13 | `examples/results` 中 `display=true&PR_merged=false` 135 个 | 误导契约理解 | 修正示例或标注历史样本 |
| T-Q14 | conda 验证容器 `--privileged` | 安全边界 | 评估降权；至少限制挂载与网络 |

---

## 10. 里程碑建议

| 阶段 | 内容 | 产出 |
|---|---|---|
| M1 | 口径与契约对齐：更新 schema（原因字符串/conda/unknown/missing/时间/分片）、校验脚本、分支 README、旧文档 | 契约修订记录；线上样本校验通过 |
| M2 | 安全整改：测试前凭据清理、超时、资源限制、禁网、必要时的独立发布 job | 安全基线验收 |
| M3 | 语义补齐：无脚本可区分、conda `upstream_supported` 语义、conda merged 更新程序归属、`install_method` 缺省 `unknown` | 看板口径统一 |
| M4 | 可追溯与观测：脚本来源/sha、digest、覆盖率与失败指标、补跑/告警流程 | 监控看板上线 |
| M5 | 增强：合入重跑（如拍板需要）、Distroless 覆盖、`test.sh` 路径与自动升级对齐 | 验收 AC-T01～AC-T15 |

---

## 11. 需求追踪

| 需求组 | 说明 | 主要验收 |
|---|---|---|
| FR-T-01～07 | Docker 触发与编排 | AC-T01、AC-T04 |
| FR-T-08～14 | 脚本约定与执行 | AC-T02、AC-T03 |
| FR-T-15～19 | test-only | AC-T04 |
| FR-T-20～25 | 上游支持判定 | AC-T09 |
| FR-T-26～33 | 报告生成 | AC-T04、AC-T14 |
| FR-T-34～43 | 报告仓库与生命周期 | AC-T04、AC-T05、AC-T06、AC-T07、AC-T08 |
| FR-T-44～48 | push 与门禁 | AC-T03、AC-T05 |
| FR-T-49～58 | conda 触发、验证、测试 | AC-T10、AC-T11 |
| FR-T-59～66 | conda 报告与推送 | AC-T12、AC-T13 |
| FR-T-67～70 | 契约、校验与可观测 | AC-T14、AC-T15 |
| NFR-T-01～12 | 非功能 | 故障注入 / 安全评审 |
