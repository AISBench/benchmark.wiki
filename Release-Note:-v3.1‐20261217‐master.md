
> Diff range: `v3.1-20261013-master..v3.1-20261217-master`

## English Version

## 🌟 Highlights

1. **AgentX Weka Trace Offline Performance Evaluation + Prebuilt AgentX Multi-arch Images**: Integrates `agentx-harness==1.0.13` and provides `--mode agentx` / `--mode agentx_raw`, with environment preflight, corpus provenance and sha256 verification, desensitized execution plan / manifest persistence, and `official_agentx` / `internal_only` / `smoke` / `invalid` comparison scopes; ships new `-agentx` multi-arch (amd64 + arm64) images for Ubuntu 24.04 / Python 3.12 and openEuler 24.03 / Python 3.11.
2. **Multi-Concurrency / Multi-Combination Performance Testing**: `--batch-size` and `--num-prompts` accept lists paired by position; one command expands multiple concurrency stages into independent tasks, writes `combos_manifest.json`, and produces `batch_perf_summary.csv` plus an offline `batch_perf_report.html`, with serial execution and cooldown by default.
3. **New Benchmarks & Agent Support**: Added VABench T2AV evaluation adapter (15 official metrics, 778-prompt standard set), Terminal-Bench 4.0 operational adapter (66 tasks, socket / dind modes), Harbor support for NL2RepoBench plus `dsh-minimal` / `openhands` agents, and AutomationBench configuration with unified Harbor results.
4. **Prefix Cache Enhancements**: Added MRCR dataset support for speculative reasoning and DSpark / vLLM speculative decoding metrics, optimized large-scenario planning, fixed Unicode truncation prompt construction, and preinstalled the `prefix_cache` plugin in Ubuntu / openEuler images.
5. **Response Anomaly Detection Enhancements**: Omits `origin_logprobs` from predictions when enabled and appends 12 anomaly metrics to summary reports, adapts to non-fast tokenizers, and fixes config injection loss and snapshot type misjudgment.
6. **Ascend LLM Agent Skills**: Added the self-contained `ascend-llm-deploy-eval` skill, modular Ascend LLM skills with a shared CLI, and an offline skill evaluation framework and suite.

---

## 🚀 New Features

### Benchmarks & Agent Support

