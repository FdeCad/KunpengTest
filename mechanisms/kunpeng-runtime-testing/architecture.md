# 软件在鲲鹏上的实测机制 · 架构设计

| 项目 | 内容 |
|---|---|
| 文档编号 | KP-TEST-ARCH-001 |
| 版本 | V1.1 |
| 日期 | 2026-12-15 |
| 状态 | 已按现行 CI 代码与报告仓库刷新 |
| 代码基线 | Docker：`https://atomgit.com/m0_46560176/eulerpublisher` 分支 `arm-report-index`（最新提交 `0cf2176`，2026-12-07）；Conda：`https://gitcode.com/m0_46560176/conda-ecopkgs` 分支 `master`（最新提交 `a30c993`，2026-12-01） |
| 报告基线 | `https://github.com/opensourceways/upstream-dashboard` 分支 `KunpengTest`（目录 `openeuler-docker-images-test/`、`openeuler-conda-test/`） |
| 关联 | [机制说明](README.md) · [需求分析](requirements.md) · [发现机制架构](../upstream-issue-discovery/architecture.md) · 原始设计：[design-kunpeng-functional-test-v0.5.md](../../docs/design-kunpeng-functional-test-v0.5.md) |

> 本文描述**现行落地架构**，并在第 7 节标注与早期设计稿（v0.5 / 4+1 稿 C 侧）的差异。

---

## 1. 上下文与边界

```mermaid
flowchart LR
    subgraph SRC[代码来源]
        EP[AtomGit eulerpublisher<br/>arm-report-index]
        CE[GitCode conda-ecopkgs<br/>fork master]
    end
    subgraph CI[Jenkins 多架构流水线]
        DPR[GitCode PR<br/>openeuler-docker-images] --> DJ[Docker 镜像 job<br/>aarch64 / x86]
        CPR[GitCode PR<br/>conda-ecopkgs] --> CJ[conda job<br/>aarch64 / x86]
    end
    EP --> DJ
    CE --> CJ
    DJ --> REG[(registry<br/>openeulertest / openeuler)]
    DJ --> COND[(openeuler/conda:25.1.1-oe2403sp4)]
    CJ --> COND
    DJ --> STORE[(GitHub upstream-dashboard<br/>分支 KunpengTest<br/>openeuler-docker-images-test/)]
    CJ --> STORE
    STORE --> DASH[上游看板<br/>报告摄入/判级/展示]
    DJ --> PRC[PR 评论 / 门禁状态]
    CJ --> PRC
```

| 边界内 | 边界外 |
|---|---|
| `eulerpublisher@arm-report-index` 的 `update/container/app/*`：check/push/test 流程、构建测试、报告生成、报告仓库读写；`conda-ecopkgs` 的 `scripts/*`：差异验证、安装、用例执行、报告推送；Jenkins job 编排；报告仓库分支数据 | 上游看板（消费报告并判级）、自动升级系统（产生 PR）、上游软件仓库、GitCode PR 流程 |

CI 不判断支持等级，只产出：门禁结论、报告（check / merged）、PR 评论。看板读取 `openeuler-docker-images-test/` 下 `display=true` 的 merged 报告判级。

---

## 2. 逻辑视图（组件）

### 2.1 Docker 镜像流水线（`eulerpublisher/update/container/app`）

