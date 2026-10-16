
> Diff range: `v3.1-20260630-master..v3.1-20261013-master`

## English Version

## 🌟 Highlights

1. **Agent Benchmarking Fully Aligned with Harbor + One-Click Offline Deployment**: Agent evaluation now fully supports Harbor-based agents and Harbor-format datasets (SWE-Bench, terminal-bench, DeepSWE), and provides a one-click offline evaluation solution for commonly used agents (claude-code, terminus-2, mini-swe-agent, etc.), with a dedicated agent-runtime (harbor-only) image and dual-mode (socket / dind) startup scripts.
2. **Prefix Cache Scenario-based Stress Testing & Metric Analysis**: Provides end-to-end capability covering data generation, request scheduling, cache warmup, metric collection and result analysis, supporting single / multi Prefix Group, target hit-rate back-computation, cold/warmup dual modes and multi-DP targeted routing, and adds metrics such as `prefix_hit_rate`. It now also supports multimodal multi-image-input understanding scenarios.
3. **Inference Response Anomaly Detection**: Automatically detects generation anomalies (repetition, garbled text, rare characters, NaN) in model responses during inference. Detection can be enabled with zero configuration via `--response-anomaly`; results are persisted per dataset as JSONL for independent audit without affecting the original accuracy/performance metrics.
4. **Speculative Decoding Performance Benchmarking**: Adds speculative decoding metric collection, calculation and display into the performance evaluation flow, plus a `/metrics` endpoint in the infer/serve simulator and an `origin_top_logprobs` field in the vLLM custom API.
5. **Real-Traffic Replay Performance Benchmark (TELE)**: Adds `LLMIOReplayTask`, which replays every record of a source inference log as a whole chat-completions request, reproducing production traffic for performance stress testing.
6. **New 1M Long-Context Datasets**: Added MRCR 1M (multi-round co-reference resolution, multiple-needle retrieval) and corpusQA 1M (long-sequence reasoning) datasets to validate models' long-context capability.
7. **Multi LoRA Inference Evaluation**: Adapts to inference services loading multiple LoRA adapters simultaneously for multi-tenant production scenarios, without splitting evaluation per adapter.
8. **Docker-in-Docker Support**: All base images now pre-install Docker Engine and Docker Compose v2, so agent benchmarks can launch sub-task containers inside the evaluation container out of the box.
9. **New Datasets, Tools & CLI Enhancements**: Added MME, IFBench, AA-LCR and Geometry3K datasets, the `api_model_args` CLI command group, and the `herding_coreset_selector` tool.

---

## 🚀 New Features

### Datasets