* Benchmark: Added VABench text-to-audio-video (T2AV) evaluation adapter covering 15 official metrics on the 778-prompt standard set, with GPU scoring, normalized score reporting and report re-aggregation. ([#636](https://github.com/AISBench/benchmark/pull/636))
* Benchmark: Added Terminal-Bench 4.0 operational adapter documentation and support (66 tasks: 63 CPU + 3 GPU; socket / DooD and dind modes). ([#657](https://github.com/AISBench/benchmark/pull/657))
* Agent: Added NL2RepoBench dataset support and added `dsh-minimal` and `openhands` to the supported agent list under Harbor. ([#651](https://github.com/AISBench/benchmark/pull/651))
* Benchmark: Added AutomationBench configuration with unified Harbor result reporting. ([#639](https://github.com/AISBench/benchmark/pull/639))

### Features

* Feature: AgentX Weka Trace offline dataset performance evaluation with `--mode agentx` / `--mode agentx_raw`, `agentx-harness==1.0.13`, environment preflight, corpus traceability (`full` / `256k` variants, sha256), desensitized execution plan and manifest persistence, and `official_agentx` / `internal_only` / `smoke` / `invalid` scopes. ([#675](https://github.com/AISBench/benchmark/pull/675))
* Feature: Multi-concurrency / multi-combination performance testing with list-valued `--batch-size` / `--num-prompts`, per-stage task outputs, `combos_manifest.json`, `batch_perf_summary.csv` and offline `batch_perf_report.html`. ([#633](https://github.com/AISBench/benchmark/pull/633))
* Feature: Prefix Cache now supports the MRCR dataset for speculative reasoning and parses DSpark / vLLM speculative decoding metrics (`spec_decode_num_*`, acceptance rate, mean acceptance length, efficiency). ([#664](https://github.com/AISBench/benchmark/pull/664))
* Feature: Added self-contained Ascend deployment evaluation agent skill for Ascend model deployment and performance testing. ([#641](https://github.com/AISBench/benchmark/pull/641))
* Feature: Added modular Ascend LLM agent skills and shared Python CLI for deployment and evaluation workflows. ([#666](https://github.com/AISBench/benchmark/pull/666))
* Feature: Added Agent / developer skills: PR checklist ([#656](https://github.com/AISBench/benchmark/pull/656)), CI failure triage ([#659](https://github.com/AISBench/benchmark/pull/659)), client API compatibility check ([#660](https://github.com/AISBench/benchmark/pull/660)), AISBench development workflow orchestration `devflow` ([#669](https://github.com/AISBench/benchmark/pull/669)), and evidence-driven code review ([#693](https://github.com/AISBench/benchmark/pull/693)).

---

## 🐛 Bug Fixes

* Fix: Fixed Harbor task reward metrics calculation. ([#606](https://github.com/AISBench/benchmark/pull/606))
* Fix: When response anomaly detection is enabled, omit `origin_logprobs` from prediction outputs and append 12 anomaly metrics to summary reports. ([#663](https://github.com/AISBench/benchmark/pull/663))
* Fix: Adapted response anomaly detection to non-fast tokenizer scenarios. ([#714](https://github.com/AISBench/benchmark/pull/714))
* Fix: Fixed response anomaly config injection loss when `generation_kwargs` is omitted and fixed model `type` snapshot misjudgment. ([#766](https://github.com/AISBench/benchmark/pull/766))
* Fix: Updated MMLU chat prompt text postprocessor import. ([#653](https://github.com/AISBench/benchmark/pull/653))
* Fix: GPQA answer choices with a leading dollar sign are now accepted. ([#717](https://github.com/AISBench/benchmark/pull/717))
* Fix: Fixed IFBench package dependency / packaging issue. ([#648](https://github.com/AISBench/benchmark/pull/648))
* Fix: Skip `host_ip` / `host_port` validation when a custom `url` is provided. ([#614](https://github.com/AISBench/benchmark/pull/614))
* Fix: Fixed Prefix Cache prompt construction failure caused by Unicode truncation. ([#721](https://github.com/AISBench/benchmark/pull/721))
* Fix: Fixed same-abbr dataset records being overwritten in single-stage sweep runs. ([#722](https://github.com/AISBench/benchmark/pull/722))
* Fix: Fixed relative path resolution for custom datasets. ([#743](https://github.com/AISBench/benchmark/pull/743))
* Fix: Fixed `import copy` leakage into dumped config under mmengine lazy import. ([#745](https://github.com/AISBench/benchmark/pull/745))
* Fix: Fixed AgentX image compilation failure. ([#684](https://github.com/AISBench/benchmark/pull/684))

---

## ⚙️ Optimizations and Refactoring

* Optimize: Optimized Prefix Cache planning for large scenarios. ([#596](https://github.com/AISBench/benchmark/pull/596))
* Refactor: Extracted batch performance report presentation helpers. ([#702](https://github.com/AISBench/benchmark/pull/702))
* Refactor: Separated herding CLI from the herding selection workflow. ([#701](https://github.com/AISBench/benchmark/pull/701))
* Refactor: Merged duplicated streaming emission and request parameter extraction logic in the infer/serve simulator. ([#748](https://github.com/AISBench/benchmark/pull/748))
* Refactor: Extracted response anomaly configuration logic into an independent module. ([#756](https://github.com/AISBench/benchmark/pull/756))

---

## 🏗️ Infrastructure Refactoring

* Infrastructure: Pinned `filelock<3.30.0` to fix HumanEval multiprocessing fork error. ([#668](https://github.com/AISBench/benchmark/pull/668))
* Infrastructure: Installed the `prefix_cache` plugin in Ubuntu and openEuler base images. ([#747](https://github.com/AISBench/benchmark/pull/747))
* Infrastructure: Added AgentX image variant build / multi-arch manifest / OBS upload support and fixed image compilation issues. ([#675](https://github.com/AISBench/benchmark/pull/675)) ([#684](https://github.com/AISBench/benchmark/pull/684))

---

## 🔄 CI/CD Optimizations

* CI/CD: Enforced issue and PR template compliance; issues / PRs bypassing templates are detected and handled automatically. ([#673](https://github.com/AISBench/benchmark/pull/673))
* CI/CD: Updated issue templates and fixed issue template order / display issues. ([#599](https://github.com/AISBench/benchmark/pull/599)) ([#601](https://github.com/AISBench/benchmark/pull/601))
* CI/CD: Run unit tests by changed paths and gate PR coverage incrementally with a path-to-test selection map and `diff-cover`. ([#727](https://github.com/AISBench/benchmark/pull/727))
* CI/CD: Optimized the smoke-test framework to reduce repeated installs / scheduling waits and harden process cleanup. ([#718](https://github.com/AISBench/benchmark/pull/718))

---

## 📚 Documentation

* Docs: Added contribution guide. ([#594](https://github.com/AISBench/benchmark/pull/594))
* Docs: Removed an inaccessible link from `docker/OVERVIEW_en.md`. ([#595](https://github.com/AISBench/benchmark/pull/595))
* Docs: Added `AGENTS.md` skill navigation. ([#686](https://github.com/AISBench/benchmark/pull/686))
* Docs: Aligned bilingual tutorials and fixed documentation links and paths. ([#735](https://github.com/AISBench/benchmark/pull/735))
* Docs: Aligned VABench official data preparation script paths. ([#753](https://github.com/AISBench/benchmark/pull/753))
* Docs: Added documentation for AgentX ([#675](https://github.com/AISBench/benchmark/pull/675)), multi-concurrency performance testing ([#633](https://github.com/AISBench/benchmark/pull/633)), VABench ([#636](https://github.com/AISBench/benchmark/pull/636)), Terminal-Bench 4.0 ([#657](https://github.com/AISBench/benchmark/pull/657)), NL2RepoBench / dsh-minimal / openhands and AutomationBench ([#651](https://github.com/AISBench/benchmark/pull/651), [#639](https://github.com/AISBench/benchmark/pull/639)).

---

## ✅ Tests

* Test: Added skill evaluation suite and offline evaluation framework for `ascend-llm-deploy-eval`. ([#670](https://github.com/AISBench/benchmark/pull/670))
* Test: Added UT for performance artifact publishing and reading in summarizers. ([#694](https://github.com/AISBench/benchmark/pull/694))
* Test: Added UT for LLM I/O replay task. ([#695](https://github.com/AISBench/benchmark/pull/695))
* Test: Added UT for AgentX pre-start validation and watchdog. ([#696](https://github.com/AISBench/benchmark/pull/696))
* Test: Added UT for Prefix Cache runtime client, multimodal and inferencer. ([#738](https://github.com/AISBench/benchmark/pull/738))
* Test: Fixed legacy UT after the herding CLI refactor. ([#740](https://github.com/AISBench/benchmark/pull/740))
* Test: Added FewCLUE dataset UT. ([#754](https://github.com/AISBench/benchmark/pull/754))
* Test: Added Prefix Cache cold / warmup smoke cases and simulator prefix cache support. ([#731](https://github.com/AISBench/benchmark/pull/731))

---

## 📦 Docker Images For This Release

## Agent Runtime Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-ubuntu24.04-py312](https://github.com/orgs/AISBench/packages/container/agent-runtime?tag=v3.1-20261217-master-ubuntu24.04-py312)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/agent_time/ais_bench_agent_runtime_image_v3.1-20261217-master-ubuntu24.04-py312-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/agent_time/ais_bench_agent_runtime_image_v3.1-20261217-master-ubuntu24.04-py312-x86_64.tar.gz) | aarch64: 3.31 GB <br>x86_64: 3.55 GB | aarch64: 934.35 MB <br>x86_64: 1014.24 MB |

[👉 **Click Here For Agent Runtime Docker Images Usage Guidance**](https://github.com/AISBench/benchmark/blob/master/docker/agent_runtime/USAGE.md)

## AgentX Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-ubuntu24.04-py312-agentx](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu24.04-py312-agentx)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-agentx-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-agentx-x86_64.tar.gz) | aarch64: 4.36 GB <br>x86_64: 4.49 GB | aarch64: 1.21 GB <br>x86_64: 1.25 GB |
|[v3.1-20261217-master-openeuler24.03-py311-agentx](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler24.03-py311-agentx)| 3.11 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-agentx-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-agentx-x86_64.tar.gz) | aarch64: 4.68 GB <br>x86_64: 4.89 GB | aarch64: 1.28 GB <br>x86_64: 1.34 GB |

Multi-arch image digests:

- `ghcr.io/aisbench/aisbench_benchmark:v3.1-20261217-master-ubuntu24.04-py312-agentx`
  digest: `sha256:42a2a2249ff4b09e8eb10955caadb61f71bc4ba98e67f6073d2f6c3d6d4aa897`
- `ghcr.io/aisbench/aisbench_benchmark:v3.1-20261217-master-openeuler24.03-py311-agentx`
  digest: `sha256:665f7d4960005405e218465070eba7911880111fd9f113a92b5af9f0c843b2c7`

Single-arch tags (`...-ubuntu24.04-py312-agentx-x86_64` / `...-aarch64`, `...-openeuler24.03-py311-agentx-x86_64` / `...-aarch64`) are also pushed; all four images passed the in-script AgentX functional validation (`agentx-harness 1.0.13`, `ais_bench`, AgentX entry, etc.).

## Base Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-openeuler22.03-py310](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler22.03-py310)| 3.10 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler22.03-py310-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler22.03-py310-x86_64.tar.gz) | aarch64: 3.62 GB <br>x86_64: 3.72 GB | aarch64: 1007.19 MB <br>x86_64: 1075.69 MB |
|[v3.1-20261217-master-ubuntu22.04-py310](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu22.04-py310)| 3.10 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu22.04-py310-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu22.04-py310-x86_64.tar.gz) | aarch64: 2.76 GB <br>x86_64: 3.02 GB | aarch64: 776.36 MB <br>x86_64: 845.38 MB |
|[v3.1-20261217-master-openeuler24.03-py311](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler24.03-py311)| 3.11 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-x86_64.tar.gz) | aarch64: 3.41 GB <br>x86_64: 3.64 GB | aarch64: 956.59 MB <br>x86_64: 1035.98 MB |
|[v3.1-20261217-master-ubuntu24.04-py312](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu24.04-py312)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-x86_64.tar.gz) | aarch64: 3.02 GB <br>x86_64: 3.23 GB | aarch64: 838.71 MB <br>x86_64: 913.00 MB |

[👉 **Click Here For Base Docker Images Usage Guidance**](https://github.com/AISBench/benchmark/blob/master/docker/OVERVIEW.zh.md)

## 📄 Document For This Release

https://ais-bench-benchmark-rf.readthedocs.io/zh-cn/v3.1-20261217-master/

---

## 简体中文版

## 🌟 亮点

1. **AgentX Weka Trace 离线数据集性能测评 + 预集成 AgentX 多架构镜像**：集成 `agentx-harness==1.0.13`，提供 `--mode agentx` 与 `--mode agentx_raw` 两种模式，支持环境预检、语料溯源与 sha256 校验、执行计划与 manifest 全程脱敏落盘，以及 `official_agentx` / `internal_only` / `smoke` / `invalid` 口径判定；新增 Ubuntu 24.04 / Python 3.12 与 openEuler 24.03 / Python 3.11 的 `-agentx` 多架构（amd64 + arm64）镜像。
2. **多组合 / 多档并发场景服务化性能测试**：`--batch-size` / `--num-prompts` 支持列表并按位一一配对，一条命令即可将多个并发档展开为独立任务批量执行；生成 `combos_manifest.json`、`batch_perf_summary.csv` 与可离线打开的可视化 HTML 报告 `batch_perf_report.html`，默认串行执行并在任务间冷却。
3. **新增评测基准与 Agent 适配**：新增 VABench 音视频（T2AV）评测适配（15 项官方指标、778 题标准集）、Terminal-Bench 4.0 操作适配（66 个任务，支持 socket / dind 模式）、Harbor 下 NL2RepoBench 数据集与 `dsh-minimal` / `openhands` Agent 支持，以及 AutomationBench 配置与统一 Harbor 结果输出。
4. **Prefix Cache 场景能力增强**：新增 MRCR 数据集投机推理场景与 DSpark / vLLM 投机推理指标解析；优化大规模场景 planning；修复 Unicode 截断导致的 prompt 构造失败；Ubuntu / openEuler 镜像预装 `prefix_cache` 插件。
5. **推理响应异常检测能力增强**：开启检测时预测产物自动省略 `origin_logprobs`，并在 summary 中追加 12 项异常统计指标；适配非 fast tokenizer 场景，修复配置注入丢失与快照 type 误判。
6. **昇腾（Ascend）LLM 部署与评测 Agent Skills**：新增自包含的 `ascend-llm-deploy-eval` 部署评测 Skill、模块化昇腾 LLM Skills 及共享 Python CLI，并配套离线 SKILL 测评框架与测评集。

---

## 🚀 新特性

### 评测基准与 Agent 支持

* 基准：新增 VABench 文本生成音视频（T2AV）评测适配，覆盖 15 项官方指标与 778 题标准集，支持 GPU 评分、归一化分展示与报告再聚合。([#636](https://github.com/AISBench/benchmark/pull/636))
* 基准：新增 Terminal-Bench 4.0 操作适配文档与支持（66 个任务：63 CPU + 3 GPU；socket / DooD 与 dind 模式）。([#657](https://github.com/AISBench/benchmark/pull/657))
* Agent：新增 NL2RepoBench 数据集支持，并在 Harbor 支持列表中新增 `dsh-minimal` 与 `openhands` Agent。([#651](https://github.com/AISBench/benchmark/pull/651))
* 基准：新增 AutomationBench 配置，并统一 Harbor 结果输出。([#639](https://github.com/AISBench/benchmark/pull/639))

### 功能

* 功能：AgentX Weka Trace 离线数据集性能测评，支持 `--mode agentx` / `--mode agentx_raw`、集成 `agentx-harness==1.0.13`、环境预检、语料溯源（`full` / `256k` 变体与 sha256）、执行计划与 manifest 全程脱敏落盘，以及 `official_agentx` / `internal_only` / `smoke` / `invalid` 口径判定。([#675](https://github.com/AISBench/benchmark/pull/675))
* 功能：多组合 / 多档并发场景服务化性能测试，支持列表形式的 `--batch-size` / `--num-prompts`、分档任务落盘、`combos_manifest.json`、`batch_perf_summary.csv` 与可离线打开的 `batch_perf_report.html`。([#633](https://github.com/AISBench/benchmark/pull/633))
* 功能：Prefix Cache 支持 MRCR 数据集投机推理场景，并解析 DSpark / vLLM 投机推理指标（`spec_decode_num_*`、接受率、平均接受长度、效率）。([#664](https://github.com/AISBench/benchmark/pull/664))
* 功能：新增自包含的昇腾部署评测 Agent Skill，支持昇腾模型部署与性能测试。([#641](https://github.com/AISBench/benchmark/pull/641))
* 功能：新增模块化昇腾 LLM Agent Skills 与共享 Python CLI，支持部署与评测流程。([#666](https://github.com/AISBench/benchmark/pull/666))
* 功能：新增 Agent 研发技能：PR 规范检查（[#656](https://github.com/AISBench/benchmark/pull/656)）、CI 失败诊断（[#659](https://github.com/AISBench/benchmark/pull/659)）、客户端接口兼容性核查（[#660](https://github.com/AISBench/benchmark/pull/660)）、AISBench 研发流程编排 `devflow`（[#669](https://github.com/AISBench/benchmark/pull/669)）与证据驱动代码检视（[#693](https://github.com/AISBench/benchmark/pull/693)）。

---

## 🐛 问题修复

* 修复：修复 Harbor task reward 指标计算问题。([#606](https://github.com/AISBench/benchmark/pull/606))
* 修复：开启推理响应异常检测时，预测产物省略 `origin_logprobs`，并在 summary 中追加 12 项异常统计指标。([#663](https://github.com/AISBench/benchmark/pull/663))
* 修复：异常检测适配非 fast tokenizer 场景。([#714](https://github.com/AISBench/benchmark/pull/714))
* 修复：修复省略 `generation_kwargs` 时 response anomaly 配置注入丢失，以及模型 `type` 快照误判问题。([#766](https://github.com/AISBench/benchmark/pull/766))
* 修复：更新 MMLU chat prompt 文本后处理导入。([#653](https://github.com/AISBench/benchmark/pull/653))
* 修复：GPQA 答案选项支持以 `$` 开头。([#717](https://github.com/AISBench/benchmark/pull/717))
* 修复：修复 IFBench 包依赖 / 打包问题。([#648](https://github.com/AISBench/benchmark/pull/648))
* 修复：传入自定义 `url` 时跳过 `host_ip` / `host_port` 校验。([#614](https://github.com/AISBench/benchmark/pull/614))
* 修复：修复 Unicode 截断导致的 Prefix Cache prompt 构造失败问题。([#721](https://github.com/AISBench/benchmark/pull/721))
* 修复：修复单档运行下同名 abbr 数据集记录被覆盖问题。([#722](https://github.com/AISBench/benchmark/pull/722))
* 修复：修复自定义数据集相对路径解析问题。([#743](https://github.com/AISBench/benchmark/pull/743))
* 修复：修复 mmengine 惰性导入下 `import copy` 泄露到配置导致报错的问题。([#745](https://github.com/AISBench/benchmark/pull/745))
* 修复：修复 AgentX 镜像编译失败问题。([#684](https://github.com/AISBench/benchmark/pull/684))

---

## ⚙️ 优化与重构

* 优化：优化大规模场景下的 Prefix Cache planning。([#596](https://github.com/AISBench/benchmark/pull/596))
* 重构：抽取批量性能报表展示辅助函数。([#702](https://github.com/AISBench/benchmark/pull/702))
* 重构：拆分 herding 选样工具的 CLI 与选样流程。([#701](https://github.com/AISBench/benchmark/pull/701))
* 重构：合并推理服务模拟器流式发射与请求参数提取重复逻辑。([#748](https://github.com/AISBench/benchmark/pull/748))
* 重构：将 response anomaly 配置逻辑抽取为独立模块。([#756](https://github.com/AISBench/benchmark/pull/756))

---

## 🏗️ 基础设施重构

* 基础设施：限制 `filelock<3.30.0`，修复 HumanEval 多进程 fork 报错。([#668](https://github.com/AISBench/benchmark/pull/668))
* 基础设施：Ubuntu 与 openEuler 基础镜像预装 `prefix_cache` 插件。([#747](https://github.com/AISBench/benchmark/pull/747))
* 基础设施：新增 AgentX 镜像变体构建 / 多架构 manifest 合并 / OBS 上传支持，并修复镜像编译问题。([#675](https://github.com/AISBench/benchmark/pull/675)) ([#684](https://github.com/AISBench/benchmark/pull/684))

---

## 🔄 CI/CD 优化

* CI/CD：强制 Issue 与 PR 模板合规，自动识别并处理绕过模板的 Issue / PR。([#673](https://github.com/AISBench/benchmark/pull/673))
* CI/CD：更新 Issue 模板，并修复模板顺序与展示问题。([#599](https://github.com/AISBench/benchmark/pull/599)) ([#601](https://github.com/AISBench/benchmark/pull/601))
* CI/CD：按改动路径选择执行单元测试，并通过路径到测试映射与 `diff-cover` 对 PR 覆盖率做增量门禁。([#727](https://github.com/AISBench/benchmark/pull/727))
* CI/CD：优化冒烟框架，减少重复安装与调度等待并加固进程清理。([#718](https://github.com/AISBench/benchmark/pull/718))

---

## 📚 文档

* 文档：新增贡献指南。([#594](https://github.com/AISBench/benchmark/pull/594))
* 文档：删除 `docker/OVERVIEW_en.md` 中无法访问的链接。([#595](https://github.com/AISBench/benchmark/pull/595))
* 文档：新增 `AGENTS.md` 技能导航。([#686](https://github.com/AISBench/benchmark/pull/686))
* 文档：对齐双语教程并修正文档链接与路径。([#735](https://github.com/AISBench/benchmark/pull/735))
* 文档：对齐 VABench 官方数据准备脚本路径。([#753](https://github.com/AISBench/benchmark/pull/753))
* 文档：新增 AgentX（[#675](https://github.com/AISBench/benchmark/pull/675)）、多档并发性能测试（[#633](https://github.com/AISBench/benchmark/pull/633)）、VABench（[#636](https://github.com/AISBench/benchmark/pull/636)）、Terminal-Bench 4.0（[#657](https://github.com/AISBench/benchmark/pull/657)）、NL2RepoBench / dsh-minimal / openhands 与 AutomationBench（[#651](https://github.com/AISBench/benchmark/pull/651)、[#639](https://github.com/AISBench/benchmark/pull/639)）相关文档。

---

## ✅ 测试

* 测试：新增 `ascend-llm-deploy-eval` 的 SKILL 测评集与离线测评框架。([#670](https://github.com/AISBench/benchmark/pull/670))
* 测试：补充 summarizers 性能产物发布与读取单元测试。([#694](https://github.com/AISBench/benchmark/pull/694))
* 测试：补充 LLM I/O 回放任务单元测试。([#695](https://github.com/AISBench/benchmark/pull/695))
* 测试：补充 AgentX 启动前校验与看门狗单元测试。([#696](https://github.com/AISBench/benchmark/pull/696))
* 测试：补充 Prefix Cache 运行时客户端、多模态与推理器单元测试。([#738](https://github.com/AISBench/benchmark/pull/738))
* 测试：修复 herding CLI 重构后的遗留单元测试。([#740](https://github.com/AISBench/benchmark/pull/740))
* 测试：补充 FewCLUE 数据集单元测试。([#754](https://github.com/AISBench/benchmark/pull/754))
* 测试：新增 Prefix Cache cold / warmup 冒烟用例并支持模拟器 Prefix Cache。([#731](https://github.com/AISBench/benchmark/pull/731))

---

## 📦 Docker Images For This Release

## Agent Runtime Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-ubuntu24.04-py312](https://github.com/orgs/AISBench/packages/container/agent-runtime?tag=v3.1-20261217-master-ubuntu24.04-py312)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/agent_time/ais_bench_agent_runtime_image_v3.1-20261217-master-ubuntu24.04-py312-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/agent_time/ais_bench_agent_runtime_image_v3.1-20261217-master-ubuntu24.04-py312-x86_64.tar.gz) | aarch64: 3.31 GB <br>x86_64: 3.55 GB | aarch64: 934.35 MB <br>x86_64: 1014.24 MB |

[👉 **Click Here For Agent Runtime Docker Images Usage Guidance**](https://github.com/AISBench/benchmark/blob/master/docker/agent_runtime/USAGE.md)

## AgentX Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-ubuntu24.04-py312-agentx](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu24.04-py312-agentx)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-agentx-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-agentx-x86_64.tar.gz) | aarch64: 4.36 GB <br>x86_64: 4.49 GB | aarch64: 1.21 GB <br>x86_64: 1.25 GB |
|[v3.1-20261217-master-openeuler24.03-py311-agentx](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler24.03-py311-agentx)| 3.11 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-agentx-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-agentx-x86_64.tar.gz) | aarch64: 4.68 GB <br>x86_64: 4.89 GB | aarch64: 1.28 GB <br>x86_64: 1.34 GB |

多架构镜像 digest：

- `ghcr.io/aisbench/aisbench_benchmark:v3.1-20261217-master-ubuntu24.04-py312-agentx`
  digest: `sha256:42a2a2249ff4b09e8eb10955caadb61f71bc4ba98e67f6073d2f6c3d6d4aa897`
- `ghcr.io/aisbench/aisbench_benchmark:v3.1-20261217-master-openeuler24.03-py311-agentx`
  digest: `sha256:665f7d4960005405e218465070eba7911880111fd9f113a92b5af9f0c843b2c7`

单架构 tag（`...-ubuntu24.04-py312-agentx-x86_64` / `...-aarch64`、`...-openeuler24.03-py311-agentx-x86_64` / `...-aarch64`）也已推送；四个镜像均通过脚本内的 AgentX 功能验证（`agentx-harness 1.0.13`、`ais_bench`、AgentX entry 等）。

## Base Images For This Release

| name  | python version| offline resources| image size | offline resource size |
| ---- | ---- | ---- | ---- | ---- |
|[v3.1-20261217-master-openeuler22.03-py310](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler22.03-py310)| 3.10 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler22.03-py310-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler22.03-py310-x86_64.tar.gz) | aarch64: 3.62 GB <br>x86_64: 3.72 GB | aarch64: 1007.19 MB <br>x86_64: 1075.69 MB |
|[v3.1-20261217-master-ubuntu22.04-py310](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu22.04-py310)| 3.10 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu22.04-py310-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu22.04-py310-x86_64.tar.gz) | aarch64: 2.76 GB <br>x86_64: 3.02 GB | aarch64: 776.36 MB <br>x86_64: 845.38 MB |
|[v3.1-20261217-master-openeuler24.03-py311](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-openeuler24.03-py311)| 3.11 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-openeuler24.03-py311-x86_64.tar.gz) | aarch64: 3.41 GB <br>x86_64: 3.64 GB | aarch64: 956.59 MB <br>x86_64: 1035.98 MB |
|[v3.1-20261217-master-ubuntu24.04-py312](https://github.com/AISBench/benchmark/pkgs/container/aisbench_benchmark?tag=v3.1-20261217-master-ubuntu24.04-py312)| 3.12 | [aarch64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-aarch64.tar.gz) <br>[x86_64](https://aisbench.obs.cn-north-4.myhuaweicloud.com/images/benchmark/github/ais_bench_benchmark_image_v3.1-20261217-master-ubuntu24.04-py312-x86_64.tar.gz) | aarch64: 3.02 GB <br>x86_64: 3.23 GB | aarch64: 838.71 MB <br>x86_64: 913.00 MB |

[👉 **Click Here For Base Docker Images Usage Guidance**](https://github.com/AISBench/benchmark/blob/master/docker/OVERVIEW.zh.md)

## 📄 Document For This Release

https://ais-bench-benchmark-rf.readthedocs.io/zh-cn/v3.1-20261217-master/
