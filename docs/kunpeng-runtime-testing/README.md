# 软件在鲲鹏上的实测机制

> 配套文档：[需求分析](requirements.md) · [架构设计](architecture.md) · 原始设计：[design-kunpeng-functional-test-v0.5.md](../design-kunpeng-functional-test-v0.5.md)、[upstream-issue-handling.md](../upstream-issue-handling.md) · 契约：[test-result.schema.json](../../schema/test-result.schema.json)、[结果仓库 README](../../README.md)

## 1. 机制定位

实测机制回答一个问题：**这个版本的镜像，在鲲鹏上能不能按上游方式真正跑起来？**

它把测试内嵌进 aarch64 构建 job：镜像构建并推送成功后，立即在同一 job 内执行随 PR 提交的 `test.sh`，无论通过与否都生成结构化报告并推送到结果仓库，同时把测试结果作为 CI 门禁。PR 合入后再重跑一次，写入 canonical 结果供看板判级。

设计目标（v0.5）：

1. trigger job 保持不变，不引入新的事件接收端和服务；
2. aarch64 子 job 构建并推送镜像成功后，立即在同一 job 内执行功能测试；
3. 测试脚本随 PR 提交，默认仓库根目录 `test.sh`；PR 未提供时回退到目标分支既有脚本；
4. 测试后执行上游归因，无论通过与否都生成结果并推送；
5. 测试通过 → CI 通过；测试失败 → CI 阻塞；
6. PR 合入后再跑一次，结果写入 canonical 目录。

非目标：存量镜像批量回填（用参数化手工触发）、性能测试、多 OS 全量矩阵、看板以外的二次消费。

## 2. 流水线总览

```text
GitCode PR
   │
   ▼
trigger job（现有，完全不变）
   ├─ Groovy：abort 同 PR 旧构建
   └─ Bash：打 ci_processing label → ac.py（仅 ACL）
        │
        └─ downstream
             ├─ comment
             ├─ x86
             └─ aarch64 构建 job（改动点）
                  ├─ 1. Build / Push                （现有逻辑）
                  ├─ 2. Cleanup Credentials         （docker logout、清理 DOCKER_CONFIG、unset 凭据变量）
                  ├─ 3. Resolve Test Script         （PR → 目标分支回退 → NOT_APPLICABLE）
                  ├─ 4. Run Functional Test         （专用非特权用户，容器内执行，硬超时）
                  ├─ 5. Triage                      （规则归因，失败也执行）
                  ├─ 6. post: Archive + Publish     （always，异步投递独立发布 job）
                  └─ 测试失败 → job FAILURE → 门禁阻塞
```

关键约束：

- **必须在推送之后、测试之前清理凭据**：PR 提供的脚本视为不可信代码，执行节点上不能同时存在 registry 写凭据；
- 测试容器参数固定：`--rm`、`--pids-limit`、`--memory`、`--cpus`、`--security-opt no-new-privileges`，默认禁用网络，仅脚本显式声明 `NETWORK=1` 时放开；
- 超时双层：Jenkins `timeout` + 容器硬超时，超时按 `error` 处理并强制清理容器；
- 结果由独立可信 job 推送，推送成败不影响门禁结论。

### 2.1 两个分支，两类报告

| 场景 | 分支 | 根目录 | 说明 |
|---|---|---|---|
| PR（通过或失败） | `KunpengTest-pr` | `openeuler-docker-images-test-pr/` | check 报告；看板只记「已测、未合入」，不参与判级 |
| 合入后重跑 | `KunpengTest` | `openeuler-docker-images-test/` | merged 报告，文件名带 `-merged` 后缀，供看板判级 |

```text
<root>/<A-Z>/<app>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>[-merged].json
```

- 首字母分片：应用名首字母大写，非字母开头归入 `0-9`；
- OS 取简写：`oe2403sp4`（openEuler 24.03 LTS SP4）、`ub2604`（Ubuntu 26.04.x）；
- 一个文件 = 一次测试运行；没有 `index.json`，看板 / 脚本直接遍历目录读取；
- 去重键：`image_digest + hardware + test_script_sha + PR_merged`，命中则覆盖原报告，不新增文件；
- 同一 PR 合入后重跑覆盖该 PR 原有 merged 报告；其他运行按时间戳各自保留；
- 推送 job 串行（`disableConcurrentBuilds`），冲突时 rebase 重试 3 次。

## 3. 测试脚本契约

