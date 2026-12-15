# 机制文档总览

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
- **软件在鲲鹏上的实测机制**：持续回答「这个镜像在鲲鹏上到底能不能按上游方式跑通」。它在 PR 与合入流水线内构建并测试 aarch64 镜像，用统一契约产出测试报告，作为 CI 门禁和看板判级的唯一事实来源。

## 文档地图

| 机制 | 文档 | 内容 |
|---|---|---|
| 总览 | 本文件 | 机制关系、闭环交接物、术语、口径差异 |
| 上游问题发现 | [README.md](upstream-issue-discovery/README.md) | 机制说明：问题定义、发现路径、判定规则、角色、现状 |
| 上游问题发现 | [requirements.md](upstream-issue-discovery/requirements.md) | 需求分析：目标、范围、功能/非功能需求、验收标准 |
| 上游问题发现 | [architecture.md](upstream-issue-discovery/architecture.md) | 架构设计：4+1 视图、组件、契约、运行流程、演进 |
| 鲲鹏实测 | [README.md](kunpeng-runtime-testing/README.md) | 机制说明：流水线、脚本契约、报告契约、门禁、安全边界、已知限制 |
| 鲲鹏实测 | [requirements.md](kunpeng-runtime-testing/requirements.md) | 需求分析：目标、范围、功能/非功能需求、验收标准 |
| 鲲鹏实测 | [architecture.md](kunpeng-runtime-testing/architecture.md) | 架构设计：CI 组件、分支与数据、运行视图、部署与信任边界 |
| 配套 | [上游问题跟踪需求文档](../上游问题跟踪需求文档.md) | 发现的问题进入人工处理后的页面需求（triage → 上游 PR → 闭环） |
| 原始资料 | [architecture-4plus1.md](architecture-4plus1.md) | 上游实测闭环架构（v2.0）原始设计稿 |
| 原始资料 | [upstream-issue-handling.md](upstream-issue-handling.md) | 上游问题分析与处理机制（分类、判定、证据、分级） |
| 原始资料 | [design-kunpeng-functional-test-v0.5.md](design-kunpeng-functional-test-v0.5.md) | 鲲鹏镜像功能测试设计方案（v0.5） |
| 契约 | [test-result.schema.json](../schema/test-result.schema.json) | 测试报告数据契约（`0.6`） |
| 契约 | [unsupported-rules.md](../examples/unsupported-rules.md) | 上游不支持规则码表（示例） |
| 数据 | [README.md](../README.md)、[validate_examples.py](../scripts/validate_examples.py) | 结果仓库布局、示例数据、校验脚本 |

## 跨机制的三个交接物

| 编号 | 交接物 | 方向 | 载体 | 说明 |
|---|---|---|---|---|
| `C1` | `test_request.json` | 看板 → 自动升级系统 | HTTP / 证据包 | 软件、版本、上游证据、L3 镜像证据、安装候选；`request_id` 幂等 |
| `C2` | gitcode commit / PR | 自动升级系统 → 镜像资产仓库 | GitCode PR | Dockerfile、`test.sh`、`image-info`、`meta.yml`、说明；PR 标题带 `[kunpeng-install:source\|binary]` |
| `C3` | 测试报告（schema `0.6`） | CI → 看板 | `KunpengTest-pr`（PR 阶段）/ `KunpengTest`（合入）分支 | 设计稿中称 `result.json`，架构稿中称 `test_report.json`，同一契约；一个文件 = 一次运行 |

## 核心术语