| 文件 | 职责 | 关键点 |
|---|---|---|
| `build.sh` | check 入口 | 校验 `prid/repo/scodeurl/branch`；确保 docker；清缓存；安装 `splitter`；克隆 `arm-report-index` 并安装 `eulerpublisher`；执行 `update.py -op check` |
| `push.sh` | push（合入）入口 | `state=merged` 才执行；安装 `regctl`/`splitter`/`eulerpublisher`；执行 `update.py -op push` |
| `update.py` | 编排 | `ContainerVerification`：取 PR 改动文件与标题、clone 代码；`-op check` → `check_code` + `check_updates`；`-op push` → `publish_updates`；`-op test` → 对已有镜像执行 test-only 流程 |
| `constants.py` | 常量 | 报告环境变量名、默认目录/分支、schema `0.6`、报告保留上限 3、`missing` 状态、`install_method` 正则、补丁分类常量（blocking/non-blocking 类别、标记、文件桶、阈值 300 行） |
| `format.py` | 仓库格式解析 | `parse_meta_yml`（name/tag/arch/latest）、`parse_image_prefix`、`check_report` 发布规范检查 |
| `imageops.py` | 镜像操作 | `_check_app_image`：aarch64 → `_check_app_image_local`，其余 → 旧流程 publish 到 `openeulertest` + `container app check`；`_check_distroless_image`；`_publish_app_image`（带 `-m`、`-s` 验证镜像复用）；`_publish_distroless_image`；`_push_readme` |
| `armflow.py` | aarch64 本地测试流程 | `_check_app_image_local`：meta.yml arch 检查 → 本地 `container app build` → 找脚本 → 镜像内测试 → 推送测试镜像 → 判定并推报告；`_finish_local_test`：收尾、`display=CI_passed&&PR_merged`、推送、按 `blocking` 返回退出码 |
| `testrunner.py` | 脚本定位与执行 | `_find_test_script`（三处候选）；`_run_test_in_image`（`docker run --rm --entrypoint bash`，缺 bash 回退 `sh`）；`_parse_test_cases`（shUnit2 优先，其次 PASS/FAIL/FATAL 行按函数定义顺序） |
| `testonly.py` | 仅测试脚本 PR 流程 | `_is_test_only`；`_candidate_targets` / `_latest_version_targets`（最新版本 + OS 倒序）；`_select_image`（pull 官方镜像探测、arch 排除、`missing`）；`_test_script`；`_test_existing_images`（对每个脚本产一份报告，任一失败即失败） |
| `source_rules.py` | 上游源码修改识别与补丁分类 | 行级正则、`COPY/ADD` 与 `sed -i` 解析、补丁内容提取（heredoc/本地/tar/URL）、`classify_patch`、`classify_dockerfile`（返回 classes / blocking_reasons / annotation_reasons / evidence） |
| `report.py` | 报告模型 | `_new_test_report`（默认字段）、`_parse_install_method`、`_judge_upstream_support` / `_apply_upstream_support`、`_report_relpath`（小写首字母）、`_os_short_name`、`_ci_log_url` |
| `report_repo.py` | 报告仓库读写 | `_clone_report_repo`（环境变量配置，临时目录）、`_git_auth_args`（临时 credential helper）、`_listed_reports`、`_prune_reports`、`_push_test_report`（写 check 报告 + 裁剪 + 重试推送）、`_update_report_after_merge`（找最新 check、水位保护、写 `-merged`、删旧 merged、重试推送） |

**逻辑分层：** `update.py`（编排）→ `imageops/armflow/testonly`（流程）→ `testrunner/source_rules/report`（能力）→ `report_repo`（持久化）。`build.sh` / `push.sh` 是 Jenkins 与 Python 之间的薄封装。

### 2.2 conda 生态包流水线（`conda-ecopkgs/scripts`）

| 文件 | 职责 | 关键点 |
|---|---|---|
| `check.sh` | CI 入口 | `yum install python3 python3-pip wget`；安装/重启 docker；清理 docker 资源；按 `CI_CODE_REPO_SLUG` / `CI_CODE_BRANCH` clone 代码到 `conda-ecopkgs/`；`pip3 install click requests pyyaml`；`sudo -E python3 scripts/update.py -pr ${prid} -sr ${repo} -br ${branch}`；清理 |
| `update.py` | 主流程 | 常量（`DEFAULT_WORKDIR=/tmp/ecopkgs/verify/`、`openeuler/conda:25.1.1-<os>`、目标 OS 文件、报告仓库缺省值）；GitCode PR API；clone 更新分支与 origin；`verify_updates`（两类触发）；`verify_package`；`build_report`/`make_report_file`；`comment_results`；`push_dashboard`（避让 + 裁剪 + rebase 重试） |
| `verify.sh` | 验证容器内安装脚本 | 参数 `-p <pkg> -c <channel> -v <version> [-d <依赖channel>...] [-t spec.json] [-r results]`；`conda create -n <pkg>`、`conda activate`、添加依赖 channel、`conda install -y --quiet -c <channel> <pkg>=<version>` 重试 3 次；有测试时调用 `/tmp/test-runner.py` |
| `test-runner.py` | 容器内用例执行器 | 读 `test-spec.json`；设置 `PKG_VERSION/OS_VERSION/ARCH` 环境变量；逐条 `subprocess.run(cmd, shell=True, timeout=…)`；写 `test-results.json`；`fail`/`error` → 退出 1 |
| `docs/ci-env-vars.md` | 环境变量与 Jenkins 配置说明 | PR 变量、测试期变量、报告变量、凭证、Jenkins 参考配置 |
| `packages/<pkg>/` | 包数据 | `package.yml`（基本信息）、`supported-versions.yml`（OS × 版本 × 架构）、`tests/cases.yml`（用例） |
| `config/os-versions.txt` | 目标 OS | 当前仅 `openEuler-24.03-LTS-SP4` |

