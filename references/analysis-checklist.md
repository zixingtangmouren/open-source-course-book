# 项目扫描清单（stage-1）

本清单是 Agent 在 stage-1 扫描阶段必须遵循的操作指引。Agent 按此清单逐项执行，最终产出 `scan-report.md`。所有命令均在仓库根目录执行。

## 必读文件清单

以下文件必须读取，缺失则在 scan-report 的"风险与注意事项"中记录。

- `README*`（含 `README.md`、`README.rst`、`README`）：提取项目一句话定位、核心功能、快速上手示例、官方标签（如 "SDK"、"framework"、"CLI"）。
- `README.*.md`（多语言变体，如 `README.zh-CN.md`、`README.es.md`）：仅在与主 README 冲突或包含本地化补充时参考，提取差异点。
- 清单文件（按存在性读取其一）：
  - `package.json`：提取 `name`、`version`、`main`/`module`/`exports`、`bin`、`scripts`、`dependencies`/`devDependencies`、`workspaces`、`type`。
  - `go.mod`：提取 `module`、`go` 版本、`require` 主依赖。
  - `Cargo.toml`：提取 `[package]`、`[[bin]]`、`[lib]`、`[workspace]`、`[dependencies]`。
  - `pyproject.toml`：提取 `[project]`、`[project.scripts]`、`[build-system]`、`[tool.poetry]`。
  - `pom.xml` / `build.gradle`：提取 `groupId`/`artifactId`、`packaging`、`mainClass`、核心依赖。
  - `setup.py`：提取 `name`、`entry_points`、`install_requires`。
- `CONTRIBUTING.md`：提取贡献流程、分支策略、commit 规范、PR 模板位置，用于判断"如何参与"主题素材。
- `CHANGELOG.md`：提取最近 3-5 个版本的变更主题，识别活跃演进方向。
- `LICENSE`：提取许可证类型（MIT/Apache-2.0/GPL/...），写入 scan-report。
- `docs/` 目录索引：读取 `docs/README.md` 或 `docs/index.md`，若有 `mkdocs.yml`/`_sidebar.md`/`SUMMARY.md`（GitBook）也一并读取，提取文档结构与核心主题。

## 目录结构信号

通过 `ls` 或 `find . -maxdepth 2 -type d` 观察顶层目录，每个目录暗示不同项目类型与职责。

- `bin/`：可执行入口目录，通常配合 `package.json#bin` 或 shell 脚本，强烈暗示 **CLI** 或带 CLI 的工具型项目。
- `cmd/`：Go 项目惯例，每个子目录是一个可执行入口（如 `cmd/server/main.go`、`cmd/cli/main.go`），暗示 **app** 或 **CLI**。
- `src/`：源码主目录（TS/JS/前端/Rust 常见），需结合入口文件判断是 library 还是 app。
- `lib/`：库代码目录，常配合 `package.json#main` 指向 `lib/index.js`，暗示 **library**。
- `app/`：应用层目录（Next.js、Rails、Electron 常见），暗示 **app**。
- `server/`：服务端代码目录，暗示 **app**（后端服务）。
- `internal/`：Go 项目私有包目录，Go 编译器强制限制外部不可导入，暗示 **app** 或 **library**（Go 生态）。
- `pkg/`：Go 项目对外公开包目录，常作为 library 的对外 API 面，暗示 **library**（Go 生态）。
- `examples/`：示例代码目录，library/framework 几乎必备，是课程素材的重要来源。
- `scripts/`：构建/发布/CI 脚本目录，提取 `release.sh`、`publish.sh`、`build.sh` 等可揭示发布流程。
- `tests/` 或 `__tests__/`：测试目录，`__tests__/` 是 Jest 惯例，`tests/` 是 Rust/Python 通用惯例。
- `api/`：API 定义目录（OpenAPI、gRPC proto、路由定义），暗示 **app** 或 **SDK**。
- `web/` / `frontend/` / `ui/`：前端代码目录，暗示 **app**（全栈或前端应用）。

## 项目类型判定信号

按优先级从高到低判定，命中任一即倾向该类型；多类型信号冲突时取最高优先级。

