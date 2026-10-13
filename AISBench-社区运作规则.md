***

## 目录

- [1. 社区角色与职责](#1-社区角色与职责)

- [2. 代码合入规则](#2-代码合入规则)

- [3. PR 提交模板](#3-pr-提交模板)

- [4. Issue 提交方式](#4-issue-提交方式)

- [5. 分支与提交规范](#5-分支与提交规范)

- [6. 开发环境与代码规范](#6-开发环境与代码规范)

- [7. Review 规范与响应时效](#7-review-规范与响应时效)

- [8. 重大变更（Breaking Change）流程](#8-重大变更breaking-change流程)

- [附录 A：CI 命令速查](#附录-aci-命令速查)

- [附录 B：标签体系](#附录-b标签体系)

- [附录 C：管理员配置清单](#附录-c管理员配置清单)

***

## 1. 社区角色与职责

### 1.1 角色定义

AISBench 社区采用四级角色模型。角色逐级递进，权限只增不减。

| 角色  | 英文            | 说明                                     | 如何获得                              |
| --- | ------------- | -------------------------------------- | --------------------------------- |
| 贡献者 | Contributor   | 任何提交过 Issue、PR、文档、测试用例或参与讨论的人          | 首次贡献即自动成为贡献者                      |
| 检视者 | Reviewer      | 熟悉某一模块、可对 PR 提出检视意见的活跃贡献者              | 由 Maintainer 提名，累计 ≥ 5 次有效 Review |
| 维护者 | Maintainer    | **拥有代码合入权限**，负责模块质量、Issue 分诊与版本发布      | 由现有 Maintainer 投票通过               |
| 所有者 | Owner / Admin | 仓库管理员，负责分支保护、Secrets、CI Runner 等基础设施配置 | 由社区核心组指定                          |

### 1.2 权限矩阵

| 能力                 | Contributor | Reviewer | Maintainer | Owner |
| ------------------ | :---------: | :------: | :--------: | :---: |
| 提交 Issue / PR      |      ✅      |     ✅    |      ✅     |   ✅   |
| 打标签、指派 Issue       |      ❌      |     ✅    |      ✅     |   ✅   |
| 提交 Review 意见       |      ✅      |     ✅    |      ✅     |   ✅   |
| **合入 PR（Merge）**   |      ❌      |     ❌    |      ✅     |   ✅   |
| 关闭 / 重开他人 Issue    |      ❌      |     ✅    |      ✅     |   ✅   |
| 移除 `not_fixed` 标签  |      ❌      |     ❌    |      ✅     |   ✅   |
| 发布 Release / 打 Tag |      ❌      |     ❌    |      ✅     |   ✅   |
| 修改分支保护规则、CI 配置     |      ❌      |     ❌    |      ❌     |   ✅   |
| 管理仓库 Secrets       |      ❌      |     ❌    |      ❌     |   ✅   |

> **合入权限的唯一出口是 Maintainer。** 任何情况下都不得绕过 PR 直接 push 到 `master`。

### 1.3 Maintainer 名单

| GitHub ID      | 所属组织   | 负责模块                                                             | 合入权限范围    |
| -------------- | ------ | ---------------------------------------------------------------- | --------- |
| [Keithwwa](https://github.com/Keithwwa) | AISBench | 全仓 | 全仓 |
| [Libotry](https://github.com/Libotry) | AISBench | 全仓  | 全仓 |
| [SJTUyh](https://github.com/SJTUyh) | AISBench | 全仓  | 全仓    |
| [GaoHuaZhang](https://github.com/AISBench/benchmark/pulls?q=is%3Apr+state%3Aclosed+author%3AGaoHuaZhang) | AISBench | 全仓 | 全仓 |
| [ivanbao9783](https://github.com/AISBench/benchmark/pulls?q=is%3Apr+state%3Aclosed+author%3Aivanbao9783) | AISBench | 全仓 | 全仓 |
| [jschen069](https://github.com/AISBench/benchmark/pulls?q=is%3Apr+state%3Aclosed+author%3Ajschen069) | AISBench | 全仓 | 全仓 |

### 1.4 Maintainer 的产生与退出

**提名条件**（满足任意三项）：

- 近 6 个月内有 ≥ 10 个已合入 PR；

- 近 6 个月内有 ≥ 60 条有效 Review 意见；

- 长期维护某一模块或某类数据集接入；

- 在社区答疑、Issue 分诊中持续活跃。

**流程**：由任一 Maintainer 在 Issue 中发起提名 → 公示 7 天 → 现有 Maintainer 投票，**≥ 2/3 赞成且无反对**即通过 → 更新本文件 1.3/1.4 表格并提交 PR。

**退出**：连续 3 个月无社区活动、或主动请辞的 Maintainer ；出现严重违规（如绕过流水线强行合入、泄露 Secrets）的，由 Owner 撤销权限。

***

## 2. 代码合入规则

### 2.1 合入总览

一个 PR 从提交到合入，必须依次通过**四道关卡**。任何一道失败，GitHub 分支保护都会拒绝合入。

```mermaid
flowchart LR
    A["提交 PR<br/>填写模板"] --> B["Auto Label PR<br/>自动打类型标签"]
    B --> C{"关卡一<br/>PR Quality Gate<br/>五项质量检查"}
    C -- 失败 --> X1["打红色失败标签<br/>禁止合入"]
    X1 --> A
    C -- 通过 --> D{"关卡二<br/>run_ut_on_pr<br/>单元测试 + 覆盖率"}
    D -- 失败 --> X2["测试或覆盖率不达标<br/>禁止合入"]
    X2 --> A
    D -- 通过 --> E{"关卡三<br/>run_smoke_framework_daily<br/>冒烟测试"}
    E -- 失败 --> X3["冒烟用例失败<br/>禁止合入"]
    X3 --> A
    E -- 通过 --> F{"关卡四<br/>Maintainer Review<br/>≥1 人 Approve"}
    F -- Request Changes --> A
    F -- Approve --> G["Maintainer 合入 master"]
```

### 2.2 关卡一：PR 质量检测流水线（PR Quality Gate）

> 配置文件：[`.github/workflows/pr_quality_check.yml`](https://github.com/AISBench/benchmark/blob/master/.github/workflows/pr_quality_check.yml)
> Workflow 名称：`PR Quality Check (PR 合入质量看护)`
> Job 名称（即 Required Status Check 名）：**`PR Quality Gate`**

这是 AISBench 合入规则的**核心强制门禁**。它由一个 `actions/github-script` Job 组成，通过 GraphQL 一次性拉取 PR 的新增行数、描述正文、标签、关联 Issue、Review 记录与检视意见闭环状态，执行五项检查。

#### 五项检查明细

| # | 检查项                         | 失败标签            | 判定规则                                                                     | 如何整改                                   |
| - | --------------------------- | --------------- | ------------------------------------------------------------------------ | -------------------------------------- |
| 1 | **超大 PR**                   | `large_pr`      | PR 新增行数 `additions > 1000`                                               | 将 PR 拆分为多个独立、可单独评审的小 PR                |
| 2 | **必须关联 Issue**              | `no_issue`      | `closingIssuesReferences` 为 0 **且** PR 描述中不含 `#123` / `issues/123` 形式的引用 | 在描述中写 `Fixes #123` 或 `Relates to #123` |
| 3 | **必须有检视意见**                 | `no_review`     | 不存在任何状态为 `APPROVED` / `CHANGES_REQUESTED` / `COMMENTED` 的已提交 Review      | 邀请至少一位 Reviewer 提交正式 Review            |
| 4 | **检视意见必须闭环**                | `review_opened` | 存在 `isResolved == false` 的 reviewThread                                  | 逐条回复并 Resolve 全部行内检视意见                 |
| 5 | **feature / bugfix 必须带 UT** | `no_UT`         | 含 `feature` 标签，**或**含 `bugfix` 标签且新增行数 > 50，但 `tests/UT/` 下无任何文件新增或修改    | 在 `tests/UT/` 对应目录补充单元测试               |

**关于检查 5 的豁免范围**：`docs`、`ci/cd`、`refactor`、`perf`、`dependency`、`test-cases`、`other` 类型的 PR，以及新增 ≤ 50 行的 `bugfix` PR，**不强制**要求 UT 变更，该检查自动跳过。

#### 失败与通过的表现

- **任一项失败**：Workflow 在 PR 下自动评论「🚫 PR 合入质量检查未通过，PR 已被禁止合入」并列出全部失败项与整改建议，同时给 PR 打上对应的红色标签（色值 `d73a4a`），最后调用 `core.setFailed()` 使 `PR Quality Gate` 这个 status check 变为 failure。

- **全部通过**：Workflow 在 PR 下评论「✅ PR 合入质量五项检查全部通过，允许合入。」，并自动移除历史遗留的失败标签。

> ⚠️ 检查项与标签是**幂等自维护**的：整改后重新推送，通过的项对应的失败标签会被自动摘除，无需人工清理。

#### 触发时机

| 触发方式 | 事件                                 | 说明                                      |
| ---- | ---------------------------------- | --------------------------------------- |
| 自动   | `pull_request_target: opened`      | PR 创建时                                  |
| 自动   | `pull_request_target: synchronize` | PR 推送新 commit 时                         |
| 手动   | `issue_comment: created`           | 在 PR 下评论 `/pr_check` 或 `/pr_check <说明>` |
| 手动   | `workflow_dispatch`                | Owner 在 Actions 页面手动触发，用于回溯校验           |

> 该 Workflow 刻意使用 `pull_request_target` 而非 `pull_request`，**目的就是要拦截来自 fork 仓库的 PR**。无论 PR 来自内部还是 fork，检查一律执行。fork PR 上写标签可能因 Token 只读而 403，此时静默忽略——status check 仍会正常失败，合入照样被阻断。

#### 管理员必做：开启分支保护

流水线本身只负责「报告失败」，**真正阻断合入依赖分支保护规则**。Owner 必须在 `Settings → Branches` 中完成配置：

1. 为 `master` 添加 Branch protection rule；
2. 勾选 **Require status checks to pass before merging**；
3. 勾选 **Require branches to be up to date before merging**；
4. 在 Required status checks 中加入：`PR Quality Gate`、`pr_run_test`、`run_smoke_test_cases`；
5. 勾选 **Require a pull request before merging**，并将 Required approvals 设为 ≥ 1；
6. 勾选 **Do not allow bypassing the above settings**（含管理员）。

配置完成后即可达到「无论如何都不允许合入不合规 PR」的效果。

### 2.3 关卡二：单元测试流水线（run\_ut\_on\_pr）

> 配置文件：[`.github/workflows/run-ut-on-pr-py.yml`](https://github.com/AISBench/benchmark/blob/master/.github/workflows/run-ut-on-pr-py.yml)

| 项目     | 配置                                            |
| ------ | --------------------------------------------- |
| Job 名  | `pr_run_test`                                 |
| 触发路径   | `ais_bench/**`、`tests/**`、`plugins/**`        |
| 其他触发   | 每日 `0 1 * * *` 定时、`workflow_dispatch`         |
| Runner | `[self-hosted, Linux, run]`                   |
| 超时     | 20 分钟                                         |
| Python | 3.10.12                                       |
| 并发     | 同分支新推送自动取消进行中的旧任务（`cancel-in-progress: true`） |

**执行内容**：安装主包与 `requirements/api.txt`、`extra.txt`、`datasets/bfcl_dependencies.txt`、`datasets/geometry3k.txt`，并安装 `plugins/prefix_cache`；随后运行：

```bash
python3 tests/run_tests.py tests/UT -p 16
python3 tests/run_tests.py plugins/prefix_cache/tests \
  --source-dirs plugins/prefix_cache/ais_bench_prefix_cache \
  --output test_reports/prefix_cache
```

**质量门禁**（主包与 prefix\_cache 插件**各自独立**校验，任一不达标即失败）：

| 门禁项                   | 阈值        | 校验方式                  |
| --------------------- | --------- | --------------------- |
| `test_summary.txt` 存在 | 必须存在      | 文件不存在直接 `exit 1`      |
| 失败用例数                 | **必须为 0** | `grep -q "Failed: 0"` |
| Total coverage        | **≥ 80%** | 解析 summary 中的百分比      |
| Line coverage         | **≥ 80%** | 解析 summary 中的百分比      |
| Branch coverage       | **≥ 60%** | 解析 summary 中的百分比      |

> 覆盖率配置见 [`.coveragerc`](https://github.com/AISBench/benchmark/blob/master/.coveragerc)，报告输出至 `test_reports/`（HTML / XML / JSON / Terminal 四种格式）。`pragma: no cover`、`def __repr__`、`if __name__ == '__main__':`、`@abstractmethod` 等已在排除列表中。

**提 PR 前请务必在本地跑通同样的命令：**

```bash
# 全量 UT（与 CI 一致，16 进程）
python tests/run_tests.py tests/UT -p 16

# 只跑受影响的目录（更快）
python tests/run_tests.py tests/UT/models -p 8

# 单独调试某个用例
pytest tests/UT/test_example.py -v
```

### 2.4 关卡三：冒烟测试流水线（run\_smoke\_framework\_daily）

> 配置文件：[`.github/workflows/run_smoke_test_pr_and_daily.yml`](https://github.com/AISBench/benchmark/blob/master/.github/workflows/run_smoke_test_pr_and_daily.yml)

| 项目          | 配置                                                                  |
| ----------- | ------------------------------------------------------------------- |
| Job 名       | `run_smoke_test_cases`                                              |
| 触发路径        | `ais_bench/benchmark/**`、`smoke_tests/**`、`plugins/prefix_cache/**` |
| 其他触发        | 每日 `0 2 * * *` 定时、`workflow_dispatch`                               |
| Environment | `smoke-test-approval`（**需要人工审批后才执行**）                               |
| Runner      | `[self-hosted, Linux, smoke]`                                       |
| 超时          | 30 分钟                                                               |

执行 `bash smoke_tests/scripts/run_steps.sh -t short`，随后检查 `smoke_tests/RunWorkspace/<最新目录>/failed_case_logs/` 是否存在。结果打包为 `smoke_test_results` artifact，保留 7 天。

**失败判定**：测试脚本执行失败，**或** `failed_case_logs/` 目录非空，Job 均置为失败。

> 由于该 Job 绑定了 `smoke-test-approval` environment，来自 fork 的 PR 需要 Maintainer 在 Actions 页面手动批准后才会真正运行。请 Maintainer 及时处理待审批任务，避免阻塞贡献者。

### 2.5 Issue 内容质量看护（AI）

> 配置文件：[`.github/workflows/ai_issue_content_check.yml`](https://github.com/AISBench/benchmark/blob/master/.github/workflows/ai_issue_content_check.yml)、[`.github/scripts/check_issue_content.py`](https://github.com/AISBench/benchmark/blob/master/.github/scripts/check_issue_content.py)

Issue 提交后会由 Gemini（`gemini-2.5-flash`，`temperature=0.3`）自动校验内容完整性，并打上 `content_check_passed` 或 `content_check_failed` 标签。

**这不是 PR 合入门禁，但** **`content_check_failed`** **的 Issue 会被 Maintainer 优先要求补全，关联此类 Issue 的 PR 可能被打回。**

| 触发方式                      | 说明                   |
| ------------------------- | -------------------- |
| `issues: opened / edited` | 新建或编辑 Issue 时自动校验    |
| 评论 `@issue_checker`       | 在 Issue 下评论，手动触发重新校验 |

### 2.6 合入前置条件清单

Maintainer 点击 Merge 前，请逐项确认：

- [ ] `PR Quality Gate` status check 为 ✅，且 PR 上无 `large_pr` / `no_issue` / `no_review` / `review_opened` / `no_UT` 任一红色标签

- [ ] `pr_run_test` status check 为 ✅（UT 全过、覆盖率达标）

- [ ] `run_smoke_test_cases` status check 为 ✅（若被路径触发）

- [ ] PR 标题符合 `[type][scope]<subject>` 规范

- [ ] PR 描述已完整填写模板，且勾选了正确的 **PR Type**（自动打标签依赖它）

- [ ] 所有 commit 均带 `Signed-off-by`（DCO）

- [ ] 至少 1 位 Maintainer 已 Approve；涉及多模块的，相关 Module Owner 均已 Approve

- [ ] 所有行内检视意见已 Resolve

- [ ] 若为 Breaking Change，已按[第 8 节](#8-重大变更breaking-change流程)完成提前讨论与 CHANGELOG 更新

- [ ] 分支已与 `master` 同步，无冲突

### 2.7 禁止事项

- ❌ 直接向 `master` push 代码

- ❌ 使用 Admin 权限 **force merge** 绕过失败的门禁

- ❌ 自行 Resolve 他人提出的检视意见（应由提出者或 Maintainer Resolve）

- ❌ 通过删减测试用例、放宽 `.coveragerc` 排除规则来「凑」覆盖率

- ❌ 在一个 PR 中混杂多个不相关的变更（请拆分）

- ❌ 关闭带有 `not_fixed` 标签的 Issue（详见 [4.5](#45-issue-关闭保护)）

***

## 3. PR 提交模板

### 3.1 PR 标题规范

统一格式：

```text
[type][scope]<subject>
```

| Type           | 含义                       |
| -------------- | -------------------------- |
| `[feat]`       | 新功能                     |
| `[fix]`        | Bug 修复                   |
| `[docs]`       | 文档更新                   |
| `[style]`      | 代码格式调整（不影响功能） |
| `[refactor]`   | 代码重构                   |
| `[test]`       | 测试相关                   |
| `[ci/cd]`      | CI/CD相关改动              |
| `[perf]`       | 性能优化                   |
| `[dependency]` | 依赖更新                   |

`scope` 可选，常用值：`models`、`datasets`、`inferencer`、`evaluator`、`calculators`、`cli`、`configs`、`plugins`、`docs`、`ci`。

**示例：**

```text
[feat][models] 添加 MindIE 流式推理后端支持
[fix][datasets] 修复 MBPP pass@k 计算的 task_id 聚合错误
[docs][readme] 更新 Python 版本要求说明
[test][calculators] 补充吞吐率计算器单元测试
[perf][inferencer] 优化多进程 + 协程调度的并发能力
```

### 3.2 完整 PR 模板

> 对应文件：[`.github/pull_request_template.md`](https://github.com/AISBench/benchmark/blob/master/.github/pull_request_template.md)
> 创建 PR 时会自动带出，请**如实填写，不要删除章节**。

```markdown
Thanks for your contribution; we appreciate it a lot. The following instructions will
make your pull request healthier and help you get feedback more easily. If you do not
understand some items, don't worry, just make the pull request and seek help from maintainers.

感谢您的贡献，我们非常重视。以下说明将使您的拉取请求更健康，更易于获得反馈。
如果您不理解某些项目，请不要担心，只需提交拉取请求并从维护人员那里寻求帮助即可。

**PR Type / PR类型**

- [ ] Feature（功能新增）
- [ ] Bugfix（Bug 修复）
- [ ] Docs（文档更新）
- [ ] CI/CD（持续集成/持续部署）
- [ ] Refactor（代码重构）
- [ ] Perf（性能优化）
- [ ] Dependency（依赖项更新）
- [ ] Test-Cases（测试用例更新）
- [ ] Other（其他）

**Related Issue | 关联 Issue**

Fixes #(issue ID / issue 编号) / Relates to #(issue ID / issue 编号)

## 🔍 Motivation / 变更动机

Please describe the motivation of this PR and the goal you want to achieve through this PR.
请描述您的拉取请求的动机和您希望通过此拉取请求实现的目标。

## 📝 Modification / 修改内容

Please briefly describe what modification is made in this PR.
请简要描述此拉取请求中进行的修改。

## 📐 Associated Test Results / 关联测试结果

Please provide links to the related test results, such as CI pipelines, test reports, etc.
请提供相关测试结果的链接，例如 CI 管道、测试报告等。

## ⚠️ BC-breaking (Optional) / 向后不兼容变更（可选）

Does the modification introduce changes that break the backward compatibility of the
downstream repositories? If so, please describe how it breaks the compatibility and how
the downstream projects should modify their code to keep compatibility with this PR.

是否引入了会破坏下游存储库向后兼容性的更改？如果是，请描述它如何破坏兼容性，
以及下游项目应该如何修改其代码以保持与此 PR 的兼容性。

## ⚠️ Performance degradation (Optional) / 性能下降（可选）

If the modification introduces performance degradation, please describe the impact of the
performance degradation and the expected performance improvement.

如果引入了性能下降，请描述性能下降的影响和预期的性能改进。

## 🌟 Use cases (Optional) / 使用案例（可选）

If this PR introduces a new feature, it is better to list some use cases here and update
the documentation.

如果此拉取请求引入了新功能，最好在此处列出一些用例并更新文档。

## ✅ Checklist / 检查列表

**Before PR**:

- [ ] Pre-commit or other linting tools are used to fix the potential lint issues.
      / 使用预提交或其他 linting 工具来修复潜在的 lint 问题。
- [ ] Bug fixes are fully covered by unit tests, the case that causes the bug should be
      added in the unit tests. / 修复的 Bug 已完全由单元测试覆盖，导致 Bug 的情况应在单元测试中添加。
- [ ] The modification is covered by complete unit tests. If not, please add more unit
      tests to ensure the correctness. / 此拉取请求中的修改已完全由单元测试覆盖。如果不是，请添加更多单元测试以确保正确性。
- [ ] All relevant documentation (API docs, docstrings, example tutorials) has been
      updated to reflect these changes. / 所有相关文档（API 文档、文档字符串、示例教程）已更新以反映这些更改。

**After PR**:

- [ ] If the modification has potential influence on downstream or other related projects,
      this PR should be tested with those projects. / 如果此拉取请求对下游或其他相关项目有潜在影响，应在那些项目中测试此 PR。
- [ ] CLA has been signed and all committers have signed the CLA in this PR.
      / CLA 已签署，且本 PR 中的所有提交者均已签署 CLA。

## 👥 Collaboration Info / 协作信息

- Suggested Reviewers / 建议审核人: @xxx
- Relevant Module Owners / 相关模块负责人: @xxx
- Other Collaboration Notes / 其他协作说明：

## 🌟 Useful CI Command / 实用的CI命令

|   Command / 命令   |   Introduction / 介绍  |
| ---- | ----- |
| `/gemini review` | 对当前拉取请求由 Gemini 执行代码审核。 |
| `/gemini summary` | 对当前拉取请求由 Gemini 提供摘要。 |
| `/gemini help` | 显示 Gemini 可用命令的列表。 |
| `/readthedocs build` | 触发 Read the Docs 构建当前 PR 的文档。 |
| `/pr_check` | 手动重新触发 PR 合入质量检查工作流（PR Quality Check）。 |
```

### 3.3 模板填写要点（与门禁的对应关系）

模板不是形式主义，**其中三处直接决定 PR 能否通过门禁**：

| 模板章节                 | 关联的门禁检查                                 | 注意事项                                                                        |
| -------------------- | --------------------------------------- | --------------------------------------------------------------------------- |
| **PR Type** 勾选框      | `Auto Label PR` 自动打标签 → 影响检查 5（`no_UT`） | 必须把 `- [ ]` 改成 `- [x]`。勾了 `Feature` 才会打 `feature` 标签，进而强制要求 `tests/UT/` 有变更 |
| **Related Issue**    | 检查 2（`no_issue`）                        | 必须出现 `#数字`，推荐 `Fixes #123`。只写文字描述而不带编号会失败                                   |
| **Checklist / 检视意见** | 检查 3、4（`no_review` / `review_opened`）   | Reviewer 的每条行内意见都要回复并 Resolve                                               |

### 3.4 已知问题：模板文案与自动打标签脚本不一致

`auto_label_pr.yml` 通过在 PR 描述中匹配 **完全相同的字符串** `- [x] <类型文案>` 来打标签。目前以下两项在模板与脚本中存在文案差异，会导致标签打不上：

| PR 模板中的文案           | `auto_label_pr.yml` 中期望的文案 | 结果                      |
| ------------------- | -------------------------- | ----------------------- |
| `CI/CD（持续集成/持续部署）`  | `CI/CD（流水线工程）`             | ❌ 无法自动打 `ci/cd` 标签      |
| `Dependency（依赖项更新）` | `Dependency（依赖更新）`         | ❌ 无法自动打 `dependency` 标签 |

其余 7 项（Feature、Bugfix、Docs、Refactor、Perf、Test-Cases、Other）文案一致，可正常打标签。

**建议**：提交 `[chore][ci]` PR 统一两侧文案。在修复前，若 PR 属于 CI/CD 或 Dependency 类型，请 Maintainer 手动补打标签。

***

## 4. Issue 提交方式

### 4.1 Issue 模板清单

> 目录：[`.github/ISSUE_TEMPLATE/`](https://github.com/AISBench/benchmark/tree/master/.github/ISSUE_TEMPLATE)

中英文模板**成对提供**，请按提问语言选择，这直接决定后续自动回复的语言。

| 模板文件               | 类型                     | 语言      | 自动打的标签                           |
| ------------------ | ---------------------- | ------- | -------------------------------- |
| `1_bug.yml`        | 🐛 Bug 反馈              | 中文      | `bug`                            |
| `2_consult.yml`    | 💬 咨询答疑                | 中文      | `question`                       |
| `3_doc.yml`        | 📃 文档问题                | 中文      | `documentation`、`Pending Update` |
| `4_feature.yml`    | 💡 功能建议                | 中文      | `enhancement`                    |
| `5_bug_en.yml`     | 🐛 Bug Report          | English | `bug`                            |
| `6_consult_en.yml` | 💬 Consultation        | English | `question`                       |
| `7_doc_en.yml`     | 📃 Documentation Issue | English | `documentation`、`Pending Update` |
| `8_feature_en.yml` | 💡 Feature Request     | English | `enhancement`                    |
| `9_roadmap.yml`    | 🗺️ Roadmap / 需求规划     | 中文      | `roadmap`                        |

### 4.2 各类型 Issue 必填章节

AI 内容校验会按 Issue 类型检查以下章节是否填写完整，缺失即打 `content_check_failed`：

| Issue 类型          | 必填章节（中文模板）                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| **Bug**           | 操作系统及版本 / 安装工具的 python 环境 / python 版本 / AISBench 工具版本 / AISBench 执行命令 / 模型配置文件或自定义配置文件内容 / 实际行为 |
| **Feature**       | 问题/痛点描述 / 建议方案 / 预期价值                                                                           |
| **Documentation** | 文档位置（可指定多个文档链接） / 当前内容描述 / 修改建议                                                                 |
| **Consult**       | 疑问描述                                                                                            |

**提 Bug 时请额外附带**：可复现步骤、预期行为与实际行为的对比、完整的错误日志或堆栈、以及相关依赖版本。信息越全，定位越快。

### 4.3 自动回复与自动指派

Issue 创建后会并行触发两个 Workflow：

| Workflow                  | 作用                |
| ------------------------- | ----------------- |
| `issue_auto_reply_cn.yml` | 标题含中文字符时，用中文自动回复  |
| `issue_auto_reply_en.yml` | 标题不含中文字符时，用英文自动回复 |

**语言判定逻辑**：`/[\u4e00-\u9fa5]/.test(issueTitle)` —— 只看**标题**是否含中文字符。因此请保证标题语言与正文一致，否则可能收到错误语言的自动回复。

**按标签的响应承诺与自动指派**：

| 标签              | 自动回复内容                              | 响应时效承诺 | 自动指派给                 |
| --------------- | ----------------------------------- | ------ | --------------------- |
| `bug`           | 排障指引：DeepWiki、历史 Issue 搜索、文档搜索、@维护者 | —      | —                     |
| `question`      | 同上                                  | —      | —                     |
| `enhancement`   | 功能建议已受理                             | 3 天内响应 | `@Keithwwa`、`@SJTUyh` |
| `documentation` | 文档问题已受理                             | 1 天内响应 | `@SJTUyh`             |
| 无匹配标签           | 通用欢迎语                               | —      | —                     |

> 多个标签同时存在时，优先级为 `bug` → `question` → `enhancement` → `documentation`。
> 自动指派名单硬编码在 Workflow 中，Maintainer 变动时需同步修改 `issue_auto_reply_cn.yml` 与 `issue_auto_reply_en.yml`。

### 4.4 重新触发内容校验

Issue 被判定为 `content_check_failed` 后，补全内容会有两种方式重新校验：

1. **直接编辑 Issue 正文** —— `issues: edited` 事件会自动重跑校验；
2. **在 Issue 下评论** **`@issue_checker`** —— 手动触发重新校验。

校验通过后，`content_check_failed` 会被自动移除并替换为 `content_check_passed`。

> 若 Issue 正文过长导致超出模型 token 上限，脚本会**默认判为 PASS** 并附上说明评论，此时请 Reviewer 人工复核。

### 4.5 Issue 关闭保护

> 配置文件：[`.github/workflows/prevent_issue_close.yml`](https://github.com/AISBench/benchmark/blob/master/.github/workflows/prevent_issue_close.yml)

带有 **`not_fixed`** 标签的 Issue **不允许被关闭**。一旦检测到关闭动作，Workflow 会立即将其重新打开，并自动评论：

> ⚠️ **此 Issue 无法关闭**
> 该 Issue 带有 `not_fixed` 标签，表示问题尚未完全解决。修复此问题的 PR 可能已经合入，请 @<提交者> 验证后移除 `not_fixed` 标签并手动关闭此 Issue。

**使用约定**：

- 修复 PR 已合入但**尚未验证生效**时，Maintainer 应给 Issue 打 `not_fixed`；

- Issue 提交者验证通过后，由 **Maintainer** 移除 `not_fixed` 标签，再关闭 Issue；

- 该机制确保「PR 合入」不等于「问题解决」，避免 Issue 被过早静默关闭。

### 4.6 Issue 与 PR 的关系

| 场景         | 要求                                                  |
| ---------- | --------------------------------------------------- |
| Bug 修复     | **必须**先有 Issue（PR 的 `no_issue` 检查会拦截无 Issue 关联的 PR） |
| 新功能 / 重大变更 | **必须**先创建 Issue 讨论并达成共识，再提 PR                       |
| 文档错别字、明显笔误 | 可直接提 PR，但仍需在描述中关联一个 Issue（可用 `[chore]` 类型的跟踪 Issue） |

***

## 5. 分支与提交规范

### 5.1 分支命名

```bash
git checkout -b feature/<简短功能名>     # 新功能
git checkout -b fix/<简短缺陷名>         # Bug 修复
git checkout -b docs/<简短文档名>        # 文档
git checkout -b refactor/<简短重构名>    # 重构
```

### 5.2 DCO 签名（强制）

AISBench 采用 [Developer Certificate of Origin (DCO)](https://developercertificate.org/)。**每个 commit 都必须带** **`Signed-off-by`** **行**，由 Maintainer 在 Review 时人工检查。

```bash
git commit -s -m "[feat][models] 添加新的模型后端支持"
```

`-s` 参数会自动追加：

```text
Signed-off-by: Your Name <your.email@example.com>
```

签署即表示确认：

1. 该贡献是您的原创作品，或您有权以开源许可证提交它；
2. 您同意该贡献在 Apache License 2.0 下发布。

**漏签的补救方式：**

```bash
# 只漏了最后一个 commit
git commit --amend -s --no-edit
git push --force-with-lease

# 漏了多个 commit（对整个分支补签）
git rebase --signoff master
git push --force-with-lease
```

### 5.3 Commit Message

- 与 PR 标题保持一致的 `[type][scope]<subject>` 格式；

- 一个 commit 只做一件逻辑上的事（Atomic Change）；

- 复杂变更在 body 中说明动机与取舍，不要只写「update」「fix」。

***

## 6. 开发环境与代码规范

### 6.1 环境要求

| 项目      | 要求                                               |
| ------- | ------------------------------------------------ |
| Python  | **仅支持 3.10 / 3.11 / 3.12**（不支持 ≤ 3.9，不兼容 ≥ 3.13） |
| 环境管理    | 推荐 Conda                                         |
| CI 基准版本 | 3.10.12（UT 流水线）                                  |

```bash
git clone https://github.com/AISBench/benchmark.git
cd benchmark/

conda create --name ais_bench_dev python=3.10 -y
conda activate ais_bench_dev

# 核心依赖
pip3 install -e ./ --use-pep517

# 可选依赖
pip3 install -r requirements/api.txt      # 服务化模型（vLLM / TGI / Triton / MindIE）
pip3 install -r requirements/extra.txt    # 附加功能
pip3 install -r requirements/datasets/bfcl_dependencies.txt --no-deps
```

> ⚠️ `bfcl_dependencies.txt` **必须**带 `--no-deps`：`bfcl_eval` 会自动安装 `pathlib`，而 Python 3.5+ 已内置该库，不加此参数会造成版本冲突。

### 6.2 代码风格

- 遵循 [PEP 8](https://www.python.org/dev/peps/pep-0008/)，缩进 4 空格，行长建议 ≤ 120 字符；

- 公共类与函数必须写 docstring，函数参数与返回值建议使用类型注解；

- 统一使用 `AISLogger` 打日志，异常统一使用 `ais_bench.benchmark.utils.logging.exceptions` 中的自定义异常类；

- 新增组件必须通过注册器接入：`@MODELS.register_module()`、`@LOAD_DATASET.register_module()`、`@ICL_EVALUATORS.register_module()`、`@ICL_INFERENCERS.register_module()`；

- 单一职责、DRY，复杂逻辑必须写注释。

```bash
# 格式化
black ais_bench/
isort ais_bench/

# 语法自检
python -m py_compile your_file.py
```

### 6.3 测试要求

| 要求   | 说明                                                |
| ---- | ------------------------------------------------- |
| 目录镜像 | `tests/UT/<模块>` 与 `ais_bench/benchmark/<模块>` 一一对应 |
| 命名   | 测试函数以 `test_` 前缀开头，推荐 `test_<功能>_<条件>()`          |
| 覆盖率  | 新增代码目标覆盖率 ≥ 80%，与 CI 门禁一致                         |
| 隔离性  | 每个用例独立，不依赖执行顺序                                    |
| 外部依赖 | API 调用、文件 IO、网络操作必须 Mock                          |
| 资源清理 | 用例结束须清理文件、进程与临时数据                                 |

`tests/run_tests.py` 中的 `TestRunner` 会根据测试目录**自动推断**覆盖率统计的源码目录：

```text
tests/UT/cli     → ais_bench/benchmark/cli
tests/UT/models  → ais_bench/benchmark/models
tests/UT         → ais_bench/benchmark（整包）
```

### 6.4 文档要求

| 目录                   | 语言      |
| -------------------- | ------- |
| `docs/source_zh_cn/` | 简体中文    |
| `docs/source_en/`    | English |

- 新增功能必须**同步更新中英双语文档**；

- 修改 API 必须同步更新对应文档说明；

- 新增数据集或模型配置必须提供 `README.md`；

- 所有代码示例必须完整可运行，所有链接必须有效；

- 可在 PR 下评论 `/readthedocs build` 触发文档构建预览。

***

## 7. Review 规范与响应时效

### 7.1 Reviewer 职责

- **及时响应**：收到 Review 请求后尽快处理，提供建设性反馈；

- **友好沟通**：以专业、友善的方式表达，对事不对人；

- **解释原因**：说明「为什么需要改」，帮助贡献者理解而非单纯下指令；

- **认可贡献**：对优秀贡献明确肯定，鼓励持续参与。

**Review 关注维度**：功能正确性、代码质量与可维护性、测试覆盖充分性、文档完整性、性能影响、向后兼容性。

### 7.2 Contributor 职责

- **保持 PR 规模适中**：新增代码控制在 1000 行以内（超出的 PR 会被 `large_pr` 拦截）；

- **积极响应**：及时回复检视意见并修改；

- **闭环所有意见**：每条行内 thread 都需 Resolve，否则 `review_opened` 会阻断合入；

- **保持礼貌**：将 Review 视为学习机会。

### 7.3 建议响应时效（SLA）

| 事项                             | 建议时效                             | 责任方                       |
| ------------------------------ | -------------------------------- | ------------------------- |
| Issue 首次响应（`bug` / `question`） | 3 个工作日                           | Maintainer                |
| Issue 首次响应（`enhancement`）      | 3 天（自动回复中已承诺）                    | `@Keithwwa`、`@SJTUyh`     |
| Issue 首次响应（`documentation`）    | 1 天（自动回复中已承诺）                    | `@SJTUyh`                 |
| PR 首次 Review                   | 5 个工作日                           | Module Owner / Maintainer |
| Review 意见修改后复审                 | 3 个工作日                           | 原 Reviewer                |
| 冒烟测试 environment 审批            | 1 个工作日                           | Maintainer                |
| 贡献者回复 Review 意见                | 7 天（超期 Maintainer 可 ping 或关闭 PR） | Contributor               |

***

## 8. 重大变更（Breaking Change）流程

**判定标准**：架构性变更且新增代码 **> 1000 行**（不含数据 / 配置 / 测试），或属于以下任一情形：

- API 接口变更

- 配置文件格式变更

- 默认行为变更

- 移除已弃用的功能

**必须完成的五个步骤：**

| # | 步骤       | 要求                                          |
| - | -------- | ------------------------------------------- |
| 1 | **提前讨论** | 在 GitHub Issues 中创建讨论，说明变更原因与影响范围，达成共识后再动代码 |
| 2 | **向后兼容** | 尽量保持兼容；确实无法兼容时，必须提供迁移指南                     |
| 3 | **文档更新** | 更新所有相关文档（中英双语）                              |
| 4 | **测试覆盖** | 确保充分的测试覆盖，通过 UT 门禁                          |
| 5 | **版本说明** | 在 CHANGELOG 中详细记录变更内容                       |

> 注意： < 1000 行的 Breaking Change 可通过 `large_pr` 检查；**超过 1000 行必须拆分**，或在 Issue 中说明拆分不可行的理由并由 Maintainer 特批（特批需 2 名 Maintainer 同意，并在 PR 中留痕）。

***

## 附录 A：CI 命令速查

在 Issue 或 PR 下评论以下命令即可触发对应能力：

| 命令                   | 作用                                    | 适用位置     |
| -------------------- | ------------------------------------- | -------- |
| `/pr_check`          | 手动重新触发 **PR 合入质量检查**（PR Quality Gate） | PR 评论    |
| `/pr_check <说明>`     | 同上，可附带说明文字                            | PR 评论    |
| `/gemini review`     | 由 Gemini 对 PR 当前状态执行代码审核              | PR 评论    |
| `/gemini summary`    | 由 Gemini 生成 PR 当前状态的摘要                | PR 评论    |
| `/gemini help`       | 列出 Gemini 可用命令                        | PR 评论    |
| `/readthedocs build` | 触发 Read the Docs 构建当前 PR 的文档          | PR 评论    |
| `@issue_checker`     | 手动重新触发 Issue 内容 AI 校验                 | Issue 评论 |

**本地自检命令：**

```bash
# 安装测试依赖
pip3 install pytest pytest-cov pytest-xdist

# 与 CI 完全一致的全量 UT（16 进程）
python3 tests/run_tests.py tests/UT -p 16

# 指定并发数
python3 tests/run_tests.py tests/UT -p 4

# 插件测试
python3 tests/run_tests.py plugins/prefix_cache/tests \
  --source-dirs plugins/prefix_cache/ais_bench_prefix_cache \
  --output test_reports/prefix_cache

# 冒烟测试
bash smoke_tests/scripts/run_steps.sh -t short

# 单个用例调试
pytest tests/UT/test_example.py -v

# 覆盖率报告（HTML）
# 生成于 test_reports/htmlcov/index.html
```

***

## 附录 B：标签体系

### B.1 PR 类型标签（由 `auto_label_pr.yml` 自动打）

| 标签           | 来源（PR 模板勾选项）                                                 |
| ------------ | ------------------------------------------------------------ |
| `feature`    | `- [x] Feature（功能新增）`                                        |
| `bugfix`     | `- [x] Bugfix（Bug 修复）`                                       |
| `docs`       | `- [x] Docs（文档更新）`                                           |
| `ci/cd`      | `- [x] CI/CD（流水线工程）` ⚠️ 见 [3.4](#34-已知问题模板文案与自动打标签脚本不一致)     |
| `refactor`   | `- [x] Refactor（代码重构）`                                       |
| `perf`       | `- [x] Perf（性能优化）`                                           |
| `dependency` | `- [x] Dependency（依赖更新）` ⚠️ 见 [3.4](#34-已知问题模板文案与自动打标签脚本不一致) |
| `test-cases` | `- [x] Test-Cases（测试用例更新）`                                   |
| `other`      | `- [x] Other（其他）`                                            |

### B.2 质量门禁失败标签（红色 `d73a4a`，由 `pr_quality_check.yml` 自动维护）

| 标签              | 含义                                               |
| --------------- | ------------------------------------------------ |
| `large_pr`      | PR 新增代码超过 1000 行，建议拆分为更小的 PR                     |
| `no_issue`      | PR 未关联任何 Issue，合入前必须关联 Issue                     |
| `no_review`     | PR 未包含任何检视意见，合入前必须包含检视意见                         |
| `review_opened` | PR 中存在未闭环的检视意见，所有检视意见必须闭环后才能合入                   |
| `no_UT`         | feature / bugfix 类型 PR 缺少 `tests/UT` 下的单元测试新增或修改 |

### B.3 Issue 标签

| 标签                     | 含义                | 打标签方                         |
| ---------------------- | ----------------- | ---------------------------- |
| `bug`                  | 缺陷                | Issue 模板                     |
| `question`             | 咨询答疑              | Issue 模板                     |
| `enhancement`          | 功能建议              | Issue 模板                     |
| `documentation`        | 文档问题              | Issue 模板                     |
| `Pending Update`       | 文档待更新             | Issue 模板                     |
| `roadmap`              | 需求规划              | Issue 模板                     |
| `content_check_passed` | AI 校验：内容完整        | `ai_issue_content_check.yml` |
| `content_check_failed` | AI 校验：内容不完整，需补全   | `ai_issue_content_check.yml` |
| `not_fixed`            | 问题尚未验证解决，**禁止关闭** | Maintainer                   |

***

## 附录 C：管理员配置清单

Owner 在初始化或交接仓库时，请确认以下配置：

### C.1 分支保护（Settings → Branches）

对 `master` 分支启用保护规则：

- ✅ Require a pull request before merging（Required approvals ≥ 1）

- ✅ Require status checks to pass before merging

- ✅ Require branches to be up to date before merging

- ✅ Required status checks：`PR Quality Gate`、`pr_run_test`、`run_smoke_test_cases`

- ✅ Do not allow bypassing the above settings

- ✅ Do not allow force pushes / Do not allow deletions

### C.2 Secrets（Settings → Secrets and variables → Actions）

| Secret                               | 用途             | 使用者                          |
| ------------------------------------ | -------------- | ---------------------------- |
| `GEMINI_API_KEY`（或 `GOOGLE_API_KEY`） | Issue 内容 AI 校验 | `ai_issue_content_check.yml` |
| `GITHUB_TOKEN`                       | GitHub API 操作  | Actions 自动提供，无需配置            |

### C.3 Environments

| Environment           | 用途         | 建议配置                                |
| --------------------- | ---------- | ----------------------------------- |
| `smoke-test-approval` | 冒烟测试人工审批闸门 | Required reviewers 设为 Maintainer 团队 |

### C.4 Self-hosted Runner

| Runner 标签                     | 服务的 Workflow                            |
| ----------------------------- | --------------------------------------- |
| `[self-hosted, Linux, run]`   | `run-ut-on-pr-py.yml`（需 Python 3.10.12） |
| `[self-hosted, Linux, smoke]` | `run_smoke_test_pr_and_daily.yml`       |

### C.5 Labels

首次运行时 `pr_quality_check.yml` 会自动创建 5 个红色失败标签，无需手工预建。其余标签建议按[附录 B](#附录-b标签体系)预先创建，保证颜色与描述统一。


> 本规则的修订同样需要走 PR 流程：提交 `[docs][governance]` 类型 PR → 社区公示 7 天 → ≥ 2/3 Maintainer 赞成 → 合入。