### 2.3 报告仓库与看板消费

| 组件 | 职责 |
|---|---|
| `upstream-dashboard@KunpengTest` 分支 | 只存数据；`openeuler-docker-images-test/`（现行 Docker + conda 报告，看板读取）；`openeuler-conda-test/`（旧版 conda 数据）；`README.md`（报告仓库约定，部分字段描述滞后） |
| 看板报告摄入器 | 拉取分支、校验/解析、按 `prid` 对齐、区分 check / merged、按主环境与硬件/OS 选报告、合成实测结论与当前等级（见发现机制架构） |

---

## 3. 运行视图

### 3.1 Docker check（aarch64 路径）

```mermaid
sequenceDiagram
    autonumber
    participant GH as Jenkins aarch64 job
    participant BS as build.sh
    participant UP as update.py
    participant SA as armflow/imageops
    participant TR as testrunner
    participant RP as report.py/source_rules.py
    participant RR as report_repo.py
    participant REG as registry
    participant DASH as upstream-dashboard@KunpengTest

    GH->>BS: prid/repo/scodeurl/branch
    BS->>BS: 安装 eulerpublisher@arm-report-index
    BS->>UP: update.py -op check
    UP->>UP: GitCode API 取改动文件 + PR 标题；clone PR 代码
    UP->>UP: check_code（发布规范；失败评论并退出 1）
    UP->>SA: _check_app_image(Dockerfile)
    SA->>SA: 解析 meta.yml；arch 不含 aarch64 → 报告 aborted，结束
    SA->>SA: eulerpublisher container app build（本地，一次）
    alt 构建失败
        SA->>RP: run_status=error, CI_passed=false
        SA->>RR: 推送报告（blocking=true → 退出 1）
    else 构建成功
        SA->>TR: _find_test_script（{app}/tests → {app}/ → Dockerfile 同级）
        alt 无脚本
            SA->>REG: 推送测试镜像（供 push 复用）
            SA->>RP: CI_passed=false, run_status=completed, 原因「功能测试未通过」
            SA->>RR: 推送报告（不阻塞）
        else 有脚本
            SA->>TR: docker run --rm --entrypoint bash|sh -v 脚本目录:/tmp/eptest:ro … 镜像 /tmp/eptest/test.sh
            TR-->>SA: 退出码 + 合并输出
            SA->>RP: 解析用例；CI_passed=退出码==0；非 0 且无 fail 用例→最后一条标 fail
            SA->>RP: _apply_upstream_support(Dockerfile, CI_passed)
            SA->>SA: 若通过：推送测试镜像到 openeulertest
            SA->>RR: _push_test_report（写文件、裁剪、commit、rebase 重试 3 次）
            RR->>DASH: openeuler-docker-images-test/<lower>/<software>/<version>/<hardware>-<os>-<ts>.json
            SA-->>GH: 失败 → 退出 1（阻塞）；通过/无脚本 → 退出 0
        end
    end
```

**x86_64 路径**：`imageops._check_app_image` 非 aarch64 分支：`container app publish` 到 `openeulertest/<name>:<tag>-<arch>` → `container app check -h openeulertest -n <name> -t <tag>-<arch>`；只返回退出码，不生成报告。test-only PR 在 x86 直接返回 0。

