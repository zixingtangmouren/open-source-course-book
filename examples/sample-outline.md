# 示例大纲：httpkit

> 本文件演示 `open-source-course-book` skill 为一个假设的 TypeScript HTTP 库 `httpkit` 生成的标准大纲。
> 实际使用时，skill 会根据真实项目结构与深度参数动态生成对应章节。

## 顶层说明

- **项目名**: httpkit
- **项目类型**: library
- **深度档位**: standard（标准档，目标章节总数 8–12 章）
- **目标读者**: 想了解 HTTP 库内部实现的中级前端开发者
- **核心定位**: 一个轻量、可扩展、支持拦截器与取消能力的 TypeScript HTTP 客户端库，同时兼容浏览器与 Node.js 运行时。

## 章节列表（共 10 章，覆盖 5 大部分）

### 第一部分：快速上手（01-quick-start）

#### 01-installation.md
- **标题**: 安装与环境准备
- **摘要**: 介绍 npm/yarn/pnpm 三种安装方式、浏览器与 Node.js 运行时要求、TypeScript 类型自带的说明，以及通过 CDN 直接引入浏览器的方式。
- **目标字数**: 800
- **依赖源文件**: package.json, README.md, tsconfig.json, dist/browser.html

#### 02-hello-world.md
- **标题**: 第一个请求：Hello World
- **摘要**: 用一个最小可运行示例展示 `httpkit.get(url)` 的基本用法，包含浏览器与 Node.js 两个版本的完整代码，并解释响应对象的结构。
- **目标字数**: 1000
- **依赖源文件**: examples/hello-world.ts, examples/hello-world.node.ts, src/core/request.ts

### 第二部分：使用指南（02-usage-guide）

#### 03-basic-api.md
- **标题**: 常用 API 速查：get / post / put / delete
- **摘要**: 系统讲解四个基础请求方法的签名、参数（url、data、config）、返回值与典型用法，并给出 JSON 提交、表单提交、URL 查询参数等常见场景代码片段。
- **目标字数**: 1500
- **依赖源文件**: src/index.ts, src/core/methods.ts, src/types/request.ts, docs/api-reference.md

#### 04-interceptors.md
- **标题**: 拦截器：请求/响应的统一处理
- **摘要**: 介绍 `useRequestInterceptor` 与 `useResponseInterceptor` 的用法，演示如何统一添加鉴权头、统一错误转换、统一日志埋点，并说明拦截器执行顺序与移除方式。
- **目标字数**: 1400
- **依赖源文件**: src/interceptors/chain.ts, src/interceptors/types.ts, examples/interceptors-auth.ts

#### 05-error-handling.md
- **标题**: 错误处理与重试
- **摘要**: 区分网络错误、超时错误、HTTP 状态码错误三类异常，讲解 `HttpError` 的结构、`onError` 回调、可配置重试策略（次数、退避、条件判定）与用户自定义错误转换。
- **目标字数**: 1300
- **依赖源文件**: src/errors/HttpError.ts, src/retry/retryPolicy.ts, examples/retry-with-backoff.ts

### 第三部分：架构解析（03-architecture）

#### 06-module-overview.md
- **标题**: 模块总览与目录结构
- **摘要**: 自顶向下介绍 `src/` 下的核心目录（core、interceptors、retry、adapters、errors、utils）及其职责，给出模块依赖关系图，帮助读者建立全局心智模型。
- **目标字数**: 1600
- **依赖源文件**: src/, package.json, tsconfig.json, ARCHITECTURE.md

#### 07-adapter-design.md
- **标题**: 适配器层：浏览器与 Node.js 的统一抽象
- **摘要**: 讲解 `HttpAdapter` 接口的抽象设计，对比 `XHRAdapter` 与 `NodeHttpAdapter` 两个实现，说明运行时自动选择策略以及用户自定义适配器的扩展点。
- **目标字数**: 1700
- **依赖源文件**: src/adapters/HttpAdapter.ts, src/adapters/XHRAdapter.ts, src/adapters/NodeHttpAdapter.ts, src/core/dispatcher.ts

### 第四部分：核心流程（04-core-flows）

#### 08-request-lifecycle.md
- **标题**: 请求生命周期：从调用到响应
- **摘要**: 以一次 `httpkit.post()` 调用为主线，端到端追踪请求经过方法封装、配置合并、拦截器前置、适配器派发、响应解析、拦截器后置、Promise 解析的完整链路，配时序图。
- **目标字数**: 2000
- **依赖源文件**: src/core/request.ts, src/core/dispatcher.ts, src/interceptors/chain.ts, src/adapters/XHRAdapter.ts

#### 09-interceptor-chain.md
- **标题**: 拦截器链的内部实现
- **摘要**: 深入剖析 `InterceptorChain` 类如何以「洋葱模型」串联请求与响应拦截器，解析 `fulfilled`/`rejected` 双回调的 Promise 链组合方式，以及取消令牌如何在链中传播中断。
- **目标字数**: 1800
- **依赖源文件**: src/interceptors/chain.ts, src/interceptors/types.ts, src/cancel/CancelToken.ts

### 第五部分：开发贡献（05-contributing）

#### 10-contributing.md
- **标题**: 参与贡献：环境、测试与发布
- **摘要**: 说明本地开发环境准备（Node 版本、pnpm 安装）、`pnpm test` 单测与 e2e 测试运行、提交规范（Conventional Commits）、PR 流程、版本号与发布脚本（changesets）以及如何新增一个适配器的能力扩展指南。
- **目标字数**: 1500
- **依赖源文件**: CONTRIBUTING.md, package.json, .changeset/config.json, scripts/release.ts, test/

## 大纲统计

- 章节总数: 10（符合 standard 档 8–12 的要求）
- 五大部分覆盖情况:
  - 01-quick-start: 2 章（01-installation, 02-hello-world）
  - 02-usage-guide: 3 章（03-basic-api, 04-interceptors, 05-error-handling）
  - 03-architecture: 2 章（06-module-overview, 07-adapter-design）
  - 04-core-flows: 2 章（08-request-lifecycle, 09-interceptor-chain）
  - 05-contributing: 1 章（10-contributing）
- 预计总字数: 约 14600 字
