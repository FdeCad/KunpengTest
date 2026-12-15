# 机制文档总览

> 更新：2026-12-15 · 已按当前实际 CI 与报告仓库刷新（此前版本基于设计稿，部分口径已过时）

本目录整理了「鲲鹏上游看护」的两大机制：**上游问题发现机制** 与 **软件在鲲鹏上的实测机制**。两者不是并列的两个系统，而是同一条闭环上的上下游：

```text
                 ┌──────────────────────── 上游问题发现机制 ────────────────────────┐
                 │                                                                  │
  上游软件/新版本 → 证据采集(L1-L5) → 声明支持判级 → 触发实测 → 报告摄入 → 实测判定 → 等级合成 │
                 │        │                                   ▲            │             │
                 │        │ C1 test_request.json              │ C3 报告     │ 分歧/问题    │
                 │        ▼                                   │            ▼             │
                 │   自动升级系统(B) ── C2 PR ──▶ CI 实测 ─────┘      上游问题跟踪/上游PR   │
                 └──────────────────────────────────────────────────────────────────┘
                                    ▲                         ▲
                                    └──── 软件在鲲鹏上的实测机制 ────┘
```

一句话概括：

- **上游问题发现机制**：持续回答「上游是否真的支持鲲鹏」。它巡检新版本、采集上游官方支持证据、驱动实测、合成等级，并把「声明支持但实测不通过」「依赖本地补丁」「上游缺陷」等问题识别出来，推进到通知、判定、上游 PR 和复核。
- **软件在鲲鹏上的实测机制**：持续回答「这个软件在鲲鹏上到底能不能按上游方式跑通」。它由**两条独立 CI 流水线**组成——Docker 镜像流水线与 conda 生态包流水线——在鲲鹏节点上执行安装/功能测试，用统一报告契约产出结果并写入同一个报告目录，作为 CI 门禁和看板判级的事实来源。

## 现行运行入口（实际）

| 对象 | 地址 | 说明 |
|---|---|---|
| Docker 镜像 CI 代码 | <https://atomgit.com/m0_46560176/eulerpublisher/tree/arm-report-index> | fork 的 `arm-report-index` 分支；`eulerpublisher` 上游本身是通用镜像构建/发布工具，该分支新增鲲鹏本地测试 + 报告 + 补丁分类 |
| └ check 入口 | `update/container/app/build.sh` → `update.py -op check` | 由 Jenkins aarch64/x86 job 调用 |
| └ push（合入）入口 | `update/container/app/push.sh` → `update.py -op push` | 仅在 PR 合入（`state=merged`）时执行 |
| └ 核心模块 | `update/container/app/`：`update.py`、`armflow.py`、`imageops.py`、`testrunner.py`、`testonly.py`、`source_rules.py`、`report.py`、`report_repo.py`、`format.py`、`constants.py` | 详见[实测机制说明](kunpeng-runtime-testing/README.md) |
| Conda CI 入口 | <https://raw.gitcode.com/m0_46560176/conda-ecopkgs/raw/master/scripts/check.sh> | 仓库 <https://gitcode.com/m0_46560176/conda-ecopkgs>（fork `master`）；`check.sh` 克隆 `CI_CODE_REPO_SLUG:-m0_46560176/conda-ecopkgs` 后执行 `scripts/update.py` |
| └ 核心脚本 | `scripts/update.py`、`scripts/verify.sh`、`scripts/test-runner.py`、`docs/ci-env-vars.md` | 验证容器固定为 `openeuler/conda:25.1.1-<os>` |
| 测试报告仓库 | <https://github.com/opensourceways/upstream-dashboard/tree/KunpengTest> | 分支 `KunpengTest`；CI 直接写正式目录，不再有 `KunpengTest-pr` 分支 |
| └ 报告目录（现行） | `openeuler-docker-images-test/<首字母小写>/<software>/<version>/<hardware>-<os>-<ts>[-merged].json` | Docker 镜像与 conda 包**共用**；`<首字母小写>` 如 `a`、`z`、`3` |
| └ 历史目录 | `openeuler-conda-test/` | 旧版 conda 报告目录（首字母大写、含 `extensions`，仅历史数据） |

