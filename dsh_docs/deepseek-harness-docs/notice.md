# NOTICE：DSH 问题与约束

`NOTICE` 位于 `dsh_docs/` 根目录，与 `DSHD.md`、`OVERVIEW.md`、`INDEX.md` 同级。它不使用 Markdown，记录与 DeepSeek Harness（DSH）本身相关、且会严重影响使用体验的问题与约束，供 DSH 在开发插件或使用 DSH 时避开已知问题。工具契约见 [`tools.md`](./tools.md)，实现见 [`implementation.md`](./implementation.md)。

## 1. 规范源与反馈路径

- **规范源**：本仓库 `dsh_docs/NOTICE`（GitHub：<https://github.com/xuetianhao98/dsh_docs/blob/main/dsh_docs/NOTICE>）。默认 raw 地址为 `https://raw.githubusercontent.com/xuetianhao98/dsh_docs/main/dsh_docs/NOTICE`。
- **反馈路径**：通过 GitHub issue 提交到 <https://github.com/xuetianhao98/dsh_docs/issues>。
- **合入流程**：使用者提交 issue（注明 DSH 版本、现象、复现方式、规避方式）→ 维护者核实 → 在规范源中新增一行 → 各项目运行 `dsh_docs_notice` 同步。

只记录**严重影响使用体验**的问题：例如 DSH 无法启动、无法正常工作，或同等严重的问题。细节问题、使用疑问、功能建议不要提交到 NOTICE。

## 2. 格式

每条问题一行，字段之间用 `" | "` 分隔，每个字段是 `key=value`：

```text
version=<DSH 版本> | title=<短标识> | description=<现象与规避方式>
```

- 以 `#` 开头的行是注释，空行忽略。
- **规范源**只写 `version`、`title`、`description`；`dsh_docs_notice` 生成**本地** NOTICE 时追加 `status`（`current` 或 `verify`）。
- `version`：发现该问题时的 DSH 版本，必须是语义化版本（如 `0.2.2-rc.5`），可带 prerelease 与 build metadata。
- `title`：短标识，建议使用小写字母、数字和横线（如 `credential-name-charset`），便于筛选。
- `description`：一句话说明现象与规避方式。

值中的反斜杠、换行与 `|` 必须转义：`\` 写成 `\\`，换行写成 `\n`，`|` 写成 `\|`。没有转义的 `|` 会被当作字段分隔符。

规范源示例：

```text
version=0.2.2-rc.5 | title=credential-name-charset | description=credential names 只允许小写字母、数字和横线；使用下划线等其它字符会导致 DSH 无法启动
```

本地生成的示例：

```text
version=0.2.2-rc.5 | status=current | title=credential-name-charset | description=credential names 只允许小写字母、数字和横线；使用下划线等其它字符会导致 DSH 无法启动
```

## 3. 版本过滤规则

`dsh_docs_notice` 按语义化版本比较规范源中每条记录的 `version` 与本地 DSH 版本：

| 比较结果 | 本地处理 | `status` |
| --- | --- | --- |
| 规范源版本 > 本地版本 | 过滤掉，不写入 | — |
| 规范源版本 = 本地版本 | 保留 | `current` |
| 规范源版本 < 本地版本 | 保留，需验证 | `verify` |

比较规则遵循 semver：先比较 `major.minor.patch`，再比较 prerelease 标识；有 prerelease 的版本低于同 core 的正式版本；数字标识按数值比较（`rc.10` > `rc.5`）。build metadata 不参与比较。

- `status=current`：问题适用于当前版本，开发时必须遵守对应约束。
- `status=verify`：记录自更低版本，新版本可能已经修复；需要先在当前版本复现验证，再决定是否遵守。工具会把这类记录写入本地 NOTICE，并在工作单中要求验证。

## 4. `dsh_docs_notice` 行为

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `directory` | `string` | 否 | 包含 `dsh_docs/` 的项目根目录；默认使用会话工作目录。 |
| `source` | `string` | 否 | 规范源位置：http(s) URL 或本地文件路径；默认使用 GitHub raw 地址。 |
| `version` | `string` | 否 | 用于过滤的 DSH 版本；默认自动检测正在运行的 DSH 版本。 |
| `overwrite` | `boolean` | 否 | 为 `true` 时才允许覆盖“看起来是规范源”的 NOTICE；默认 `false`。 |

执行流程：

1. 确认项目下存在 `dsh_docs/` 目录，否则提示先调用 `dsh_docs_init`。
2. 确定本地 DSH 版本：`version` 参数优先；否则读取 `profileContext.installAnchor` 指向的 `package.json`，再回退到 `DSH_INSTALL_DIR/package.json`。都失败时要求显式传入 `version`。
3. 读取规范源：http(s) URL 用全局 `fetch`（15 秒超时），否则按本地路径读取；超过 128 KiB 报错。
4. 解析记录并过滤：高版本丢弃、当前版本标记 `current`、低版本标记 `verify`；无效行与超限记录写入 `issues`，不写入本地文件。
5. 写入 `dsh_docs/NOTICE`。若现有文件包含规范源头标记 `# 本文件是 DSH 问题的规范源` 且未传 `overwrite: true`，拒绝覆盖。
6. 返回 `dshVersion`、`source`、保留/过滤/无效计数、`entries`、`filtered`、`issues` 与 `workOrder`。

网络或读取失败时工具直接报错，已有 NOTICE 保持不变。`source` 指向本地文件时可用于离线与测试。

## 5. 校验与维护

`dsh_docs_update` 把 `NOTICE` 视为必需的固定文件，并逐行解析：

- 缺失 → `MISSING_REQUIRED_FILE`（`dsh_docs_init` 会创建骨架）。
- 行格式错误、版本无效或缺字段 → `NOTICE_LINE_INVALID`。
- 记录数超过 200 条 → `NOTICE_TOO_LARGE`。

本地 NOTICE 是生成物，不要手工编辑；规范内容变化应提交到 GitHub 规范源，再运行 `dsh_docs_notice` 同步。只有本仓库的规范源 NOTICE 可以在维护者核实 issue 后直接修改。

## 6. 典型流程

1. 用户在项目中要求“同步 NOTICE”。
2. agent 调用 `dsh_docs_notice`，得到按本地 DSH 版本过滤后的 NOTICE。
3. agent 读取 `entries`：把 `current` 记录当作约束；对 `verify` 记录在当前版本下复现验证。
4. 若某条 `verify` 记录已被新版本修复，向 GitHub 提交 issue 或由维护者更新规范源。
5. 开发过程中发现新的严重 DSH 问题，通过 <https://github.com/xuetianhao98/dsh_docs/issues> 反馈，而不是直接改本地 NOTICE。

## 7. 边界

- 工具只做“按版本过滤”，不能自动验证问题是否仍存在；`verify` 需要人工或 agent 复现。
- 自动检测版本依赖 DSH profile 安装上下文；测试、非 profile 启动或远程文件系统下可能失败，此时用 `version` 参数显式指定。
- 规范源格式错误时，错误行不会写入本地文件，但工具仍会写入其余合法记录；问题通过 `issues` 返回。
- 网络不可用且未提供本地 `source` 时无法同步；工具不会用旧数据静默覆盖。
