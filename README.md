> **结项提交文件快捷下载**：[`陈凯权-26d8e0078-结项报告.pdf`](./%E9%99%88%E5%87%AF%E6%9D%83-26d8e0078-%E7%BB%93%E9%A1%B9%E6%8A%A5%E5%91%8A.pdf) · [`陈凯权-26d8e0078-结项报告.md`](./%E9%99%88%E5%87%AF%E6%9D%83-26d8e0078-%E7%BB%93%E9%A1%B9%E6%8A%A5%E5%91%8A.md)

# 开源之夏 2026 项目结项报告

## 基于容器隔离的 Agent Skill 自动化评测平台

| 项目信息 | 内容 |
|---|---|
| **项目名称** | 基于容器隔离的 Agent Skill 自动化评测平台 |
| **项目编号** | `26d8e0078` |
| **项目社区** | SkillHub (`iflytek`) |
| **项目仓库** | https://github.com/iflytek/skillhub |
| **开源协议** | Apache License 2.0 |
| **项目难度** | 进阶 / Advanced |
| **项目导师** | 陈松年 (`snchen5@iflytek.com` / `@dongmucat`) |
| **学生姓名** | 陈凯权 (`SummCoder` / `2404174187@qq.com`) |
| **技术领域** | AI、Kubernetes、Cloud Native、DevOps |
| **编程语言** | Java、TypeScript、Python |
| **架构支持** | `linux/amd64`、`linux/arm64`、`linux/riscv64` |
| **追踪 Issue** | https://github.com/iflytek/skillhub/issues/1302 |
| **核心 PR 列表** | [#1303](https://github.com/iflytek/skillhub/pull/1303)、[#1312](https://github.com/iflytek/skillhub/pull/1312)、[#1313](https://github.com/iflytek/skillhub/pull/1313)、[#1314](https://github.com/iflytek/skillhub/pull/1314)、[#1315](https://github.com/iflytek/skillhub/pull/1315)、[#1316](https://github.com/iflytek/skillhub/pull/1316) |

---

## 一、项目概述

### 1.1 项目背景与解决的核心痛点

SkillHub 是面向企业的开源 Agent Skill 管理与分发平台，已具备 Skill 包发布、版本管理、Namespace 与 RBAC 权限控制、审计日志、对象存储及容器化部署底座。然而，Skill 并非静态声明式文本——在被真实 Agent 运行时加载执行时，Skill 会读取附属资源、运行 Python/Shell 脚本并调用工具。原有平台仅对目录结构和静态元数据做检查，存在三大缺口：

1. **静态检查无法衡量真实执行质量**：缺少统一的评测集规范（Schema）、确定性规则评分器以及真实 Agent 运行时闭环，无法验证 Skill 在实际任务中的输出准确性与版本演进回归表现。
2. **不可信脚本直接执行存在高危风险**：未经隔离的 Skill 脚本可能发起越权外网连接、窃取宿主机上游大模型 API Key、篡改只读文件、通过符号链接逃逸或触发进程/内存耗尽（Fork 炸弹、OOM）。
3. **缺少生产级任务生命周期与多副本容错治理**：缺少评测集不可变快照冻结、异步队列超时看门狗、跨实例滚动升级安全的崩溃重启任务收敛、孤儿容器/暂存目录清扫以及报告幂等防重机制。

### 1.2 项目建设目标

围绕项目产出要求与立项申请书规划，本项目在 SkillHub 中设计并落地了一套**可复现、强隔离、高可靠、可离线回归**的 Agent Skill 自动化评测平台，达成以下核心目标：

- 构建领域内聚的 `EvalDataset`、`EvalTask`、`EvalReport` 模型与数据库迁移（`V160`），定义与具体运行时解耦的 `EvalRunner` SPI；
- 完整支持 **`USER_PROVIDED`（界面展示为 `custom`）** 与 **`MODEL_GENERATED`（界面展示为 `auto`）** 两类必做评测集来源，统一通过 Schema v1 校验并冻结为不可变对象存储快照；
- 接入真实 **`OpenCode 1.19.6`** Agent 运行时，在施加**五维隔离边界**的 Docker 容器沙箱中完整挂载被测版本的全量 Skill 文件与可执行脚本并逐例运行，配合**容器内零真实密钥**的宿主机受控 stdio LLM 网关完成安全推理；
- 实现确定性规则评测器（`EXACT`、`CONTAINS`、`REGEX`、`JSON_FIELD` 加权评分）、UTF-8 边界安全的分片执行日志与 NDJSON 工具轨迹采集；
- 落地任务创建、查询、取消、超时看门狗、服务重启状态对账恢复、孤儿沙箱资源清理与三重幂等防重复报告机制；
- 交付最小化 Web 评测工作台（完整中/英/韩/俄 4 语种国际化）、跨平台一键无密钥离线回归脚本、部署与真实模型演示文档，并原生支持 **`RISC-V64`** 架构。

---

## 二、已完成工作与项目要求对照

### 2.1 项目产出要求完成情况核对表

| 产出编号 | 官方产出要求 | 完成状态 | 核心落地模块与实现要点 | 对应 PR |
|---|---|---|---|---|
| **1.1** | 支持 `custom` 导入及 `auto` 生成评测集 | **100% 完成** | `DatasetSource`（`USER_PROVIDED`↔`custom`，`MODEL_GENERATED`↔`auto`）、`EvalDatasetValidator`（Schema v1 + 4 MiB 限额 + `<think>` 与代码块剥离）、`OpenAiCompatibleEvalModelClient`、`RecordedEvalModelClient`、`FROZEN` 不可变快照 | [#1303](https://github.com/iflytek/skillhub/pull/1303)、[#1312](https://github.com/iflytek/skillhub/pull/1312) |
| **1.2** | 接入真实 Agent 运行时并执行 Skill | **100% 完成** | `DockerOpenCodeEvalRunner`（`runtimeType="opencode"`）、`eval-runner/` 多架构镜像（内置 `OpenCode 1.19.6` + `ripgrep` + `eval_harness.py`）、`SkillStageExtractor` 全量文件提取与脚本 `0755` 赋权 | [#1314](https://github.com/iflytek/skillhub/pull/1314) |
| **1.3** | 通过容器限制网络、文件、进程和资源访问 | **100% 完成** | `--network none` + 宿主机受控 stdio 网关 `EvalAgentLlmGateway`（容器零真实 API Key）；`--read-only` + `:/eval-input:ro` + 限额 `tmpfs` + `NOFOLLOW_LINKS`/`fsuid` 宿主机防护；`--cap-drop ALL` + `no-new-privileges` + `--init` + `--pids-limit` + `10001:10001`；`--cpus` + `--memory`/`--memory-swap` | [#1314](https://github.com/iflytek/skillhub/pull/1314) |
| **1.4** | 采集执行日志，生成逐例结果和综合评分 | **100% 完成** | 增量与终态 `run.log` 对象存储持久化、UTF-8 字节对齐分片流式读取、OpenCode NDJSON `trajectory.json` 采集、`EvalRuleEvaluator` 四类确定性规则加权评分与 `EvalReport` JSONB 持久化 | [#1313](https://github.com/iflytek/skillhub/pull/1313)、[#1314](https://github.com/iflytek/skillhub/pull/1314) |
| **2.1** | 支持任务创建、查询、取消和状态恢复 | **100% 完成** | `/api/v1/eval/*` 与 `/api/web/eval/*` 双前缀 REST 接口（含 `@RateLimit`、RBAC 与审计日志）、9 状态严格状态机、入队超时看门狗、冻结命名空间下安全取消、`EvalTaskLifecycleManager` 启动与定时游标分页恢复 | [#1303](https://github.com/iflytek/skillhub/pull/1303)、[#1313](https://github.com/iflytek/skillhub/pull/1313)、[#1315](https://github.com/iflytek/skillhub/pull/1315) |
| **2.2** | 清理异常任务并避免重复生成报告 | **100% 完成** | `UNIQUE(task_id)` + `SELECT ... FOR UPDATE` 悲观行锁 + 崩溃已落库报告自动挂载恢复 `SUCCEEDED`；`skillhub.eval.managed=true` 标签孤儿容器清扫与过期暂存目录清理（全部外部 I/O 置于数据库事务外） | [#1303](https://github.com/iflytek/skillhub/pull/1303)、[#1313](https://github.com/iflytek/skillhub/pull/1313)、[#1315](https://github.com/iflytek/skillhub/pull/1315) |
| **2.3** | 完成最小化页面、一键测试及部署文档 | **100% 完成** | `SkillEvaluationPanel`（技能详情页「评测」标签页 + `en`/`zh`/`ko`/`ru` 4 语种对齐 + 登出缓存清理）、`scripts/run-eval-regression.sh` & `.ps1` 无密钥全链路回归脚本、`docs/28-skill-evaluation-platform.md` 部署与真实模型演示手册 | [#1316](https://github.com/iflytek/skillhub/pull/1316) |
| **附加** | 支持 `RISC-V64` 架构与无侵入工程规范 | **100% 完成** | `python:3.11-slim-trixie` 多架构构建、`platform.machine()` 自动探测与 `opencode_riscv64_shim.py` 协议兼容工具循环（经 QEMU `linux/riscv64` 实测验证）；严格遵守仓库 DDD 分层、时间门禁与 OpenAPI 契约同步 | [#1314](https://github.com/iflytek/skillhub/pull/1314)、[#1316](https://github.com/iflytek/skillhub/pull/1316) |

### 2.2 与立项申请书开发排期的对照与方案升级

本项目按申请书规划的 7 个阶段（阶段 0 ~ 阶段 6）全部如期完成，并在落地过程中结合 SkillHub 生产架构对原申请书方案做了 **4 项关键安全性与可靠性升级**：

1. **从“容器内直连或白名单放行”升级为“全程 `--network none` + 宿主机受控 stdio 帧网关”**：彻底消除容器内持有 LLM API Key 或借白名单域名渗漏数据的隐患，宿主机侧统一强控模型标识、单任务调用次数上限（64 次）与响应体积（8 MiB）。
2. **从“单机 `@PostConstruct` 全表扫描”升级为“`ApplicationReadyEvent` + `@Scheduled` Keyset 游标分页 + 多副本滚动升级宽限期保护”**：默认 `startupReconcileAllUnowned=false` 仅结算超过 `createdAt + timeoutSeconds + graceSeconds` 的陈旧任务，避免 Kubernetes 多副本滚动重启时新实例误杀健康兄弟节点正在运行的评测容器；单节点亦可一键开启即时收敛。
3. **从“简单标记崩溃任务失败”升级为“崩溃前已生成报告无损挂载恢复”**：若进程在 `eval_report` 已写入数据库后、`eval_task` 更新终态前崩溃，重启对账会原子关联既有报告收敛至 `SUCCEEDED`，兼顾零重复报告与零成果丢失。
4. **补齐完整 `linux/riscv64` 容器运行闭环**：针对上游 Bun 单文件二进制暂未发布 `riscv64` 预编译包的问题，实现了 CLI 参数、工具链（`skill`/`bash`/`read`/`write`）与 NDJSON 事件流完全同构的 `opencode_riscv64_shim.py`。

---

## 三、核心架构与关键技术实现

### 3.1 五层系统架构与跨模块职责边界

代码严格遵循 SkillHub `skillhub-domain` → `skillhub-infra` → `skillhub-app` → `eval-runner` → `web` 的依赖方向，不引入任何跨层反向耦合：

```mermaid
flowchart TD
    UI["Web 评测工作台 (React + TanStack Query, 4 Locales)<br/>评测集导入/生成 · 快照预览 · 任务启停 · 报告/分片日志/Agent轨迹"]
    API["评测接口层 (/api/v1/eval/* & /api/web/eval/*)<br/>EvalDatasetController · EvalTaskController (@RateLimit + RBAC + AuditLog)"]
    APP["应用编排与生命周期层 (skillhub-app)<br/>EvalDatasetAppService · EvalTaskAppService · EvalTaskOrchestrator · EvalTaskLifecycleManager"]
    DOM["评测领域核心层 (skillhub-domain)<br/>EvalDataset · EvalTask (9态状态机) · EvalReport · EvalDatasetValidator · EvalRuleEvaluator · EvalRunner SPI"]
    RUN_DOC["DockerOpenCodeEvalRunner (opencode)<br/>SkillStageExtractor + EvalAgentLlmGateway"]
    RUN_REC["RecordedEvalRunner (recorded)<br/>无密钥确定性离线回归执行器"]
    SANDBOX["五维隔离 Docker 沙箱容器 (skillhub-eval-runner)<br/>--network none · --read-only · 10001:10001 · OpenCode 1.19.6 + eval_harness.py"]
    STORE["持久化基础设施 (PostgreSQL 16 V160 + ObjectStorageService)<br/>eval_dataset / eval_task / eval_report · snapshot.json / run.log / trajectory.json"]

    UI --> API --> APP
    APP --> DOM
    APP --> RUN_DOC
    APP --> RUN_REC
    RUN_DOC <-->|"Framed stdio (零 API Key 入容器)"| SANDBOX
    APP --> STORE
    RUN_DOC --> STORE
    RUN_REC --> STORE
```

### 3.2 领域模型、状态机与数据库隔离设计（`PR #1303`）

- **独立表结构（`V160__eval_platform_foundation.sql`）**：新增 `eval_dataset`、`eval_task`、`eval_report` 三张表，零修改既有表结构。
  - 外键策略：`eval_task.dataset_id` 采用 `ON DELETE RESTRICT`，防止被评测任务引用的已冻结评测集被意外删除；`namespace_id` / `skill_id` / `skill_version_id` 采用 `ON DELETE CASCADE`，与平台既有不可逆硬删除顺序（先删 `skill_version` 再删 `skill`）完全兼容，日常归档/隐藏操作完整保留历史评测记录。
  - 数据不变量约束：数据库层施加 `case_count >= 0`、`timeout_seconds > 0`、`overall_score >= 0.0 AND overall_score <= 1.0` 以及 `UNIQUE (task_id)` 报告唯一性约束；所有时间字段统一采用 `TIMESTAMPTZ`（Java `Instant`），通过 `FlywayMigrationGuardrailTest` 与 `BackendTimeGuardrailTest`。
- **9 状态严格状态机（`EvalTaskStatus`）**：

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PREPARING
    PREPARING --> QUEUED: "绑定 FROZEN 数据集"
    QUEUED --> RUNNING: "Runner 提交并记录 containerId"
    RUNNING --> SCORING: "采集输出与轨迹完成"
    SCORING --> SUCCEEDED: "幂等落库并绑定 reportId"

    PENDING --> CANCELLED
    PREPARING --> CANCELLED
    QUEUED --> CANCELLED
    RUNNING --> CANCELLED

    PENDING --> FAILED
    PREPARING --> FAILED
    QUEUED --> FAILED
    RUNNING --> FAILED
    SCORING --> FAILED

    PENDING --> TIMEOUT
    PREPARING --> TIMEOUT
    QUEUED --> TIMEOUT
    RUNNING --> TIMEOUT
    SCORING --> TIMEOUT
```

### 3.3 双来源评测集校验与不可变快照冻结（`PR #1312`）

- **来源模型与展示映射**：领域枚举 `DatasetSource` 持久化为 `USER_PROVIDED` 与 `MODEL_GENERATED`，对外响应 DTO `displayType` 与前端标签页统一映射为 `custom` 与 `auto`。
- **统一 Schema v1 校验（`EvalDatasetValidator`）**：
  - 在反序列化前先执行 `4 MiB` UTF-8 字节上限拦截，启用 `FAIL_ON_UNKNOWN_PROPERTIES` 拒绝非法字段；
  - 自动剥离大模型常见的 ` ```json ` 代码围栏及推理模型输出的 `<think>...</think>` 思考前缀（`OpenAiCompatibleEvalModelClient.stripLeadingThinkingBlocks`）；
  - 校验用例数量（`1..100`）、唯一 `caseId`、正数权重、正则表达式长度上限（512 字符）与预编译合法性，以及 `JSON_FIELD` 点分路径必填约束。
- **事务外外部调用与快照冻结**：`EvalDatasetAppService.generateAutoDataset` 通过信号量（默认上限 4 并发）限流，在只读事务读取目标版本的 `SKILL.md` 后**立即释放数据库连接**，在事务外请求上游模型，校验通过后写入 `eval/datasets/{id}/snapshot.json` 并流转为 `FROZEN`。

### 3.4 异步任务编排、规则评分器与无密钥录制回放（`PR #1313`）

- **入队即计时看门狗（`EvalTaskOrchestrator`）**：任务提交至有界线程池（`evalTaskExecutor`）的同时在 `ScheduledExecutorService` 注册任务级超时定时器，覆盖排队等待与容器运行全周期；若队列满触发 `RejectedExecutionException`，立即取消定时器并将任务安全收敛为 `FAILED`。
- **确定性规则评测器（`EvalRuleEvaluator`）**：支持 `EXACT`（首尾空白归一化精确匹配）、`CONTAINS`（子串断言）、`REGEX`（`DOTALL` 正则匹配）与 `JSON_FIELD`（自动提取 Markdown JSON 代码块并按嵌套点分路径取值比对），按 $\text{overallScore} = \frac{\sum_{i \in \text{passed}} w_i}{\sum_{i} w_i}$ 计算 `[0.0, 1.0]` 加权总分，并对入库 JSONB 的长文本做 2,000 字符安全截断预览。
- **UTF-8 多字节安全的日志流式切片**：`RecordedEvalRunner.alignUtf8SliceLength` 在按字节 `offset` / `maxBytes` 切片时自动回退尾部未闭合的 UTF-8 续字节（`0x80..0xBF`），彻底避免中文/多语种日志在分片边界出现乱码（`U+FFFD`）。
- **无密钥同链路回归（`RecordedEvalRunner`）**：实现与 `DockerOpenCodeEvalRunner` 完全一致的 `EvalRunner` 接口，从对象存储加载真实的已冻结快照、落盘 `run.log` 与 `trajectory.json` 并交由同一 `EvalRuleEvaluator` 计分。

### 3.5 五维容器隔离沙箱与零密钥 stdio 宿主机网关（`PR #1314`）

```mermaid
sequenceDiagram
    participant Orch as EvalTaskOrchestrator
    participant Stage as SkillStageExtractor
    participant Runner as DockerOpenCodeEvalRunner
    participant Harness as 容器内 eval_harness.py<br/>(--network none, uid 10001)
    participant Agent as 容器内 OpenCode 1.19.6<br/>(skill / bash / read / write)
    participant GW as 宿主机 EvalAgentLlmGateway

    Orch->>Runner: submit(task, frozenDataset)
    Runner->>Stage: stageTaskInput(全量 SkillFile + snapshot.json)
    Note over Stage: NOFOLLOW_LINKS + fsuid 校验<br/>脚本赋权 0755, 普通文件 0644
    Runner->>Harness: docker create/start (-i --network none --read-only :/eval-input:ro)
    loop 逐条评测用例 (case-0 .. case-N)
        Harness->>Harness: 拷贝整套 Skill 包至 /workspace/case-i/.opencode/skills/<slug>
        Harness->>Agent: 启动 opencode run --pure --auto --format json
        Agent->>Harness: POST http://127.0.0.1:<port>/v1/chat/completions (一次性随机 Token)
        Harness->>Runner: stdout 帧 @@SKILLHUB_EVAL@@ {"type":"llm_request",...}
        Runner->>GW: 强制锁定宿主机 model / 校验 64 次调用上限
        GW-->>Runner: 返回模型响应 (或 recorded 确定性工具调用桩)
        Runner-->>Harness: stdin 帧 @@SKILLHUB_EVAL@@ {"type":"llm_response",...}
        Harness-->>Agent: 返回 OpenAI 兼容 JSON / SSE 响应
        Agent->>Agent: 加载 SKILL.md 并真实执行包内 scripts/* 脚本与文件读写
        Agent-->>Harness: 输出 NDJSON 工具轨迹与最终回答
        Harness->>Harness: 立即清空 /workspace/case-i 与 /tmp/oc-home/case-i
        Harness-->>Runner: stdout 帧 @@SKILLHUB_EVAL@@ {"type":"case_result",...}
    end
    Harness-->>Runner: @@SKILLHUB_EVAL@@ {"type":"complete"}
    Runner->>Runner: docker rm -f + docker inspect 确认内核卸载 + 清理宿主机暂存目录
```

五维安全边界全部在宿主机侧硬编码强制注入，不依赖被测 Skill 自觉：

| 隔离维度 | 强制施加机制 | 防御风险目标 |
|---|---|---|
| **网络与凭据** | `--network none`；容器内启动 `127.0.0.1` 随机端口 + 32 字节随机 Bearer Token 代理，经私有帧通道（`close_fds=True` 隔离子进程文件描述符）转发宿主机 `EvalAgentLlmGateway` | 彻底阻断外网探测、内网 SSRF、窃取宿主机 LLM API Key 或篡改协议帧 |
| **文件系统** | `--read-only` 只读根盘；宿主机全量暂存目录以 `:/eval-input:ro` 只读挂载；仅 `/workspace`（`64m`）与 `/tmp`（`128m`）挂载 `rw,nosuid,nodev,mode=0700` 内存 `tmpfs`；宿主机 `SkillStageExtractor` 执行 `NOFOLLOW_LINKS` 与 `/proc/self/status` `fsuid` 核验 | 阻断篡改系统二进制、写入持久化后门、Zip-Slip 路径穿越及宿主机 `/tmp` 软链接提权 |
| **进程与权限** | `--user 10001:10001` 非 root 运行、`--cap-drop ALL`、`--security-opt no-new-privileges`、`--init` 僵尸进程回收、`--pids-limit 64` | 阻断容器内特权提升与 Fork 炸弹耗尽宿主机 PID 表 |
| **计算与内存** | `--cpus 1.0`、`--memory 512m`、`--memory-swap 512m`（与内存上限对齐以禁用 Swap 膨胀），所有参数经白名单正则校验后传入 `ProcessBuilder` | 阻断死循环占满宿主机 CPU、内存溢出（OOM）及命令参数注入 |
| **时间与清理** | 单例 `perCaseTimeoutSeconds` + 宿主机任务级看门狗双重超时；`finally` 块执行 `docker rm -f` 并轮询 `docker inspect` 确认异步卸载完毕后递归清理暂存目录 | 杜绝容器悬挂残留、磁盘空间泄漏与跨任务状态污染 |

### 3.6 崩溃恢复、多副本安全对账与孤儿资源清扫（`PR #1315`）

- **单真源对账（`EvalTaskLifecycleManager`）**：以 PostgreSQL 为唯一真源，在 `ApplicationReadyEvent` 与定时任务（默认每 60 秒）采用 `WHERE status IN (...) AND id > :afterId ORDER BY id ASC` **Keyset 游标分页**扫描活动任务，避免大偏移量 `OFFSET` 退化或状态变更导致漏扫。
- **三重防重复报告保障**：
  1. 数据库层：`uq_eval_report_task UNIQUE (task_id)` 唯一索引兜底；
  2. 事务行锁：正常结算（`settleSucceededWithIdempotentReport`）与恢复对账（`reconcileTaskUnderLock`）均先获取 `SELECT ... FOR UPDATE` 行锁；
  3. 断点续结：对账时若检测到 `eval_report` 已存在且任务处于 `RUNNING`/`SCORING`，直接关联既有 `reportId` 收敛为 `SUCCEEDED`，绝不二次生成或覆盖报告。
- **孤儿沙箱清扫**：通过 `docker ps -a --filter label=skillhub.eval.managed=true --format "{{.ID}}|{{.Labels}}"`（无引号 Go 模板，跨 Linux `execve` 与 Windows `CreateProcess` 兼容）定位并销毁不再对应活动任务的残留容器，同时清理超过最小存活期（120 秒）的孤儿 `task-<id>-*` 暂存目录。

### 3.7 最小化 Web 评测工作台、一键回归脚本与部署文档（`PR #1316`）

- **前端评测工作台（`web/src/features/eval/`）**：在技能详情页新增「评测（Evaluation）」标签页，纯 TanStack Query 驱动（活动任务每 2 秒自动轮询状态与增量日志），支持：
  - `custom` JSON 导入（含一键填充示例模板）与 `auto` 模型生成双标签页、`custom`/`auto` 来源徽标展示与不可变快照弹窗查看；
  - 绑定指定技能版本与已冻结评测集（或任务内按需生成 `auto` 评测集）启动评测、运行中一键取消；
  - 评测报告弹窗三视图：**评测报告**（综合得分、通过率、逐例输入/期望/实际输出/判定说明）、**执行日志**（支持分片加载与流式追踪）、**Agent 轨迹**（完整 JSON 事件树）；
  - RBAC 与优雅降级：只读访客自动隐藏写操作表单，未登录 `401` 引导登录，后端关闭评测特性 `404` 展示友好提示；登出时 `clearSessionScopedQueries` 自动清空 `['eval']` 缓存；完整对齐 `en`、`zh`、`ko`、`ru` 4 语种各 113 个翻译键值并同步更新 `docs/frontend-analytics-manifest.json`。
- **一键无密钥回归脚本与运维手册**：提供 `scripts/run-eval-regression.sh`（Linux/macOS）与 `scripts/run-eval-regression.ps1`（Windows PowerShell），以及 `docs/28-skill-evaluation-platform.md` 完整架构、配置矩阵、多副本滚动升级指南、RISC-V64 构建与真实模型演示手册。

---

## 四、PR 链接与代码贡献明细

本项目采用**模块化单提交堆叠 PR（Stacked PRs）**方式向社区仓库 `iflytek/skillhub` 交付全部代码，共涉及 **95 个文件**，累计净增 **`+15,726 / -81` 行**（含 13 个后端测试类与 5 个前端测试套件）。全部 6 个 PR 均已通过上游 **`DCO` 签名检查（`success`）**、**`license/cla` 贡献者协议检查（`success`）** 且 **`MERGEABLE`（零冲突）**：

| 序号 | 上游 PR 链接 | 分支名称 & Commit | 增量文件数 | 增量代码行数 | 核心交付内容与状态 |
|---|---|---|---|---|---|
| **1/6** | https://github.com/iflytek/skillhub/pull/1303 | `feat/eval-domain-model`<br/>`b0959a6cc8` | 26 | `+1,716 / -0` | 领域聚合根（`EvalDataset`/`EvalTask`/`EvalReport`）、状态机、`EvalRunner` SPI、`V160` 迁移与 JPA 仓储实现（**Open · DCO/CLA 已通过**） |
| **2/6** | https://github.com/iflytek/skillhub/pull/1312 | `feat/eval-datasets`<br/>`1c8cbfc34a` | 27 | `+2,634 / -0` | `custom` 导入与 `auto` 模型生成、Schema v1 校验器、4 MiB 限额、对象存储快照冻结与双前缀数据集 API（**Open · DCO/CLA 已通过**） |
| **3/6** | https://github.com/iflytek/skillhub/pull/1313 | `feat/eval-tasks`<br/>`bf2d1f48cc` | 23 | `+3,661 / -21` | 任务 REST API、异步编排器与超时看门狗、四类确定性规则评测器、UTF-8 日志分片与 `RecordedEvalRunner`（**Open · DCO/CLA 已通过**） |
| **4/6** | https://github.com/iflytek/skillhub/pull/1314 | `feat/eval-docker-runner`<br/>`73b7c3078f` | 18 | `+3,596 / -0` | 五维隔离 `DockerOpenCodeEvalRunner`、零密钥 `EvalAgentLlmGateway`、`SkillStageExtractor` 与多架构（含 `riscv64`）`eval-runner` 镜像（**Open · DCO/CLA 已通过**） |
| **5/6** | https://github.com/iflytek/skillhub/pull/1315 | `feat/eval-lifecycle-recovery`<br/>`2916886d09` | 11 | `+1,177 / -24` | `EvalTaskLifecycleManager` 启动与定时游标分页状态恢复、断点报告幂等挂载、孤儿容器与暂存目录清扫（**Open · DCO/CLA 已通过**） |
| **6/6** | https://github.com/iflytek/skillhub/pull/1316 | `feat/eval-web-and-docs`<br/>`dd215531a2` | 24 | `+3,025 / -119` | 技能详情页 Web 评测工作台（4 语种国际化）、跨平台一键无密钥回归脚本及 `docs/28-skill-evaluation-platform.md` 文档（**Open · DCO/CLA 已通过**） |
| **合计** | **追踪 Issue**: [#1302](https://github.com/iflytek/skillhub/issues/1302) | 全量 6 层线性提交链 | **95（去重）** | **`+15,726 / -81`** | 完整覆盖产出要求 `1.1 ~ 1.4`、`2.1 ~ 2.3` 及 `RISC-V64` 多架构支持 |

---

## 五、开发过程中遇到的技术难点及解决方案

### 5.1 难点一：`--network none` 断网容器内如何安全驱动真实 OpenCode Agent 调用大模型？
- **问题分析**：`OpenCode` 运行时需要请求 OpenAI-compatible `/chat/completions` 接口才能完成工具规划与推理；若开放容器网络并注入 `OPENAI_API_KEY`，被测 Skill 的恶意脚本即可直接读取环境变量或连外网泄露数据。
- **解决方案**：设计**“容器内随机 Token 回环代理 + 私有帧化 stdio 管道 + 宿主机受控网关”**三段式架构。容器保持 `--network none`，`eval_harness.py` 在 `127.0.0.1:<随机端口>` 启动仅持有一次性内存随机 Token 的本地 HTTP 代理，并以 `close_fds=True` 启动 `opencode` 子进程防止其直接读写宿主机管道；代理将请求封装为 `@@SKILLHUB_EVAL@@` JSON 帧经容器 `stdout/stdin` 交由宿主机 `EvalAgentLlmGateway` 代发，宿主机强制锁定 `model` 并限制调用上限，实现**断网隔离与真实模型推理的两全**。

### 5.2 难点二：Linux 原生 Docker Engine 下 `docker rm -f` 异步卸载竞态
- **问题分析**：在 Windows/WSL2 Docker Desktop 下 `docker rm -f` 返回后容器已不可见，但在原生 Linux 内核（GitHub Actions Ubuntu Runner）上，`docker rm -f` 进程以退出码 `0` 返回后的约 `50~150ms` 内，内核仍在异步卸载 `tmpfs`/根文件系统，此时 `docker inspect` 仍能查到处于 `Status: "removing"` 的容器，导致取消后立刻断言容器已销毁的契约测试偶发竞态失败，且后台工作线程可能与取消线程争抢状态结算。
- **解决方案**：在 `DockerOpenCodeEvalRunner.cancel()` 中调整时序为先 `workerFuture.cancel(true)` 中断工作线程再强杀进程与容器；并在 `forceRemoveContainer()` 中增加 `awaitContainerRemoved()`，以 50ms 步长轮询 `docker inspect` 直至返回非零退出码（最长 5 秒封顶），同时将 `runContainerLifecycle` 的终态落点收敛至最外层 `finally` 块，确保 `status()` 变为终态时底层容器与暂存目录已 100% 物理销毁。

### 5.3 难点三：`linux/riscv64` 架构沙箱镜像构建与运行时兼容
- **问题分析**：① Debian `bookworm` 官方 Python slim 镜像未提供 `linux/riscv64` 清单；② `Dockerfile` 中若设置 `ARG TARGETARCH=amd64`，在传统非 BuildKit `docker build` 下会导致 `riscv64` 容器误下载 `x86_64` ELF 二进制并在启动时报 `exit code 127`；③ OpenCode 官方基于 Bun 编译的单文件二进制尚未发布 `linux/riscv64` 版本。
- **解决方案**：① 将基础镜像升级至原生支持 `linux/riscv64` 的 `python:3.11-slim-trixie`；② 移除 `ARG TARGETARCH` 硬编码默认值并在 `install_opencode.py` 中使用 `platform.machine()` 探测真实容器架构（`x86_64` / `aarch64` / `riscv64`）；③ 编写纯 Python 标准库实现的 `opencode_riscv64_shim.py`（支持相同 CLI 参数、`skill`/`bash`/`read`/`write` 工具循环、`Path.is_relative_to` 严格路径围栏及同构 NDJSON 轨迹输出），在 QEMU `linux/riscv64` 容器中实测通过。

### 5.4 难点四：多副本 Kubernetes 滚动重启下的任务恢复误杀与慢 I/O 占锁问题
- **问题分析**：多副本部署滚动升级时，若新启动节点无脑将数据库中所有 `RUNNING` 任务置为 `FAILED`，会误杀其他存活副本正在正常执行的任务；同时若在 `@Transactional` 方法内执行 `docker rm -f` 或远程 LLM 调用，极易耗尽 HikariCP 连接池。
- **解决方案**：全链路采用编程式 `TransactionTemplate` 精确裁剪事务边界——所有外部 LLM 调用、对象存储上传、Docker CLI 与文件清理均在事务外执行；恢复管理器默认启用 `startupReconcileAllUnowned=false` 宽限模式，仅对超过 `createdAt + timeoutSeconds + graceSeconds` 的失联陈旧任务获取 `FOR UPDATE` 行锁进行收敛。

---

## 六、测试验证与端到端演示结果

### 6.1 一键无密钥离线回归测试（13 个后端套件 + 5 个前端套件）

执行 `bash scripts/run-eval-regression.sh`（或 `pwsh -File scripts/run-eval-regression.ps1`），脚本在启动前自动 `unset` 所有外部 API Key 环境变量，强制验证无密钥条件下的完整闭环：

1. **领域与校验单元测试**：`EvalDatasetTest`、`EvalTaskStateMachineTest`、`EvalReportAndRunnerTypesTest`、`EvalDatasetValidatorTest`、`EvalRuleEvaluatorTest`、`SkillStageExtractorTest`（覆盖 symlink 拦截、Zip-Slip 防护、`fsuid` 核验）、`OpenAiCompatibleEvalModelClientTest`（覆盖 `<think>` 剥离、超长响应截断与错误脱敏）。
2. **Runner 统一契约与真实五维沙箱对抗测试**：`RecordedEvalRunnerContractTest` 与 `DockerOpenCodeEvalRunnerIntegrationTest` 共用同一抽象契约基类 `AbstractEvalRunnerContractTest`；在真实 `skillhub-eval-runner` 容器内执行 `scripts/probe.py` 对抗探针，实测断言：**外网与宿主机端口连接 100% 阻断（`networkBlocked=true`）、根盘与输入卷只读（`rootfsReadOnly=true, inputMountReadOnly=true`）、`/workspace` 可写且用例间清空、`UID=10001`、`CapEff=0000000000000000`、`NoNewPrivs=1`、容器环境变量零真实密钥、取消后容器与暂存目录 100% 销毁**。
3. **Testcontainers PostgreSQL 16 全链路集成测试**：`EvalPersistenceTest`、`EvalDatasetFlowIntegrationTest`、`EvalTaskFlowIntegrationTest`（覆盖命名空间冻结后取消任务、看门狗超时、队列满拒绝、幂等防重复报告）、`EvalLifecycleRecoveryIntegrationTest`（覆盖各非终态崩溃恢复、已有报告挂载恢复 `SUCCEEDED`、孤儿容器与目录清扫）。
4. **前端组件、多语种与埋点清单测试**：`skill-evaluation-panel.test.tsx`、`notification-session.test.ts`、`ko-locale.test.ts`、`ru-locale.test.ts`、`analytics-manifest.test.ts`。

### 6.2 GitHub Actions 云端 Linux 全矩阵流水线验证结果

全部代码已在 GitHub Actions 云端 Ubuntu Linux + PostgreSQL 16 + Docker Engine + QEMU 多架构环境中完成全套自动化构建与验证：

| 验证流水线名称 | 覆盖验证范围 | 运行状态 | 云端验证记录链接 |
|---|---|---|---|
| **Verify Eval Sandbox & RISC-V64** | 构建 `linux/amd64` 与 QEMU `linux/riscv64` 沙箱镜像并实机运行验证 + 执行 `bash scripts/run-eval-regression.sh` 全量 13 后端（含真 Docker 容器隔离测试）+ 5 前端套件 | **PASSED (`success`)** | [Run #52718377066](https://github.com/SummCoder/skillhub/actions/runs/52718377066) |
| **backend-tests (PostgreSQL 16)** | 全仓后端单元与 PostgreSQL 16 Testcontainers 集成测试（含 Flyway `V1..V160` 迁移门禁与时间门禁） | **PASSED (`success`)** | [Run #52718377047](https://github.com/SummCoder/skillhub/actions/runs/52718377047) |
| **PR Tests (Node 22 / Node 24 / Java)** | 前端 TypeScript 类型检查与生产构建（Node 22 & 24 双矩阵）、Vitest 全量测试、服务端单元测试与文档构建 | **PASSED (`success`)** | [Run #52718377005](https://github.com/SummCoder/skillhub/actions/runs/52718377005) |
| **PR E2E Tests (Real Services)** | 多容器真实后端集群 + PostgreSQL + Redis + Playwright 浏览器端到端回归测试 | **PASSED (`success`)** | [Run #52718376915](https://github.com/SummCoder/skillhub/actions/runs/52718376915) |
| **RISC-V Images** | 仓库级 `linux/riscv64` 容器镜像兼容性构建校验 | **PASSED (`success`)** | [Run #52718377093](https://github.com/SummCoder/skillhub/actions/runs/52718377093) |
| **PR Scripts** | Shell / 工作流脚本安全与规范性测试 | **PASSED (`success`)** | [Run #52718377049](https://github.com/SummCoder/skillhub/actions/runs/52718377049) |

### 6.3 申请书质量指标达成度与真实模型端到端演示

对照立项申请书第 `5.3` 节设定的四项核心质量指标：
- **隔离拦截率：`100%`**（外网/宿主机探测、根盘/输入卷写入、软链接越界、特权能力均被沙箱 100% 拦截）；
- **任务收敛正确率：`100%`**（`PENDING`/`PREPARING`/`QUEUED`/`RUNNING`/`SCORING` 各阶段崩溃后均按契约准确收敛至 `FAILED`/`TIMEOUT`/`CANCELLED`/`SUCCEEDED`）；
- **报告幂等性：`100%`**（并发结算、取消竞态与崩溃重放均保证单任务至多生成唯一一份 `EvalReport`）；
- **端到端可复现性：`100%`**（冻结快照不可篡改，录制响应下多次运行逐例得分与综合得分完全一致）。

同时，已完成使用真实大模型（OpenRouter `deepseek/deepseek-v4.1-flash-1214`）与真实 `OpenCode 1.19.6` Docker 沙箱的 Web 端到端全流程实机录屏演示（覆盖 `custom` 导入冻结、快照查看、`auto` 模型生成冻结、Docker 隔离任务运行、分片日志、Agent 轨迹与评分报告查看，完整演示见 Tracking Issue [#1302](https://github.com/iflytek/skillhub/issues/1302)）。

---

## 七、总结与后续演进展望

### 7.1 后续可继续演进的方向

基于本项目已落地的 `EvalRunner` SPI、冻结快照协议与五维沙箱底座，后续可在社区中向以下三个方向平滑扩展：

1. **多领域预置沙箱镜像矩阵（Runtime Image Profiles）**：针对依赖专业工具链的复杂 Skill（如文档排版 `python-pptx`/LibreOffice、数据分析 Pandas、3D 参数化建模 OpenSCAD 等），在保持 `--network none` 断网安全前提下提供可选的预构建领域沙箱镜像标签。
2. **沙箱内独立文件产物断言（Artifact Validator）**：在当前文本/JSON 规则评测基础上，支持由 `eval_harness.py` 在清理 `/workspace` 前对 Skill 生成的目标产物文件执行独立的存在性、结构或校验脚本断言，避免仅依赖 Agent 文本自述。
3. **多模态与语义混合裁判（VLM / LLM-as-a-Judge 互补评分）**：针对前端页面生成、演示文稿制作等偏视觉表现力的 Skill，在确定性规则保障功能底线的基础上，经宿主机受控网关引入可选的多模态/语义评分维度。

### 7.2 个人总结与致谢

衷心感谢开源之夏组委会提供的宝贵实践平台，感谢项目导师陈松年老师在课题方向、架构边界与安全隔离标准上的专业指引。通过这四个月在 `iflytek/skillhub` 社区的深度开发，我不仅系统实践了企业级多模块 DDD 架构、高并发状态机与行锁事务边界设计、Linux 容器内核隔离（cgroups / namespaces / capabilities / tmpfs）以及 `RISC-V64` 跨架构构建验证，更深刻体会到“默认最小权限、契约先行、可复现可验证”的开源工程文化。后续我将持续跟进全部 PR 的社区评审与合入工作，并继续参与 SkillHub 社区的长期维护与演进。
