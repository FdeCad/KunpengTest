<u></u># 上游实测闭环架构

> 状态：v2.0 · 2026-11-18
> 配套需求：[上游实测闭环需求文档](../上游实测闭环需求文档.md)（V1.0，2026-12-16）
> 视图体系：按 CodeArts Modeling 的 4+1 组织——用例视图（+1）、逻辑视图、开发视图、部署视图、运行视图
> 配图：3 张用例图、2 张组件图、2 张顺序图、1 张部署图，均为 draw.io 导出
> 目标：把「上游声明支持 ARM」升级为「在鲲鹏机器上按上游方式跑通」的可验证结论

## 1. 三个系统

| 系统 | 职责 |
|---|---|
| A 看板 `upstream-dashboard` | 采集上游证据、导出证据包、摄入报告、判定等级、展示与通知 |
| B 自动升级系统 | 依据证据包生成 Dockerfile / 测试用例 / image-info / 文档，校验后提 PR |
| C CI | 对 PR 构建镜像、执行功能测试、生成并回传报告；PR 合入后自动推送镜像 |

闭环一句话：**A 出证据包 → B 出 PR → C 出报告 → A 摄入并判级**。

跨系统只有三个交接物：

| 编号 | 交接物 | 方向 | 内容 |
|---|---|---|---|
| `C1` | `test_request.json` | A → B | 软件、版本、上游证据、安装候选 |
| `C2` | gitcode commit | B → 镜像资产仓库 | 一个版本的一套资产变更与 PR |
| `C3` | `test_report.json` | CI → A | 构建与测试结论、失败原因、硬件/OS |

## 2. 4+1 视图对照

| 视图 | 模型 | 本文位置 | 图 |
|---|---|---|---|
| 用例视图（+1） | 上下文模型、用例模型 | 第 3 章 | 3 张用例图 |
| 逻辑视图 | 逻辑模型 | 第 4 章 | 2 张组件图 |
| 开发视图 | 构建模型、接口契约 | 第 5 章 | 无 |
| 部署视图 | 交付模型、部署模型 | 第 6 章 | 部署视图.svg |
| 运行视图 | 运行模型-顺序图 | 第 7 章 | 2 张顺序图 |

- 用例视图是 +1 视图，用用例驱动并验证其余四个视图；它不增加设计元素
- 逻辑视图的组件是运行视图生命线的来源；运行视图不定义新元素，只画消息连线
- 等级判定属于业务规则，不落在任何视图里，单列第 8 章

## 3. 用例视图（+1）

上下文模型定义系统边界与外部角色，用例模型描述每个系统的关键用例；交互场景另用 UML 顺序图表达，见第 7 章。

### 3.1 A 看板

![A 看板用例图](上游看板用例.svg)

- 参与者：看板维护者、看板读者、CI、自动升级系统
- 看板维护者的四个目标：维护软件采集配置、人工调整等级、触发实测、查看支持状态
- 「查看支持状态」包含「获取状态明细」，对应详情页的证据链展开
- 「采集新版本证据」与「摄入测试报告」都包含「判定支持等级」
- 「触发实测」包含「导出可执行证据包」，后者包含「上游证据解析」，产物交给自动升级系统

### 3.2 B 自动升级系统

![自动升级系统用例图](Autopilot.svg)


- 参与者：看板、Agent、镜像资产仓库
- 顶层目标只有一个：**生成镜像资产变更**，其下包含生成 Dockerfile、生成测试用例、更新 image-info、校验并提交 PR
- 看板只是输入方，不生成任何资产；生成与提交分离，门禁不通过则不出 PR
- Agent 参与三个生成用例；提交 PR 由镜像资产仓库承接

### 3.3 C CI

![CI 用例图](CI.svg)

- 参与者：自动升级系统、看板、评审人
- 顶层目标是「提交 PR」，在其上构建镜像、执行功能测试、生成测试报告
- 「回传测试报告」是 CI 唯一面向看板的出站动作：check与合入后的报告写入 `KunpengTest` 分支
- CI 负责构建、执行功能测试，并在 PR 合入后自动推送镜像；不判断等级
### 3.4 跨系统的三样东西