* Dataset: Added MME dataset, covering 14 perception / cognition subtasks (existence, count, position, color, OCR, commonsense reasoning, etc.) with a unified Yes/No answering format and ACC / ACC+ metrics for multimodal understanding evaluation. ([#577](https://github.com/AISBench/benchmark/pull/577))
* Dataset: Added DeepSWE dataset, supporting long-horizon software engineering agent evaluation via the Harbor framework. ([#522](https://github.com/AISBench/benchmark/pull/522))
* Dataset: Added MRCR 1M dataset (Multi-Round Co-reference Resolution, 2needle / 4needle / 8needle subsets), supporting 1M-token multiple-needle long-context retrieval evaluation with rule-based scoring. ([#512](https://github.com/AISBench/benchmark/pull/512))([#515](https://github.com/AISBench/benchmark/pull/515))
* Dataset: Added corpusQA 1M dataset, supporting long-sequence reasoning accuracy verification. ([#495](https://github.com/AISBench/benchmark/pull/495))
* Dataset: Added IFBench dataset and 0-shot config, supporting instruction-following generalization evaluation (prompt/inst level strict/loose). ([#417](https://github.com/AISBench/benchmark/pull/417))([#416](https://github.com/AISBench/benchmark/pull/416))([#541](https://github.com/AISBench/benchmark/pull/541))
* Dataset: Added AA-LCR (Artificial Analysis Long Context Retrieval) dataset with LLM judge config, supporting long-context retrieval & reasoning evaluation. ([#411](https://github.com/AISBench/benchmark/pull/411))([#415](https://github.com/AISBench/benchmark/pull/415))
* Dataset: Added Geometry3K dataset, supporting multimodal geometric reasoning evaluation. ([#453](https://github.com/AISBench/benchmark/pull/453))([#459](https://github.com/AISBench/benchmark/pull/459))

### Models

* Model: Added `origin_top_logprobs` field in the vLLM custom API output to support original logprobs collection. ([#458](https://github.com/AISBench/benchmark/pull/458))

### Features

* Feature: New Harbor adapter enabling end-to-end Agent evaluation, fully supporting Harbor-based agents and Harbor-format datasets (SWE-Bench, terminal-bench, DeepSWE). ([#503](https://github.com/AISBench/benchmark/pull/503))
* Feature: Unified Harbor task templates and summary. ([#528](https://github.com/AISBench/benchmark/pull/528))
* Feature: Harbor args support `--extra-docker-compose` to extend docker compose files. ([#519](https://github.com/AISBench/benchmark/pull/519))
* Feature: Added agent-runtime image (harbor-only) and dual-mode startup scripts (default socket mode / `--mode dind`), providing one-click offline evaluation deployment for common agents. ([#531](https://github.com/AISBench/benchmark/pull/531))([#537](https://github.com/AISBench/benchmark/pull/537))
* Feature: Prefix cache scenario-based stress testing & metric analysis, covering data generation, request scheduling, cache warmup, metric collection and result analysis, with `prefix_hit_rate` etc. metrics. ([#509](https://github.com/AISBench/benchmark/pull/509))([#489](https://github.com/AISBench/benchmark/pull/489))
* Feature: Prefix cache now supports multimodal / multi-image-input understanding scenarios, with text / mm dual-mode data preparation (`ais-bench-prefix-cache prepare --mode text|mm`) and built-in scenarios such as `single_1080p` / `multi_720p_5`. ([#554](https://github.com/AISBench/benchmark/pull/554))([#562](https://github.com/AISBench/benchmark/pull/562))
* Feature: Added the TELE real-traffic replay performance benchmark (`LLMIOReplayTask`), which replays each line of a source inference log as a whole chat-completions request to reproduce production traffic for performance stress testing. ([#563](https://github.com/AISBench/benchmark/pull/563))
* Feature: Response anomaly detection for service inference (repetition / garbled text / rare characters / NaN), zero-config enable via `--response-anomaly`; results persisted as JSONL for independent audit. ([#468](https://github.com/AISBench/benchmark/pull/468))
* Feature: Added `api_model_args` CLI command group to pass API model generic parameters (`path`, `model`, `request_rate`, `host_ip`, `host_port`, `url`, `max_out_len`, `generation_kwargs`, etc.) from the command line, overriding the corresponding config fields without editing config files. ([#492](https://github.com/AISBench/benchmark/pull/492))
* Feature: Multi LoRA inference evaluation for multi-adapter inference services. ([#408](https://github.com/AISBench/benchmark/pull/408))
* Feature: Speculative decoding (spec-decode) performance benchmark, adding spec-decode metric collection, calculation and display. ([#433](https://github.com/AISBench/benchmark/pull/433))
* Feature: Added `/metrics` endpoint in the infer/serve simulator for spec-decode exception testing. ([#472](https://github.com/AISBench/benchmark/pull/472))
* Feature: Added `herding_coreset_selector` tool for compressing large model quantization evaluation sets. ([#474](https://github.com/AISBench/benchmark/pull/474))
* Feature: Support docker-in-docker in base images so agent evaluation can launch sub-task containers inside the evaluation container. ([#392](https://github.com/AISBench/benchmark/pull/392))

---

## 🐛 Bug Fixes

* Fix: Aligned the response-format pattern used in the C-Eval/CMMLU template and the evaluation postprocessor to avoid parsing mismatches. ([#524](https://github.com/AISBench/benchmark/pull/524))
* Fix: Fixed a JSON decode error in the API model base client. ([#572](https://github.com/AISBench/benchmark/pull/572))
* Fix: Fixed the GSM8K answer extraction issue (issue #483). ([#571](https://github.com/AISBench/benchmark/pull/571))
* Fix: LiveCodeBench now supports a stdin buffer for solution execution. ([#570](https://github.com/AISBench/benchmark/pull/570))
* Fix: API model CLI overrides are now correctly ignored for local models. ([#569](https://github.com/AISBench/benchmark/pull/569))
* Fix: Suppressed verbose evaluation artifacts in logs. ([#565](https://github.com/AISBench/benchmark/pull/565))
* Fix: Simplified the run output and fixed the prefix-cache model import. ([#564](https://github.com/AISBench/benchmark/pull/564))
* Fix: Corrected the prefix cache scenario description. ([#562](https://github.com/AISBench/benchmark/pull/562))
* Fix: Modified the prefix cache import method to check only for the existence of the physical package. ([#561](https://github.com/AISBench/benchmark/pull/561))
* Fix: Fixed the image path resolution problem in OmniDocBench. ([#555](https://github.com/AISBench/benchmark/pull/555))
* Fix: Fixed the spec-decode display concatenation issue when both pre-inference and post-inference errors exist (now prefixed with `[before]` / `[after]` respectively). ([#551](https://github.com/AISBench/benchmark/pull/551))
* Fix: Fixed the AA-LCR working-directory path. ([#549](https://github.com/AISBench/benchmark/pull/549))
* Fix: Fixed the import in the vLLM prefix cache API. ([#547](https://github.com/AISBench/benchmark/pull/547))
* Fix: Moved the IFBench package to the correct location. ([#462](https://github.com/AISBench/benchmark/pull/462))
* Fix: Added docker buildx to base Dockerfiles and fixed the `--ak` / `--ae` append behavior. ([#534](https://github.com/AISBench/benchmark/pull/534))
* Fix: Response anomaly `model_name` is now derived from the model path instead of the abbr (fail-fast when no reliable name is available), and `--response-anomaly` becomes the sole CLI enable switch. ([#487](https://github.com/AISBench/benchmark/pull/487))
* Fix: Removed the empty `payload_staging` directory left after response anomaly detection cleanup. ([#502](https://github.com/AISBench/benchmark/pull/502))
* Fix: Fixed the logic for displaying steady-state test results. ([#464](https://github.com/AISBench/benchmark/pull/464))
* Fix: Non-streaming mode no longer displays ttft/tpot metrics. ([#444](https://github.com/AISBench/benchmark/pull/444))
* Fix: GPQA postprocess now returns the last matched answer instead of the first. ([#442](https://github.com/AISBench/benchmark/pull/442))
* Fix: Fixed Prefill Token Throughput calculation and display logic. ([#427](https://github.com/AISBench/benchmark/pull/427))
* Fix: Removed hard-coded values. ([#436](https://github.com/AISBench/benchmark/pull/436))
* Fix: Fixed the NLTK loading path. ([#439](https://github.com/AISBench/benchmark/pull/439))
* Fix: Added `.gitignore` rules to exclude downloaded dataset data files in `ais_bench/datasets/`. ([#386](https://github.com/AISBench/benchmark/pull/386))
* Fix: Limited `max_out_len` to (0, 131072] and removed its default value. ([#388](https://github.com/AISBench/benchmark/pull/388))

---

## ⚙️ Optimizations and Refactoring

* Refactor: Normalized SWE-Bench / SWE-Bench Pro image operations and optimized temporary container cleanup with Session-level lifecycle management. ([#385](https://github.com/AISBench/benchmark/pull/385))
* Refactor: Optimized customer-facing text display of SWE-Bench Pro evaluation. ([#400](https://github.com/AISBench/benchmark/pull/400))
* Refactor: Downgraded IFBench verbose logs to debug level, keeping phase-level milestone logs as one-line info. ([#417](https://github.com/AISBench/benchmark/pull/417))

---

## 🏗️ Infrastructure Refactoring

* Infrastructure: Added docker buildx support in base Dockerfiles for multi-arch builds. ([#534](https://github.com/AISBench/benchmark/pull/534))
* Infrastructure: Added agent-runtime image (harbor-only) build scripts, dual-mode startup scripts and image sync tool. ([#531](https://github.com/AISBench/benchmark/pull/531))([#537](https://github.com/AISBench/benchmark/pull/537))
* Infrastructure: Constrained the `setuptools` upper version to avoid environment conflicts. ([#558](https://github.com/AISBench/benchmark/pull/558))
* Infrastructure: Limited the `pyarrow` version to avoid dependency conflicts. ([#590](https://github.com/AISBench/benchmark/pull/590))
* Infrastructure: Updated the dependencies version of BFCL V4. ([#585](https://github.com/AISBench/benchmark/pull/585))

---

## 🔄 CI/CD Optimizations

* CI/CD: Added a PR quality check workflow to standardize PR review. ([#451](https://github.com/AISBench/benchmark/pull/451))
* CI/CD: Added `prefix_cache` plugin tests to the CI gate with 80/60 coverage thresholds. ([#489](https://github.com/AISBench/benchmark/pull/489))

---

## 📚 Documentation

* Docs: Rewrote and fixed the Prefix Cache documentation (EN/ZH), README and example configs. ([#592](https://github.com/AISBench/benchmark/pull/592))([#562](https://github.com/AISBench/benchmark/pull/562))([#564](https://github.com/AISBench/benchmark/pull/564))
* Docs: Added FAQ for Harbor docker subnet exhaustion in sidecar mode (EN/ZH). ([#560](https://github.com/AISBench/benchmark/pull/560))
* Docs: Polished the response anomaly documentation wording in models.md and the tutorial (EN/ZH). ([#566](https://github.com/AISBench/benchmark/pull/566))
* Docs: Fixed the link to dataset configuration in README. ([#532](https://github.com/AISBench/benchmark/pull/532))
* Docs: Updated the MMLU-Pro dataset README. ([#573](https://github.com/AISBench/benchmark/pull/573))
* Docs: Added Terminal-Bench 2.1 documentation (EN/ZH). ([#476](https://github.com/AISBench/benchmark/pull/476))
* Docs: Added spec-decode performance evaluation user guide (EN/ZH). ([#445](https://github.com/AISBench/benchmark/pull/445))
* Docs: Added Harbor-based agent benchmark user guide and agent-runtime image usage guide (EN/ZH). ([#503](https://github.com/AISBench/benchmark/pull/503))([#531](https://github.com/AISBench/benchmark/pull/531))
* Docs: Added DeepSWE dataset docs and updated agent dataset links in agent benchmark docs. ([#522](https://github.com/AISBench/benchmark/pull/522))([#528](https://github.com/AISBench/benchmark/pull/528))([#448](https://github.com/AISBench/benchmark/pull/448))
* Docs: Added MRCR dataset documentation (EN/ZH). ([#515](https://github.com/AISBench/benchmark/pull/515))
* Docs: Added corpusQA dataset documentation (EN/ZH). ([#495](https://github.com/AISBench/benchmark/pull/495))
* Docs: Added IFBench dataset README and datasets.md entry (EN/ZH). ([#416](https://github.com/AISBench/benchmark/pull/416))([#462](https://github.com/AISBench/benchmark/pull/462))
* Docs: Added AA-LCR dataset README and datasets.md entry (EN/ZH). ([#415](https://github.com/AISBench/benchmark/pull/415))
* Docs: Added Geometry3K dataset materials (EN/ZH). ([#459](https://github.com/AISBench/benchmark/pull/459))
* Docs: Added MME dataset README. ([#577](https://github.com/AISBench/benchmark/pull/577))
* Docs: Added Prefix Cache advanced tutorial (EN/ZH). ([#509](https://github.com/AISBench/benchmark/pull/509))([#489](https://github.com/AISBench/benchmark/pull/489))
* Docs: Added response anomaly detection advanced tutorial (EN/ZH) and announced the feature in README news. ([#486](https://github.com/AISBench/benchmark/pull/486))([#502](https://github.com/AISBench/benchmark/pull/502))([#506](https://github.com/AISBench/benchmark/pull/506))
* Docs: Added recommendation instructions for custom configs (EN/ZH). ([#349](https://github.com/AISBench/benchmark/pull/349))
* Docs: Added test-set preparation instructions. ([#423](https://github.com/AISBench/benchmark/pull/423))
* Docs: Updated dataset descriptions and fixed documentation errors. ([#440](https://github.com/AISBench/benchmark/pull/440))([#530](https://github.com/AISBench/benchmark/pull/530))

---

## ✅ Tests

* Test: Added UT coverage for the MME dataset. ([#577](https://github.com/AISBench/benchmark/pull/577))
* Test: Added UT coverage for the TELE / `llm_io_replay` benchmark and the argument parser. ([#563](https://github.com/AISBench/benchmark/pull/563))
* Test: Added UT coverage for multimodal prefix cache (multimodal / aisbench adapters). ([#554](https://github.com/AISBench/benchmark/pull/554))
* Test: Added UT coverage for the prefix cache CLI flow, model import and runtime. ([#564](https://github.com/AISBench/benchmark/pull/564))([#562](https://github.com/AISBench/benchmark/pull/562))([#561](https://github.com/AISBench/benchmark/pull/561))
* Test: Added UT coverage for LiveCodeBench `testing_util`. ([#570](https://github.com/AISBench/benchmark/pull/570))
* Test: Added UT coverage for `config_manager` API CLI overrides. ([#569](https://github.com/AISBench/benchmark/pull/569))
* Test: Added UT coverage for `openicl_eval`. ([#565](https://github.com/AISBench/benchmark/pull/565))
* Test: Added UT coverage for the model registry. ([#561](https://github.com/AISBench/benchmark/pull/561))
* Test: Added UT coverage for OmniDocBench image path resolution. ([#555](https://github.com/AISBench/benchmark/pull/555))
* Test: Added UT coverage for Harbor runner / monitor / task / summarizer. ([#503](https://github.com/AISBench/benchmark/pull/503))([#528](https://github.com/AISBench/benchmark/pull/528))
* Test: Added UT coverage for DeepSWE dataset. ([#522](https://github.com/AISBench/benchmark/pull/522))
* Test: Added UT coverage for response anomaly detection (utils, payload, gen\_model\_config). ([#468](https://github.com/AISBench/benchmark/pull/468))([#487](https://github.com/AISBench/benchmark/pull/487))([#502](https://github.com/AISBench/benchmark/pull/502))
* Test: Added `prefix_cache` plugin test suite, raising total coverage from 77.92% to 92.66%. ([#489](https://github.com/AISBench/benchmark/pull/489))
* Test: Added UT coverage for spec-decode (calculator / reporter / snapshot / urls). ([#433](https://github.com/AISBench/benchmark/pull/433))
* Test: Added UT coverage for Multi LoRA inference. ([#408](https://github.com/AISBench/benchmark/pull/408))
* Test: Added UT coverage for mrcr and corpusQA datasets. ([#512](https://github.com/AISBench/benchmark/pull/512))([#495](https://github.com/AISBench/benchmark/pull/495))
* Test: Added UT coverage for Geometry3K dataset. ([#453](https://github.com/AISBench/benchmark/pull/453))
* Test: Added UT coverage for api models and steady-state result display. ([#492](https://github.com/AISBench/benchmark/pull/492))([#464](https://github.com/AISBench/benchmark/pull/464))
* Test: Added UT coverage for herding\_coreset\_selector. ([#474](https://github.com/AISBench/benchmark/pull/474))
* Test: Added UT coverage for SWE-Bench Pro utils. ([#385](https://github.com/AISBench/benchmark/pull/385))([#400](https://github.com/AISBench/benchmark/pull/400))

---

## 简体中文版

## 🌟 亮点

1. **Agent 测评全面对接 Harbor 框架 + 一键部署离线测评方案**：Agent 测评完全支持 Harbor 适配的 agent 与 Harbor 格式的数据集（SWE-Bench、terminal-bench、DeepSWE），并为常用 agent（claude-code、terminus-2、mini-swe-agent 等）提供一键部署的离线测评解决方案，新增 agent-runtime（harbor-only）镜像与双模式（socket / dind）拉起脚本。
2. **Prefix Cache 场景化压测与指标分析**：提供数据生成、请求调度、缓存预热、指标采集与结果分析全链路能力，支持单 Prefix / 多 Prefix Group、目标命中率反算、cold/warmup 双模式与多 DP 定向路由，新增 `prefix_hit_rate` 等指标查询；本次进一步支持多模态多图输入理解场景。
3. **大模型推理响应异常检测**：在推理评测的同时自动检测模型响应中的生成异常（**重复、乱码、生僻字、NaN** 四类），命令行增加 `--response-anomaly` 即可零配置开启；检测结果按数据集落盘为 JSONL 供独立审计，不影响原有精度与性能指标。
4. **投机推理（Speculative Decoding）性能评测**：在既有性能评测流程中新增投机推理指标采集、计算与展示，并新增 infer/serve 模拟器 `/metrics` 端点与 vLLM 自定义 API `origin_top_logprobs` 字段。
5. **真实流量回放性能压测（TELE）**：新增 `LLMIOReplayTask`，将源推理日志的每一行作为一次完整的 chat-completions 请求进行回放，复现真实生产流量用于性能压测。
6. **新增 1M 长上下文数据集**：新增 MRCR 1M（多轮共指消解、多针检索）与 corpusQA 1M（长序列推理）数据集，验证模型长上下文能力。
7. **Multi LoRA 推理评测**：适配推理服务同时加载多个 LoRA 适配器的多租户生产场景，无需按适配器拆分多次独立评测。
8. **Docker-in-Docker 支持**：全部系统镜像预装 Docker Engine 与 Docker Compose v2，agent 类测评可在测评容器内开箱即用地启动子任务容器。
9. **新增数据集、工具与 CLI 增强**：新增 MME、IFBench、AA-LCR、Geometry3K 数据集、`api_model_args` CLI 命令组与 `herding_coreset_selector` 工具。

---

## 🚀 新特性

### 数据集

* 数据集：新增 MME 数据集，覆盖 14 个感知 / 认知子任务（存在性、计数、位置、颜色、OCR、常识推理等），统一采用 Yes/No 作答格式与 ACC / ACC+ 指标，用于多模态理解能力评测。([#577](https://github.com/AISBench/benchmark/pull/577))
* 数据集：新增 DeepSWE 数据集，支持基于 Harbor 框架的长时域软件工程智能体评测。([#522](https://github.com/AISBench/benchmark/pull/522))
* 数据集：新增 MRCR 1M 数据集（多轮共指消解，2needle / 4needle / 8needle 子集），支持 1M token 多针长上下文检索评测，采用纯规则评分。([#512](https://github.com/AISBench/benchmark/pull/512))([#515](https://github.com/AISBench/benchmark/pull/515))
* 数据集：新增 corpusQA 1M 数据集，支持验证模型长序列推理精度能力。([#495](https://github.com/AISBench/benchmark/pull/495))
* 数据集：新增 IFBench 数据集及 0-shot 配置，支持新颖指令遵循泛化能力评测（prompt/inst 级 strict/loose）。([#417](https://github.com/AISBench/benchmark/pull/417))([#416](https://github.com/AISBench/benchmark/pull/416))([#541](https://github.com/AISBench/benchmark/pull/541))
* 数据集：新增 AA-LCR（Artificial Analysis Long Context Retrieval）数据集及 LLM 裁判配置，支持长上下文检索与推理评测。([#411](https://github.com/AISBench/benchmark/pull/411))([#415](https://github.com/AISBench/benchmark/pull/415))
* 数据集：新增 Geometry3K 数据集，支持多模态几何推理评测。([#453](https://github.com/AISBench/benchmark/pull/453))([#459](https://github.com/AISBench/benchmark/pull/459))

### 模型

* 模型：vLLM 自定义 API 输出新增 `origin_top_logprobs` 字段，支持原始 logprobs 采集。([#458](https://github.com/AISBench/benchmark/pull/458))

### 功能

* 功能：新增 Harbor 适配器，端到端支持 Harbor 适配的 agent 与 Harbor 格式数据集（SWE-Bench、terminal-bench、DeepSWE）的智能体评测。([#503](https://github.com/AISBench/benchmark/pull/503))
* 功能：统一 Harbor task 模版与 summary。([#528](https://github.com/AISBench/benchmark/pull/528))
* 功能：Harbor 参数支持 `--extra-docker-compose`，可扩展 docker compose 文件。([#519](https://github.com/AISBench/benchmark/pull/519))
* 功能：新增 agent-runtime 镜像（harbor-only）与双模式拉起脚本（默认 socket 模式 / `--mode dind`），为常用 agent 提供一键部署的离线测评方案。([#531](https://github.com/AISBench/benchmark/pull/531))([#537](https://github.com/AISBench/benchmark/pull/537))
* 功能：Prefix Cache 场景化压测与指标分析，覆盖数据生成、请求调度、缓存预热、指标采集与结果分析，新增 `prefix_hit_rate` 等指标。([#509](https://github.com/AISBench/benchmark/pull/509))([#489](https://github.com/AISBench/benchmark/pull/489))
* 功能：Prefix Cache 支持多模态 / 多图输入理解场景，支持 text / mm 双模式数据构造（`ais-bench-prefix-cache prepare --mode text|mm`）与 `single_1080p` / `multi_720p_5` 等内置场景。([#554](https://github.com/AISBench/benchmark/pull/554))([#562](https://github.com/AISBench/benchmark/pull/562))
* 功能：新增 TELE 真实流量回放性能压测（`LLMIOReplayTask`），将源推理日志的每一行作为一次完整的 chat-completions 请求进行回放，复现真实生产流量用于性能压测。([#563](https://github.com/AISBench/benchmark/pull/563))
* 功能：服务化推理响应异常检测（重复 / 乱码 / 生僻字 / NaN），`--response-anomaly` 零配置开启，结果按数据集落盘为 JSONL 供独立审计。([#468](https://github.com/AISBench/benchmark/pull/468))
* 功能：新增 `api_model_args` CLI 命令组，支持在命令行显式传入 `path`、`model`、`request_rate`、`host_ip`、`host_port`、`url`、`max_out_len`、`generation_kwargs` 等 API 模型通用参数，并在配置加载阶段覆盖对应字段，免去临时修改配置文件。([#492](https://github.com/AISBench/benchmark/pull/492))
* 功能：Multi LoRA 推理评测，适配多 LoRA 适配器推理服务。([#408](https://github.com/AISBench/benchmark/pull/408))
* 功能：投机推理（spec-decode）性能评测，新增投机推理指标采集、计算与展示。([#433](https://github.com/AISBench/benchmark/pull/433))
* 功能：infer/serve 模拟器新增 `/metrics` 端点，用于 spec-decode 异常场景测试。([#472](https://github.com/AISBench/benchmark/pull/472))
* 功能：新增 `herding_coreset_selector` 工具，用于压缩大规模模型量化评测集。([#474](https://github.com/AISBench/benchmark/pull/474))
* 功能：系统镜像支持 docker-in-docker，agent 类测评可在测评容器内启动子任务容器。([#392](https://github.com/AISBench/benchmark/pull/392))

---

## 🐛 问题修复

* 修复：对齐 C-Eval/CMMLU 模版与评测后处理使用的响应格式正则，避免解析不一致。([#524](https://github.com/AISBench/benchmark/pull/524))
* 修复：修复 API 模型基础客户端 JSON 解析错误。([#572](https://github.com/AISBench/benchmark/pull/572))
* 修复：修复 GSM8K 答案提取问题（issue #483）。([#571](https://github.com/AISBench/benchmark/pull/571))
* 修复：LiveCodeBench 支持 stdin buffer 运行方案。([#570](https://github.com/AISBench/benchmark/pull/570))
* 修复：本地模型正确忽略 API 模型的 CLI 覆盖参数。([#569](https://github.com/AISBench/benchmark/pull/569))
* 修复：抑制日志中冗长的评测产物输出。([#565](https://github.com/AISBench/benchmark/pull/565))
* 修复：精简运行输出并修复 prefix cache 模型导入。([#564](https://github.com/AISBench/benchmark/pull/564))
* 修复：修正 prefix cache 场景描述。([#562](https://github.com/AISBench/benchmark/pull/562))
* 修复：prefix cache 导入方式改为仅检查物理包是否存在。([#561](https://github.com/AISBench/benchmark/pull/561))
* 修复：修复 OmniDocBench 图片路径解析问题。([#555](https://github.com/AISBench/benchmark/pull/555))
* 修复：修复推理前后都有错误时，spec-decode 展示分别添加 `[before]` / `[after]` 前缀后拼接的问题。([#551](https://github.com/AISBench/benchmark/pull/551))
* 修复：修复 AA-LCR 工作目录路径。([#549](https://github.com/AISBench/benchmark/pull/549))
* 修复：修复 vLLM prefix cache API 的导入。([#547](https://github.com/AISBench/benchmark/pull/547))
* 修复：将 IFBench 包移动到正确位置。([#462](https://github.com/AISBench/benchmark/pull/462))
* 修复：基础 Dockerfile 新增 docker buildx，并修复 `--ak` / `--ae` 追加行为。([#534](https://github.com/AISBench/benchmark/pull/534))
* 修复：响应异常检测 `model_name` 改为从模型路径推导而非 abbr（无法推导时快速失败并给出指引），`--response-anomaly` 作为唯一的 CLI 启用开关。([#487](https://github.com/AISBench/benchmark/pull/487))
* 修复：清理响应异常检测后残留的空 `payload_staging` 目录。([#502](https://github.com/AISBench/benchmark/pull/502))
* 修复：修复稳态测试结果展示逻辑。([#464](https://github.com/AISBench/benchmark/pull/464))
* 修复：非流式模式不再展示 ttft 和 tpot 指标。([#444](https://github.com/AISBench/benchmark/pull/444))
* 修复：GPQA 后处理改为返回最后一个匹配的答案。([#442](https://github.com/AISBench/benchmark/pull/442))
* 修复：修复 Prefill Token Throughput 计算与展示逻辑。([#427](https://github.com/AISBench/benchmark/pull/427))
* 修复：解决硬编码问题。([#436](https://github.com/AISBench/benchmark/pull/436))
* 修复：修复 NLTK 加载路径。([#439](https://github.com/AISBench/benchmark/pull/439))
* 修复：新增 `.gitignore` 规则，排除 `ais_bench/datasets/` 下载的数据集文件。([#386](https://github.com/AISBench/benchmark/pull/386))
* 修复：限制 `max_out_len` 取值范围为 (0, 131072] 并移除默认值。([#388](https://github.com/AISBench/benchmark/pull/388))

---

## ⚙️ 优化与重构

* 重构：归一 SWE-Bench / SWE-Bench Pro 镜像操作逻辑，以 Session 粒度优化临时容器清理。([#385](https://github.com/AISBench/benchmark/pull/385))
* 重构：优化 SWE-Bench Pro 评测面向用户的文本展示。([#400](https://github.com/AISBench/benchmark/pull/400))
* 重构：IFBench 详细日志降级为 debug，阶段里程碑日志保持单行 info。([#417](https://github.com/AISBench/benchmark/pull/417))

---

## 🏗️ 基础设施重构

* 基础设施：基础 Dockerfile 新增 docker buildx 支持多架构构建。([#534](https://github.com/AISBench/benchmark/pull/534))
* 基础设施：新增 agent-runtime（harbor-only）镜像构建脚本、双模式拉起脚本与镜像同步工具。([#531](https://github.com/AISBench/benchmark/pull/531))([#537](https://github.com/AISBench/benchmark/pull/537))
* 基础设施：限制 `setuptools` 版本上限，避免环境依赖冲突。([#558](https://github.com/AISBench/benchmark/pull/558))
* 基础设施：限制 `pyarrow` 版本，避免依赖冲突。([#590](https://github.com/AISBench/benchmark/pull/590))
* 基础设施：更新 BFCL V4 依赖版本。([#585](https://github.com/AISBench/benchmark/pull/585))

---

## 🔄 CI/CD 优化

* CI/CD：新增 PR 质量检查工作流，规范 PR 评审。([#451](https://github.com/AISBench/benchmark/pull/451))
* CI/CD：门禁新增 `prefix_cache` 插件测试，按 80/60 阈值校验覆盖率。([#489](https://github.com/AISBench/benchmark/pull/489))

---

## 📚 文档

* 文档：重写并修复 Prefix Cache 文档（EN/ZH）、README 与示例配置。([#592](https://github.com/AISBench/benchmark/pull/592))([#562](https://github.com/AISBench/benchmark/pull/562))([#564](https://github.com/AISBench/benchmark/pull/564))
* 文档：新增 Harbor sidecar 模式下 docker 子网耗尽问题 FAQ（EN/ZH）。([#560](https://github.com/AISBench/benchmark/pull/560))
* 文档：润色 models.md 与教程中的响应异常检测文档措辞（EN/ZH）。([#566](https://github.com/AISBench/benchmark/pull/566))
* 文档：修复 README 中数据集配置的跳转链接。([#532](https://github.com/AISBench/benchmark/pull/532))
* 文档：更新 MMLU-Pro 数据集 README。([#573](https://github.com/AISBench/benchmark/pull/573))
* 文档：新增 Terminal-Bench 2.1 使用文档（EN/ZH）。([#476](https://github.com/AISBench/benchmark/pull/476))
* 文档：新增投机推理性能评测使用文档（EN/ZH）。([#445](https://github.com/AISBench/benchmark/pull/445))
* 文档：新增基于 Harbor 框架的 agent 测评使用文档与 agent-runtime 镜像使用文档（EN/ZH）。([#503](https://github.com/AISBench/benchmark/pull/503))([#531](https://github.com/AISBench/benchmark/pull/531))
* 文档：新增 DeepSWE 数据集资料，并更新 agent 评测文档中的数据集链接。([#522](https://github.com/AISBench/benchmark/pull/522))([#528](https://github.com/AISBench/benchmark/pull/528))([#448](https://github.com/AISBench/benchmark/pull/448))
* 文档：新增 MRCR 数据集资料（EN/ZH）。([#515](https://github.com/AISBench/benchmark/pull/515))
* 文档：新增 corpusQA 数据集资料（EN/ZH）。([#495](https://github.com/AISBench/benchmark/pull/495))
* 文档：新增 IFBench 数据集 README 与 datasets.md 条目（EN/ZH）。([#416](https://github.com/AISBench/benchmark/pull/416))([#462](https://github.com/AISBench/benchmark/pull/462))
* 文档：新增 AA-LCR 数据集 README 与 datasets.md 条目（EN/ZH）。([#415](https://github.com/AISBench/benchmark/pull/415))
* 文档：新增 Geometry3K 数据集资料（EN/ZH）。([#459](https://github.com/AISBench/benchmark/pull/459))
* 文档：新增 MME 数据集 README。([#577](https://github.com/AISBench/benchmark/pull/577))
* 文档：新增 Prefix Cache 高级教程（EN/ZH）。([#509](https://github.com/AISBench/benchmark/pull/509))([#489](https://github.com/AISBench/benchmark/pull/489))
* 文档：新增推理响应异常检测高级教程（EN/ZH），并在 README 新闻中发布功能公告。([#486](https://github.com/AISBench/benchmark/pull/486))([#502](https://github.com/AISBench/benchmark/pull/502))([#506](https://github.com/AISBench/benchmark/pull/506))
* 文档：新增自定义配置推荐说明（EN/ZH）。([#349](https://github.com/AISBench/benchmark/pull/349))
* 文档：新增准备测试集说明。([#423](https://github.com/AISBench/benchmark/pull/423))
* 文档：更新数据集资料描述并修复文档错误。([#440](https://github.com/AISBench/benchmark/pull/440))([#530](https://github.com/AISBench/benchmark/pull/530))

---

## ✅ 测试

* 测试：新增 MME 数据集 UT 覆盖。([#577](https://github.com/AISBench/benchmark/pull/577))
* 测试：新增 TELE / `llm_io_replay` 压测与参数解析 UT 覆盖。([#563](https://github.com/AISBench/benchmark/pull/563))
* 测试：新增多模态 Prefix Cache（multimodal / aisbench adapters）UT 覆盖。([#554](https://github.com/AISBench/benchmark/pull/554))
* 测试：新增 Prefix Cache CLI 流程、模型导入与 runtime UT 覆盖。([#564](https://github.com/AISBench/benchmark/pull/564))([#562](https://github.com/AISBench/benchmark/pull/562))([#561](https://github.com/AISBench/benchmark/pull/561))
* 测试：新增 LiveCodeBench `testing_util` UT 覆盖。([#570](https://github.com/AISBench/benchmark/pull/570))
* 测试：新增 `config_manager` API CLI 覆盖参数 UT 覆盖。([#569](https://github.com/AISBench/benchmark/pull/569))
* 测试：新增 `openicl_eval` UT 覆盖。([#565](https://github.com/AISBench/benchmark/pull/565))
* 测试：新增模型注册表 UT 覆盖。([#561](https://github.com/AISBench/benchmark/pull/561))
* 测试：新增 OmniDocBench 图片路径解析 UT 覆盖。([#555](https://github.com/AISBench/benchmark/pull/555))
* 测试：新增 Harbor runner / monitor / task / summarizer UT 覆盖。([#503](https://github.com/AISBench/benchmark/pull/503))([#528](https://github.com/AISBench/benchmark/pull/528))
* 测试：新增 DeepSWE 数据集 UT 覆盖。([#522](https://github.com/AISBench/benchmark/pull/522))
* 测试：新增响应异常检测 UT 覆盖（utils / payload / gen\_model\_config）。([#468](https://github.com/AISBench/benchmark/pull/468))([#487](https://github.com/AISBench/benchmark/pull/487))([#502](https://github.com/AISBench/benchmark/pull/502))
* 测试：新增 `prefix_cache` 插件测试套件，总覆盖率由 77.92% 提升至 92.66%。([#489](https://github.com/AISBench/benchmark/pull/489))
* 测试：新增 spec-decode UT 覆盖（calculator / reporter / snapshot / urls）。([#433](https://github.com/AISBench/benchmark/pull/433))
* 测试：新增 Multi LoRA 推理 UT 覆盖。([#408](https://github.com/AISBench/benchmark/pull/408))
* 测试：新增 mrcr 与 corpusQA 数据集 UT 覆盖。([#512](https://github.com/AISBench/benchmark/pull/512))([#495](https://github.com/AISBench/benchmark/pull/495))
* 测试：新增 Geometry3K 数据集 UT 覆盖。([#453](https://github.com/AISBench/benchmark/pull/453))
* 测试：新增 api 模型与稳态结果展示 UT 覆盖。([#492](https://github.com/AISBench/benchmark/pull/492))([#464](https://github.com/AISBench/benchmark/pull/464))
* 测试：新增 herding\_coreset\_selector UT 覆盖。([#474](https://github.com/AISBench/benchmark/pull/474))
* 测试：新增 SWE-Bench Pro utils UT 覆盖。([#385](https://github.com/AISBench/benchmark/pull/385))([#400](https://github.com/AISBench/benchmark/pull/400))

---

## 📦 Docker Images For This Release

> Image packages and offline-resource links for this release are produced by the CI pipeline; the table below is filled in after the images are published.

## Agent Runtime Images For This Release

| name | python version | offline resources | image size | offline resource size |
| ---- | -------------- | ----------------- | ---------- | --------------------- |
| v3.1-20261013-master-ubuntu24.04-py312 | 3.12 | TBD | TBD | TBD |

## Base Images For This Release

| name | python version | offline resources | image size | offline resource size |
| ---- | -------------- | ----------------- | ---------- | --------------------- |
| v3.1-20261013-master-openeuler22.03-py310 | 3.10 | TBD | TBD | TBD |
| v3.1-20261013-master-ubuntu22.04-py310 | 3.10 | TBD | TBD | TBD |
| v3.1-20261013-master-openeuler24.03-py311 | 3.11 | TBD | TBD | TBD |
| v3.1-20261013-master-ubuntu24.04-py312 | 3.12 | TBD | TBD | TBD |

[👉 **Click Here For Base Docker Images Usage Guidance**](https://github.com/AISBench/benchmark/blob/master/docker/OVERVIEW.zh.md)

## 📄 Document For This Release

<https://ais-bench-benchmark-rf.readthedocs.io/zh-cn/v3.1-20261013-master/>
