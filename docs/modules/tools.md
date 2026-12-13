# tools

外部工具接入——CLI 编码 agent 统一调用/公开资料检索/git 工作副本沙箱/确定性 SAST 扫描/Shell 命令静态裁决

## 概况

| 项 | 值 |
| --- | --- |
| 层 | tier 2 · 集成层（依赖 tier 0/1 + 重第三方地板） |
| oekit 对应 | `kitex-examples` |
| 仓内依赖 | `textx`、`guardx`、`toolname`、`toolgate` |
| 被依赖 | —（矩阵叶子） |
| 第三方地板 | `github.com/cloudwego/eino`、`mvdan.cc/sh/v3`、`github.com/dop251/goja` |
| 包数 | 10 |

## 安装

```bash
go get github.com/oagentkit/tools@latest
```

源码与该仓 `AGENTS.md`：[oagentkit/tools](https://github.com/oagentkit/tools)

## 包

| 包 | 说明 |
| --- | --- |
| `acpx` | CLI 编码 agent 统一调用（claude / codex / gemini / kimi / mcode 等） |
| `acpx/codexparse` | codex exec --json JSONL 协议解析内核：会话多键名 / 消息多形态 / 失败分类（error·turn.failed·stream_error）/ 用量别名归一（只有费用不冒充用量）；全量 Scan 与流式 ScanLine 两形态共用一个内核，判据以 runtime externalharness 全量版为准合并（Experimental） |
| `websearch` | 公开资料检索抽象，接口可插拔（缺省 SearXNG 自建实例） |
| `workcopy` | Git 工作副本沙箱：隔离环境 + merge-base 校验 |
| `sast` | 确定性 SAST 前置扫描（不执行被扫代码） |
| `bashguard` | Shell 命令静态风险裁决（自 guardx/bashguard 迁入）：经真 shell AST 判定只读性，不执行命令 |
| `bgjob` | 远程后台作业 marker 协议原语：经宿主既有 SSH 会话起「脱离会话的长任务」，退出码走 marker 文件做终态探测与收尾（tools#106） |
| `cmdpolicy` | 命令级放行裁决与事实面：前缀 token 规则 + 三态裁决（allow 放行 / prompt 需人审 / forbidden 禁止），规则自带样例、加载期自检；裁决与事实同仓，只收机制，业务词表由宿主注入 |
| `harness` | 外部 CLI agent 执行的进程事实强判据收尾骨架：三条不可协商（超时不是完成/取消不是完成/截断不是完整成功）+ ApplyProcessFacts 打回 partial + Synthesize 按进程事实合成最小结果 + StartupFailed 基础设施故障上抛；判据以 runtime externalharness 强口径为准合并（Experimental） |
| `ptc` | 程序式执行后端：进程内 goja VM（保守 JS 子集+三重预算）+ 子进程后端（guardx/wire 零泄漏取消、procx 内存兜底单源）；自 goagent-kernel 收编（tools#250 / kernel#658 目的地修正案） |

## 本仓硬规则

以下约束出自该仓 `AGENTS.md`。**改代码前先读仓库根目录的 `AGENTS.md`**，此处是摘要，不是替代。

- **CLI 编码 agent 调用必须隔离环境**（用 `runtime.ChildEnv` 构造最小环境），
  不得继承完整宿主环境 —— 凭据泄漏面。
- `workcopy` 的 git 操作必须限制在沙箱目录内，`EnsureMergeBase` 失败要显式报错，
  不得跳过继续。
- SAST 扫描是**确定性前置扫描**，不执行被扫代码。
- **`bashguard` 自 `guardx/bashguard` 迁入**（v0.10.0）：它依赖 `mvdan.cc/sh/v3`（真 shell AST 解析），而 guardx 是 tier 0 零依赖底层。语义不变（静态解析、不执行命令），只是 import 路径变了。

## 日志约定

- 日志走 `oekit/logx`，组件 logger 用 `logx.Delegating("oagentkit-tools")`。
- 子进程输出落日志前过 `guardx/logredact` —— 外部 CLI 的输出不可信。

## 相关

- [架构总览](/guide/architecture.html) —— 分层不变量与依赖方向
- [工具接入与治理](/guide/tools-and-mcp.html)