| 交接物 | 方向 | 内容 |
|---|---|---|
| `test_request.json`（C1） | A → B | 软件、版本、上游证据、安装候选 |
| gitcode commit（C2） | B → 镜像资产仓库 | 一个版本的一套资产变更与 PR |
| `test_report.json`（C3） | CI → A | 构建与测试结论、失败原因、硬件/OS |

## 4. 逻辑视图

组件图对应逻辑模型，组件即逻辑元素；跨系统只经由第 3.4 节的三个交接物。

### 4.1 A 看板

![A 看板组件图](组件图.svg)

边界内 10 个组件、外部 4 个系统，跨边界只走 C1 与 C3 两个接口。

| 组件 | 职责 |
|---|---|
| 版本巡检 | 定时发现上游新版本，产生新版本事件 |
| **触发实测任务** | 建任务、状态机、幂等派发、对账；向证据导出器发起导出请求 |
| **证据导出器** | 读取证据存储，把声明证据归一化成 `test_request.json` |
| 采集调度 | 驱动采集 Agent 的滚动调度 |
| 采集 Agent | 采集 L1-L3 九个检查点的证据 |
| 证据存储 | 按版本存放证据链与报告 |
| 报告摄入器 | 从 `KunpengTest-pr` / `KunpengTest` 分支拉取报告、校验 schema、对齐版本 |
| **实测证据合成** | 报告 → `kp.rt.runtime_verified` |
| **等级引擎** | 读全部证据，合成声明、实测、当前三个值 |
| 数据库 | 存软件、版本与三个判定值 |

图中的 C1 由证据导出器提供、自动升级系统使用；C3 由  `KunpengTest` 分支提供、报告摄入器使用。

主要连线：

| 连线 | 标签 |
|---|---|
| 版本巡检 → 触发实测任务 | 新版本事件 |
| 触发实测任务 → 证据导出器 | 请求导出 |
| 证据存储 → 证据导出器 | 读证据 |
| 采集调度 → 采集 Agent | 触发采集 |
| 采集 Agent → 上游仓库 | 取证 |
| 采集 Agent → 证据存储 | 写入证据 |
| 报告摄入器 → 证据存储 | 版本对齐 |
| 报告摄入器 → 实测证据合成 | 交付报告 |
| 实测证据合成 → 证据存储 | 写入 runtime 证据 |
| 等级引擎 → 证据存储 | 读全部证据 |
| 等级引擎 → 数据库 | 写三值（声明、实测、当前） |
| CI → KunpengTest-pr / KunpengTest 分支 | 写入报告 |

### 4.2 B 自动升级系统

![自动升级系统组件图](自动升级组件图.svg)

边界内 7 个组件，外部只有看板与镜像资产仓库，跨边界只有 C1 与 C2 两个接口。

| 组件 | 职责 |
|---|---|
| 证据解析 | 接收 C1 证据包，解析为生成上下文 |
| 生成编排 | 组装上下文、调用生成 / 校验 / 修复、汇总资产包 |
| 模板库 | 资产骨架、仓库约定、基础镜像白名单与参考样例 |
| 生成 | 调用 LLM 生成 Dockerfile、测试脚本与文档 |
| 校验组件 |  在x86和aarch64上同时构建docker镜像，并测试|
| 修复 | 校验失败时回灌错误并重新生成，起容器当场修复 |
| PR 提交器 | 通过 C2 提交 gitcode commit / PR；按约定生成带安装标记的 PR 标题 |

主要连线：

| 连线 | 标签 |
|---|---|
| 看板 → 证据解析 | C1 `test_request.json` |
| 证据解析 → 生成编排 | 解析上下文 |
| 生成编排 → 模板库 | 读模板与约束 |
| 生成 → 生成编排 | 生成资产 |
| 校验组件 → 生成编排 | 校验结果 |
| 修复 → 生成编排 | 修复结果 |
| 生成编排 → PR 提交器 | 资产包 |
| PR 提交器 → 镜像资产仓库 | C2 gitcode commit |

### 4.3 C CI

CI为构建、功能测试、报告回传三块。

## 5. 开发视图

构建模型描述代码到运行期交付件的映射；接口契约给出跨系统交接物的字段级定义。

