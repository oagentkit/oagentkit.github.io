# 模块总览

oagentkit 是 **14 个独立发版的 Go 模块**，依赖严格自底向上，每仓独立 SemVer + 独立 CI。

> 每个仓库根目录都有 `AGENTS.md` —— 面向 AI Agent 的权威规范与硬规则。

## tier 0 · 基础层

*零仓内依赖或仅依赖同仓包*

| 模块 | 说明 | 仓内依赖 |
| --- | --- | --- |
| [`guardx`](/modules/guardx.html) | 脱敏/出口围栏/权限判定/沙箱档位/跨进程协议 | <span class="matrix-tier">—</span> |
| [`runtime`](/modules/runtime.html) | agent 进程运行时——流式节控/泛型事件总线/子进程环境/热插拔/钩子 | <span class="matrix-tier">—</span> |
| [`textx`](/modules/textx.html) | 文本/差异/会话/报告纯函数集 | <span class="matrix-tier">—</span> |
| [`toolname`](/modules/toolname.html) | 工具名 → 程序内标识符的单一真相（规范名判定 + 规整） | <span class="matrix-tier">—</span> |

## tier 1 · 能力层

*依赖 tier 0*

| 模块 | 说明 | 仓内依赖 |
| --- | --- | --- |
| [`promptx`](/modules/promptx.html) | system prompt 分段组装/运行中转向/文件读后写一致性 | <span class="matrix-tier">`textx`、`guardx`</span> |

## tier 2 · 集成层

*依赖 tier 0/1 + 重第三方地板*

| 模块 | 说明 | 仓内依赖 |
| --- | --- | --- |
| [`llm`](/modules/llm.html) | 模型客户端/降级链/预算/成本/阶段路由/调用观测 | <span class="matrix-tier">`textx`</span> |
| [`mcpkit`](/modules/mcpkit.html) | MCP 客户端/工具池/建连单飞 | <span class="matrix-tier">—</span> |
| [`obs`](/modules/obs.html) | 敏感操作的结构化审计留痕 | <span class="matrix-tier">`guardx`</span> |
| [`queue`](/modules/queue.html) | DB 即队列 + Postgres 选主 Lease | <span class="matrix-tier">—</span> |
| [`rag`](/modules/rag.html) | 知识检索与本体层——向量化/混合召回/重排 + 实体关系本体契约 | <span class="matrix-tier">`textx`、`guardx`</span> |
| [`skillkit`](/modules/skillkit.html) | SKILL.md 渐进披露 + 领域包契约 + 装配血缘 | <span class="matrix-tier">`textx`、`guardx`</span> |
| [`toolgate`](/modules/toolgate.html) | 工具优先级/并发调度/操作审计门/不可绕过的调用链 | <span class="matrix-tier">`guardx`、`mcpkit`、`toolname`</span> |
| [`tools`](/modules/tools.html) | CLI 编码 agent 统一调用/公开检索/git 沙箱/SAST 扫描/Shell 静态裁决 | <span class="matrix-tier">`textx`、`guardx`、`toolname`、`toolgate`</span> |

## tier 3 · 编排层

*依赖 llm 等 tier 2 门面*

| 模块 | 说明 | 仓内依赖 |
| --- | --- | --- |
| [`agent`](/modules/agent.html) | ReAct 运行样板/反思循环/意图路由/多专家黑板/派发守卫/澄清 | <span class="matrix-tier">`llm`、`textx`</span> |

## 基建仓

