# 实现结构：index.js

插件全部实现在单文件 [`index.js`](../../index.js) 中，保持零运行时依赖、零构建步骤。本文说明常量、函数划分与关键处理逻辑；工具行为契约见 [`tools.md`](./tools.md)，NOTICE 格式与版本规则见 [`notice.md`](./notice.md)。

## 1. 注入的服务

```js
export const inject = ['tools', 'fs', 'workingDirectory', 'systemPrompt'];
```

- `systemPrompt`：注册名为 `deepseek-harness-docs`、`order: 550` 的提示词段落，内容为 `METHODOLOGY`。
- `tools`：注册 `dsh_docs_init`、`dsh_docs_update`、`dsh_docs_notice`。
- `fs`：`resolve` / `stat` / `listDir` / `readText` / `writeText`。
- `workingDirectory`：通过 `ctx.workingDirectory.ensure(exec.agent, exec.signal)` 取得会话工作目录，作为相对 `directory` 的解析基准。

`profileContext` 不通过 `inject` 声明：`dsh_docs_notice` 用 `ctx.get('profileContext')` 可选读取 `installAnchor`；服务不存在时回退到 `DSH_INSTALL_DIR` 环境变量。网络访问只使用全局 `fetch`，不新增注入。

## 2. 内容常量和边界常量

| 名称 | 值/作用 |
| --- | --- |
| `PLUGIN_VERSION` | `1.2.1`；同时写入 `DSHD_TEMPLATE` 和 `METHODOLOGY` |
| `DSHD_TEMPLATE` | `DSHD.md` 的固定模板（含“写代码的哲学指引”章节）；`dsh_docs_init` 原样写入，`dsh_docs_update` 据此校验 |
| `METHODOLOGY` | 注入系统提示词的文档规范与写代码的哲学指引，内嵌固定模板与 NOTICE 规范 |
| `OVERVIEW_SKELETON` / `INDEX_SKELETON` | `dsh_docs_init` 的占位内容 |
| `NOTICE_SKELETON` | `dsh_docs_init` 创建的 NOTICE 骨架 |
| `NOTICE_FILE` | `'NOTICE'` |
| `NOTICE_SOURCE_URL` | GitHub raw 规范源地址 |
| `NOTICE_ISSUE_URL` | GitHub issue 反馈地址（写入文档，不是运行时逻辑） |
| `NOTICE_CANONICAL_HEADER` | 规范源头标记；用于阻止误覆盖 |
| `NOTICE_SEPARATOR` | `' \| '`；字段分隔符 |
| `NOTICE_STATUSES` | `current`、`verify` |
| `MAX_NOTICE_BYTES` | 128 KiB；规范源与本地 NOTICE 读取上限 |
| `MAX_NOTICE_ENTRIES` | 200；单次解析的记录上限 |
| `NOTICE_FETCH_TIMEOUT_MS` | 15000；网络读取超时 |
| `DOCS_DIR_NAME` | `'dsh_docs'` |
| `FIXED_DOC_FILES` | `DSHD.md`、`OVERVIEW.md`、`INDEX.md`、`NOTICE` |
| `REQUIRED_OVERVIEW_SECTIONS` | 概述、项目结构、开发规则、禁止行为 |
| `MAX_DOC_ENTRIES` | 400；枚举文件+目录条目上限 |
| `MAX_DOC_DEPTH` | 8；目录递归深度上限 |
| `MAX_DOC_BYTES` | 512 KiB；单篇 Markdown 内容检查上限 |
| `MAX_PROJECT_ENTRIES` | 80；返回给模型的顶层代码条目上限 |
| `MAX_ISSUES` | 200；单次校验最多列出的问题数，超出追加 `ISSUE_LIMIT_REACHED` |
| `PROJECT_ENTRY_SKIP` | 跳过 `dsh_docs/`、`.git`、`node_modules` |
| `STATUS_TEXT` | `dsh_docs_update` 渲染状态文案 |

`DSHD_TEMPLATE` 中包含 `${PLUGIN_VERSION}` 插值，因此升级版本后，旧项目中的 `DSHD.md` 会被校验为版本不一致，工作单会要求按新模板重写。