### 5.1 构建模型

- A 看板用根目录 `Dockerfile` 构建看板镜像
- B 不进构建链，只产出资产文件交给 PR
- C 对 PR 构建被测镜像并执行功能测试，产物是 `test_report.json`；PR 合入后推送镜像

### 5.2 接口契约

契约是开发视图的制品：逻辑视图只声明接口由谁提供、谁使用（C1 / C2 / C3），字段级定义以本节为准；用例视图与运行视图只引用，不重复定义。C1、C3 的字段约定如下，C2 是仓库侧约定，单列在后面：

| 约定 | 规则 |
|---|---|
| 版本 | `schema_version` 取 `主.次`；主版本不一致即拒收，次版本向后兼容 |
| 未知字段 | 读方必须忽略，写方只可新增可选字段，不得改已有字段语义 |
| 枚举 | 只增不改；新增枚举值需升级次版本 |
| 幂等 | `request_id` 全局唯一，重复投递按首次结果返回 |
| 编码 | UTF-8；时间用 RFC 3339；校验和用 SHA-256；架构取 `uname -m` 值（`aarch64` / `x86_64`） |
| 证据 | 上游证据只导出一条；L3 镜像有则另带一条 |

#### 证据导出模型

C1 导出上游 `L1` 一条证据；`L3` 的 openEuler 镜像若存在，另带一条 `l3_evidence`，表示该版本已经在 docker 仓库中存在。`L2` 不导出。

| 等级 | 看板文案 | 检查项 `check_id` |
|---|---|---|
| `L1` | 上游支持 | `kp.l1.arm_ci`、`kp.l1.doc_declared`、`kp.l1.release_artifact` |
| `L3` | 中游支持（镜像） | `kp.l3.openeuler_image` |

- `L1` 只导出一条证据，取 `result = supported` 中最容易构建镜像的一条：发布包 → 文档 → ARM CI，取第一个命中的
- `L3` 只取 `kp.l3.openeuler_image` 且 `result = supported` 的一条，没有则为 null
- 只导出当前版本采集到的证据
- 发布包命中时 `artifact` 即 ARM 制品，B 可直接取用；否则从上游源码构建

举例两种情况：

| | Alluxio 2.9.6 | Mongoose 7.23 |
|---|---|---|
| 导出证据 | `kp.l1.doc_declared` supported | `kp.l1.arm_ci` supported（`test_depth = smoke`） |
| L3 镜像 | 无，`l3_evidence = null` | `7.23-oe2403sp4`，openEuler 镜像已存在 |
| 取值过程 | 发布包未命中，文档命中 | 发布包、文档均未命中，落到 ARM CI |
| 测法 | 从上游源码构建 | 从上游源码构建；L3 镜像可作基础镜像 |

#### C1 `test_request.json`（A → B）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `schema_version` | string | 是 | 如 `1.1` |
| `request_id` | string | 是 | 幂等键，一次实测一个 |
| `software` | object | 是 | `name`、`repo_url` |
| `version` | object | 是 | `value`、`type`（`latest_release` / `watched`）|
| `upstream_evidence` | object | 是 | `support_level`（`L1`）、`evaluated_at`、`evidence`（单个对象） |
| `l3_evidence` | object | 否 | L3 openEuler 镜像证据；`result = supported` 表示该版本已在 docker 仓库存在，无则 null |
| `install_candidates` | array | 是 | 每项含 `type`（`source` / `binary`）、`url`、`artifact`、`arch` |

`upstream_evidence.evidence`：

| 字段 | 说明 |
|---|---|
| `check_id` | 如 `kp.l1.arm_ci` |
| `result` | `supported` / `not_found` / `blocked` |
| `artifact` | 命中的制品、文档或 job 名，未命中为 null |
| `source_url` | 可点开的证据地址 |
| `checked_at` | 采集时间 |
| `test_depth` | 上游 ARM CI 的验证深度：`build_only` 只在 ARM 上构建成功；`smoke` 构建后跑了基础用例；`null` 表示不适用（文档或发布包检查） |
| `ci_workflows` | 命中 ARM 的 workflow 与运行记录，结构见下 |
| `assessment_id` | 一次评估的编号，用于回溯源 |