### 3.2 Docker test-only 与合入（push）

```mermaid
sequenceDiagram
    autonumber
    participant PR as GitCode PR
    participant CK as check（aarch64）
    participant REG as docker.io/openeuler
    participant MG as 合入 push job
    participant RR as report_repo.py
    participant DASH as upstream-dashboard@KunpengTest

    PR->>CK: 仅改动 test.sh（无 Dockerfile/Distrofile）
    CK->>CK: 候选 Dockerfile（最新版本 + OS 倒序）
    CK->>REG: docker pull openeuler/<name>:<tag>
    alt 全部 arch 排除
        CK->>RR: 报告 aborted（不阻塞）
    else 全部不存在
        CK->>RR: 报告 run_status=missing（阻塞）
    else 存在
        CK->>CK: 在拉取的镜像内执行脚本；解析用例；判定 upstream_supported
        CK->>RR: 推送 check 报告（display=false）
    end
    PR->>MG: 合入（state=merged）→ push.sh → update.py -op push
    MG->>MG: Dockerfile → 发布镜像（复用验证镜像）并更新报告；test.sh → 仅更新报告；README → push README
    MG->>RR: _update_report_after_merge(file, prid)
    RR->>DASH: 找同 prid 最新 check 报告 → 水位检查 → 写 -merged.json（合并时刻 test_time）→ 删旧 merged → 推送
```

### 3.3 conda CI 流程

```mermaid
sequenceDiagram
    autonumber
    participant J as Jenkins job（x86 + aarch64）
    participant CK as check.sh
    participant UP as update.py
    participant G as GitCode API / origin
    participant D as docker（openeuler/conda:25.1.1-oe2403sp4）
    participant V as verify.sh / test-runner.py
    participant DASH as upstream-dashboard@KunpengTest

    J->>CK: curl raw check.sh 并执行（prid/repo/branch）
    CK->>CK: 安装依赖、清理 docker、clone 代码（CI_CODE_REPO_SLUG/BRANCH）
    CK->>UP: scripts/update.py -pr -sr -br
    UP->>G: 取 PR 改动文件；clone PR 分支到 update/，clone 目标分支到 origin/
    UP->>UP: 解析 supported-versions.yml 差异（新增 OS×版本×架构）与 tests/ 变更包
    loop 每个需要验证的条目
        UP->>D: sudo docker run --rm --privileged -v verify.sh … openeuler/conda:25.1.1-oe2403sp4 bash -x verify.sh -p <pkg> -c <channel> -v <ver> [-t spec -r /results]
        D->>V: conda create/activate/install（重试 3 次）；有 tests 且本节点 aarch64+目标 OS → test-runner 执行 cases
        V-->>UP: 退出码 + /results/test-results.json
        UP->>UP: entry{install, tests, tested, status}
    end
    UP->>G: comment_results（GitCode PR 评论；DRY_RUN 跳过）
    UP->>UP: 仅取 tested 且 tests 非空 → build_report（install_method=conda）
    UP->>DASH: push_dashboard（版本目录已有非 conda 带用例报告则跳过；裁剪 conda 旧报告；rebase 重试 3 次）
    UP-->>J: 全部 status=passed → 0，否则 1
```

### 3.4 上游支持判定流程（`_judge_upstream_support`）

```mermaid
flowchart TD
    A[_apply_upstream_support report, dockerfile] --> B{dockerfile 存在?}
    B -- 否 --> B1[false + dockerfile not found]
    B -- 是 --> C[classify_dockerfile]
    C --> D[提取 heredoc 补丁 / 引用补丁 / tar / URL 内容]
    D --> E[classify_patch 逐补丁归因]
    E --> F[无补丁命中的行：_line_modifies_source → sed/COPY/正则归因]
    F --> G{CI_passed?}
    G -- 否 --> G1[false + 功能测试未通过 + blocking_reasons]
    G -- 是 --> H{blocking_reasons 非空?}
    H -- 是 --> H1[false + blocking_reasons]
    H -- 否 --> I[true + annotation_reasons]
```

**状态机（单元测试状态）：**