固定路径 `<repo>/test.sh`（与 `README.md` 同级）。

### 3.1 解析顺序

| 顺序 | 来源 | 条件 | 标记 |
|---|---|---|---|
| 1 | PR head 的 `test.sh` | 文件中存在 | `source=pr` |
| 2 | 目标分支的 `test.sh` | PR 中不存在或被删除，`git show origin/<target>:test.sh` 可取到 | `source=repo` |
| 3 | 无 | 两处都不存在 | `NOT_APPLICABLE` |

回退取**目标分支版本**而非 PR 修改后的版本，防止作者删脚本绕过测试。

### 3.2 注入环境变量与约束

| 项 | 约定 |
|---|---|
| 环境变量 | `IMAGE`（完整镜像地址含 tag）、`DIGEST`（arm64 manifest digest）、`APP`、`VERSION`、`OS`、`ARCH`、`HARDWARE`、`WORKDIR`（结果输出目录，可写） |
| 退出码 | `0` = 通过；非 `0` = 失败并阻塞 CI |
| 标准输出/错误 | 收集到 `result.log`，作为 artifact 保留 |
| 可选报告 | `$WORKDIR/test-report.json`：`{"cases":[{"name":"...","result":"pass\|fail\|skip","message":"..."}]}`；存在则并入 `test_cases`，不存在则记一条 `functional` |
| 超时 | 默认 30 分钟，可用 job 参数覆盖 |
| 网络 | 默认禁用，脚本声明 `NETWORK=1` 才放开 |
| 身份 | 专用非特权系统用户；脚本享有 Docker 权限等价 root，属于接受的残余风险，由节点隔离控制 |

示例：

```bash
#!/bin/bash
# 由 Jenkins 注入：IMAGE DIGEST APP VERSION OS ARCH HARDWARE WORKDIR
set -euo pipefail
docker run --rm "${IMAGE}" redis-cli --version
```

## 4. 测试报告契约（schema `0.6`）

完整定义见 [schema/test-result.schema.json](../../schema/test-result.schema.json)，字段速查见 [根 README](../../README.md)。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `schema_version` | string | 是 | 固定 `"0.6"`；新增可选字段升 minor，破坏性变更升 major |
| `software` / `version` | string | 是 | 小写应用名 / 原始版本写法，需与目录一致 |
| `hardware` | enum | 是 | `kunpeng920` / `kunpeng950`，需与文件名一致 |
| `os` | string | 是 | OS 简写，需与文件名一致 |
| `test_time` | string | 是 | 运行开始时间（UTC），文件名取其紧凑格式 |
| `finished_at` | string | 否 | 运行结束时间（UTC），不得早于 `test_time` |
| `run_status` | enum | 否 | `completed`（默认）/ `aborted` / `error` / `force_merged`（历史，不再产生） |
| `display` | bool | 是 | 看板展示开关（口径见待对齐 D-06） |
| `CI_passed` | bool | 是 | CI 测试是否通过（门禁依据） |
| `PR_merged` | bool | 是 | 是否来自合入后重跑 |
| `prid` | string | 否 | 产生报告/触发测试的 PR 编号 |
| `upstream_supported` | bool | 是 | 上游是否原生支持 aarch64 |
| `unsupported_reasons` | array | 是 | `false` 时至少 1 条、`true` 时 `[]`；schema 定义为 `{code, message, evidence?, checked_at?}` 对象（现状差异见 D-02） |
| `test_cases` | array | 是 | 每条含 `name`、`description`、`category`、`result`、`test_time`；同一文件内 `name` 唯一；最多 5000 条 |
| `job_url` | string | 否 | CI Job 地址 |
| `install_method` | enum | 否 | `source` / `binary` / `unknown`，CI 从 PR 标题提取，缺失按 `unknown` |
| `extensions` | object | 否 | 扩展字段，新字段优先放这里 |

- `test_cases[].result ∈ {pass, fail, skip, blocked, error}`；`category ∈ {functional, performance}`；
- 可选字段：`id`、`duration_ms`、`message`、`log_url`、`metrics`、`thresholds`（`min` / `max`，至少一项）；
- `force_merged`、`schema_version=0.5` 为历史数据口径；示例校验脚本只接受 `0.6`。

### 4.1 校验脚本

`python scripts/validate_examples.py`（无第三方依赖）检查：