`ci_workflows[]`：

| 字段 | 说明 |
|---|---|
| `workflow_path` | workflow 文件路径 |
| `workflow_url` | 该 commit 下的 workflow 文件地址 |
| `test_depth` | 该 workflow 的验证深度 |
| `runs[]` | 命中 ARM 的运行，每项含 `run_url`、`created_at`（可选）、`jobs[]` |

`runs[].jobs[]`：

| 字段 | 说明 |
|---|---|
| `name` | job 名，如 `generic ARM nxp-1` |
| `conclusion` | 该 job 自己的结论，不取整个 workflow run 的结论 |
| `job_url` | job 链接 |

`l3_evidence` 的结构与 `upstream_evidence.evidence` 相同；镜像检查不使用 `test_depth` 和 `ci_workflows`。

`test_depth` 只出现在 `kp.l1.arm_ci` 证据上，B 按它决定测试强度：`build_only` 必须补完整功能测试，`smoke` 只需补覆盖，`null` 从功能测试做起。`kp.l1.arm_ci` 命中时，`ci_workflows` 至少带一条命中 ARM 的 job 记录（`job_url`、`conclusion`），否则证据不可核验。

以下两个实例省略 `schema_version`、`request_id` 等公共字段。

Alluxio 2.9.6：发布包未命中，导出文档声明。

```json
{
  "software": {"name": "Alluxio", "repo_url": "https://github.com/Alluxio/alluxio", "raw_category": "大数据 鲲鹏"},
  "version": {"value": "2.9.6", "type": "latest_release"},
  "upstream_evidence": {
    "support_level": "L1", "computed_by": "kp-2026.10.2", "evaluated_at": "2026-11-16T04:53:01",
    "evidence": {"check_id": "kp.l1.doc_declared", "result": "supported", "artifact": "docs/en/deploy/Requirements.md", "source_url": "https://github.com/Alluxio/alluxio/blob/8681841b4b676ad03a7990614e31111d403d1236/docs/en/deploy/Requirements.md", "checked_at": "2026-11-16T04:42:08.060509", "test_depth": null, "ci_workflows": [], "assessment_id": "Alluxio:2.9.6:20261116045301"}
  },
  "l3_evidence": null,
  "install_candidates": [
    {"type": "source", "url": "https://github.com/Alluxio/alluxio/tree/v2.9.6", "artifact": "v2.9.6"}
  ]
}
```

Mongoose 7.23：发布包与文档均未命中，导出 ARM CI；整次 run 因其他平台失败，结论取 ARM job 自身。

```json
{
  "software": {"name": "Mongoose", "repo_url": "https://github.com/cesanta/mongoose", "raw_category": "Web 鲲鹏"},
  "version": {"value": "7.23", "type": "latest_release"},
  "upstream_evidence": {
    "support_level": "L1", "computed_by": "kp-2026.10.2", "evaluated_at": "2026-11-16T03:59:21",
    "evidence": {
      "check_id": "kp.l1.arm_ci", "result": "supported", "artifact": "generic ARM nxp-1",
      "source_url": "https://github.com/cesanta/mongoose/blob/02bdbb9ed6f0a8f7c42228c6e7cb35d748b60551/.github/workflows/nightly_tests.yml",
      "checked_at": "2026-11-16T03:50:31.313683", "test_depth": "smoke",
      "ci_workflows": [
        {
          "workflow_path": ".github/workflows/nightly_tests.yml",
          "workflow_url": "https://github.com/cesanta/mongoose/blob/02bdbb9ed6f0a8f7c42228c6e7cb35d748b60551/.github/workflows/nightly_tests.yml",
          "test_depth": "smoke",
          "runs": [
            {
              "run_url": "https://github.com/cesanta/mongoose/actions/runs/31750256942",
              "jobs": [
                {"name": "generic ARM nxp-1", "conclusion": "success", "job_url": "https://github.com/cesanta/mongoose/actions/runs/31750256942/job/94774535761"}
              ]
            }
          ]
        }
      ],
      "assessment_id": "Mongoose:7.23:20261116035921"
    }
  },
  "l3_evidence": {
    "check_id": "kp.l3.openeuler_image", "result": "supported", "artifact": "7.23-oe2403sp4",
    "source_url": "https://gitcode.com/openeuler/openeuler-docker-images/tree/master/Others/mongoose",
    "checked_at": "2026-11-16T03:59:21.531581", "assessment_id": "Mongoose:7.23:20261116035921"
  },
  "install_candidates": [
    {"type": "source", "url": "https://github.com/cesanta/mongoose/tree/7.23", "artifact": "7.23"}
  ]
}
```