```mermaid
stateDiagram-v2
    [*] --> built: 本地构建成功
    [*] --> aborted: meta.yml arch 不含 aarch64
    [*] --> build_error: 构建失败（error，阻塞）
    built --> no_script: 三处均无 test.sh（completed, CI_passed=false, 不阻塞）
    built --> passed: 退出码 0（completed, CI_passed=true）
    built --> failed: 退出码非 0（completed, CI_passed=false, 阻塞）
    [*] --> missing: test-only 无官方镜像（阻塞）
    passed --> check_pushed: display=false, PR_merged=false
    failed --> check_pushed
    no_script --> check_pushed
    aborted --> check_pushed
    build_error --> check_pushed
    missing --> check_pushed
    check_pushed --> merged: 合入 push 按 prid 找到（display=true, PR_merged=true, CI_passed=true）
```

---

## 4. 部署视图与信任边界

```mermaid
flowchart LR
    subgraph Jenkins[Jenkins]
        J1[x86 job<br/>openeuler-docker-images]
        J2[aarch64 job<br/>openeuler-docker-images]
        J3[x86 job<br/>conda-ecopkgs]
        J4[aarch64 job<br/>conda-ecopkgs]
    end
    subgraph Hosts[执行节点]
        H1[x86 节点]
        H2[aarch64 节点<br/>docker + 构建/测试]
    end
    subgraph Ext[外部]
        A[AtomGit eulerpublisher@arm-report-index]
        G[GitCode conda-ecopkgs]
        R[(registry)]
        D[(GitHub upstream-dashboard@KunpengTest)]
    end
    J1-->H1
    J2-->H2
    J3-->H1
    J4-->H2
    A-->J2
    G-->J4
    H2-->R
    H2-->D
```

| 节点 / 组件 | 执行内容 | 凭据 | 说明 |
|---|---|---|---|
| Jenkins 控制节点 | 拉取 `check.sh`、分发 job、注入环境变量 | Jenkins credentials | 报告 token（`EP_TEST_REPORT_TOKEN` / `DASHBOARD_GIT_TOKEN`）、`GITCODE_API_TOKEN`、registry 登录信息以环境变量注入 |
| x86 节点 | Docker 旧流程门禁；conda 仅安装验证 | 同上（按 job 配置） | 不产出报告 |
| aarch64 节点 | Docker 本地构建 + 镜像内测试 + 报告推送；conda 安装 + 用例 + 报告推送 | `EP_TEST_REPORT_TOKEN` / `DASHBOARD_GIT_TOKEN` 可用于推送报告 | PR 提供的 `test.sh` / `verify.sh` / `cases.yml` 在此执行 |
| 代码来源 | `build.sh`/`push.sh` 克隆 `atomgit.com/m0_46560176/eulerpublisher` 分支 `arm-report-index`；conda `check.sh` 克隆 `gitcode.com/${CI_CODE_REPO_SLUG}` | 公开仓库 | 每次任务都安装最新分支代码 |
| 报告仓库 | GitHub `opensourceways/upstream-dashboard` 分支 `KunpengTest` | PAT（GitHub 写权限） | 通过临时 credential helper 注入；不落 URL/命令行/`.git/config` |

**信任边界现状（与设计稿差异）：**

1. **没有「Cleanup Credentials」stage**，也**没有独立可信发布 job**：aarch64 节点既执行不可信 PR 脚本，也持有并使用报告仓库推送 token；
2. Docker 测试以 `--entrypoint bash|sh` 在镜像内运行脚本，镜像本身可能具有 root 权限；conda 验证容器使用 `--privileged` + `sudo docker run`；
3. 未见默认禁网、内存/CPU/pid 限制、`no-new-privileges`、Jenkins/容器超时封装（分支 README 明示脚本超时不受保护）；conda 用例有单用例超时；
4. 凭据保护已落地：报告 token 仅存于环境变量，通过 `-c credential.helper=...` 临时 helper 传给 git；日志对仓库 URL 脱敏；
5. 设计稿的安全基线（凭据清理、专用无凭据节点、禁网、资源限制、双层超时）**仍是待办**，见 [需求分析](requirements.md) NFR-T-06/T-07 与 T-Q02。