- 必填字段与枚举、未知字段拒绝、schema 文件可解析；
- 目录首字母分片 / 应用名 / 版本与字段一致；
- 文件名 `<hardware>-<os>-<compact(test_time)>[-6位字母数字]` 与字段一致；
- `CI_passed` 与运行状态 / 用例结果一致性（仅告警）、`completed` 且空用例的告警；
- `upstream_supported` 与 `unsupported_reasons` 一致性（强校验对象结构）；
- 用例 `name` 唯一、时间落在运行区间附近、`metrics` / `thresholds` 类型。

当前 `examples/results` 共 **145** 个文件、**45** 个软件版本，校验结果 `PASS`（0 errors / 0 warnings）：

| 维度 | 分布 |
|---|---|
| OS | `oe2403sp4` 90，`ub2604` 55 |
| 硬件 | `kunpeng920` 89，`kunpeng950` 56 |
| 结果 | 通过 136（其中 1 个 merged），未通过 9，`run_status=aborted` 4 |
| `upstream_supported` | 145 个均为 `true` |
| `display=true` 且 `PR_merged=false` | 135 个（与 display 规则不一致，见 D-06） |

> 注意：校验脚本是「示例数据校验器」，不替代 CI 落库前的 schema 校验；目前未强制 `display` 与 `CI_passed && PR_merged` 的一致性，也未强制 `CI_passed=true` 时不得存在 `fail/error` 用例（仅告警）。

## 5. 门禁语义

| 测试结局 | `run_status` | `CI_passed` | aarch64 job | CI |
|---|---|---|---|---|
| 通过 | `completed` | `true` | SUCCESS | 通过 |
| 失败 | `completed` | `false` | FAILURE | 阻塞 |
| 无测试脚本 | `completed` | `true` + `skip_reason=no_test_script`（设计稿口径） | SUCCESS | 通过（标注未测） |
| 脚本超时 / 环境异常 | `error` | `false` | FAILURE | 阻塞 |
| 拉镜像失败（已重试 3 次） | `error` | `false` | FAILURE | 阻塞 |

- 用 `FAILURE` 而不是 `UNSTABLE`，确保下游聚合一定判失败；
- stage 名称固定为 `Kunpeng Functional Test`；PR 评论区分「构建失败」与「功能测试失败」；
- 结果推送 job 的成败不计入门禁。

> 现实现中无测试脚本的语义与设计稿不同（现实现 `CI_passed=false`，推送时强制 `true`），见总览 D-03。

## 6. 上游归因（Triage）

test stage 之后、推送之前执行，规则见 `rules/triage.yaml`（版本化）：

| 条件 | verdict | 置信度 |
|---|---|---|
| 测试通过 | `none` | high |
| 失败 + 集成类型为 upstream / third_party | `upstream_suspected` | high |
| 失败 + 集成类型为 openeuler / mixed 且有源码改动或 patch | `upstream_suspected` | medium |
| 失败 + 集成类型为 openeuler / mixed 且无改动 | `openeuler_suspected` | medium |
| 证据缺失或规则未命中 | `undetermined` | low |

- 归因**不改变** CI 结论，只写入结果与 PR 评论，供人工判断；
- 集成类型取自仓库内的声明文件，Dockerfile 证据仅用于校验；
- triage 失败写 `undetermined`，不影响门禁与推送。

## 7. 上游支持判定（报告字段）

由 `_judge_upstream_support` 执行，输入是 Dockerfile 源码修改检测与功能测试结果：

| 修改上游源码 | 功能测试 | `upstream_supported` | 原因 |
|---|---|---|---|
| 否 | 通过 | `true` | `[]` |
| 否 | 未通过 / 未执行 | `false` | 功能测试未通过 |
| 是 | 通过 | `false` | Dockerfile 修改了上游源码: line N: ... |
| 是 | 未通过 | `false` | 以上两条 |