列表页的「当前等级」是多级并集渲染（`L2` / `L3` 都显示「中游支持」）；C1 只带 L3 镜像是否存在，不改变声明与实测的口径。「支持的OS与硬件」来自历史实测，不是证据派生。实测为空时看板仍显示 `openEuler24.03:kunpeng920`，与第 8 章「无报告不得显示默认硬件标签」冲突，需在看板侧修。

#### C2 gitcode commit（B → 镜像资产仓库）

| 项 | 约定 |
|---|---|
| 接口 | 镜像资产仓库提供 GitCode API，PR 提交器调用；图中记为 «C2» gitcode commit |
| 分支 | `kunpeng/<software>/<version>`，与 `version` 字段一致 |
| 提交内容 | Dockerfile、test.sh、image-info、meta.yml、实测说明 |
| 元数据 | PR 标题以 `【自动升级】` 开头，并在前缀后带安装标记；commit message 含软件和版本 |
| 安装方式 | PR 标题格式：`【自动升级】[kunpeng-install:source]` 或 `【自动升级】[kunpeng-install:binary]`，后接 `<software> <version>`；CI 调 `GET /pulls/{prid}` 读取 `title` 后用正则提取 |
| 触发 | PR 打开触发 check；合入触发 push 与 Merged 报告 |

PR 标题示例：

```text
【自动升级】[kunpeng-install:source] Mongoose 7.23
【自动升级】[kunpeng-install:binary] Bowtie2 2.5.5
```

CI 先校验标题以 `【自动升级】` 开头，再提取 `[kunpeng-install:(source|binary)]`；缺失或非法时记为 `unknown`，不阻塞构建与测试。安装方式必须与 C1 `install_candidates` 中被选中的候选一致：`source` 对源码 tag，`binary` 对发布包地址。

#### C3 `test_report.json`（CI → A）

继承 KunpengTest 的 `result.json`（schema `0.6`），一个文件代表一次运行。字段全部为顶层字段：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `schema_version` | string | 是 | 固定 `0.6` |
| `software` / `version` | string | 是 | 应用名、版本，与目录名一致 |
| `hardware` | string | 是 | `kunpeng920` / `kunpeng950` |
| `os` | string | 是 | `oe2403sp4` / `ub2604` 等简写 |
| `test_time` / `finished_at` | string | 是 / 否 | UTC ISO 8601，开始 / 结束时间 |
| `run_status` | string | 否 | `completed` / `aborted` / `error` / `force_merged`，默认 `completed` |
| `display` | boolean | 是 | 看板展示开关 |
| `CI_passed` | boolean | 是 | 本次测试是否通过 |
| `PR_merged` | boolean | 是 | 是否来自合入后重跑 |
| `prid` | string | 否 | 产生该报告的 PR 编号 |
| `upstream_supported` | boolean | 是 | 上游是否原生支持 aarch64 |
| `unsupported_reasons` | array | 是 | 每项含 `code`、`message`，可选 `evidence`、`checked_at`；为 false 时至少一条 |
| `test_cases` | array | 是 | 每项含 `name`、`description`、`category`、`result`、`test_time`，可选 `id`、`duration_ms`、`message`、`log_url`、`metrics`、`thresholds` |
| `job_url` | string | 否 | CI job 地址 |
| **`install_method`** | string | 否 | **新增**：`source` / `binary` / `unknown`，CI 从 PR 标题提取；缺失按 `unknown` |
| `extensions` | object | 否 | 扩展字段；新增字段优先放这里，若走顶层则必须同步改 schema |