## 文档地图

| 机制 | 文档 | 内容 |
|---|---|---|
| 总览 | 本文件 | 机制关系、运行入口、交接物、术语、口径差异清单 |
| 上游问题发现 | [README.md](upstream-issue-discovery/README.md) | 机制说明：问题定义、发现路径、证据与判级、实测状态、现行补丁分类、规则、角色、现状 |
| 上游问题发现 | [requirements.md](upstream-issue-discovery/requirements.md) | 需求分析：目标、范围、功能/非功能需求、验收标准 |
| 上游问题发现 | [architecture.md](upstream-issue-discovery/architecture.md) | 架构设计：4+1 视图、组件、契约、运行流程、演进 |
| 鲲鹏实测 | [README.md](kunpeng-runtime-testing/README.md) | 机制说明：Docker CI 与 conda CI 两条流水线、测试脚本、报告契约、报告仓库、现行判定、数据快照、已知限制 |
| 鲲鹏实测 | [requirements.md](kunpeng-runtime-testing/requirements.md) | 需求分析：目标、范围、功能/非功能需求、验收标准 |
| 鲲鹏实测 | [architecture.md](kunpeng-runtime-testing/architecture.md) | 架构设计：两条流水线组件、运行视图、部署与信任边界、数据布局、设计决策 |
| 配套 | [上游问题跟踪需求文档](../上游问题跟踪需求文档.md) | 发现的问题进入人工处理后的页面需求（triage → 上游 PR → 闭环） |
| 原始资料 | [architecture-4plus1.md](../docs/architecture-4plus1.md) | 上游实测闭环架构（v2.0）原始设计稿 |
| 原始资料 | [upstream-issue-handling.md](../docs/upstream-issue-handling.md) | 上游问题分析与处理机制（早期设计） |
| 原始资料 | [design-kunpeng-functional-test-v0.5.md](../docs/design-kunpeng-functional-test-v0.5.md) | 鲲鹏镜像功能测试设计方案（v0.5，部分未按此实现） |
| 契约 | [test-result.schema.json](../schema/test-result.schema.json) | 测试报告 JSON Schema（`0.6`，与线上数据存在差距，见 D 清单） |
| 契约 | [unsupported-rules.md](../examples/unsupported-rules.md) | 上游不支持规则码表（设计态，现行 CI 未使用） |
| 数据 | [README.md](../README.md)、[validate_examples.py](../scripts/validate_examples.py) | 结果仓库说明、示例数据（145 个）、校验脚本 |

## 跨机制的三个交接物

| 编号 | 交接物 | 方向 | 载体 | 说明 |
|---|---|---|---|---|
| `C1` | `test_request.json` | 看板 → 自动升级系统 | HTTP / 证据包 | 软件、版本、上游证据、L3 镜像证据、安装候选；`request_id` 幂等 |
| `C2` | gitcode commit / PR | 自动升级系统 → 镜像资产仓库 | GitCode PR | Dockerfile、`test.sh`、`image-info`、`meta.yml`、说明；PR 标题带 `[kunpeng-install:source\|binary]`。注意：当前测试脚本在仓库中的位置是 `{app}/tests/test.sh` 等（见实测机制），不是仓库根目录 |
| `C3` | 测试报告（schema `0.6`） | CI → 看板 | `upstream-dashboard` 仓库 `KunpengTest` 分支 `openeuler-docker-images-test/` | 一个文件 = 一次运行；check 报告直接写正式目录（`PR_merged=false, display=false`），合入后生成或更新 `-merged.json`（`PR_merged=true, display=true`） |

## 核心术语

