# 软件在鲲鹏上的实测机制

> 配套文档：[需求分析](requirements.md) · [架构设计](architecture.md) · 原始设计：[design-kunpeng-functional-test-v0.5.md](../../docs/design-kunpeng-functional-test-v0.5.md)、[upstream-issue-handling.md](../../docs/upstream-issue-handling.md) · 契约：[test-result.schema.json](../../schema/test-result.schema.json) · 报告仓库：[KunpengTest 分支 README](https://github.com/opensourceways/upstream-dashboard/blob/KunpengTest/README.md)
>
> 更新：2026-12-15。本文按**现行 CI 代码**（`arm-report-index` 分支）与**现行报告数据**（`upstream-dashboard@KunpengTest`）刷新，早期设计稿与现行实现的差异见 [总览 D 清单](../README.md#口径差异与待对齐清单按实际现状刷新)。

## 1. 机制定位

实测机制回答两个问题：

- Docker 镜像：**这个版本的镜像，在鲲鹏上能不能按上游方式真正跑起来？**
- conda 生态包：**这个 conda 包在 openEuler + 鲲鹏上能不能装上并正常运行？**

两条流水线相互独立，但**产出同一套报告契约，写入同一个报告目录** `openeuler-docker-images-test/`，供上游看板（`upstream-dashboard`）读取。

| 维度 | Docker 镜像流水线 | conda 生态包流水线 |
|---|---|---|
| 被测仓库 | `openeuler/openeuler-docker-images`（GitCode） | `openeuler/conda-ecopkgs`（GitCode，当前实测用 fork `m0_46560176/conda-ecopkgs`） |
| CI 代码 | `eulerpublisher` fork 的 `arm-report-index` 分支（AtomGit） | `conda-ecopkgs` 的 `scripts/`（GitCode fork `master`） |
| 入口 | `build.sh`（check）/ `push.sh`（合入）→ `update.py` | `check.sh` → `scripts/update.py` |
| 被测对象 | PR 改动的 `Dockerfile`（及仅改 `test.sh` 的 test-only PR） | PR 改动的 `supported-versions.yml` 新条目，或 `tests/` 变更包的当前支持版本 |
| 执行方式 | 在鲲鹏节点本地构建镜像 → 镜像内执行 `test.sh` | 在 `openeuler/conda:25.1.1-<os>` 容器内执行 `verify.sh`（`conda install`），可选执行 `cases.yml` 用例 |
| 门禁 | 构建失败 / 测试失败 / 镜像缺失 → 阻塞 | 安装失败 / 任一用例 `fail`/`error` → 阻塞 |
| 报告 | 镜像为 `Dockerfile` 时生成；`test.sh` 无脚本也生成 | 仅 `aarch64` 节点 + 目标 OS + 有测试用例时生成 |
| 报告 `install_method` | `source` / `binary` / `""`（缺失标记时） | `conda` |

早期设计稿（v0.5）中的「测试脚本放仓库根目录、双分支 `KunpengTest-pr`/`KunpengTest`、独立可信发布 job、凭据清理 stage」**均未按原样落地**；现行实现以本文为准。

## 2. 运行入口

| 对象 | 地址 |
|---|---|
| Docker CI 代码 | <https://atomgit.com/m0_46560176/eulerpublisher/tree/arm-report-index> |
| Docker check 入口 | `update/container/app/build.sh` → `sudo -E python3 update/container/app/update.py -pr <prid> -sr <repo> -su <scodeurl> -br <branch> -op check` |
| Docker 合入入口 | `update/container/app/push.sh` → `python3 update/container/app/update.py -pr <prid> -sr <repo> -br <target_branch> -su <target_url> -op push`（仅 `state=merged` 执行） |
| Conda CI 入口 | <https://raw.gitcode.com/m0_46560176/conda-ecopkgs/raw/master/scripts/check.sh> |
| Conda 代码仓库 | <https://gitcode.com/m0_46560176/conda-ecopkgs>（`scripts/update.py`、`scripts/verify.sh`、`scripts/test-runner.py`、`docs/ci-env-vars.md`） |
| 报告仓库（分支） | <https://github.com/opensourceways/upstream-dashboard/tree/KunpengTest> |
| 报告目录 | `openeuler-docker-images-test/`（现行，Docker + conda 共用）；`openeuler-conda-test/`（旧版 conda 历史目录） |
| 示例 Jenkins Job | `.../job/aarch64/job/openeuler-docker-images/`、`.../job/aarch64/job/conda-ecopkgs/` |

`build.sh` 每次会重新克隆 `arm-report-index` 分支并安装 `eulerpublisher`、`splitter`；`push.sh` 同样从该分支安装后执行发布。

---

## 3. Docker 镜像 CI 流水线

### 3.1 check 阶段（`update.py -op check`）

1. 通过 GitCode API `GET /repos/openeuler/openeuler-docker-images/pulls/{prid}/files` 取 PR 改动文件；取 PR 标题用于解析 `install_method`；
2. clone PR 源分支代码到临时工作目录；
3. `check_code`：对改动文件做发布规范检查（`format.check_report`），失败则评论 PR 并退出 1；
4. `check_updates`：遍历改动文件：
   - **仅改 `test.sh`、不改 `Dockerfile`/`Distrofile`** 的 PR → 走 test-only 流程（见 3.3）；x86 节点直接跳过；
   - `Dockerfile` → `_check_app_image`：
     - **aarch64 节点**（`platform.machine() == "aarch64"`）→ 走本地测试报告流程 `_check_app_image_local`；
     - **x86_64 节点** → 仍走旧流程：`eulerpublisher container app publish` 到 `openeulertest/<name>:<tag>-x86_64` 再 `container app check`，**只产出门禁结论、不产出报告**；
   - `Distrofile` → `_check_distroless_image`：发布到 `openeulertest` 做检查，**不走本地测试与报告流程**；
   - 已删除文件跳过。

**aarch64 本地测试流程（`armflow.py::_check_app_image_local`）：**

```text
解析 meta.yml（name / tag / arch）→ 目标镜像 docker.io/openeulertest/<name>:<tag>-aarch64
  ├─ meta.yml 的 arch 不含 aarch64 → 报告 run_status=aborted、upstream_supported=false、原因写明 arch；
  │                                 不阻塞，直接推送报告结束
  ├─ eulerpublisher container app build 本地构建（仅一次）
  │     └─ 构建失败 → 报告 run_status=error，阻塞（blocking=true），推送报告
  ├─ 按顺序查找 test.sh（见 3.2）
  │     └─ 找不到 → 跳过测试：CI_passed=false（默认）、run_status=completed、原因「功能测试未通过」、
  │                不阻塞；仍把镜像推送到 openeulertest 供 push 阶段复用，推送报告
  ├─ 在镜像内执行 test.sh（见 3.2）
  │     ├─ 退出码非 0 → CI_passed=false；若输出没有 fail 用例，把最后一条用例标为 fail；阻塞
  │     └─ 退出码 0  → CI_passed=true
  ├─ 推送测试镜像到 openeulertest/<name>:<tag>-aarch64（供 push 复用，不重复构建）
  └─ _finish_local_test：重新判定 upstream_supported → 写报告并推送报告仓库（成败都推）
```

要点：

- 镜像 tag 为 `meta.yml` 的 tag 加 `-aarch64` 后缀（如 `5.0.1-oe2403sp4-aarch64`）；
- 报告里的 `version` 取 `{app}/{version}/{os}/Dockerfile` 的 `{version}` 目录名；`os` 由 OS 目录名经 `_os_short_name` 转为短名（`24.03-lts-sp4`→`oe2403sp4`，`ubuntu-26.04`→`ub2604` 等）；
- 报告里的 `hardware` 取环境变量 `EP_HARDWARE`，未设置时为 `unknown`；
- 报告推送失败（仓库未配置、克隆失败、push 失败）只记录告警，**不影响门禁结论**；
- 测试失败阻塞时 `run_status` 仍为 `completed`，`CI_passed=false`。

### 3.2 测试脚本 `test.sh`

**位置（按顺序查找，命中即用）：**

| 顺序 | 位置 | 说明 |
|---|---|---|
| 1 | `{app}/tests/test.sh` | 推荐；现有约 45 个应用使用 |
| 2 | `{app}/test.sh` | 直接放在应用目录 |
| 3 | `{app}/{version}/{os}/test.sh` | 与 Dockerfile 同级（少数应用） |

> 注意：现行脚本位置**不是**设计稿里的仓库根目录 `test.sh`；`test.sh` 不随自动升级 PR 一定生成，缺失时不阻塞。

**运行方式（等价命令，`testrunner.py`）：**

```bash
docker run --rm --entrypoint bash \
  -v "$(dirname "$test_sh")":/tmp/eptest:ro \
  -w /tmp/eptest \
  -e EXPECTED_VERSION=<version> \
  -e DOCKER_NAMESPACE=openeulertest \
  -e DOCKER_PACKAGE=<name> \
  -e DOCKER_TAG=<tag>-aarch64 \
  -e DOCKER_IMAGE=docker.io/openeulertest/<name>:<tag>-aarch64 \
  openeulertest/<name>:<tag>-aarch64 \
  /tmp/eptest/test.sh
```

- 若镜像没有 `bash`（distroless/slim），自动回退用 `sh` 重试；
- 脚本所在目录只读挂载到 `/tmp/eptest`，工作目录为 `/tmp/eptest`；需要写文件用 `mktemp -d` 并自行清理；
- stdout 与 stderr 合并为同一管道，保证 `PASS:`/`FAIL:` 顺序与函数定义顺序一致；
- `--entrypoint bash` 会覆盖镜像默认入口，**被测服务不会自动启动**；服务型镜像（如 kvrocks）需在脚本内自行拉起服务并等待就绪；
- 现行代码未设置容器超时、内存/CPU 限制、`no-new-privileges`、默认禁网等参数，脚本需自行用 `timeout` 或轮询计数控制时长（见 §5、§6）。

**注入的环境变量：**

| 变量 | 说明 |
|---|---|
| `EXPECTED_VERSION` | 期望版本，取自 `{version}` 目录名 |
| `DOCKER_NAMESPACE` | 测试镜像命名空间，固定 `openeulertest` |
| `DOCKER_PACKAGE` | 应用名 |
| `DOCKER_TAG` | 本次测试镜像 tag（`{tag}-aarch64`） |
| `DOCKER_IMAGE` | 完整镜像地址 |

**输出约定（两种均可解析）：**

1. **`PASS:` / `FAIL:` / `FATAL:` 行（推荐，现有脚本均为该风格）**：每个 `test_xxx()` 输出且只输出一行结果；CI 按脚本中 `test_xxx()` 函数定义顺序对应用例名，多余结果行命名为 `check_N`。`PASS` → `pass`，其余 → `fail`。
2. **shUnit2**：`testXxx` 函数名独占一行记为一条用例，后续包含 `ASSERT:` 的行将该用例标为 `fail`。

**编写要求：**

- 用例函数名只能是 `test` 加字母、数字、下划线（`test[A-Za-z0-9_]+`）；
- 不要用 `set -e` 让脚本在断言失败时中断，否则输出和退出码都会失真；不要手动 `exit 0`；
- 不要把容器原始日志整段打印——若其中出现独占一行的 `test_xxx` 会伪造用例；
- 至少保留一个用例输出，否则报告 `test_cases` 为空；
- 退出码 `0` 通过，非 `0` 失败并阻塞 CI。

### 3.3 仅测试脚本 PR（test-only 流程）

条件：PR 改动文件里有 `test.sh`，且没有任何 `Dockerfile` / `Distrofile`（`testonly.py::_is_test_only`）。只在 aarch64 节点执行，x86 节点跳过。

1. 对每个 `test.sh` 查找候选 Dockerfile：
   - 若与 Dockerfile 同级 → 只测该镜像；
   - 若在 `{app}/tests/test.sh` 或 `{app}/test.sh` → 该应用下全部 `version/os/Dockerfile`，按版本号（语义版本优先，解析失败按字符串）与 OS 版本（如 `24.03-lts-sp4` 高于 `24.03-lts`）倒序，**只保留最新版本**；
2. 依次取官方镜像 `docker.io/openeuler/<name>:<tag>`，`docker pull` 兼作存在性探测：
   - `meta.yml` 的 arch 均不含 aarch64 → `run_status=aborted`，不阻塞；
   - 所有候选镜像都不存在 → `run_status=missing`，原因「官方镜像不存在: …」，**阻塞**，推送报告；
   - 找到镜像 → 在拉取的官方镜像内执行测试脚本；
3. 生成报告并推送（`version`/`os` 取目标 Dockerfile 的目录；无对应 Dockerfile 的畸形 PR 生成 `run_status=error` 报告并阻塞）；
4. 合入（push）时：不发布镜像；按同样的候选规则找到最新版本目标，尝试 `_update_report_after_merge` 生成 merged 报告（成功一次即止）。

### 3.4 push 阶段（合入后，`update.py -op push`）

仅当 `state=merged` 时执行；按改动文件类型：

| 改动文件 | 动作 |
|---|---|
| `README.md` | 调用 `pushrm.sh` 推送镜像 README |
| `Dockerfile` | `_publish_app_image`：调用 `eulerpublisher container app publish` 发布镜像到 `openeuler`（复用 check 阶段推送到 `openeulertest` 的 `-<arch>` 验证镜像，`-m` 多仓库发布）；成功后调用 `_update_report_after_merge(file, prid)` |
| `Distrofile` | 发布 distroless 镜像；不产出报告 |
| `test.sh` | 不发布镜像；按 test-only 规则对最新版本目标调用 `_update_report_after_merge` |

**`_update_report_after_merge` 逻辑（`report_repo.py`）：**

1. clone 报告仓库目标分支（`EP_TEST_REPORT_REPO` / `EP_TEST_REPORT_BRANCH` / `EP_TEST_REPORT_DIR`）；
2. 在 `{report_dir}/{首字母小写}/{software}/{version}/` 查找 `prid` 相同的**非 merged** check 报告；
   - 找不到 → 只打告警，**不生成任何文件**；
3. 若有 merged 报告（每版本只保留一份），仅当本次 check 报告**更新**时才允许替换（同一 PR 重跑始终允许）；否则告警跳过；
4. 取最新 check 报告为底稿：`schema_version=0.6`、补 `install_method`（缺失时为空串）、`prid`、`PR_merged=true`、`CI_passed=true`、`run_status=completed`、`display=true`，`test_time` 与 `finished_at` 置为合入写入时刻，`test_cases` 原样继承；
5. 按合入的 Dockerfile **重新判定** `upstream_supported` / `unsupported_reasons`；
6. 写入 `<hardware>-<os>-<test_time>-merged.json`，删除该版本目录下旧的 merged 报告，提交并推送（rebase 重试 3 次）。

### 3.5 上游支持判定（现行实现）

代码：`report.py::_judge_upstream_support` + `source_rules.py::classify_dockerfile`。判定口径：**上游开箱即用、openEuler 不携带上游缺失的修复**才为 `true`。

| 条件 | `upstream_supported` | `unsupported_reasons` |
|---|---|---|
| 功能测试未通过 | `false` | `["功能测试未通过"] + blocking_reasons` |
| 测试通过 + 存在 blocking 类补丁 | `false` | `blocking_reasons` |
| 测试通过 + 无 blocking 类补丁 | `true` | `annotation_reasons`（非阻塞类注记，可能非空） |
| Dockerfile 不存在 | `false` | `["dockerfile not found: ..."]` |

**补丁分类（`classify_patch`，按内容归因）：**

| 类别 | 判定依据（优先级从上到下） | 归类 |
|---|---|---|
| `hardware-port` | 新增行绑定加速硬件（`torch_npu`、`npu`、`CANN`、`Ascend`、`昇腾`、`910` 等） | 非阻塞（注记） |
| `arch-port` | 新增行含 `aarch64` / `__aarch64__` / `arm64` / `NEON` / `armv8` | **阻塞** |
| `upstream-backport` | 补丁含 git format-patch 头（`From <40位hex>`），疑似上游已合入修复的回移 | 非阻塞（注记） |
| `runtime-config` | 新增行含发行版环境适配（`dnf`/`yum`/`apt`/`ln -s /usr` 等），或只改文档+部署/运行脚本/配置 | 非阻塞（注记） |
| `test-only` | 仅改文档/说明类文件 | 非阻塞（注记） |
| `build-fix` | 仅改构建文件（CMakeLists、Makefile、configure、`*.cmake`、`setup.py` 等），或源码小改（≤300 行）且含编译修复特征 | **阻塞** |
| `source-replace` | 涉及源码且改动 >300 行或非编译修复类改动（视为重写/私有化） | **阻塞** |
| `unknown` | 补丁内容为空/不是 unified diff/无法读取（远程失败或文件缺失） | **阻塞** |
| `wrapper` | 自研启动层：Dockerfile 未拉取上游源码、含自研 `src/` + 构建清单（如 spring-cloud-* 启动层） | 非阻塞（注记） |

**补丁来源发现：** heredoc 内联补丁（`COPY <<'EOF' x.patch`）；Dockerfile 引用的 `.patch`/`.diff`（含 `.patch.tar`/`.tgz`/`.tar.gz` 等 tarball、远程 URL）；同一文件名多处引用共享内容。

**无补丁文件的逐行识别（`_line_modifies_source`）：**

- 行级正则：`git apply`、`patch -p<N>` / `patch < file`、引用 `.patch`/`.diff`、`perl -i`；
- `COPY/ADD`：`--from=<stage>` 不算；源路径含 `src`/`source`/`patches` 段算；目标为绝对路径且位于 `/src/`、`/source/` 算（`/src/main/`、`/src/test/` 脚手架不算）；
- `sed -i`：目标是配置类（`/etc/`、`/conf/`、`conf/`、`.conf/.cfg/.ini/.properties/.yaml/.yml/.xml/.json` 等）不算；`build.xml`/`pom.xml` 仍算；部署/文档目标记为 `runtime-config`，构建文件记为 `build-fix`，其余源码记为 `source-modify`（阻塞）；续行无法判断时保守算命中。

> 历史 `0.5` 报告的判定是旧口径（「未修改上游源码且测试通过」）。现行数据混有 0.5 与 0.6，分析时需区分。

### 3.6 报告生成与字段

报告由 `report.py::_new_test_report` 初始化，`_finish_local_test` 收尾并推送。`schema_version` 固定写 `"0.6"`。

| 字段 | 实际取值 / 说明 |
|---|---|
| `schema_version` | `"0.6"`（历史数据有 `0.5`） |
| `software` / `version` | 应用名（小写）/ 版本目录名 |
| `hardware` | `EP_HARDWARE`：`kunpeng920` / `kunpeng950`；未设置时为 `unknown` |
| `os` | 短名：`oe2403sp4`、`ub2604` 等 |
| `install_method` | 从 PR 标题正则提取 `\[kunpeng-install:(source\|binary)\]`（忽略大小写，不强制 `【自动升级】` 前缀）；未命中为 **`""`**（不是 `unknown`） |
| `test_time` / `finished_at` | 紧凑 UTC 格式 `YYYYMMDDTHHMMSSZ`；merged 报告两者均改为合入写入时刻 |
| `run_status` | `completed` / `error` / `aborted` / `missing`（test-only 无官方镜像）/ 历史 `force_merged` |
| `display` | check：恒 `false`（`CI_passed && PR_merged`）；merged：`true` |
| `CI_passed` | 脚本退出码为 0；无脚本/构建失败/arch 排除/缺失镜像为 `false` |
| `PR_merged` | check：`false`；merged：`true` |
| `upstream_supported` / `unsupported_reasons` | 见 3.5；`unsupported_reasons` 为**字符串数组**（可能包含非阻塞注记） |
| `test_cases` | `{name, description, category:"functional", result:"pass"\|"fail", test_time}`；未执行到用例时为空数组 |
| `prid` | 使 PR 编号（字符串），check 与 merged 都写 |
| `job_url` | 取环境变量 `EP_TEST_LOG_URL`，否则 Jenkins `BUILD_URL`；为空则不写该字段 |

报告内**不包含** `image_digest`、`image_tag`、`test_script_source`、`test_script_sha`、`skip_reason`、`failure_attribution` 等设计稿字段。

### 3.7 报告仓库布局与生命周期

```text
opensourceways/upstream-dashboard  ── 分支 KunpengTest
├── README.md
├── openeuler-docker-images-test/          # 现行报告目录（Docker + conda 共用，看板读取）
│   └── <首字母小写>/<software>/<version>/<hardware>-<os>-<YYYYMMDDTHHMMSSZ>[-merged].json
│       例：openeuler-docker-images-test/g/gulp/5.0.1/kunpeng920-oe2403sp4-20261031T080013Z.json
│           openeuler-docker-images-test/g/gulp/5.0.1/kunpeng920-oe2403sp4-20261101T090512Z-merged.json
└── openeuler-conda-test/                  # 旧版 conda 报告目录（仅历史数据，首字母大写、含 extensions）
```

- **单分支、直接写正式目录**：没有 `KunpengTest-pr` 分支，也没有 `_pending` 索引目录；check 与 push 读写同一个 `EP_TEST_REPORT_DIR`，以 `PR_merged` / `display` / `-merged` 后缀区分阶段；
- **分片目录为软件名首字母小写**（`3`、`a`…`z`），与 schema 描述的 `<A-Z>` 不同；
- **命名**：`<hardware>-<os>-<test_time compact>[-merged].json`；
- **prid**：写在报告字段里，不出现在路径中；
- **保留**：每次写入后 `_prune_reports` 在该版本目录内执行 `while len(entries) > 3` 删除最旧的非 merged 报告；merged 报告永不删除（因为计入总数，极端情况下目录可多于 3 个文件）；历史目录中存在多份 merged（旧流程遗留）；
- **合入**：每版本目录只保留一份 merged（新逻辑会删除旧的 merged）；只有比现有 merged 更新的 check 报告可以替换它（同一 PR 重跑始终允许）；
- **并发**：推送被拒时 `git pull --rebase` 重试 3 次；报告路径互不重叠，冲突极少；
- **失败**：报告推送失败只记日志/告警，不改变门禁；
- **孤儿报告参数**：`KunpengTest` 分支 README 的 Q&A 写「只保留最近 3 个非 merged，merged 不计入」，与代码实际（merged 计入总数）不一致，见 D-07；
- **请勿手工改字段语义**；分支 README 允许的手工操作仅限：清理误写数据、批量修正 `schema_version`。

### 3.8 Docker CI 环境变量

| 变量 | 用途 | 缺省 / 实际值 |
|---|---|---|
| `EP_TEST_REPORT_REPO` | 报告仓库地址 | 代码无缺省，未设置则跳过推送；实际 `https://github.com/opensourceways/upstream-dashboard.git` |
| `EP_TEST_REPORT_BRANCH` | 报告分支 | 代码缺省 `master`；实际配置为 `KunpengTest` |
| `EP_TEST_REPORT_DIR` | 报告根目录（check 写、push 读写） | 缺省 `openeuler-docker-images-test` |
| `EP_TEST_REPORT_TOKEN` | 报告仓库推送 token（GitHub PAT） | 通过临时 credential helper 注入，不写入 URL/命令行/`.git/config` |
| `EP_HARDWARE` | 节点硬件型号 | 未设置时报告写 `unknown`；实际为 `kunpeng920` / `kunpeng950` |
| `EP_TEST_LOG_URL` | 写入 `job_url` | 缺省回退 `BUILD_URL`，都没有则不写字段 |
| Jenkins `prid` / `repo` / `scodeurl` / `branch` | check 入参 | 由 `build.sh` 校验非空 |
| Jenkins `giteePullRequestId` / `giteeRepoName` / `giteeTargetBranch` / `giteeTargetRepoUrl` / `state` | push 入参 | `push.sh` 仅在 `state=merged` 时执行 |

> check 与 push 必须使用相同的仓库、分支与 `EP_TEST_REPORT_DIR`，否则合入时按 `prid` 找不到 check 报告，不会生成 merged 报告。

### 3.9 线上数据快照（2026-12-15 抓取 `KunpengTest` 分支）

`openeuler-docker-images-test/` 共 **3364** 个报告：

| 维度 | 分布 |
|---|---|
| `schema_version` | `0.6` 1846，`0.5` 1518 |
| `install_method` | `source` 788，`conda` 489，`binary` 158，`""` 411，缺失（0.5）1518 |
| `run_status` | `completed` 3084，`error` 274，`aborted` 3，`missing` 2，`force_merged` 1 |
| `hardware` | `kunpeng920` 3259，`kunpeng950` 104，`unknown` 1 |
| 主要 `os` | `oe2403sp4` 3127，`ub2604` 87，`oe2403` 48，`oe2403sp3` 43，其余少量 |
| `CI_passed / PR_merged / display` | `T/T/T` 1496，`T/F/F` 897，`F/F/F` 791，`F/T/F` 51，`T/F/T` 129（后两类为历史/异常口径） |
| `upstream_supported` | `true` 1954，`false` 1410；非空 `unsupported_reasons` 938 个（全部为字符串）；`true` 且原因非空 12 个（非阻塞注记） |
| 合入报告 | 文件名/字段标记 merged 共 1547 个；0.6 的 `-merged` 820 个（含 `test_cases` 566 个） |
| 目录形态 | 1256 个 `软件/版本` 目录；单目录最多 10 个文件；337 个目录有多份 merged（历史遗留，最多 5 份） |

`openeuler-conda-test/`（旧版 conda 目录）：96 个报告，全部 `0.6`、`install_method=conda`、`kunpeng920/oe2403sp4`，首字母大写分片，含 `extensions.{arch,install_verified}`，90 个 `test_cases` 为空，`upstream_supported` 仅 1 个为 `true`。现行 conda 代码不再写此目录。

---

## 4. conda 生态包 CI 流水线

### 4.1 入口与环境

**入口**：<https://raw.gitcode.com/m0_46560176/conda-ecopkgs/raw/master/scripts/check.sh>（Jenkins ARM job 下载后执行）。

`check.sh` 做的事：

1. `yum install -y python3 python3-pip wget`；无 docker 时安装 docker 并重启；
2. 清理 docker 缓存/容器/网络/卷；
3. 读取 `CI_CODE_REPO_SLUG`（缺省 `m0_46560176/conda-ecopkgs`）与 `CI_CODE_BRANCH`（缺省 `master`），`git clone` 到本地 `conda-ecopkgs/`；
4. `pip3 install click requests pyyaml`；
5. `sudo -E python3 scripts/update.py -pr ${prid} -sr ${repo} -br ${branch}`；
6. 清理目录。

`update.py` 的 PR API 与 origin 对比基准由 `CI_REPO_SLUG` 决定（缺省 `openeuler/conda-ecopkgs`），实测期用 fork 代码、PR 对象指向上游。

**仓库结构（249 个包目录）：**

```text
conda-ecopkgs/
├── config/os-versions.txt            # 跑测试并产出报告的目标 OS（当前：openEuler-24.03-LTS-SP4 → oe2403sp4）
├── docs/ci-env-vars.md               # 环境变量与 Jenkins 配置说明
├── scripts/
│   ├── check.sh                      # CI 入口
│   ├── update.py                     # 主流程：PR 差异 → 验证 → 评论 → 报告 → 推送
│   ├── verify.sh                     # 在验证容器内执行 conda 安装（可选测试）
│   └── test-runner.py                # 在验证容器内执行 cases.yml 用例并写结果
└── packages/<pkg>/
    ├── package.yml                   # 包名、描述、channel 等
    ├── supported-versions.yml        # 各 openEuler 版本 × 包版本 × 架构 的支持记录
    └── tests/cases.yml               # 可选：功能测试用例声明
```

### 4.2 触发与验证流程

`update.py` 拉取 PR 改动文件后分两类处理：

1. **`packages/{pkg}/supported-versions.yml` 变更**：与 origin（目标分支）对比，只验证新增的 `OS × 版本 × 架构` 条目（`need_verify`）；已支持条目不重复验证；
2. **`packages/{pkg}/tests/` 变更**：不看 origin，直接对该包在目标 OS 上支持的最新版本执行「安装 + 测试」并产出报告；若该条目本轮已验证过则跳过重复；
3. 仅 `aarch64` 节点（`TEST_ARCH` 缺省 `aarch64`）且 `os_version ∈ config/os-versions.txt` 时 `with_tests=True`；其它节点仅做安装验证，不跑用例、不生成报告；x86 节点上 tests 变更直接跳过；
4. 每条验证调用 `verify_package`，返回结构化结果 `{package, os_version, package_version, arch, install, tests, tested, test_time, finished_at, status}`；全部 `status=passed` 才返回成功（否则 CI 失败）；
5. `comment_results` 通过 GitCode API 把结果摘要表评论到 PR（`DRY_RUN` 时只打印）。

**验证容器（`verify_package`）：**

```bash
sudo docker run --rm --privileged \
  -v <verify.sh>:<verify.sh> \
  [ -v <spec.json>:/tmp/test-spec.json:ro \
    -v <test-runner.py>:/tmp/test-runner.py:ro \
    -v <tests_dir>:/tests:ro \
    -v <results_dir>:/results ] \
  openeuler/conda:25.1.1-<os_short> \
  bash -x -- <verify.sh> -p <pkg> -c <channel> -v <version> \
  [-t /tmp/test-spec.json -r /results] [-d <依赖 channel>...]
```

- 验证镜像固定 `openeuler/conda:25.1.1-<os>`（`os` 由 `24.03-LTS-SP4` 转为 `oe2403sp4`）；
- `verify.sh` 取 PR head 版本优先（未改则与目标分支相同）；
- `verify.sh` 逻辑：加载 `/usr/local/miniconda/etc/profile.d/conda.sh` → `conda create -y -n <pkg>` → 添加依赖 channel → `conda install -y --quiet -c <channel> <pkg>=<version>`，最多重试 3 次（间隔 5 秒）；`verify.sh` 退出码非 0 记为安装失败，安装失败时仍尽量读取已写出的用例结果；
- 未声明用例（无 `cases.yml` 或为空）时退化为纯安装验证，不产出报告。

### 4.3 测试用例（`packages/{pkg}/tests/cases.yml`）

```yaml
cases:
  - name: import                  # 用例名，报告内唯一
    description: "导入 bcrypt 模块"  # 写入报告 description
    category: functional          # functional | performance
    cmd: python -c "import bcrypt; print('ok')"
    timeout: 60                   # 秒，缺省 120
    # skip: true                  # 可选，结果 skip；blocked: true 时结果 blocked
```

- 用例在验证容器内**已激活的隔离 conda 环境**中执行；`packages/{pkg}/tests/` 目录只读挂载到 `/tests`，可被命令行引用；
- 环境变量：`PKG_VERSION`、`OS_VERSION`、`ARCH`；
- 结果映射（`test-runner.py`）：退出码 0 → `pass`；非 0 → `fail`；超时 → `error`（message 含 timeout 与输出尾部）；跳过 → `skip`（`blocked: true` 时为 `blocked`）；执行异常 → `error`；
- 每条用例产出 `{name, description, category, test_time(ISO Z), result, duration_ms?, message?}`；`fail` 或 `error` 使 runner 退出码为 1，**任一用例 fail/error 导致 CI 失败（阻塞）**；`skip`/`blocked` 可接受；
- 输出写到 `/results/test-results.json`，由 `update.py` 读入 `tests`。

### 4.4 conda 报告与推送规则

**生成条件（`run_ci`）：** `r["tested"] and r["tests"]` 同时为真（aarch64 + 目标 OS + 有测试用例且非空）才生成报告；其余仅安装验证的结果只出现在 PR 评论中。

**报告字段（`build_report`）：**

| 字段 | 取值 |
|---|---|
| `schema_version` | `REPORT_SCHEMA_VERSION`，缺省 `0.6` |
| `software` / `version` | 包名 / 包版本 |
| `hardware` | 环境变量 `HARDWARE`，缺省 `kunpeng920` |
| `os` | `oe2403sp4` |
| `test_time` / `finished_at` | ISO 8601 UTC，带 `-`、`:`（如 `2026-11-25T02:42:48Z`），与 Docker 报告的紧凑格式不同 |
| `run_status` | 恒 `completed` |
| `display` / `PR_merged` | check 阶段固定 `false`；后续由**独立的合入检测程序**在实际合入后更新为 `true`（线上已存在 215 个 merged 的 conda 报告） |
| `CI_passed` | 安装成功且无用例 `fail`/`error` |
| `upstream_supported` | 固定 `false`，`unsupported_reasons` 恒 `[]`（与 schema 的 `false→≥1 条` 约束冲突，见 D 清单） |
| `test_cases` | 来自 `tests`（runner 结果） |
| `install_method` | `REPORT_INSTALL_METHOD`，固定 `conda`（不在 schema `0.6` 枚举内） |
| `prid` / `job_url` | PR 编号（字符串）/ 可选 `JOB_URL` |

**文件名与路径：** `<hardware>-<os>-<test_time 去分隔符>.json`，路径 `openeuler-docker-images-test/<首字母小写>/<pkg>/<version>/`（与 Docker 共用目录）。

**推送规则（`push_dashboard`）：**

- 目标仓库：`DASHBOARD_REPO_URL`（缺省 `https://github.com/opensourceways/upstream-dashboard.git`），分支 `DASHBOARD_BRANCH`（缺省 `KunpengTest`），根目录 `DASHBOARD_RESULTS_DIR`（缺省 `openeuler-docker-images-test`），token `DASHBOARD_GIT_TOKEN`（临时 credential helper 注入）；缺 token 或 `DRY_RUN` 时告警跳过，不影响 CI；
- **共用目录避让**：若目标版本目录内已存在**非 conda** 且 `test_cases` 非空的报告（即 Docker 镜像测试报告），跳过推送该版本（告警，不失败）；目录内只有 Docker 的仅安装验证报告、或只有 conda 旧报告时照常推送；
- **保留**：只作用于 conda 报告——每个版本目录最多保留 3 份最新的未合入报告（按文件名时间戳倒序删除最旧），`PR_merged=true` 的 conda 报告永不删除；Docker 报告不参与统计、永不触碰；
- 推送冲突 `pull --rebase` 重试 3 次；commit 身份缺省 `conda-ecopkgs-ci <ci@openeuler.org>`。

**目标 OS 与硬件：** 只对 `config/os-versions.txt` 声明的 OS 跑测试与出报告（当前仅 `openEuler-24.03-LTS-SP4`）；`HARDWARE` 按 ARM 节点实际机型设置（缺省 `kunpeng920`）。

### 4.5 conda 环境变量

| 变量 | 缺省 | 说明 |
|---|---|---|
| `prid` / `repo` / `branch` | 无（必填） | PR 触发器注入 |
| `CI_REPO_SLUG` / `CI_CODE_BRANCH` | `openeuler/conda-ecopkgs` / 仓库默认分支 | 被测仓库 slug（PR API、origin 基准）；实测期 `check.sh` 中 clone 的代码仓库由 `CI_CODE_REPO_SLUG`（缺省 `m0_46560176/conda-ecopkgs`）决定 |
| `TEST_ARCH` | `aarch64` | 允许执行测试并产出报告的节点架构 |
| `HARDWARE` | `kunpeng920` | 报告 `hardware` |
| `JOB_URL` | 空 | 写入报告 `job_url`（可选） |
| `REPORT_SCHEMA_VERSION` | `0.6` | 报告 schema 版本 |
| `REPORT_INSTALL_METHOD` | `conda` | 报告 `install_method`，固定 `conda` |
| `DRY_RUN` | 关 | 非空时跳过评论与 dashboard 推送，只打印 |
| `DASHBOARD_REPO_URL` | `https://github.com/opensourceways/upstream-dashboard.git` | 报告仓库 |
| `DASHBOARD_BRANCH` | `KunpengTest` | 报告分支 |
| `DASHBOARD_RESULTS_DIR` | `openeuler-docker-images-test` | 报告根目录 |
| `DASHBOARD_GIT_TOKEN` | 空 | GitHub PAT（需 upstream-dashboard 写权限） |
| `DASHBOARD_COMMIT_NAME` / `DASHBOARD_COMMIT_EMAIL` | `conda-ecopkgs-ci` / `ci@openeuler.org` | 报告提交身份 |
| `GITCODE_API_TOKEN` | 空 | 读取 PR 信息/文件、发表 PR 评论 |

---

## 5. 安全边界（现状 vs 设计目标）

| 项 | 现行实现（`arm-report-index` / conda `master`） | 设计稿目标 / 待办 |
|---|---|---|
| 凭据清理 | `eulerpublisher` 测试前无显式清理 stage；check 阶段用 `EP_TEST_REPORT_TOKEN` 直接推送报告 | 测试前清理 registry 凭据 |
| 报告推送主体 | 与测试同一 Jenkins job，用 token 通过临时 credential helper 推送 | 独立可信发布 job，凭据不上测试节点 |
| 容器执行参数 | `docker run --rm --entrypoint bash/sh -v <script dir>:/tmp/eptest:ro -w /tmp/eptest ...`；conda 为 `--privileged` | 非特权用户、`--pids-limit`、`--memory`、`--cpus`、`no-new-privileges`、默认禁网、双层超时 |
| 超时 | 代码未包裹脚本超时（分支 README 明确「脚本超时不受 CI 保护」）；conda 用例有单用例 `timeout` | Jenkins timeout + 容器硬超时（默认 30 分钟） |
| 隔离 | PR 脚本在构建节点镜像内以 `bash` 运行；`push` 阶段由 Jenkins 触发 | 专用节点、无凭据、无内网、可重建 |
| 可审计 | 报告含 `job_url`、`prid`、`test_cases`；未记录 `test_script_source`/`test_script_sha`/`image_digest` | 记录脚本来源与 sha、镜像 digest |
| 凭据保护 | token 只在环境变量中，不写入 URL / 命令行 / `.git/config`；日志对仓库 URL 脱敏 | 保持 |

> 结论：现行实现可运行、可出报告，但设计稿中的安全基线**尚未落实**，属于上线前需补齐的差距（见 [需求分析](requirements.md) §9 与 NFR-T-06/T-07）。

---

## 6. 已知限制与差异

| 限制 | 影响 | 处理方式 |
|---|---|---|
| 无 `test.sh` 时 `CI_passed=false` 但不阻塞，原因写「功能测试未通过」 | 「无脚本」与「测试失败」在报告中不可区分；自动升级 PR 可能静默无测试通过 | 统一语义（如 `skip_reason`）并明确是否允许合入（D-03） |
| 测试脚本位置在 `{app}/tests/test.sh` 等，与自动升级生成的根目录 `test.sh` 约定不一致 | 自动升级新写的根目录 `test.sh` 不会被发现 | 对齐 B 侧输出路径与 `_find_test_script` 候选路径 |
| 服务型镜像被 `--entrypoint bash` 覆盖入口且无超时保护 | 服务不自动启动；脚本挂死会拖住 job | 脚本内自行拉起服务并用 `timeout`；后续在流水线加超时/禁网/资源限制 |
| `PASS/FAIL` 按函数定义顺序对齐 | 辅助函数也打印结果行时用例名错位 | 约定每个 `test_xxx()` 只输出一行结果 |
| `install_method` 空串、`conda` 不在 schema 枚举；`upstream_supported=true` 时原因可非空；`run_status=missing`、`hardware=unknown`、时间格式不统一 | 严格按 schema `0.6` 校验线上报告会失败 | 更新 schema 与校验脚本以匹配实际（D-02、D-10、D-11） |
| conda 报告 `upstream_supported=false` 且原因为空 | 与 schema 约束冲突；看板可能误判为「上游不支持」 | conda 包应单独语义或修正字段 |
| 合入阶段找不到 check 报告不写 merged | 看板缺判级依据 | 告警 + 补跑 check 后重触发 push；确认 check/push 使用同一 `EP_TEST_REPORT_DIR` |
| 每版本 3 份保留口径文档与代码不一致 | 目录可能多于 3 个文件；历史多 merged 遗留 | 统一口径并清理历史（D-07） |
| `Distrofile`（distroless）未接入本地测试与报告 | 无 distroless 报告 | 后续补齐或明确不覆盖 |
| x86_64 仅旧流程门禁、无报告 | 报告只覆盖 aarch64 | 设计即如此 |
| 分支 README 仍写 `schema_version=0.5`、旧 `upstream_supported` 定义；schema 描述用大写分片 | 读者易混淆 | 同步更新分支 README 与 schema（D-01、D-05、D-08） |
| `examples/results` 示例与本仓库校验脚本是旧样本 | 与线上真实数据形态不符 | 用线上形态样本替换/补充（D-12） |

## 7. 职责分工

| 角色 | 职责 |
|---|---|
| PR 作者 | 提供/维护 `test.sh`（按位置与输出约定）、Dockerfile、`supported-versions.yml`、`cases.yml`；按评论修复 |
| CI 维护者 | 维护 `eulerpublisher@arm-report-index` 与 `conda-ecopkgs` 流水线代码、报告仓库分支、schema 与校验脚本；处理缺失 merged 报告与推送失败 |
| 上游维护者 / 社区 | 确认或修复上游缺陷，对「不支持 aarch64」给出明确结论 |
| 看板 / 数据使用方 | 读取 `openeuler-docker-images-test/` 下 `display=true` 的 merged 报告判级；check 报告仅记录状态与排查；按 `install_method` 区分 Docker 与 conda |
| 评审人 | 审核 PR 中的镜像资产、测试脚本与测试用例 |
