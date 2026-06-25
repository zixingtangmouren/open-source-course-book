---
name: open-source-course-book
description: 分析本地开源项目并生成一本由浅入深的中文课程书（多篇 markdown），覆盖快速上手、使用指南、架构解析、核心流程、开发贡献 5 大部分。支持 library/framework/CLI/app/SDK 5 种项目类型与 monorepo。当用户提供本地项目路径并希望生成项目教程/课程书/学习材料时使用。
---

# open-source-course-book

本 Skill 是整本课程书生成流程的编排核心。它通过 5 个阶段，把一个本地开源项目转化为结构化、由浅入深的中文 markdown 课程书，并引用 `references/` 与 `templates/` 下已有的资料文件完成类型识别、大纲生成、写作规范与错误处理。

## 何时使用

当用户出现以下任一表述时触发本 Skill：

- "分析这个开源项目"
- "生成一份项目教程"
- "写一本 X 项目的课程书"
- "帮我理解这个项目"
- "做一份 X 的学习材料"
- 其他等价意图（如"梳理 X 的源码"、"把 X 整理成一本中文书"）

**前置条件：** 用户必须提供一个本地项目路径。本 Skill 仅接受本地路径，不接受 URL，也不会联网 clone 任何仓库。若用户只给了项目名或仓库 URL，应先请用户将项目克隆或拷贝到本地后提供本地路径，再进入工作流。

## 参数

| 参数 | 取值 | 默认 | 说明 |
|---|---|---|---|
| `project_path` | 任意本地路径（必填） | — | 必须存在且非空 |
| `mode` | `interactive` / `auto` | `interactive` | 交互式分阶段确认 / 全自动一次性 |
| `depth` | `quick` / `standard` / `deep` | `standard` | 3-5 篇 / 8-12 篇 / 15+ 篇 |
| `output` | 任意路径 | `./<项目名>-course-book/` | 输出目录 |
| `language` | 固定 `zh` | `zh` | 当前版本仅支持中文，参数预留 |
| `focus` | 子包路径 | 无 | monorepo 选主包时由用户交互填入，也可直接传入 |

## 工作流

Skill 按 5 个阶段顺序执行。每阶段有明确的输入、输出、工具建议。

### 阶段 1：扫描识别

- 输入：项目本地路径
- 动作：读必读文件（README、清单、CONTRIBUTING、docs/）、检测 monorepo、判定项目类型、用 WebSearch 补充项目背景与生态
- 参考：`references/analysis-checklist.md`（完整扫描清单与 scan-report 模板）；若检测到 monorepo，参考 `references/monorepo.md` 并暂停询问用户选主包还是整体
- 产出：`.meta/scan-report.md`

### 阶段 2：大纲生成

- 输入：scan-report + depth + mode
- 动作：查 `templates/book-structure.yaml` 取 5 大部分 × 三档深度骨架；查 `references/project-types/<type>.md` 叠加类型专属章节；查 `references/section-templates.md` 填章节结构；用项目信号具化占位符（如把 flow_1 具化为"请求生命周期"）
- 交互模式：输出大纲 → 等用户确认/调整 → 进入阶段 3
- 自动模式：直接进入阶段 3
- 产出：`.meta/outline.md`（每章标题、一句话摘要、目标字数、依赖源文件）

### 阶段 3：分章写作

- 输入：outline.md
- 动作：按大纲顺序逐章生成 markdown；每章遵循 `references/writing-style.md`（由浅入深、代码示例、mermaid 图）；鼓励派子 Agent 深入调研该章涉及的源码模块（详见 `## 工具使用契约`）
- 交互模式：每写完一篇 → 用户 review → 调整后下一篇
- 自动模式：连续写完所有篇章
- 产出：`01-quick-start/*.md` ... `05-contributing/*.md`

### 阶段 4：整合收尾

- 生成顶层 `README.md`：课程书介绍、目标读者、章节导航、学习路径建议
- 生成 `GLOSSARY.md`：项目中出现的术语表（中英对照）
- 生成 `.meta/book-manifest.json`：所有篇章的元数据

### 阶段 5：自检交付

- 检查所有 md 中无 TODO/占位符
- 检查章节间交叉引用链接有效（相对路径指向已存在文件）
- 检查 mermaid 语法
- 输出最终交付清单（文件列表 + 字数统计）

## 工具使用契约

- **WebSearch：** 阶段 1 查项目背景/生态/对比项目；阶段 3 写架构章时查设计决策背景
- **子 Agent（general-purpose / Explore）：** 阶段 3 每个核心流程章可派一个子 Agent 深入读源码，保护主上下文；monorepo 整体模式时按子包并行派发
- **禁止：** 修改原项目任何文件；执行原项目代码（不做 npm install / go build 等）；联网下载原项目（仅用本地路径）

## 错误处理

| 场景 | 处理 |
|---|---|
| `project_path` 不存在 / 为空 | 立即报错，终止，不创建任何文件 |
| 路径存在但无任何清单文件 | 报"无法识别项目类型"并列出已检查的信号，让用户手动指定类型 |
| 项目类型低置信度 | scan-report 标注；交互模式下询问用户确认；自动模式下默认 library 并在 README 中标注"类型待人工复核" |
| Monorepo 用户未回应选择 | 交互模式：保持等待；自动模式：默认选"主包"（取依赖最多、被其他子包引用最多的子包），scan-report 标注"自动选择" |
| 输出目录已存在 | 询问用户：覆盖 / 改名 / 取消；自动模式默认改名为 `<output>-<timestamp>` |
| WebSearch 失败 / 无网络 | 不阻塞，scan-report 记录"外部调研未完成"，继续基于本地信息写作 |
| 子 Agent 调研超时或返回空 | 主 Agent 回退到自行读源码，并在该章节元数据标注"未深度调研" |
| 某篇章写作中 Agent 上下文不足 | 写"占位草稿"+ 章节顶部标注"需人工补充"，不中断后续篇章 |
| git log 不可用（非 git 仓库） | 跳过历史分析，scan-report 标注 |

## 输出目录结构

```
<output>/
├── README.md                      # 课程书导航 + 学习路径
├── GLOSSARY.md                    # 术语表
├── 01-quick-start/                # 第一部分：快速上手
│   ├── 01-installation.md
│   └── 02-hello-world.md
├── 02-usage-guide/                # 第二部分：使用指南
├── 03-architecture/               # 第三部分：架构解析
├── 04-core-flows/                 # 第四部分：核心流程
├── 05-contributing/               # 第五部分：开发贡献
└── .meta/
    ├── scan-report.md             # 阶段 1 产出
    ├── outline.md                 # 阶段 2 产出
    └── book-manifest.json         # 阶段 4 产出
```

## 范围与限制

明确不在本期范围内：

- 不执行原项目代码：纯静态分析，不做 `npm install`/`go build` 等运行时验证
- 不联网下载原项目：仅接受本地路径，不做 git clone
- 不生成英文版：参数预留，本期仅中文
- 不自动发布：产出是本地 markdown 文件，不发布到任何站点
- 不生成可交互站点：不做 Docusaurus/VitePress 部署，仅纯 md（用户可自行用任何 md 工具渲染）
- 不做跨项目对比：课程书聚焦单个项目，不做"X vs Y"对比
- 不做视频/音频产出：仅文本 markdown