| 信号 | 判定 |
|---|---|
| 包名含 `-sdk`/`sdk-`、README 提及"X 的 SDK"/"official SDK"、入口是 Client 类、有 `auth`/`credentials` 模块、大量 endpoint/resource 封装 | **SDK** |
| 有 `bin/` 字段、`click`/`commander`/`cobra`/`urfave/cli` 依赖、入口是 CLI 框架 | **CLI** |
| 清单 `main`/`module` 指向可执行入口、有 `app/`/`server/`/`cmd/` 目录、配置文件 | **app** |
| 提供 `create-*` 脚手架、插件机制、配置驱动、文档强调"基于 X 构建" | **framework** |
| 导出 API 为主、无 `bin`、有 `exports`/`module`、README 示例以 `import` 为主 | **library** |

无法判定时默认 library，scan-report 标注"低置信度"。

## Monorepo 检测信号

以下任一文件存在即判定为 monorepo：

- `pnpm-workspace.yaml`（pnpm workspace）
- `lerna.json`（Lerna）
- `turbo.json`（Turborepo）
- `nx.json`（Nx）
- `package.json` 中存在 `workspaces` 字段（npm/yarn workspace）
- `Cargo.toml` 中存在 `[workspace]` 段（Rust workspace）
- `go.work`（Go workspace，Go 1.18+）

检测命令：

```bash
find . -maxdepth 2 \( -name "pnpm-workspace.yaml" -o -name "lerna.json" -o -name "turbo.json" -o -name "nx.json" -o -name "go.work" \) -print
```

对 `package.json#workspaces` 与 `Cargo.toml#[workspace]` 需直接读取清单文件确认。检测到 monorepo 后，列出所有子包路径，并在 stage-1 末尾询问用户："是否针对某个主包撰写课程？请指定主包路径，或选择'整体'。"用户回答记录到 scan-report 的"Monorepo 决策"段。

## Git 历史分析

若仓库是 git 仓库（存在 `.git` 目录或 `git rev-parse --is-inside-work-tree` 返回 0），执行以下命令提取活跃度信号；若不是 git 仓库，跳过本段并在 scan-report 的"风险与注意事项"中记录"git 不可用"。

最近 30 天提交（识别活跃演进方向）：

```bash
git log --since="30 days ago" --pretty=format:"%h %s"
```

最近 30 天最活跃文件（识别核心模块，top 20）：

```bash
git log --since="30 days ago" --name-only --pretty=format:"" | sort | uniq -c | sort -rn | head -20
```

最近 30 天活跃贡献者（识别核心维护者）：

```bash
git shortlog -sn --since="30 days ago"
```

若 30 天内无提交，将窗口放宽至 90 天再试；仍无则记录"项目近 90 天无活动"。

## 外部调研清单

通过 WebSearch 补充仓库内部无法获取的背景信息，提升课程深度。建议查询以下主题（每个主题 1-2 次查询）：

- 项目背景与历史：项目诞生的背景、解决的核心问题、关键里程碑（如 v1.0 发布、重大重构）。
- 生态与对比项目：同类项目对比（如 React vs Vue、FastAPI vs Flask）、项目在生态中的定位。
- 设计决策上下文：关键架构选择的原因（如为何选 Rust 而非 C、为何用 Actor 模型），常出现在博客、会议演讲、RFC 文档。
- 社区讨论：GitHub Discussions、Issues 中的设计争议、RFC/MEP/PEP 提案、邮件列表存档。

若 WebSearch 失败或无网络连接，跳过本段并在 scan-report 的"风险与注意事项"中记录"外部调研未完成"。查询结果以要点形式汇总到 scan-report 的"外部调研结果"段，每条注明来源链接。

## scan-report.md 输出格式

`scan-report.md` 必须严格使用以下模板（字段不可删，值可空并注明"未检测到"）：

```markdown
# 项目扫描报告

## 项目基本信息
- 项目名：
- 主语言：
- 仓库路径：
- License：

## 技术栈
- 运行时：
- 主要依赖：
- 构建/打包工具：

## 项目类型
- 判定结果：[library | framework | CLI | app | SDK]
- 置信度：[高 | 低（默认 library）]
- 判定依据：

## 模块清单
- （列出主要模块/目录及其职责）

## 关键文件
- （入口文件、配置文件、核心源文件）

## Monorepo 决策（如适用）
- 检测到：[是 | 否]
- 子包清单：
- 用户选择：[主包：xxx | 整体]

## 外部调研结果
- （WebSearch 调研到的背景、生态、设计决策）

## 风险与注意事项
- （低置信度、外部调研未完成、git 不可用等）
```
