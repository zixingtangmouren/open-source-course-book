# 手动测试项目清单：open-source-course-book skill

> 本文件列出 5 个真实的开源项目，用于人工验证 `open-source-course-book` skill 在不同项目类型、不同 monorepo 结构、不同深度档位下的生成效果。
> 测试时请将对应仓库 clone 到本地，再调用 skill 生成课程书，按下表「验证重点」逐项检查产物。

---

## 1. axios

- **GitHub**: https://github.com/axios/axios
- **预期类型**: library
- **是否 monorepo**: 否（核心包，虽有 examples 目录但不是 workspace 结构）
- **推荐 depth**: `standard`
- **验证重点**:
  - API 分类讲解是否合理：能否正确识别 `request` 方法、`get/post/put/delete` 快捷方法、拦截器（interceptors）、取消令牌（CancelToken / AbortController）等核心 API 并分章节讲解。
  - 错误处理章节是否独立成章，能否覆盖 `AxiosError` 结构、`validateStatus`、超时与网络错误的区分。
  - 浏览器入口（`xhr` adapter）与 Node.js 入口（`http` adapter）的差异是否在「架构解析」或「核心流程」中说明，包括 `adapter` 字段的运行时选择逻辑。
  - 生成产物是否避免了把 `examples/` 目录误判为 monorepo 子包。

---

## 2. React

- **GitHub**: https://github.com/facebook/react
- **预期类型**: framework
- **是否 monorepo**: 是（`packages/` 下含 `react`、`react-reconciler`、`react-dom`、`scheduler` 等多个子包，使用 Yarn workspace）
- **推荐 depth**: `deep`
- **验证重点**:
  - monorepo 处理：skill 是否在启动时提示用户选择主包（推荐 `react` 或 `react-reconciler`），而不是把整个仓库当作单一项目扫描。
  - 核心抽象是否被识别：Fiber 架构、Reconciler（协调器）、Renderer（渲染器）、Scheduler（调度器）应在「架构解析」部分被分别成章或成节。
  - 插件机制：React 无传统插件机制，但有 Hook 机制，应验证 skill 能否把 Hooks 归入「使用指南」或「架构解析」合理位置，而不是强行套用插件章节模板。
  - deep 档位下章节总数应在 13–18 之间，且包含 Fiber 树构建、提交阶段、副作用调度等核心流程章节。

---

## 3. ripgrep

- **GitHub**: https://github.com/BurntSushi/ripgrep
- **预期类型**: CLI
- **是否 monorepo**: 否（单一 Rust 二进制 crate，含 `ignore`、`grep` 等内部库但非 workspace 子包发布）
- **推荐 depth**: `standard`
- **验证重点**:
  - 子命令速查表：是否在「使用指南」部分生成 `rg <pattern>`、`rg -r`、`rg -t`、`rg -g`、`rg --files`、`rg --json` 等子命令与常用 flag 的速查表。
  - 退出码语义：是否说明 `0`（命中）、`1`（未命中）、`2`（错误）的语义，这对 CLI 工具的脚本化使用至关重要。
  - 配置文件与命令行参数优先级：是否讲解 `RIPGREP_CONFIG_PATH`、`~/.config/ripgrep/config` 与命令行 flag 的合并规则与覆盖优先级。
  - Rust 项目扫描：skill 是否正确识别 `Cargo.toml` 与 `src/` 结构，能否处理 Rust 的模块系统（`mod` 声明）而非生搬硬套 TypeScript/JavaScript 的目录约定。

---

## 4. Next.js（位于 vercel/vercel monorepo）

- **GitHub**: https://github.com/vercel/vercel
- **预期类型**: framework（也可验证为 app，用于测试类型误判场景）
- **是否 monorepo**: 是（`vercel/vercel` 是 monorepo，含 `packages/next`、`packages/edge`、`packages/vercel` 等多个包，Next.js 框架本身在 `packages/next`）
- **推荐 depth**: `deep`
- **验证重点**:
  - monorepo 整体模式下的并行子 Agent 调度：skill 是否能识别 monorepo 并提示用户聚焦 `packages/next`，避免扫描整个 `vercel` 仓库导致上下文爆炸。
  - 框架插件机制：Next.js 的插件体系（`next.config.js` 的 `webpack` 钩子、`next-plugin`、自定义 server、middleware）是否被正确分类。
  - 构建流水线：是否生成「核心流程」章节讲解 `.next` 构建产物生成、静态生成（SSG）、服务端渲染（SSR）、增量静态再生（ISR）的内部链路。
  - SSR / RSC 核心流程：React Server Components 的渲染管线、流式 SSR、`app/` 目录与 `pages/` 目录的差异是否在 deep 档位下被深入讲解。

---

## 5. @aws-sdk/client-s3（位于 aws-sdk-js-v3 monorepo）

- **GitHub**: https://github.com/aws/aws-sdk-js-v3
- **预期类型**: SDK
- **是否 monorepo**: 是（`aws-sdk-js-v3` 含上百个子包，每个 AWS 服务一个 `clients/client-<service>` 包，加上 `packages/*` 下的共享核心库）
- **推荐 depth**: `standard`
- **验证重点**:
  - SDK monorepo 特殊处理：skill 是否在启动时识别出这是 SDK 型 monorepo，并提示用户优先选择主包（如 `clients/client-s3`）而非扫描整个仓库，避免上百个子包导致大纲失控。
  - 凭证链：是否生成章节讲解 `defaultProvider` 凭证解析顺序（环境变量 → 共享配置文件 → ECS/EC2 IAM Role → SSO），这是 SDK 类项目最重要的使用指南内容。
  - 分页迭代器：是否讲解 `paginateXxx` 命令返回的 async iterator 用法，以及 `@aws-sdk/types` 中的 `Paginator` 抽象。
  - 错误分类与重试：是否覆盖 `S3ServiceException` 基类、具体子类错误（如 `NoSuchKey`、`AccessDenied`）、`retryStrategy`（标准退避、适配器退避）与 `maxAttempts` 配置。

---

## 测试建议

1. **按类型覆盖**: 5 个项目分别覆盖 library / framework / CLI / framework(app) / SDK 五种类型，建议每次只测一个项目，对照本表逐项打勾。
2. **按深度对照**: axios 与 ripgrep 用 `standard` 档（章节 8–12），React 与 Next.js 用 `deep` 档（章节 13–18），aws-sdk 用 `standard` 档验证 SDK 类型在标准深度下的表现。
3. **monorepo 行为**: React、Next.js、aws-sdk 三个项目都涉及 monorepo，重点观察 skill 是否在「分析阶段」就主动询问用户聚焦哪个子包，而不是在生成阶段才发现问题。
4. **产物抽查**: 每个项目生成完成后，至少抽查 2 个章节的源文件引用是否准确（章节末尾应列出依赖的源文件路径）。