## 3. 工具注册与执行

### `dsh_docs_init`

- 参数：可选 `directory`。
- 计算 `docsDirRel = join(base, DOCS_DIR_NAME)`。
- 内部 `writeFile(rel, content, createOnly)`：
  - 先用 `ctx.fs.resolve` 得到目标，再按需 `ctx.fs.stat`；
  - `createOnly` 且目标存在时记入 `skipped`，不写；
  - 否则调用 `ctx.fs.writeText` 并记入 `created`。
- 写入顺序：`DSHD.md`（可覆盖）→ `OVERVIEW.md`（仅新建）→ `INDEX.md`（仅新建）→ `NOTICE`（仅新建）。
- 返回 Host 绝对路径 `root` 以及文档约定路径列表。

### `dsh_docs_update`

执行流程：

1. 解析 `base`，并用 `ctx.fs.resolve` + `ctx.fs.stat` 确认项目根存在且为目录；不存在或不是目录时抛出明确错误（属于工具调用失败，不是文档问题码）。
2. 解析 `dsh_docs` 目标并 `stat`；缺失或非目录的结果交给 `inspectDshDocs` 转成问题码。
3. `listProjectEntries` 列出项目根顶层条目，作为 agent 阅读代码的入口。
4. `inspectDshDocs` 完成全部只读校验并生成工作单。
5. 返回 `{ projectRoot, root, status, documents, directories, projectEntries, issues, workOrder }`。

`dsh_docs_update` 在整条路径上只调用 `resolve`、`stat`、`listDir`、`readText`，不调用 `writeText`。

### `dsh_docs_notice`

执行流程：

1. 解析 `base` 与 `dsh_docs/`，要求目录已存在。
2. 先校验显式 `version`；否则调用 `detectDshVersion`：读取 `profileContext.installAnchor`（`@deepseek-ai/dsh/package.json`），再回退 `DSH_INSTALL_DIR/package.json`，从 `package.json.version` 解析语义化版本。
3. `readNoticeSource`：http(s) 用 `fetch` + 超时 + `exec.signal`；否则用 `ctx.fs` 读本地文件。读取后做 128 KiB 上限检查。
4. `parseNoticeText` 解析规范源；逐条用 `compareVersions` 与本地版本比较，生成 `entries`（`current`/`verify`）与 `filtered`。
5. 解析目标 `NOTICE`，若已存在且包含 `NOTICE_CANONICAL_HEADER` 且未传 `overwrite: true`，抛出错误。
6. `buildNoticeContent` 生成带注释头的本地 NOTICE，`ctx.fs.writeText` 写入。
7. 生成工作单（`verify` 记录数、无效行、阅读提示），返回计数与记录。

## 4. 校验函数 `inspectDshDocs`

`inspectDshDocs(ctx, options)` 接收 `docsDirRel`、`docsDirTarget`、`docsDirInfo`、`projectRoot`、`resolveOptions`、`signal`，分阶段执行：

1. **早退**：`docsDirInfo === undefined` → 返回 `not_initialized` + `MISSING_DSH_DOCS`；不是目录 → 返回 `update_required` + `DSH_DOCS_NOT_DIRECTORY`。两种情况都生成对应工作单。
2. **枚举**：`collectDocs` 递归 `listDir`，记录 `.md` 与其他文件、子目录；超过边界置 `truncated`。
3. **固定文件**：未截断时检查 `FIXED_DOC_FILES`（含 `NOTICE`）是否齐全。
4. **读取 Markdown**：对 `.md` 文件调用 `readText`；过大或读取失败记 warning，不中断其余检查。
5. **DSHD.md**：换行归一化并 `trim` 后与模板比较；用正则提取 `插件版本：X` 区分版本不一致与内容漂移。
6. **NOTICE**：单独读取（不走 Markdown 读取循环），用 `parseNoticeText` 报 `NOTICE_LINE_INVALID` / `NOTICE_TOO_LARGE`；超过 128 KiB 报 `DOC_TOO_LARGE`；读取失败报 `DOC_READ_FAILED`。
7. **OVERVIEW.md**：占位注释正则 + 标题行提取（`/^#{1,6}\s+(.+)$/gm`）后的四段包含检查。
8. **INDEX.md**：占位注释检查；提取索引链接得到 `indexedTargets`；计算“包含 `.md` 的顶层目录 + 顶层 `.md` 文件”集合，逐个判断是否被链接覆盖或被 INDEX 文本按相对路径提及。
9. **链接**：对每份已读取文档，先由 `maskMarkdownCode` 屏蔽围栏代码块、行内代码与 HTML 注释，再逐个解析内联链接目标并 `stat`；同一文档内相同解析目标去重。
10. **状态与工作单**：`issues.length === 0` → `ok`，否则 `update_required`；`buildUpdateWorkOrder` 根据问题码追加针对性步骤（含 NOTICE 重新生成提示）。

