# Monorepo 检测与处理

本文档定义 monorepo 的检测信号、子包列举方法、用户交互流程，以及主包模式与整体模式的后续处理差异。被 SKILL.md 的阶段 1（扫描）和阶段 2（大纲）引用。

## Monorepo 检测信号

以下是判定一个仓库为 monorepo 的全部 marker 文件：

| Marker 文件 / 字段 | 工具 / 生态 |
| --- | --- |
| `pnpm-workspace.yaml` | pnpm workspace |
| `lerna.json` | Lerna |
| `turbo.json` | Turborepo |
| `nx.json` | Nx |
| 根 `package.json` 的 `workspaces` 字段 | npm / yarn workspaces |
| 根 `Cargo.toml` 的 `[workspace]` 节 | Cargo workspace |
| `go.work` | Go workspace |

检测命令（在仓库根执行）：

```bash
find . -maxdepth 2 \( -name "pnpm-workspace.yaml" -o -name "lerna.json" -o -name "turbo.json" -o -name "nx.json" -o -name "go.work" \) -print
# 另外检查 package.json 的 workspaces 字段、Cargo.toml 的 [workspace] 节、go.work 的 use 块
```

判定规则：上述命令输出任意一个文件，**或**根 `package.json` 含非空 `workspaces` 字段，**或**根 `Cargo.toml` 含 `[workspace]` 节且 `members` 非空，**或** `go.work` 含至少一个 `use` 块，即判定为 monorepo。

`lerna.json` 和 `turbo.json` / `nx.json` 通常伴随 npm/yarn workspaces，三者任一命中即足以判定。

## 列出子包

对每种 monorepo 工具，按下表方法列举子包：

| 工具 | 列举方法 |
| --- | --- |
| pnpm | 读取 `pnpm-workspace.yaml` 的 `packages` 字段，对每个 glob 模式展开得到子包目录 |
| npm / yarn workspaces | 读取根 `package.json` 的 `workspaces` 字段（字符串数组或 `{ packages: [...] }`），逐个 glob 展开 |
| turbo / nx | 读取根 `package.json` 的 `workspaces` 字段（同上），再读取每个子包目录下的 `package.json` |
| cargo workspace | 读取根 `Cargo.toml` 的 `[workspace] members`，支持 glob 通配符 |
| go work | 读取 `go.work` 的 `use` 块，每个块对应一个模块目录 |

对每个子包，提取以下元数据：

- **子包名**：`package.json` 的 `name` 字段 / `Cargo.toml` 的 `[package] name` / `go.mod` 的 `module` 路径末段
- **路径**：相对于仓库根的路径
- **主语言**：根据文件后缀判定（`package.json` → TypeScript/JavaScript；`Cargo.toml` → Rust；`go.mod` → Go；`pyproject.toml` → Python）
- **一句话描述**：优先取 `package.json` 的 `description` 字段；否则取子包目录下 `README.md` 的第一段；都没有则留空

## 询问用户

检测到 monorepo 后，Agent 使用以下模板向用户确认覆盖范围（在交互模式下）：

```
检测到这是一个 monorepo，包含以下子包：

1. <子包名> — <路径> — <一句话描述>（<主语言>）
2. ...

请选择课程书的覆盖范围：
- 选一个主包作为焦点（推荐，产出聚焦）
- 覆盖整个 monorepo（全景视角，篇幅较大）
```

**自动模式默认逻辑**：自动模式下，默认选"主包"——取依赖最多、被其他子包引用最多的子包。在 scan-report 中标注"自动选择"。具体判定步骤：

1. 对每个子包，统计其被其他子包的 `dependencies` / `devDependencies` / Cargo 的 `[dependencies]` / Go 的 `require` 引用次数
2. 取引用次数最高者；若并列，取自身依赖数最多者；仍并列则取路径字典序最小者
3. 在 scan-report 记录"自动选择：<子包名>，被引用次数：<N>"

## 主包模式的后续处理

选择主包模式后：

- 后续阶段（2-5）把焦点收窄到该子包，将其视为独立项目处理
- 其他子包仅在 `03-architecture/module-overview.md` 中作为"生态背景"用一段提及，不展开内部结构
- scan-report 中明确记录选择了哪个主包，以及选择依据（用户指定 / 自动选择 + 理由）
- 项目类型判定（参见 `project-types/*`）基于主包的特征，而非整个 monorepo
- `depth` 参数照常生效：quick / standard / deep 的产出粒度按主包规模决定

## 整体模式的后续处理

选择整体模式后：

- 阶段 2 大纲在 `03-architecture` 下增加一个 `monorepo-overview.md` 章节，内容包括：整体架构图、子包依赖关系图、构建编排（turbo/nx/cargo workspace 的任务依赖、go workspace 的模块关系）
- 5 大部分（`01-overview` / `03-architecture` / `04-core-flows` / `05-examples` / `06-troubleshooting`）按子包组织子章节，命名规范如 `04-core-flows/<子包名>-<流程名>.md`
- 阶段 3 鼓励派多个子 Agent 并行写不同子包的章节，每个子包分配一个子 Agent，子 Agent 的 scope 限定在该子包路径内
- `depth` 参数照常生效，但提醒总篇幅会显著增大（standard 模式下大致是单包的 N 倍，N 为子包数）

## Monorepo + SDK 的特殊处理

检测到 SDK monorepo 时采取特殊策略：

- **判定信号**（满足任一即判定为 SDK monorepo）：
  - 多个子包名含 `-sdk` 后缀
  - 多个子包是同一服务/协议的不同语言 SDK（如 `aws-sdk-go` / `aws-sdk-python` / `aws-sdk-js` 并存）
  - 多个子包对应不同云服务或不同 API 域（如 `storage-sdk` / `compute-sdk` / `auth-sdk`）

- **优先推荐"主包"模式**：检测到 SDK monorepo 时，即使交互模式也默认推荐主包，理由是：
  - SDK monorepo 整体覆盖篇幅容易失控（子包数常达 10+）
  - 不同语言/云服务的子包间重复度高（鉴权、重试、序列化等模式高度雷同），整体模式产出冗余

- **用户坚持整体模式的降级处理**：
  - 提示用户 `depth` 自动降为 `quick`，并在 scan-report 记录此调整及原因
  - 降级理由：整体模式下若保持 standard/deep，篇幅将远超课程书合理上限
  - 若用户明确拒绝降级（"我要 standard 整体模式"），则尊重用户选择，但在 scan-report 标注风险提示
