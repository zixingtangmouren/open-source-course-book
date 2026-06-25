# library 类型项目模板

当扫描结果判定项目为 library（库）类型时，加载此模板。Library 的核心特征是：它被设计为被其他代码 import/require 使用，而不是独立运行。其价值在于提供可复用的 API 表面（API surface），因此讲解重点应围绕"如何使用"与"内部如何实现这些 API"展开，而非部署/运维。

## library 扫描重点

扫描一个 library 时，应优先聚焦以下信息源，它们共同界定了库的公开 API 边界与使用方式：

### package.json 关键字段

- `name` / `version`：库的标识与当前版本，决定讲解时引用的版本基线
- `main`：CommonJS 入口（Node.js 默认解析）
- `module`：ESM 入口（打包工具如 webpack/rollup 优先使用，支持 tree shaking）
- `types` / `typings`：TypeScript 类型声明入口（通常是 `index.d.ts` 或 `dist/index.d.ts`）
- `exports`（现代字段，优先级最高）：条件化导出，可同时声明 `import`/`require`/`types`/`browser`/`node` 等多个条件入口
- `browser`：浏览器环境的入口替换字段（用于替换 Node.js 专属模块）
- `sideEffects`：声明模块是否有副作用，直接影响 tree shaking 行为
- `peerDependencies`：库期望宿主项目提供的依赖（如 React UI 库声明 `react` 为 peer）
- `dependencies`：库自身打包/运行时需要的依赖
- `devDependencies`：仅开发时需要，不传递给使用者

### 文档与示例

- `examples/` 目录：真实使用示例，是最贴近用户视角的素材，应作为"使用指南"章节的首要参考
- README 中链接的官方文档站点（通常是 API Reference 站点，如 typedoc/vuepress/docusaurus 生成）
- `CHANGELOG.md` / `RELEASES.md`：版本演进与 breaking changes，用于版本兼容性矩阵
- `MIGRATION.md`：大版本迁移指南（如 v1 → v2）

### 版本与兼容性

- 检查 CHANGELOG 中最近几个 major 版本，识别哪些是稳定 LTS、哪些已废弃
- 注意 pre-release 标签（beta/alpha/next）——它们不代表正式 API
- 关注 `engines` 字段对 Node.js / 浏览器版本的约束

### 常见 API 表面分类

扫描时按功能域归类 API，便于后续"使用指南"章节分块讲解：

1. **核心 API**：库的主功能入口，通常是 `export default` 或命名空间导出
2. **工厂/创建函数**：如 `createXxx()`、`makeXxx()`，用于初始化实例
3. **配置项 API**：如 `configure()`、`setDefaults()`、options 对象类型
4. **工具函数**：纯函数集合，如 `format()`、`parse()`、`validate()`
5. **类与实例方法**：面向对象风格的 API，如 `new Client()` + `client.method()`
6. **类型导出**：TypeTS 类型（`export interface`/`export type`），供使用者扩展
7. **插件/扩展 API**：`use()`、`register()`、`extend()` 等扩展点
8. **错误类型**：自定义 Error 子类，用于使用者 `instanceof` 判断

## 章节模板差异

针对 library 类型，通用章节模板需要做以下针对性调整：

### 02 使用指南

讲解顺序与重点：

- **安装**：`npm install` / `pnpm add` / `yarn add`，区分 `dependencies` vs `devDependencies`，必要时说明 peerDependencies 需要使用者自行安装
- **最小示例**：一段 10 行内可运行的代码，覆盖最常见的使用场景（如创建实例 + 调用主 API + 拿到结果）
- **常用 API 分类讲解**：按扫描阶段归类的功能域逐一讲解，每个 API 给出签名 + 示例 + 注意事项；避免把内部 API 混入
- **配置项**：列出 options 对象的完整字段表（字段名 / 类型 / 默认值 / 说明），并标注哪些是必填、哪些有环境差异

### 03 架构

- **模块划分**：自顶向下画出源码目录树，标注每个目录的职责（如 `src/core/` 核心、`src/utils/` 工具、`src/plugins/` 插件）
- **公共/内部 API 边界**：明确哪些是公开导出（在 package.json `exports` 或 `index.ts` 中声明的），哪些是内部实现（未导出、标注 `@internal` 的）；这条边界决定了使用者可以依赖什么、不能依赖什么
- **依赖关系图**：模块之间的 import 关系，识别核心层是否被上层污染

### 04 核心流程