| 仓 | 角色 |
| --- | --- |
| [`agentkit`](https://github.com/oagentkit/agentkit) | 门面仓——已退役（v1.9.0）：48 个 re-export 转发包全部删除，module 保留声明 + 零依赖 go.mod 作墓碑与迁移指引。退役条件机器化为 retireWhen（matrix-tools#196）并已提前执行（见 retired 字段）；门面族守卫（verify_facade_retirement / packages / symbols / tier_table / release）对 retired 状态全部豁免或改判墓碑形状 |
| [`.github`](https://github.com/oagentkit/.github) | org profile + 共享 reusable workflow（照抄 oekit/.github，改 org 与域名） |
| [`matrix-tools`](https://github.com/oagentkit/matrix-tools) | 版本矩阵生成/审计/巡检（照抄 oekit/matrix-tools：gen_versions.py、ekit2oekit.py 同源思路） |
| [`oagentkit.github.io`](https://github.com/oagentkit/oagentkit.github.io) | llms.txt 模块索引 + 文档站点 |

## 已退役的包：breaker

`breaker` 已从本矩阵移出，迁往 `github.com/oekit/concurrency/breaker`。**退役是分阶段完成的**——消费方先改依赖上游、上游能力补齐，最后才删包，任何一步提前做都是构建断裂。

- 消费方：llm/breaker.go —— 只做按模型名分桶 + 转发，不再有任何本地语义兜底
- 上游需求链（全部已关闭）：
  - [`#17`](https://github.com/oekit/concurrency/issues/17) —— 三态 + 代绑定 + 探测时限 —— 已落地 v0.9.0
  - [`#19`](https://github.com/oekit/concurrency/issues/19) —— 冷却期与探测时限解耦（WithCooldown）—— 已落地 v0.12.0
  - [`#20`](https://github.com/oekit/concurrency/issues/20) —— 计数型触发（WithConsecutiveFailures）—— 已落地 v0.12.0
  - [`#25`](https://github.com/oekit/concurrency/issues/25) —— 计数型只切状态、切不了放行决策 —— 已落地 v0.13.0，llm 侧兜底已删除
- 状态：已完成：llm v0.4.0 起全量使用上游 GenBreaker

退役完整时间线见 [`runtime` 模块页](/modules/runtime.html) 的「本仓硬规则」。

## 已退役的包：llm/llm

- 上游需求链（全部已关闭）：
  - [`#47`](https://github.com/oagentkit/llm/issues/47) —— 需求：llm/llm 扁平化后缺兼容子包 —— 跨大版本升级的下游需整仓改 import 路径（已关闭）
  - [`#48`](https://github.com/oagentkit/llm/issues/48) —— 实现：补 llm/llm 兼容层 —— 恢复 v0.7.0~v0.8.0 的历史 import 路径（已合入 llm v0.18.0）
- 状态：已完成：llm v0.22.0 删除兼容镜像（BREAKING，llm#181）——旧路径 import 一律改根包 github.com/oagentkit/llm（符号同名，调用点零改动）

退役完整时间线见 [`llm` 模块页](/modules/llm.html) 的「本仓硬规则」。

## 已迁移的包：obs/langfuse

`obs/langfuse` 已从 `obs` 仓移出，迁往 `github.com/oagentkit/llm/obsx`（**仍在矩阵内**——能力没有消失，只是搬到了同域的模块）。**迁移是分阶段完成的**：承接方先具备能力、来源方才删路径，两边必须一起落地，缺一不可。

- 消费方：llm/obsx —— Langfuse 写/发射端与读端同域；读端实现迁入本包
- 上游需求链（全部已关闭）：
  - [`#129`](https://github.com/oagentkit/obs/issues/129) —— langfuse 读端并入 llm/obsx（读写同域）；obs 降为 audit 单包仓 —— 已落地
- 状态：已完成：obs 删除 obs/langfuse（BREAKING）——旧路径 import 一律改 github.com/oagentkit/llm/obsx（承接方 llm#231 已合）

迁移完整时间线见 [`obs` 模块页](/modules/obs.html) 的「本仓硬规则」。

## 已移除的包

- `<root>` —— 仓根 integration_test.go 依赖全部包，拆分后无处安放

## 相关

- [快速开始](/guide/getting-started.html)
- [架构总览](/guide/architecture.html)
- [CI 门禁与模块规则](/guide/contributing.html)