---

## 5. 数据架构

### 5.1 报告仓库

```text
upstream-dashboard（分支 KunpengTest）
├── README.md
├── openeuler-docker-images-test/                 # 现行，看板读取；Docker + conda 共用
│   └── <首字母小写>/<software>/<version>/
│         <hardware>-<os>-<YYYYMMDDTHHMMSSZ>.json           # check 或 conda check
│         <hardware>-<os>-<YYYYMMDDTHHMMSSZ>-merged.json    # Docker merged
└── openeuler-conda-test/                         # 旧版 conda 数据（首字母大写、extensions）
    └── <A-Z>/<pkg>/<version>/<hardware>-<os>-<ts>.json
```

| 规则 | Docker 流水线 | conda 流水线 |
|---|---|---|
| 写入时机 | check 每次运行写一份；push 合入写/更新 merged | check 仅对 `tested && tests 非空` 写一份；合入后由独立合入检测程序更新 |
| 文件名 | 紧凑 UTC `YYYYMMDDTHHMMSSZ` | 报告字段为 ISO UTC（带 `-`/`:`），文件名去掉分隔符 |
| `PR_merged` / `display` | check：`false/false`；merged：`true/true` | check：`false/false`；合入更新后 `true/true` |
| 去重 | merged 每版本 1 份，仅由更新的 check 替换；同 PR 重跑覆盖自身；check 以时间戳命名 | 同 PR 以时间戳命名；保留按文件名时间戳 |
| 保留 | 版本目录 `len(entries) > 3` 时删最旧非 merged；merged 永不删（计入总数） | 只对 `install_method=conda` 的报告：保留最新 3 份未合入，`PR_merged=true` 不删；Docker 报告不参与、不触碰 |
| 目录冲突 | 不感知 conda | 版本目录已有非 conda 且 `test_cases` 非空的报告 → 跳过该版本推送 |
| 并发 | push 被拒 rebase 重试 3 次 | 同 |
| 失败处理 | 仅告警，门禁不变 | 仅告警，CI 不变 |

### 5.2 报告模型（schema `0.6` 与实际值）

```text
TestResult
├── schema_version: "0.6"（历史 0.5 共存）
├── software, version, hardware, os
├── install_method: "source" | "binary" | ""（缺失）| "conda"
├── test_time, finished_at
├── run_status: "completed" | "error" | "aborted" | "missing" | "force_merged"(历史)
├── display, CI_passed, PR_merged, prid?, job_url?
├── upstream_supported, unsupported_reasons[]  ← 实际为字符串数组（可含非阻塞注记）
└── test_cases[] {name, description, category:"functional", result:"pass"|"fail", test_time}
```

- 现行 `test_cases` 仅产生 `pass` / `fail`（conda runner 另有 `skip`/`blocked`/`error`，但仅用例 runner 内部；写入报告后同名字段）；
- 线上**没有** `failure_attribution` / `test_script_source` / `image_digest` / `skip_reason` 字段；
- schema 文件与仓库示例代表「目标契约」，与线上形态的偏差见总览 D 清单与 [需求分析 §6](requirements.md)。

### 5.3 数据快照（2026-12-15）

| 目录 | 文件数 | 主要特征 |
|---|---|---|
| `openeuler-docker-images-test/` | 3364 | `0.6` 1846 / `0.5` 1518；`install_method`：`source` 788 / `conda` 489 / `binary` 158 / `""` 411 / 缺失 1518；`run_status`：`completed` 3084 / `error` 274 / `aborted` 3 / `missing` 2 / `force_merged` 1；硬件 `kunpeng920` 3259 / `kunpeng950` 104 / `unknown` 1；`display/PR_merged` 组合以 `T/T`（1496）与 `T/F`、`F/F` 为主，另有 129 个 `T/F`→`display=true`（0.5 历史）与 51 个 `F/T/F`；337 个版本目录有多份 merged（历史，最多 5 份） |
| `openeuler-conda-test/` | 96 | 全部 `0.6`、`install_method=conda`、大写分片、含 `extensions.{arch,install_verified}`、90 个空用例；现行代码不再写入 |

### 5.4 看板消费方式