「修改上游源码」识别规则（行级正则 + `COPY/ADD`、`sed -i` 指令解析）与已知漏报见 [发现机制说明](../upstream-issue-discovery/README.md#32-报告中的上游支持判定矩阵) 与 [upstream-issue-handling.md](../upstream-issue-handling.md)。

## 8. 合入后重跑

- 合入触发同一条流水线（现有合入构建），在推送 manifest 之后执行与 PR 相同的 test stage，结果 `PR_merged=true`；
- 结果写入 canonical 目录供看板消费；PR 结果 `PR_merged=false`，用该字段区分，不再使用 `origin`；
- 合入构建不重新构建镜像，digest 不变，但仍重跑一次；
- 重跑失败不回滚合入，只更新看板与告警（合入后无 PR 可阻塞）；
- 若合入时找不到该 PR 的 check 报告：不生成 merged 报告，记录告警，需补跑 check 后重新触发 push。

## 9. 失败处理

| 失败 | 行为 |
|---|---|
| 测试脚本不存在 | `NOT_APPLICABLE`，不阻塞，计入覆盖率缺口 |
| 测试脚本执行失败 | 结果照常生成并推送，job FAILURE，CI 阻塞 |
| 测试脚本超时 | 强制清理容器，`run_status=error`，job FAILURE |
| 脚本访问网络 | 默认无网络；脚本声明 `NETWORK=1` 才放开 |
| triage 失败 | 写 `undetermined`，不影响门禁与推送 |
| 结果推送失败 | 告警 + 保留 artifact，门禁不变 |
| 合入后重跑失败 | 看板标红 + 告警，不回滚 |
| 镜像构建失败（check） | `run_status=error`，阻塞 PR，按镜像构建问题处理 |
| `meta.yml` 的 `arch` 不含当前架构 | `run_status=aborted`，原因写 `unsupported_reasons`，不阻塞 |

## 10. 安全边界

1. **PR 脚本是不可信代码**：执行节点必须是与构建凭据隔离的专用节点，测试前清理 registry 登录态与临时凭据；
2. **脚本享有 Docker 权限即等价 root**：接受的残余风险，控制手段是节点隔离（无凭据、无内网访问、可重建），而不是容器内沙箱；
3. **结果推送凭据不上测试节点**：推送在独立可信 job 完成；
4. **脚本来源可审计**：结果记录 `test_script_source`、`test_script_sha`；回退到仓库版本时明确标注；
5. **禁止从 PR 读取任何凭据文件**：测试容器不挂载 Jenkins workspace 之外的路径；
6. 容器安全参数：非特权用户、`--rm`、`--pids-limit`、`--memory`、`--cpus`、`no-new-privileges`、默认无网络、双层超时。

## 11. 已知限制

| 限制 | 影响 | 处理方式 |
|---|---|---|
| 服务型镜像被 `--entrypoint bash` 覆盖入口，服务不启动 | kvrocks、flannel 等依赖默认入口或 `docker exec` 的脚本必然失败；flannel 的 `docker: command not found` 可能被误判为通过 | 改为先启动容器再执行用例，或脚本改为镜像内自检 |
| `PASS/FAIL` 与 `test_xxx()` 按定义顺序对齐 | 辅助函数也打印 `PASS:` 时用例名错位（hertz `check_3…check_9`） | 约定每条用例只输出一行结果，辅助函数不输出结果行 |
| 无测试脚本未写 `skip_reason=no_test_script` | 无法区分「无脚本」与「测试失败」；合入后变成「通过但零用例」 | 报告模型补字段并明确是否允许展示（D-03） |
| `unsupported_reasons` 与 schema 未对齐 | CI 写纯文本，schema 要对象，报告无法通过 schema 校验 | CI 改对象或 schema 放宽（D-02） |
| 历史 `PR_merged=true` 报告按 merged 保护 | 与「只有 `-merged` 永久保留」表述不一致 | 明确历史数据策略（D-07） |
| 跨分支口径 | 处理机制文档仍描述 check 报告写正式目录 | 以双分支（`KunpengTest-pr` / `KunpengTest`）为准（D-04） |
| 示例数据与 `display` 规则不一致 | 校验脚本未拦截 | 修正示例或补充校验（D-06） |
| `schema_version` 主次兼容 | JSON Schema 用 `const "0.6"`，与「次版本向后兼容」存在张力 | 明确读方校验策略（D-09） |

## 12. 职责分工

| 角色 | 职责 |
|---|---|
| PR 作者 | 提供/维护 `test.sh`，修复 Dockerfile 与测试失败，提供复现信息，确认是否修改上游源码 |
| CI 维护者 | 维护流水线、`test.sh` 解析、triage 规则、schema 与校验脚本、结果仓库；处理缺失的 merged 报告 |
| 上游维护者 / 社区 | 确认或修复上游缺陷，对「不支持 aarch64」给出明确结论 |
| 看板 / 数据使用方 | 只消费 `display=true` 的 canonical 结果；PR 结果仅记录状态；`upstream_supported=false` 用于问题统计与复核 |
| 评审人 | 审核 PR 中的镜像资产与测试脚本 |