| 术语 | 含义 |
|---|---|
| 声明支持（D） | 上游证据推出的等级集合：`L1` 上游支持、`L2`/`L3` 中游支持、`L4` 下游支持（仅人工）、`L5` 不支持（空集） |
| 鲲鹏实测（T） | 主环境（`aarch64` + `openEuler 24.03 LTS SP4` + `kunpeng920`）下的实测状态：`supported` / `not_access` / `blocked` / `not_found` / `not_applicable` |
| 当前等级（C） | `D` 与 `T` 按规则合成的最终展示等级；三者按「软件 + 版本」分开存储 |
| 主环境 | `aarch64` + `oe2403sp4` + `kunpeng920`；只有主环境报告参与实测判定，其它硬件 / OS 只展示 |
| check 报告 | PR 阶段由 CI 直接写入 `openeuler-docker-images-test/` 的报告：`PR_merged=false`、`display=false`，内容是测试结果，看板不用于判级 |
| merged 报告 | PR 合入后由 push 阶段生成或更新的报告，文件名带 `-merged` 后缀：`PR_merged=true`、`CI_passed=true`、`display=true`、`run_status=completed`，`test_cases` 继承 check 报告，`upstream_supported` 按合入的 Dockerfile 重新判定 |
| `upstream_supported` | 现行实现：**上游开箱即用、openEuler 不携带上游缺失的修复**才为 `true`。按 Dockerfile 中补丁内容分类（blocking / non-blocking），非阻塞类会作为注记保留在 `unsupported_reasons` 中；失败测试一律 `false` |
| 上游问题 | 声明支持与实测不一致、依赖阻塞类本地补丁才能运行、上游源码在 aarch64 上缺陷、或上游明确不支持等情况 |
| 分歧 | 声明 `L1` 但实测 `not_access`；声明 `L5` 但实测 `supported`；人工改判与实测相反 |

## 口径差异与待对齐清单（按实际现状刷新）

> 以下为**现行实现 / 线上数据 / 设计文档 / schema** 之间的不一致。「现行口径」以 2026-12-15 的 `arm-report-index` 代码和 `upstream-dashboard@KunpengTest` 数据为准；schema、示例和旧文档尚未同步。