| 报告 | 消费方式 |
|---|---|
| Docker check 报告（`display=false, PR_merged=false`） | 仅记录「已测、未合入」；用于排查与统计；不参与等级合成 |
| Docker merged 报告（`-merged.json, display=true, PR_merged=true`） | 主环境（`aarch64 + oe2403sp4 + kunpeng920`）筛选 → 合成 `kp.rt.runtime_verified` → 等级引擎 |
| conda 报告（`install_method=conda`） | 与 Docker 报告同目录；看板按 `install_method` 区分；有 merged 标记的可参与同版本展示（注意 `upstream_supported=false` 的语义问题，T-Q09） |
| 其它硬件 / OS | 只展示，不参与主环境判定 |
| PR 映射 | 报告内 `prid` 与 PR 编号关联；看板按 `prid` / 时间对齐 check 与 merged |

---

## 6. 失败处理与降级

| 故障 | 传播范围 | 现行处理 |
|---|---|---|
| Docker 构建失败 | aarch64 job 失败；门禁阻塞 | 报告 `run_status=error`、推送、退出 1 |
| Docker 测试失败 | 门禁阻塞 | 报告 `CI_passed=false`、推送、退出 1 |
| Docker 无测试脚本 | 不阻塞 | 报告 `CI_passed=false`、原因「功能测试未通过」、镜像仍推送 |
| Docker 测试脚本挂死 | 占用 job | 无 CI 侧超时；依赖脚本自控（待补） |
| test-only 无官方镜像 | 门禁阻塞 | 报告 `run_status=missing`、退出 1 |
| 报告仓库未配置 / 克隆失败 / 推送失败 | 门禁不变 | 日志告警，`report_pushed=false`；不重试推送本身（rebase 仅针对 non-fast-forward） |
| 合入找不到 check 报告 | 无 merged 报告 | 告警，不写文件 |
| 旧 check 合入晚于新 PR | — | 水位保护，跳过写 merged |
| conda 安装失败 | conda job 失败 | 记录 `install=fail`，评论；尽量读取已有用例结果；有报告则推送 |
| conda 用例 fail/error | conda job 失败 | runner 退出 1 → 报告 `CI_passed=false` |
| conda 与 Docker 同版本冲突 | — | conda 跳过推送并告警 |
| conda 推送失败 / 缺 token | CI 不变 | 告警；不生成报告时正常结束 |
| 看板侧报告仓库不可达 | 判级暂停 | 保持上一轮结论（见发现机制） |

---

## 7. 设计决策与与早期设计的差异

