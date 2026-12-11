# AGENTS.md — oagentkit/oagentkit.github.io

> oagentkit 文档站 —— VitePress 源（`docs/`），GitHub Pages 线上站
> 线上地址：[https://oagentkit.github.io](https://oagentkit.github.io)
> 定位：**本仓只有文档，没有 Go 代码** —— 矩阵里 14 个模块仓各自独立发版，
> 本仓负责把它们讲清楚（模块页、架构指南、依赖图、AI Agent 入口 `llms.txt`）。

## 本仓包含

```
docs/
├── .vitepress/config.mts      站点配置：导航、侧边栏、主题色、editLink、双语 locales
├── .vitepress/modules-nav.json 生成物（14 模块的侧边栏数据）
├── .vitepress/graph-data.json  生成物（依赖图数据：tiers / nodes / edges / dependents）
├── .vitepress/theme/lang.ts    按系统语言自动选中文/英文 + 语言切换器共用逻辑
├── index.md                    首页（矩阵表由 parts/matrix-table.md 注入）
├── guide/                      8 篇指南（手写，不受生成物约束）
├── modules/                    14 个模块页 —— 生成物
├── parts/matrix-table.md       首页矩阵表 —— 生成物
├── en/                         英文镜像（/en/ locale）：index.md + guide/ 手写翻译
│   └── parts/matrix-table.md   英文首页矩阵表 —— 生成物
└── public/                     原样拷贝：llms.txt / versions.json / logo.svg / robots.txt
data/modules.json               站点侧模块数据源（matrix-tools 的副本）
data/i18n-en.json               站点侧英文措辞（生成器用；缺键回退中文，不承载模块事实）
scripts/gen_module_pages.py     页面 + 依赖图数据生成器
```

## 硬规则

### 数据来源：单一数据源 + 站点侧副本

- **权威源在 `matrix-tools` 仓**：[oagentkit/matrix-tools](https://github.com/oagentkit/matrix-tools)
  的 `matrix-tools/modules.json` 定义了 14 个模块及其 `packages` / `pkgDesc` / `tier` /
  `dependsOn` / `heavyDeps` / `agentNotes` / `loggingRule` 等字段。
  那边用它生成各仓的 README / AGENTS.md 与 `llms.txt`。
- **本仓持有该文件的两份副本**，schema 相同、内容必须**逐字段一致**：
  - `data/modules.json` —— 站点侧的模块数据源（`gen_module_pages.py` 吃它）；
  - `docs/public/modules.json` —— 对外发布的静态副本（`https://oagentkit.github.io/modules.json`）。

  改模块信息（加包、改分层、改依赖）时：
  1. 先在 `matrix-tools` 仓改源并提交；
  2. 再把源同步到本仓的**两份**副本（`data/modules.json` 与 `docs/public/modules.json`）；
  3. 然后 `npm run gen:modules` 重新生成。
- **禁止在本仓单方面发明模块信息。** 站点与源一旦漂移，就会出现两套互相矛盾的对外清单：
  AI Agent 读的 `docs/public/llms.txt` 里有某个包，人类读的模块页/依赖图里没有——
  这类矛盾比缺信息更糟。改动后应逐字段比对两边的 `modules.json`。
- 仓间依赖（谁依赖谁）只认 `dependsOn` 字段，**不要在脚本或页面里另抄一份依赖表**。

### 生成物不许手改

以下文件由 `data/modules.json` 生成（`npm run gen:modules` 实时数，**总数以
`python3 scripts/gen_module_pages.py --check` 的实时计数为准**——写死的计数会随矩阵增长
变假，本仓有过 17 vs 22 的陈旧实录），**手改会被 CI 直接拦下**
（`python3 scripts/gen_module_pages.py --check`，在两个 workflow 里各跑一次：
`.github/workflows/build.yml` 拦 **PR**、`.github/workflows/pages.yml` 拦 **push main**）：

```
docs/modules/*.md（每个矩阵模块一页 + docs/modules/index.md）
docs/parts/matrix-table.md
docs/en/parts/matrix-table.md
docs/reference/packages.md、docs/reference/pitfalls.md
docs/.vitepress/modules-nav.json
docs/.vitepress/graph-data.json
```

- 要改模块信息 → 改 `data/modules.json` → `npm run gen:modules` → 提交生成物。
- **不要只改生成物**：那样下次生成会被覆盖，且 CI 校验会失败。
- `docs/guide/*.md` 与 `docs/index.md` 是手写的，不受此约束 —— 但里面引用的模块事实
  （包名、分层、依赖方向）仍要与数据源对得上。

### llms.txt / versions.json / modules.json / scenarios.md 是副本

- `docs/public/llms.txt` 由 `matrix-tools/scripts/gen_llms_txt.py` 从矩阵源生成，
  本仓只持有**逐字节一致的副本**；需要更新时去 `matrix-tools` 重新生成再同步过来。
- `docs/public/versions.json` 是 `matrix-tools/versions.json` 的副本，字段 `fromLegacy` /
  `importPath` 是机器可读的旧 import 路径映射，改动同样以源为准。
- `docs/public/modules.json` 是 `matrix-tools/modules.json` 的副本（与 `data/modules.json`
  同源、同内容）——对外发布的静态清单，AI Agent 直接读它。
  ⚠️ **两份副本都要同步**：只改 `data/modules.json` 会让矩阵源仓的 `site-modules-copy`
  门禁判红（它同时比这两份），而漏改不会在本仓 CI 里暴露。
  同步入口：`matrix-tools` 的 `scripts/release.py sync-matrix`（源先、副本后）。
- `docs/reference/scenarios.md`（场景选型表）由 `matrix-tools/scripts/gen_llms_txt.py
  --out-page` 生成，同样是**逐字节副本**——数据单源在 matrix-tools `gen_skill.py` 的
  SCENARIOS 手写数据区。手改会被 matrix-tools `site-modules-copy` 的
  `verify_docs --page` 判红；导航入口在 `config.mts`（手写配置，可改）。
- 站点面向两类读者：**AI Agent 读 `llms.txt`，人类读页面**。两者的模块/包清单必须一致。

### 提交前必跑校验

```bash
python3 scripts/gen_module_pages.py --check   # CI 的校验命令：生成物与 modules.json 是否同步
npm run gen:modules                          # 如上一步报不同步，改数据源后重新生成
```

`--check` 必须输出 `OK：<N> 个生成文件均与 modules.json 同步`（N = 实时计数）才算通过。
CI 还会跑 `npm ci` + `npm run docs:build`，并断言 `docs/.vitepress/dist/guide/ai-agent.html` 存在 ——
在 **PR**（`build.yml`，只构建不部署）与 **push main**（`pages.yml`，构建后部署）两条路径上都跑。

### 站内链接

- 站内链接一律带 `.html` 后缀（`config.mts` 里 `cleanUrls: false`）。
  GitHub Pages 是静态托管、没有 rewrite 兜底，不带后缀的 URL 会 404。
- 改页面结构时注意 `guide/ai-agent.html` 有 CI 断言守着。

### 双语（zh-CN / en-US）

- root locale 是中文，`docs/en/` 是英文镜像。**英文译文覆盖范围**：`en/index.md` +
  `en/guide/*`；`modules/` 与 `reference/` 暂未翻译，en 侧导航指回中文页。
- 英文首页矩阵表 `docs/en/parts/matrix-table.md` 是**生成物**（生成器同时吃
  `data/modules.json` 的事实与 `data/i18n-en.json` 的英文措辞），手改会被 `--check` 拦下。
- 首访按系统语言自动跳转（`theme/lang.ts` 的 `AUTO_LANG_SCRIPT` 内联在 head），
  显式选择记忆在 `localStorage['vp-lang-pref']`（LangSwitch 写入）。
  **改语言切换规则时两处同步改**：`lang.ts` 的 TS 函数与同文件里的内联脚本字符串。
- 英文页站内链接：指向已翻译页面加 `/en/` 前缀，指向未翻译页面（`/modules/*`、
  `/reference/*`）保持中文路径。

## 仓特有纪律

- **不要引入构建期新依赖**来干 `scripts/gen_module_pages.py` 已经能干的活；
  生成器只用 Python 标准库，CI 在 `npm ci` 之前就调它。
- **页面文案与矩阵事实分离**：文案（`guide/`）可以润色，事实（模块/包/分层/依赖）
  只能来自数据源，不在页面里硬写第二份。
- 站点不承载 Go 代码：**不要**在本仓建 `go.mod`、不要在站点 CI 里跑 `go build`。
  各仓的 CI 门禁在 `oagentkit/.github` 的 reusable workflow 里，与本仓无关。

## 明确不属于本仓的

| 能力 | 归属 |
|---|---|
| 模块实现（14 个 Go 模块） | `github.com/oagentkit/{模块名}` 各自独立仓 |
| 矩阵数据源与生成脚本 | `github.com/oagentkit/matrix-tools` |
| 各仓 CI 门禁 | `github.com/oagentkit/.github`（reusable workflow） |
| PR 构建门禁 | 本仓 `.github/workflows/build.yml`（**只构建、不部署**，权限只有 `contents: read`） |
| Pages 部署 | 本仓 `.github/workflows/pages.yml`（GitHub Actions Source，仅 push main 触发） |