- `test_cases[].result ∈ {pass, fail, skip, blocked, error}`；`category ∈ {functional, performance}`
- 结果落库：PR 阶段写 `KunpengTest-pr` 分支的 `openeuler-docker-images-test-pr/`；合入后写 `KunpengTest` 分支的 `openeuler-docker-images-test/`
- 文件路径：`<A-Z>/<app>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>.json`

## 6. 部署视图

![部署视图](部署视图.svg)

一个 `«Zone» 基础设施`，其下四个部署节点，节点内的进程标注为 `«Process»`：

| 节点 | 部署的进程 | 说明 |
|---|---|---|
| 看板服务器 | 上游监控服务、证据包服务 | 定时巡检版本、导出证据包 |
| 自动升级服务器 | 解析服务（两处）、编排服务、生成服务、验证服务、修复服务 | 证据与资产解析、LLM 编排、生成、校验与修复 |
| x86_oe2403sp4 | 验证服务 | 普通架构的验证节点 |
| aarch64_oe2403sp4 | 验证服务 | 鲲鹏架构的验证节点 |

节点内进程之间标注「进程通信」；看板服务器与自动升级服务器之间走 `http`；验证服务向上连接解析服务与编排服务，向下部署在两台验证节点上。

## 7. 运行视图（顺序图）

运行视图描述系统运行期的交互过程与关键数据流。图上的生命线全部引用既有元素——用例视图里的角色与外部系统、逻辑视图里的组件——本视图不新建元素，只新增消息连线。

消息记号只用四种：`Message` 同步调用、`Async Message` 异步投递、`Reply Message` 返回、`Self Message` 自调用。

### 7.1 端到端顺序图

![组件时序图](组件时序图.svg)


生命线归属：

| 视图来源 | 生命线 |
|---|---|
| 用例视图 · 角色/外部系统 | openEuler-docker 仓库、CI/CD、KunpengTest、看板 |
| 逻辑视图 · A 看板 | `release_monitor`（版本巡检）、证据解析器（即证据导出器） |
| 逻辑视图 · B 自动升级系统 | 自动升级（整个系统） |

流程按图从上到下：

1. 版本巡检发现 `app 版本升级`，通知证据解析器
2. 证据解析器归集证据，把 `完整证据包` 交给自动升级（C1）
3. 自动升级内部生成构建包与文档，自验证并修复
4. 验证通过后向 openEuler-docker 仓库提 PR（C2）
5. PR 触发 check，CI/CD 开始构建镜像、执行测试
6. CI 上传 check 报告到 `KunpengTest-pr` 分支
7. 看板拉取 check 报告，只记录「已测、未合入」
8. PR 合入触发 push，CI 再构建、推送镜像并上传 Merged 报告到 `KunpengTest` 分支
9. 看板拉取 Merged 报告，合成实测结论并重算当前等级

判级只认第 9 步：check 报告通过但未合入时记 `not_found`，不参与等级合成，避免 PR 未合入就把等级升上去。

### 7.2 自动升级内部顺序图

![自动升级时序图](自动升级时序图.svg)


生命线：证据解析器、编排器、Agent、验证组件、修复 Agent、提交 PR（镜像资产仓库）。其中证据解析器来自 A 的证据导出器，编排器对应生成编排，Agent 对应生成，修复 Agent 对应修复，验证组件对应校验组件。

三个片段：两个 `alt`（是否存在上游证据、是否存在该版本的资产）和一个 `opt`（验证是否失败）。

1. 证据解析器 → 编排器：交付完整证据包
2. `alt` 存在上游证据：交付上游证据（文档、ARM 制品）与 `app、版本串`；否则只交付 `app、版本串`
3. 内层 `alt` 存在该版本的资产：编排器组装审计上下文，Agent 执行「审计 skill」；否则组装新建上下文，Agent 执行「新建 skill」
4. 编排器 → Agent：根据上下文构建 dockerfile、测试脚本、文档
5. Agent → 编排器：返回构建包
6. 编排器 → 验证组件：提交 dockerfile、test.sh
7. 验证组件 → 编排器：返回构建与测试结果
8. `opt` 结果失败：编排器 → 修复 Agent 提交错误 log；修复 Agent 执行 bug fix，把修复后的 dockerfile、test.sh 交给验证组件；验证组件返回成功/失败
9. 编排器 → 提交 PR：交付验证后的资产包

