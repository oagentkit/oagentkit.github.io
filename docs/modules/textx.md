# textx

文本与差异处理——增量切片/unified diff 解析/代码符号索引/会话滚动窗口与压缩/评审报告指纹

## 概况

| 项 | 值 |
| --- | --- |
| 层 | tier 0 · 基础层（零仓内依赖或仅依赖同仓包） |
| oekit 对应 | `pkg` |
| 仓内依赖 | —（零仓内依赖） |
| 被依赖 | `promptx`、`llm`、`rag`、`skillkit`、`tools`、`agent` |
| 第三方地板 | 零 |
| 包数 | 10 |

## 安装

```bash
go get github.com/oagentkit/textx@latest
```

源码与该仓 `AGENTS.md`：[oagentkit/textx](https://github.com/oagentkit/textx)

## 包

| 包 | 说明 |
| --- | --- |
| `textutil` | 按行边界把文本切成 ≤target(rune) 的增量片，凑片不跨行 |
| `diffx` | unified diff 解析纯函数 |
| `codeintel` | 轻量代码符号索引 |
| `compact` | 会话压缩策略面：auto-compact 判定（阈值/熔断/token 双轨）+ 压缩/恢复 |
| `conversation` | 多轮会话历史原语：滚动窗口切分、历史渲染 |
| `reportutil` | 评审/评测报告后处理：severity 归并、sampling、stats、Fingerprint 精确指纹 |
| `gotyped` | go/types 精确调用边抽取——嵌套模块隔离 go/packages 重依赖（x/tools 等），根模块 tier 0 地板零抬升；产出 caller→callee 结构化边，替换词法面同名假边 |
| `budget` | 上下文窗口输入侧预算：分段计量 + `MaxInput` 窗口钳位 + 压实计划骨架（摘要生成与原文落盘留宿主接口） |
| `spill` | 溢出存档平面单源：截断落盘 / 分页取回 / 控制台取回面共用同一套文件名净化、会话隔离与分页语义（写侧落盘由 `Save` 承担，页边界不切坏多字节字符） |
| `offload` | 内联大对象外置：内容寻址落盘 + 历史里只留占位文本（`ExtForMimeType` 显式覆盖表防扩展名静默改键） |

## 本仓硬规则

以下约束出自该仓 `AGENTS.md`。**改代码前先读仓库根目录的 `AGENTS.md`**，此处是摘要，不是替代。

- 保持**零仓内依赖的纯函数形态**：能用返回值表达的错误不要用回调里的副作用。
- 涉及 token / 预算的判定（如 `compact` 的双轨 auto-compact）必须有边界测试，
  阈值不得写死在实现里。
- **本仓含嵌套子模块** `gotyped`（go/packages 重依赖隔离，根模块 tier 0 地板零抬升，import 路径不变但版本线独立）。主模块必须保持零外部依赖——import 根模块任一包不该把 x/tools 拖进下游模块图。

## 日志约定

- **本仓不引入日志依赖。** tier0 加日志等于给所有下游抬地板；需要观测输出时返回 error 或交给调用方。

## 相关

- [架构总览](/guide/architecture.html) —— 分层不变量与依赖方向
