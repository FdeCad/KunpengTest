# O3DE PR #20404 — 回复草稿

- PR: https://github.com/o3de/o3de/pull/20404
- 标题: Add openEuler 24.03 build node package list and installer
- 当前 base: `stabilization/26100`（需改为 `development`）

---

## 1. 回复 EnterTheArcane（主回复）

### English

> Thanks for the feedback — you're right that the description covers the *what* but not the *why*. Let me fill that in.
>
> **Motivation.** We're working on native AArch64 support for O3DE, targeting ARM64 servers. openEuler is widely used on ARM64 servers, and a large number of customers on ARM64 infrastructure use it as their standard platform. Today there is no supported way to provision an openEuler build node from this repo — `install-ubuntu-packages.sh` exits immediately because `UBUNTU_CODENAME` is absent, and there is no `package-list.openeuler-*`. So anyone on ARM64 + openEuler has to carry out-of-tree patches just to get past provisioning. We think that belongs upstream rather than living forever in a downstream fork — that's the main reason we're sending it here.
>
> **Scope.** The change is intentionally additive: two new files, nothing in the Ubuntu path changes, no CI workflow changes, and no change to what the docs claim is supported. It is the minimum needed to make an openEuler 24.03 build node provisionable. The package set is not guessed — it comes from the openEuler 24.03 LTS container recipe we use to configure and build the Editor on AArch64.
>
> **On the "implied official support" concern.** That's a fair point and we don't want to claim more than is true. Two options we'd be happy with:
>
> 1. If sig-platform prefers to keep official support unchanged, we can make the scope explicit in the script header and in the PR description — community-maintained provisioning for an additional distribution, not a platform support statement — and keep it out of any support matrix.
> 2. If the group thinks openEuler is worth supporting properly, we're glad to bring it to sig-platform and work through what "supported" would require: CI coverage, ownership, release notes, testing expectations. We have access to ARM64/openEuler machines and can commit to keeping the 24.03 package list current.
>
> We're also open to restructuring this as a generic RPM/dnf path instead of a distro-specific script if that's the direction the SIG would prefer — the package list is the only genuinely openEuler-specific part.
>
> Happy to adjust the approach based on the SIG's guidance.

### 中文

> 感谢反馈——你说得对，PR 描述讲清了"改什么"，但没讲"为什么"。我补充一下背景。
>
> **动机**：我们正在做 O3DE 的 AArch64 原生支持，目标平台是 ARM64 服务器。openEuler 在 ARM64 服务器上使用非常广泛，大量使用 ARM64 基础设施的客户把它作为标准平台。目前这个仓库没有任何受支持的方式去准备一台 openEuler 构建节点——`install-ubuntu-packages.sh` 因为没有 `UBUNTU_CODENAME` 会直接退出，也没有 `package-list.openeuler-*`。所以任何用"ARM64 + openEuler"的人，光是为了通过依赖安装这一步就得维护一套树外补丁。我们认为这部分应该在上游维护，而不是长期留在下游 fork 里——这也是我们提交上游的主要原因。
>
> **改动范围**：故意做成纯增量：只加两个新文件，Ubuntu 路径不变，CI workflow 不变，文档里关于"支持什么"的表述也不变。这只是让 openEuler 24.03 构建节点可以被准备出来的最小改动。包列表不是猜的，来自我们用来在 AArch64 上配置并编译 Editor 的 openEuler 24.03 LTS 容器配方。
>
> **关于"让人误以为官方支持"的顾虑**：这个担心是合理的，我们不想夸大。两个方案我们都能接受：
>
> 1. 如果 sig-platform 希望官方支持范围保持不变，我们可以在脚本头部和 PR 描述里把范围写清楚——这是"面向额外发行版的社区维护装机脚本"，不是平台支持声明——并且不把它放进任何支持矩阵。
> 2. 如果 SIG 认为 openEuler 值得正式支持，我们很乐意到 sig-platform 讨论"受支持"需要哪些条件：CI 覆盖、维护归属、release notes、测试要求。我们有 ARM64/openEuler 机器，可以承诺持续维护 24.03 的包列表。
>
> 另外，如果 SIG 更希望做成通用的 RPM/dnf 路径而不是发行版专用脚本，我们也愿意重构——真正 openEuler 特有的只有那份包列表。
>
> 具体怎么做，我们愿意按 SIG 的意见调整。

---

## 2. 回复 amzn-changml（分支提醒）

### English

> Thanks — rebasing onto `development` and will update the PR base accordingly.

### 中文

> 谢谢，会 rebase 到 `development` 并相应更新 PR 的 base。

> 注意：没真正 rebase 之前不要写"已 rebase"。

---

## 3. PR 描述补充建议

在 "How was this PR tested?" 里加一句，让 maintainer 在描述里就能看到动机：

### English

> This is part of our AArch64 enablement work; openEuler 24.03 is the reference OS for that effort.

### 中文

> 本改动是我们在 AArch64 适配工作的一部分，openEuler 24.03 是该工作的参考操作系统。

---

## 4. 精简版（如果觉得太长）

> 感谢反馈。动机是我们在做 O3DE 的 AArch64 原生支持，面向 ARM64 服务器，而 openEuler 在 ARM64 服务器上使用广泛，很多客户有原生使用 O3DE 的需求。目前仓库没有受支持的方式准备 openEuler 构建节点，ARM64 + openEuler 用户只能维护树外补丁，所以我们希望这部分在上游维护。
>
> 改动是纯增量的两个新文件，Ubuntu 路径、CI 和文档的支持声明都不变。关于"会让人误以为官方支持"，我们完全理解：可以在脚本和描述里明确这是社区维护的额外发行版装机脚本，不进入支持矩阵；如果 SIG 认为值得正式支持，我们也愿意到 sig-platform 讨论 CI、维护归属和测试要求。我们也有 ARM64/openEuler 机器，可承诺持续维护 24.03 的包列表。
