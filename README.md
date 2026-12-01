# DeepSeek Harness Docs

一个 DeepSeek Harness（DSH）插件：在项目中创建并维护专属的 `dsh_docs` 文档目录，为 DSH 开发、维护项目提供背景知识与技术架构参考，并按本地 DSH 版本同步 DSH 问题记录（`NOTICE`）。

## 功能

1. **规范注入**：插件激活后，向 DSH 的系统提示词注入 `dsh_docs` 文档规范（目录结构、DSHD.md 固定模板、概述/索引/细分文档编写规则、NOTICE 的读写与反馈方式、“先读文档再读代码”的建议，以及面向 Agent 的写代码的哲学指引：使用最简单的架构、写“Too simple to be wrong”的代码）。
2. **初始化工具 `dsh_docs_init`**：可被 DSH 调用，一键在项目中生成 `dsh_docs/` 骨架：
   - 始终写入固定的 `dsh_docs/DSHD.md`（记录插件版本）；
   - 仅在不存在时创建 `dsh_docs/OVERVIEW.md`、`dsh_docs/INDEX.md` 占位文件与 `dsh_docs/NOTICE` 骨架。
3. **校验更新工具 `dsh_docs_update`**：由用户手动触发文档内容更新与校验。工具只读，会检查：
   - 固定文件（含 `NOTICE`）是否存在、DSHD.md 是否与当前插件版本的固定模板一致；
   - OVERVIEW.md 是否包含“概述 / 项目结构 / 开发规则 / 禁止行为”四部分且已替换占位内容；
   - INDEX.md 是否覆盖所有模块文档目录、其中的相对链接是否有效；
   - 各 Markdown 文档中的相对链接是否指向存在的路径；
   - `NOTICE` 的记录格式是否合法。

   工具返回文档清单、结构问题与更新工作单；随后由 agent 以代码为唯一事实来源，逐份核对并修正与实际情况不符的内容，再次调用工具直到结构状态为 `ok`。
4. **问题同步工具 `dsh_docs_notice`**：从 GitHub 上的规范源读取 DSH 问题记录，按本地 DSH 版本转换后写入 `dsh_docs/NOTICE`：
   - 高于本地版本的问题被过滤；
   - 等于本地版本的问题保留为 `status=current`；
   - 低于本地版本的问题保留为 `status=verify`，需在当前版本验证是否已被修复。

## 工具用法

在 DSH 中直接要求 agent 校验或更新项目文档，例如：

```
校验并更新本项目的 dsh_docs
```

agent 会调用 `dsh_docs_update` 获取工作单，对照代码修改文档后再次校验。也可以让 agent 调用 `dsh_docs_init` 初始化新的 `dsh_docs/`。

要求同步 DSH 问题记录时，例如：

```
同步本项目的 NOTICE
```

agent 会调用 `dsh_docs_notice`，从 `https://github.com/xuetianhao98/dsh_docs` 的 `dsh_docs/NOTICE` 获取规范源，并按本地 DSH 版本生成 `dsh_docs/NOTICE`。

## dsh_docs 目录结构

```
dsh_docs/
├── DSHD.md        # 固定说明文档，记录插件版本
├── OVERVIEW.md    # 概述文档（概述 / 项目结构 / 开发规则 / 禁止行为）
├── INDEX.md       # 索引文档（模块 → 细分目录的查找索引）
├── NOTICE         # DSH 版本相关的问题与约束（非 Markdown，由 dsh_docs_notice 生成）
└── <模块目录>/    # 按项目模块划分的细分文档
```

`NOTICE` 每条记录占一行，字段用 `" | "` 分隔、键与值用 `"="` 连接，例如：

```
version=0.2.2-rc.5 | status=current | title=credential-name-charset | description=credential names 只允许小写字母、数字和横线
```

发现严重影响使用体验的 DSH 问题时，可通过 <https://github.com/xuetianhao98/dsh_docs/issues> 提交；维护者核实后合入规范源。

## 安装

本插件是一个 DSH bundle 包（`package.json` 声明了 `dsh.bundle.patch`）。在 DSH 中通过 Bundle 安装：

```
plugin_manager install_bundle <本仓库绝对路径或包名>
```

或在 DSH 的插件管理界面安装。

## 开发与测试

```bash
npm test
```

测试使用 Node.js 内置测试运行器，以及一个基于本地磁盘的最小 `fs` 假实现，覆盖初始化、未初始化、结构问题、DSHD 内容漂移、缺失固定文件、问题数量上限、NOTICE 版本过滤与格式校验、合法文档树与仓库 `dsh_docs` 自检等场景。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `package.json` | 包清单，声明 `dsh.bundle.patch`、`exports`、版本与图标 |
| `cordis.patch.yml` | Loader 补丁，插入插件行 |
| `index.js` | 插件实现：注入系统提示词规范与写代码的哲学指引 + 注册 `dsh_docs_init`、`dsh_docs_update`、`dsh_docs_notice` 工具 |
| `test/tools.test.mjs` | 三个工具的自动化测试 |
| `locale/en.json` / `locale/zh.json` | 插件标题与描述（英文 / 中文） |
| `icon.svg` | 插件图标 |

## 版本

当前版本：`1.2.1`