`documents` 的排序规则：Markdown 文档中三个固定文件按固定顺序在前，其余文件按相对路径字典序；`NOTICE` 不是 Markdown，不列入 `documents`。

## 5. NOTICE 解析与版本比较辅助函数

| 函数 | 作用 |
| --- | --- |
| `parseVersion(raw)` | 解析 `major.minor.patch[-prerelease][+build]`；失败返回 `undefined` |
| `compareVersions(left, right)` | 语义化版本比较：core → prerelease 标识（数字按数值、数字低于字母），build 忽略 |
| `escapeNoticeValue` / `unescapeNoticeValue` | 转义/还原 `\`、换行、`\|` |
| `splitNoticeLine(line)` | 按未转义的 `\|` 拆分字段 |
| `parseNoticeRecord(line)` | 解析单条记录；缺字段、空标题/描述、非法版本或非法 status 返回 `undefined` |
| `parseNoticeText(text)` | 忽略注释/空行，返回 `{ entries, issues }`，应用 200 条上限 |
| `serializeNoticeEntry(entry)` | 生成 `version=... \| status=... \| title=... \| description=...` 一行 |
| `buildNoticeContent(...)` | 生成本地 NOTICE 文件内容（注释头 + 记录） |
| `readManifestVersion` / `detectDshVersion` | 从 install anchor 或 `DSH_INSTALL_DIR` 读取 DSH 版本 |
| `readNoticeSource` | 从 URL 或本地路径读取规范源，http(s) 带 15 秒超时 |

语义化版本比较的边界：`0.2.2 > 0.2.2-rc.5`，`0.2.2-rc.10 > 0.2.2-rc.5`；prerelease 数字标识用 `BigInt` 比较，避免精度问题。

## 6. 路径与错误处理约定

- 路径拼接使用 `node:path` 的 `join`/`dirname`/`normalize`；`displayPath` 把反斜杠转成 `/`，保证模型看到的路径可读、可复制。
- 所有相对路径先按 `resolveOptions.cwd`（会话工作目录）解析；`directory` 传入绝对路径时输出也使用绝对路径。
- 读文件、列目录、写文件的失败向上抛出；单个文档读取失败、单个链接 `stat` 失败则降级为 warning，避免一个坏文档阻断整次校验。
- `dsh_docs_notice` 在规范源读取失败、版本检测失败、目标 `dsh_docs/` 缺失时抛出明确错误，不写入文件；源中无效行只进入 `issues`，不影响其余合法记录写入。
- `exec.signal` 传给每个 `ctx.fs` 调用与 `fetch`，支持取消。
- `renderUpdateResult`/`renderInitResult`/`renderNoticeResult` 是纯函数，只依赖参数与结果，不读文件、不修改状态。

## 7. 与测试的关系

内部辅助函数没有单独导出；测试通过 `apply(ctx)` 捕获注册的 `ToolDefinition`，再用假 `ctx.fs` 调用 `execute`，覆盖初始化、未初始化、结构问题、缺失固定文件、NOTICE 版本过滤/规范源保护/格式校验与合法文档树。测试细节见 [`verification.md`](./verification.md)。