- **选取 2-3 个高频 API 的内部执行路径**：从使用指南中挑出调用频率最高、最能体现库价值的 API，深入源码追踪从入口到返回的完整路径
- 每个流程画时序图/流程图，标注同步/异步边界、错误抛出点、与外部系统的交互（如网络请求、文件 IO）

## 典型坑与提醒

讲解 library 时务必向读者点明以下易踩的坑：

### 公共 API 与内部实现的区分

- 不要把内部实现细节当成公共 API 来文档化——内部 API 可能在 minor 版本中被重构而不通知
- 判断依据：是否在 `exports` 字段、`index.ts`、类型声明文件中导出；是否标注 `@internal`/`@private`；是否出现在官方文档站点

### 版本兼容性矩阵

- 列出 v1 与 v2（或最近两个 major）的 API 差异，例如方法重命名、签名变更、默认行为变更
- 提供迁移要点：哪些 API 被废弃、哪些需要重写、哪些有 codemod 工具
- 标注当前推荐版本与已废弃版本

### Tree shaking 与副作用模块

- 关注 `sideEffects` 字段：`false` 表示全部可 tree shake；若是数组，列出的文件有副作用不可 shake
- 提醒使用者：从非入口路径 deep import 可能破坏 tree shaking；CSS/全局 polyfill 模块通常有副作用
- 说明 ESM 入口（`module`/`exports.import`）是 tree shaking 的前提，CommonJS 入口无法 tree shake

### peerDependencies 的含义

- peerDependencies 是库"期望宿主提供"的依赖，库本身不会安装它们，使用者项目必须安装匹配版本
- 版本不匹配（如库要 `react@^18`，宿主装 `react@17`）会导致运行时错误或类型不兼容
- 提醒使用者检查 npm/pnpm 的 peer 警告，不要忽略

### 浏览器与 Node.js 入口差异

- `browser` 字段会替换 `main`/`module` 中的部分文件，用于剔除 Node.js 专属代码（如 `fs`、`path`）
- `exports` 中的 `browser`/`node` 条件进一步细化入口
- 提醒使用者：在 SSR（服务端渲染）场景下要确保走 Node.js 入口而非 browser 入口，否则会引入浏览器 polyfill 导致报错
- 注意 `module`（ESM）与 `main`（CJS）的运行时行为差异，如 `__dirname`、`require` 在 ESM 下不可用

## 推荐的核心流程选题

library 类型的"核心流程"章节应优先选取以下高频路径作为选题（按优先级排序，实际选取 2-3 个）：

### 初始化流程

- **场景**：用户调用 `createXxx(config)` 或 `new Xxx(options)` 时库内部发生了什么
- **讲解要点**：
  - 配置加载与默认值合并（deep merge 策略、环境变量覆盖优先级）
  - 参数校验（schema 校验、类型守卫、错误抛出时机）
  - 环境检测（Node.js vs 浏览器、dev vs prod、SSR 检测）
  - 内部状态初始化（缓存、队列、上下文对象的创建）
  - 副作用注册（全局监听器、定时器、进程退出钩子）

### 核心数据结构操作

- **场景**：库管理的核心数据结构（如状态树、虚拟 DOM、查询缓存、文档模型）的增删改查路径
- **讲解要点**：
  - 插入路径：从用户 API 调用到数据落库的完整链路，含校验、转换、存储
  - 查询路径：如何从数据结构中检索，是否走缓存、是否触发重新计算
  - 更新路径：不可变更新 vs 可变更新、变更通知（订阅/观察者模式）的触发
  - 删除路径：资源清理、引用解除、GC 友好性

### 错误传播路径

- **场景**：库内部抛出的错误如何到达使用者，使用者应如何捕获与处理
- **讲解要点**：
  - 错误的产生点（input 校验失败、运行时异常、外部依赖错误）
  - 错误的包装与转换（原始 Error → 库自定义 Error 子类，附带上下文信息）
  - 错误的传播通道（同步 throw、Promise reject、回调 error-first、事件 emitter）
  - 使用者侧的处理建议：`try/catch`、`.catch()`、`instanceof` 判断错误类型

### 插件/扩展机制

- **场景**：库提供 `use(plugin)` / `register(extension)` / `extend(hook)` 等扩展点时的注册与执行流程
- **讲解要点**：
  - 插件注册流程：插件对象的校验、存储、初始化调用
  - Hook 执行顺序：同步串行、异步并行、瀑布流（waterfall）等模式
  - 优先级与覆盖：插件之间的优先级如何决定、是否能覆盖核心行为
  - 上下文与生命周期：插件能访问哪些内部 API、在什么时机被挂载/卸载
