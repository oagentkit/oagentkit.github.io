# toolgate

工具治理——优先级三层约束/注解驱动并发调度/操作审计门/构造期不可绕过的工具调用链/工具名净化

## 概况

| 项 | 值 |
| --- | --- |
| 层 | tier 2 · 集成层（依赖 tier 0/1 + 重第三方地板） |
| oekit 对应 | `middleware（toolname 源自 oekit/pkg：v0.58.2 标 Deprecated、v0.59.0 删除）` |
| 仓内依赖 | `guardx`、`mcpkit` |
| 被依赖 | `tools` |
| 第三方地板 | `github.com/cloudwego/eino`、`gopkg.in/yaml.v3` |
| 包数 | 7 |

## 安装

```bash
go get github.com/oagentkit/toolgate@latest
```

源码与该仓 `AGENTS.md`：[oagentkit/toolgate](https://github.com/oagentkit/toolgate)

## 包

| 包 | 说明 |
| --- | --- |
| `toolprior` | 工具优先级三层约束（收紧语义，下层已设的限制不得放宽） |
| `toolsched` | 注解驱动的工具并发调度（依赖分层 + 并行切组；并行许可按 `Hints` 三态判定——破坏性一票否决、幂等显式优先、只读次之、**未声明注解保守不并行**；**不做语义去重**——调度层无去重键可算，语义重复调用由宿主在装配前合并） |
| `policy` | 操作审计门：敏感工具调用的策略判定 |
| `gatecheck` | 审批层与沙箱层的联合判据——「两层是否都同意」的单点（policy 审批裁决 × guardx/sandbox 档位与预算） |
| `preset` | 具名权限预设：把「隔离档位 × 审批模式 × 出口策略」三件散参数收成一份不可变、可自检的整份配置 |
| `tooldisclose` | 渐进式工具披露 + 执行门禁：模型可见面从 schema 派生（toolname 净化单源）、披露完整性门两类失败二分（在目录未取回=可恢复 / 不在目录=不可恢复）、检索/占位符、guardx/invoke Stage 适配；自 goagent-kernel#660 收编（toolgate#189） |
| `toolname` | 工具名 → 程序内标识符：IsJSIdent 判定原样可用、Normalize 给出规整名（数字开头补 _、前导非法字符跳过、已开始后记 _） |

## 本仓硬规则

以下约束出自该仓 `AGENTS.md`。**改代码前先读仓库根目录的 `AGENTS.md`**，此处是摘要，不是替代。

- 优先级三层约束是**收紧**语义：上层只能进一步限制，**不得放宽**下层已设的限制。
- 并发调度**不做语义去重**（`Call` 无参数字段，执行体参数活在 `Task.Run` 闭包里，调度层没有「name+归一化参数」去重键可算，oagentkit/toolgate#41）——语义重复调用的合并由宿主在装配前自做。并行许可由 `Hints` 三态（ReadOnly/Idempotent/Destructive）判定：破坏性一票否决、幂等显式优先、只读次之，**未声明注解保守不并行**（匿名与具名同侧，toolgate#136）。
- **`invoke` 已迁至 `github.com/oagentkit/guardx/invoke`**（v0.12.0）：框架无关的原语不该被本仓的 eino 地板拖住。`policy` 改为依赖 guardx/invoke（tier2 → tier0，方向合法）。
- **`toolname`（2027-01-02 自独立仓 oagentkit/toolname 并回，toolgate#251）**：保持零依赖纯函数形态（只 import 标准库），不得为它引入第三方依赖。`Normalize` **不保证唯一**（`get-logs` 与 `get_logs` 同得 `get_logs`），撞名是否允许由调用方判定——本包只提供规则，不做集合级判定。规整规则必须**两侧一致**：生产侧（形态派生）与消费侧（绑定挂载）共用同一套字符规则；改一边不改另一边 ⇒ 契约静默断掉（症状是「工具在目录里，程序就是调不通」）。

## 日志约定

- 日志走 `oekit/logx`，组件 logger 用 `logx.Delegating("oagentkit-toolgate")`。
- 被拒的工具调用属审计事件，字段需带工具名、调用者、拒绝原因。

## 相关

- [架构总览](/guide/architecture.html) —— 分层不变量与依赖方向
- [AI Agent 编排](/guide/ai-agent.html)
- [工具接入与治理](/guide/tools-and-mcp.html)