| 术语 | 含义 |
|---|---|
| 声明支持（D） | 上游证据推出的等级集合：`L1` 上游支持、`L2`/`L3` 中游支持、`L4` 下游支持（仅人工）、`L5` 不支持（空集） |
| 鲲鹏实测（T） | 主环境（`aarch64` + `openEuler 24.03 LTS SP4` + `kunpeng920`）下的实测状态：`supported` / `not_access` / `blocked` / `not_found` / `not_applicable` |
| 当前等级（C） | `D` 与 `T` 按规则合成的最终展示等级；三者按「软件 + 版本」分开存储 |
| 主环境 | `aarch64` + `oe2403sp4` + `kunpeng920`；只有主环境报告参与实测判定，其它硬件 / OS 只展示 |
| check 报告 | PR 阶段产出的报告，写入 `KunpengTest-pr`，记录「已测、未合入」 |
| merged 报告 | PR 合入后重跑产出的报告，写入 `KunpengTest`，文件名带 `-merged` 后缀，是判级依据 |
| `upstream_supported` | 测试报告中「上游是否原生支持 aarch64」的判定，与软件列表的长期支持等级不是同一概念 |
| 上游问题 | 声明支持与实测不一致、依赖本地补丁才能运行、上游源码在 aarch64 上缺陷、或上游明确不支持等情况 |
| 分歧 | 声明 `L1` 但实测 `not_access`；声明 `L5` 但实测 `supported`；人工改判与实测相反 |

## 口径差异与待对齐清单

现有资料来自不同时间点，整理时发现以下不一致。**新文档以本清单的「当前口径」为准，原始资料保留历史表述。** 详细说明见各机制文档的「待确认项」。

| 编号 | 主题 | 各文档现状 | 当前整理口径 / 建议 |
|---|---|---|---|
| D-01 | 报告 schema 版本 | `upstream-issue-handling.md` 写 `0.5`；其余为 `0.6` | 以 `0.6` 为准（新增 `install_method`），旧文需同步 |
| D-02 | `unsupported_reasons` 类型 | schema `0.6` 与校验脚本要求 `{code,message,evidence?,checked_at?}` 对象；处理机制文档说明当前 CI 写纯文本 | 目标态为对象；CI 写入方或 schema 二选一，需拍板 |
| D-03 | 无 `test.sh` 时的语义 | 设计稿：不阻塞、`CI_passed=true` + `skip_reason=no_test_script`；处理机制：`CI_passed=false`，推送时强制 `true`；schema `0.6` 无 `skip_reason` | 采用设计稿语义（不阻塞、可识别），并补 schema 字段 |
| D-04 | 结果分支与目录 | 设计稿 / 架构：PR 写 `KunpengTest-pr`，合入写 `KunpengTest`；处理机制与根 README 仍描述 check 直接写正式目录 | 以双分支为准（0.6 现行） |
| D-05 | `upstream_supported` 语义 | `_judge_upstream_support`：功能测试失败或修改上游源码即 `false`；`unsupported-rules.md`：它是官方支持声明，功能失败不得写 `false` | 需统一字段语义，建议区分「官方支持 / 下游补丁依赖 / 本次测试结论」 |
| D-06 | `display` 规则与示例 | README / schema：仅 `CI_passed && PR_merged` 时为 `true`；`examples/results` 中 135/145 个文件 `display=true` 但 `PR_merged=false`；校验脚本未检查该约束 | 明确规则并在校验脚本中补约束，或修正示例 |
| D-07 | 报告保留策略 | README：目录最多 3 个文件，merged 永不删（所以可能超过 3 个）；处理机制：merged 与历史 `PR_merged=true` 计入 3 个名额 | 统一名额口径与历史数据处理策略 |
| D-08 | 文件名 | 设计稿写作 `<hardware>-<YYYYMMDDTHHMMSSZ>.json`（缺 `os`）；README / schema 含 `os`，合入版带 `-merged` | 以 README / schema 为准：`<hardware>-<os>-<ts>[-merged].json` |
| D-09 | 规则码与判定矩阵 | `unsupported-rules.md` 规则码面向「上游官方不支持」；处理机制矩阵的 `unsupported_reasons` 文本是「功能测试未通过 / Dockerfile 修改了上游源码」 | 二者合并时需定义规则码映射（如 `TEST_FAILED`、`LOCAL_SOURCE_PATCH`） |
