# goagent-runtime

Agent 运行时装配层：把 goagent-kernel 的确定性机制装配成业务方可直接用的 runtime（Loop/Pipeline/存储/事件接线与默认口径）

## 概况

| 项 | 值 |
| --- | --- |
| 层 | tier 5 · 装配层（依赖 goagent-kernel + agent，只接线不另写判据） |
| oekit 对应 | `bootstrap` |
| 仓内依赖 | `agent`、`goagent-kernel`、`guardx` |
| 被依赖 | —（矩阵叶子） |
| 第三方地板 | `github.com/jackc/pgx/v5`、`modernc.org/sqlite` |
| 包数 | 28 |

## 安装

```bash
go get github.com/yi-nology/goagent-runtime@latest
```

源码与该仓 `AGENTS.md`：[yi-nology/goagent-runtime](https://github.com/yi-nology/goagent-runtime)

## 包

| 包 | 说明 |
| --- | --- |
| `chat` | 供应商中立模型窄接口（单方法非流式契约保底 + Delta 流式承载 + DeltaAggregator 归并器） |
| `pipeline` | 工具注册与副作用施加映射（幂等键/资源互斥/重试安全声明 → kernel sideeffect） |
| `agentloop` | 可恢复回合循环：预算→模型→审批→施加→Joint 联合提交→账本续跑 |
| `adjudicate` | 副作用未知态的周期裁决框架（枚举→grace→Resolver 链→kernel Runner.Reconcile） |
| `storage` | 存储判据面 Provider 聚合契约 + 内存实现（零驱动边） |
| `storage/sqlitestore` | standalone 形态 SQLite Provider 绑定（驱动边只在此包） |
| `sqliteadapter` | SQLite(WAL) 参考实现：11 面统一门面（kernel 契约套件同源） |
| `pgstore` | PostgreSQL 参考实现：11 面统一门面 + Outbox 事件面 + SIGKILL 故障恢复 e2e |
| `runtime` | 模板装配（NewEmbedded 内存 / NewStandalone SQLite） |
| `cluster` | 多副本模板装配（PG + worker 池：认领/租约/接管代次/跨副本事件面） |
| `observe` | eventbus → 宿主回调薄适配 |
| `containerbackend` | 容器执行后端参考实现（Docker/K8s Job）——宿主抄它不 import 它 |
| `bridge/llmchat` | 钦定适配器：oagentkit/llm → chat.Model（嵌套模块，LLM SDK 边只在 bridge） |
| `bridge/einotool` | 钦定适配器：eino InvokableTool → pipeline.Tool（副作用闸字段不猜） |
| `bridge/einochat/convert` | eino↔chat 纯形状映射（消息/工具规格/工具调用）——llmchat 与宿主各持一份转换实现必然漂移，故收敛为一份（#60） |
| `trace` |  |
| `agentiface` |  |
| `preset` | 五形态标准装配（真装配非转发，ADR-004 落地面）：Simple/ReAct/Workflow/Multi/Long-running 各自默认口径——装配→会话→Run→Close 一体 |
| `externalharness` | 外部 Coding Harness（Codex / Claude Code / OpenCode / 通用 CLI）执行装配面：把宿主 Adapter 接到 kernel delegate.Executor 契约上（Experimental） |
| `externalharness/container` | External Harness 的容器执行后端装配：把同一条 argv 跑进 containerbackend.SessionBackend 驻留环境（Docker/K8s/OpenSandbox 由宿主注入）——超时/取消/截断仍按进程事实覆盖 Adapter 的解析结果（Experimental） |
| `artifactstore` | 产物存储 SPI（Runtime 装配层 R-04）：判据归 kernel artifact，落库形态由适配器选 |
| `artifactstore/artifactstoretest` | artifactstore 存储适配器的共享契约套件：摘要相符 + 未知引用 fail-closed |
| `artifactstore/localfs` | 产物存储 SPI 的本地文件系统适配器（参考实现） |
| `artifactstore/s3` | 产物存储 SPI 的对象存储（S3）适配器——独立版本线的嵌套模块 |
| `control` | 会话控制面装配：指令先落地、安全点消费、存储版本+运行代次双条件 CAS、指令 ID 幂等、进程重启后未消费指令可恢复 |
| `profile` | Agent Execution Profile 契约与装配接口：一份版本化声明，Runtime/Cluster/Remote/SessionOptions 四种配置面共用 |
| `workflow` | 定步流程执行器装配层：身份+生命周期+持久化+变量+组合；控制流复用 oekit/workflow（不实现第二套流程引擎） |
| `workspace` | Workspace 生命周期装配：task/run/session/shared-readonly/isolated-writable 五类作用域挂到会话驻留面 |

## 本仓硬规则

以下约束出自该仓 `AGENTS.md`。**改代码前先读仓库根目录的 `AGENTS.md`**，此处是摘要，不是替代。

### 判据单源纪律（ADR-0001/0002）

- 判据全部来自 goagent-kernel 契约（sideeffect/taskboard/checkpoint/roundguard/eventbus），本仓**只做接线不另写第二套**：三套副作用闸实现（storage 内存/sqliteadapter/pgstore）都跑 kernel `sidetest` 共享套件。
- **驱动边分包**：`storage` 纯判据零驱动（scripts/check-dep-edges.sh 门禁）；驱动只落在 sqliteadapter/pgstore。
- **LLM SDK 边嵌套模块**：`bridge`（独立 go.mod）承载 llm/eino 适配器（llmchat/einotool），主 module 零 LLM SDK import（ADR-0003）；不用 bridge 的宿主依赖图里没有 eino。
- 命名消歧：`oagentkit/runtime`（tier 0）是家族生命周期原语仓（hookx/hotplug/notifyx/pacer/progress）；本仓是装配层，`goagent-` 前缀即家族装配层约定。
- 发版纯 git tag；2026-11-26 归属回迁：oagentkit → yi-nology org（v0.8.0 起；v0.7.0-v0.7.1 的 oagentkit tag 只能经 oagentkit 路径消费）。

## 日志约定

- 日志走 `oekit/logx`；loop/cluster 的关键事件（审批挂起/接管/对账）经 `eventbus` 发结构化事件。

## 相关

- [架构总览](/guide/architecture.html) —— 分层不变量与依赖方向