| 编号 | 决策（现行） | 理由 | 与设计稿 v0.5 / 4+1 稿的差异 |
|---|---|---|---|
| TD-01 | 测试内嵌在 aarch64 job，不建独立测试 job | 不引入新事件接收端与调度组件，测试随 PR 走 | 一致 |
| TD-02 | 测试脚本由仓库提供，位置 `{app}/tests/test.sh`（推荐）/ `{app}/test.sh` / Dockerfile 同级；不设目标分支回退 | 复用 docker-images 仓库既有约定（约 45 个应用已使用） | 设计稿：仓库根目录 `test.sh` + 目标分支回退；**未落地** |
| TD-03 | 镜像内执行：`docker run --rm --entrypoint bash`（回退 `sh`），只读挂载脚本目录，环境变量 `EXPECTED_VERSION` / `DOCKER_*` | 与仓库既有 `test.sh` 兼容；不依赖镜像内 bash | 设计稿：`IMAGE` / `DIGEST` / `APP` / `VERSION` / `OS` / `ARCH` / `HARDWARE` / `WORKDIR` 注入 + 可选 `test-report.json`；**未落地** |
| TD-04 | 单分支 `KunpengTest` + `openeuler-docker-images-test/`；check 直接写正式目录（`display=false`），合入写 `-merged`（`display=true`） | 去掉索引/待定目录，简化看板拉取 | 设计稿：`KunpengTest-pr` / `KunpengTest` 双分支 + `-pr/` 根目录；**未落地** |
| TD-05 | 合入阶段不重跑测试：复用该 PR 最新 check 报告生成 merged（更新 `test_time`、重判 `upstream_supported`） | 节省测试资源；check 与 push 复用 digest | 设计稿：合入后重跑一次；**未落地** |
| TD-06 | 每版本只保留 1 份 merged，只有更新的 check 才能替换（同 PR 重跑始终允许）；check 报告目录上限 3 | 看板只认最新 merged，避免旧结果覆盖新结果 | 设计稿：去重键 `digest+hardware+script_sha+PR_merged`、合入重跑覆盖自身；**实现为水位保护** |
| TD-07 | 上游支持按补丁内容分类：阻塞类（arch-port / build-fix / source-replace / source-modify / unknown）→ `false`；非阻塞类（hardware-port / runtime-config / test-only / upstream-backport / wrapper）→ `true` 且说明写入原因 | 区分「上游缺陷」「环境适配」与「部署/测试适配」，减少无谓判不支持 | 原 `_judge_upstream_support` 矩阵（修改源码即 false）与 `unsupported-rules.md` 均未包含该分类；**新增** |
| TD-08 | 无测试脚本不阻塞，但 `CI_passed=false`，原因写「功能测试未通过」 | 避免无脚本仓库全部卡死 | 设计稿：`CI_passed=true` + `skip_reason=no_test_script`；**未落地** |
| TD-09 | test-only PR 独立流程（拉官方镜像、最新版本、`missing` 阻塞） | 允许只改测试脚本的 PR 不改镜像也能验证并补报告 | 设计稿未覆盖；**新增** |
| TD-10 | 报告推送用同 job + 临时 credential helper，失败不阻塞门禁 | 实现简单，token 不落盘 | 设计稿：独立可信发布 job、测试前清理凭据、非特权用户/禁网/资源限制/双层超时；**未落地** |
| TD-11 | conda 流水线独立实现（Python + Docker 验证容器），报告共用 `openeuler-docker-images-test/`，通过 `install_method=conda` 与避让规则隔离 | 复用看板报告目录，不另建消费端 | 4+1 稿未包含 conda 流水线；**新增** |
| TD-12 | `install_method` 由 PR 标题 `[kunpeng-install:source\|binary]` 解析；缺失写 `""` | 与自动升级 PR 约定对齐 | 设计稿要求缺省写 `unknown`；**偏差**（D-10） |

---

## 8. 现状差距与演进方向

| 方向 | 说明 | 优先级 |
|---|---|---|
| 安全基线落地 | 测试前清理凭据、独立发布 job、禁网、资源限制、容器超时、非 root；评估 conda `--privileged` | P0 |
| 契约对齐 | schema/校验脚本/分支 README/本仓库示例与线上形态一致（原因字符串、conda、`missing`、`unknown`、空 `install_method`、小写分片、时间格式） | P0 |
| 语义补齐 | 无脚本可区分（`skip_reason`）、conda `upstream_supported` 语义、`install_method` 缺省 `unknown` | P0 |
| 路径对齐 | 自动升级 B 产出的 `test.sh` 位置与 CI 查找顺序对齐（`{app}/tests/test.sh`） | P1 |
| 可追溯 | 报告记录 `image_digest`、`test_script_source`/`sha`、`skip_reason`；补 triage 归因 | P1 |
| 合入复测 | 按产品决定实现合入重跑，或明确接受继承 check 报告 | P1 |
| 历史数据治理 | 清理/归档 0.5 报告、多份 merged、`display` 不一致样本；统一 conda 旧目录 | P1 |
| 覆盖补齐 | `Distrofile` 接入测试与报告；conda 合入检测程序归属明确化 | P2 |
| 可观测 | 阶段耗时、失败分布、无脚本/无报告覆盖率、推送失败告警 | P1 |

> 原始设计见 [design-kunpeng-functional-test-v0.5.md](../../docs/design-kunpeng-functional-test-v0.5.md)；现行代码见 [eulerpublisher@arm-report-index](https://atomgit.com/m0_46560176/eulerpublisher/tree/arm-report-index)、[conda-ecopkgs check.sh](https://raw.gitcode.com/m0_46560176/conda-ecopkgs/raw/master/scripts/check.sh)。