三条设计意图：

- **两条生成路径**：已有资产走「审计」，没有才「新建」，避免重复生成、也避免覆盖已评审过的资产
- **修复是闭环**：验证失败不直接提 PR，先回灌修复，修复后再验证
- **只在验证通过后提交 PR**，与逻辑视图中「校验组件 → 生成编排 → PR 提交器」的顺序一致

## 8. 等级判定

**三个值分开存**：声明支持、鲲鹏实测、当前等级。三者按 `软件 + 版本` 保存，列表、详情、筛选、统计只读保存值，不在查询时重复推导。

### 8.1 等级定义

| 等级 | 页面文案 | 来源 |
|---|---|---|
| `L1` | 上游支持 | `kp.l1.arm_ci`、`kp.l1.doc_declared`、`kp.l1.release_artifact` |
| `L2` | 中游支持 | `kp.l2.pypi`、`kp.l2.bioconda`、`kp.l2.bioconductor` |
| `L3` | 中游支持 | `kp.l3.openeuler_image`、`kp.l3.openeuler_rpm`、`kp.l3.openeuler_conda` |
| `L4` | 下游支持 | 仅人工设置 |
| `L5` | 不支持 | 无任何等级成立 |

- `L2` 与 `L3` 是两种中游来源，页面都显示「中游支持」，但存储与判级保留原始等级
- `L4` 只能人工设置，采集与实测都不得产出
- 等级是多值集合；`L5` 表示空集，不与其它等级共存

### 8.2 声明支持

- 每个等级组内任一检查 `result ∈ {supported, arch_independent}`，该等级成立
- 人工直接设置某个等级时，以人工值覆盖该等级的自动结果（`computed_by = manual`）
- 所有等级组都不成立 → `L5`
- 声明只按当前版本计算，不继承上一版本

### 8.3 鲲鹏实测

| 实测状态 | 判定条件 |
|---|---|
| `supported` | `CI_passed=true`、`PR_merged=true`，且 Dockerfile 未修改上游源码 |
| `not_access` | `CI_passed=false`，或 Dockerfile 修改了上游源码 |
| `blocked` | `run_status ∈ {aborted, error}`，或版本/硬件不匹配 |
| `not_found` | 无报告，或 `CI_passed=true` 但 `PR_merged=false` |
| `not_applicable` | 无测试脚本（`skip_reason=no_test_script`），或人工标记 |

- 判定顺序：人工 `not_applicable` → 版本对齐 → 构建结果 → 测试结果 → 合入状态 → 是否修改上游源码
- 版本对齐按核心段相等，构建戳后缀不参与比较；比较失败按 `blocked`，不做降级推断
- **主环境**：`aarch64` + `openEuler 24.03 LTS SP4` + `kunpeng920`。只有主环境的报告决定版本的实测状态，其它硬件/OS 的报告只展示、不参与判定
- 主环境有多份报告时：`KunpengTest` 的合入报告优先于 `KunpengTest-pr` 的 PR 报告；同一 `硬件 × OS` 取 `test_time` 最新的一份
- 主环境没有报告 → `not_found`；报告仓库不可达 → 保持上一轮结论；schema 不兼容或解析失败 → 丢弃该报告，不改动当前值
- 人工标记 `not_applicable` 后，报告结论不再覆盖实测状态，但报告仍保留展示

### 8.4 当前等级

```text
D = 声明支持（集合，空即 L5）
T = 主环境实测状态

supported  → C = D ∪ {L1}；D 为空时 C = {L1}
not_access → C = D − {L1}；结果为空时 C = {L5}
blocked / not_found / not_applicable → C = D
```


### 8.5 通知维护人员

实测失败必发失败通知；当前软件支持等级下降时时另发等级下降通知。

### 8.6 分歧与人工

- 分歧包括：声明 `L1` 但实测 `not_access`；声明 `L5` 但实测 `supported`；人工改判与实测相反
- 人工改判必须填写原因，记录操作人、时间、前后值
- 标记 `not_applicable` 后当前等级回退声明；解除标记后按最新报告重算，不追溯历史版本