| 编号 | 主题 | 现状（代码 / 数据 / 文档 / schema） | 建议 |
|---|---|---|---|
| D-01 | `schema_version` | 代码写 `0.6`；线上 3364 个 Docker 目录报告中 `0.6` 1846 个、`0.5` 1518 个；`KunpengTest` 分支 README 仍写「当前为 0.5」；`upstream-issue-handling.md` 写 0.5 | 看板与新写入统一按 `0.6` 解析，兼容读取 `0.5`；更新分支 README 与旧文档 |
| D-02 | `unsupported_reasons` 类型 | schema `0.6` 与 `validate_examples.py` 要求 `{code,message,evidence?,checked_at?}` 对象；**现行代码与线上数据全部是纯文本字符串**（938 个报告非空，均为 `str`） | 二选一：更新 schema/校验脚本接受字符串（含新分类注记），或改造 CI 输出对象 |
| D-03 | 无 `test.sh` 的语义 | 现行代码：跳过测试、`CI_passed=false`、`run_status=completed`、原因含「功能测试未通过」、**不阻塞 CI**、镜像仍推送供 push 复用；设计稿：`CI_passed=true` + `skip_reason=no_test_script`；schema 无 `skip_reason` | 明确最终语义并统一字段；同时修复「无脚本」与「测试失败」无法区分的问题 |
| D-04 | 结果分支 | 设计稿有 `KunpengTest-pr` / `KunpengTest` 双分支；**现行只有一个分支 `KunpengTest`**，check 与 push 直接写 `openeuler-docker-images-test/`，以 `PR_merged` / `display` / `-merged` 区分 | 以单分支为准；旧文档中的 `KunpengTest-pr`、`openeuler-docker-images-test-pr/` 均已失效 |
| D-05 | `upstream_supported` 语义 | 现行代码按补丁内容分类：阻塞类（`arch-port`/`build-fix`/`source-replace`/`source-modify`/`unknown`）→ `false`；非阻塞类（`hardware-port`/`runtime-config`/`test-only`/`upstream-backport`/`wrapper`）→ `true`，且**其说明仍写入 `unsupported_reasons`**（线上 12 个 `true` 报告原因为非空）；`unsupported-rules.md` 与分支 README 仍描述旧语义（「未修改上游源码且测试通过」） | 统一字段语义并同步文档；schema 中 `upstream_supported=true → unsupported_reasons=[]` 约束需与「注记」设计对齐（例如引入 `annotations` 字段） |
| D-06 | `display` 与示例数据 | 现行代码：check 报告 `display=false`，merged 报告 `display=true`；线上历史数据存在 129 个 `display=true,PR_merged=false`（0.5 legacy）与 51 个 `PR_merged=true,CI_passed=false,display=false`；本仓库 `examples/results` 145 个示例中 135 个 `display=true,PR_merged=false` 且校验脚本未检查 | 看板以 `display=true` 为准；补校验规则；修正或标注示例数据 |
| D-07 | 报告保留策略 | 现行代码 `_prune_reports`：每版本目录 `while len(entries) > 3` 删除最旧的非 merged（merged 计入 3 个名额且永不删）；`KunpengTest` 分支 README 一处说「最多 3 个文件」、FAQ 又说「只保留最近 3 个非 merged，merged 不计入」；历史数据中 337 个版本目录有多份 merged（最多 5 份）；conda 侧只对 conda 报告保留 3 份未合入、不碰 Docker 报告 | 统一名额口径（建议：非 merged 最多 3 份，merged 每版本 1 份且不计入名额）；写清历史数据清理策略 |
| D-08 | 路径与文件名 | 现行代码/数据：分片目录为**首字母小写** `<lower>`（数字如 `3`），文件 `<hardware>-<os>-<compact UTC>[-merged].json`；schema / `validate_examples.py` / 本仓库 README 与示例用大写分片 `<A-Z>`；设计稿文件名缺 `os` | 以现行线上格式为准，更新 schema 描述、校验脚本与示例 |
| D-09 | 规则码 | `examples/unsupported-rules.md` 定义了 `NO_UPSTREAM_*` 等规则码，但现行 CI 未产生任何 `code`，原因均为中文描述字符串 | 规则码作为规划；若启用，先登记 `TEST_FAILED`、`LOCAL_SOURCE_PATCH`、`ARCH_PORT_PATCH` 等 |
| D-10 | `install_method` | schema 枚举 `source/binary/unknown`；现行代码在 PR 标题缺少标记时写空字符串 `""`（线上 411 个）；conda 流水线写 `conda`（线上 489 个在 Docker 目录 + 96 个 legacy），不在枚举内 | schema 增加 `conda`，并规定缺省写 `unknown` 而非 `""` |
| D-11 | 时间格式与 `run_status`/`hardware` | Docker 报告 `test_time` 用紧凑格式 `YYYYMMDDTHHMMSSZ`（不符合 RFC 3339 `date-time`）；conda 报告用 `2026-11-25T02:42:48Z`；conda test-only 会产生 `run_status=missing`（schema 无此枚举，线上 2 个）；历史存在 `hardware=unknown`（schema 枚举仅 920/950） | 统一时间格式；schema 增加 `missing`、`unknown` 或清洗历史数据 |
| D-12 | 旧示例与校验脚本 | `examples/results` 145 个文件均为 `upstream_supported=true`、无 `install_method`、大写分片、135 个 `display=true&PR_merged=false`；`validate_examples.py` 只校验这套示例，未覆盖线上真实形态（字符串原因、空 `install_method`、conda 等） | 用线上真实形态样本替换/补充示例并扩展校验 |
| D-13 | 早期设计 vs 现行安全/发布 | 设计稿要求「测试前清理凭据、独立可信发布 job、非特权用户、禁网、资源限制、双层超时」；现行 `arm-report-index` 代码：`docker run --rm --entrypoint bash/sh` 直接执行，报告由同一 job 用 token 推送，未见禁网/资源限制/超时封装；`KunpengTest` 分支 README 也说明脚本超时不受 CI 保护 | 把安全基线作为待办落实到流水线（见实测机制需求 NFR）；文档区分「现状」与「目标」 |
