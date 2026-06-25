# open-source-course-book

一个 Claude Code Skill：把本地开源项目转化为一本由浅入深、结构化的中文课程书（多篇 markdown）。

## 这是什么

`open-source-course-book` 是整本课程书生成流程的编排核心。它通过 5 个阶段，把一个本地开源项目转化为结构化、由浅入深的中文 markdown 课程书，覆盖 **快速上手 / 使用指南 / 架构解析 / 核心流程 / 开发贡献** 5 大部分。

支持 5 种项目类型：`library` / `framework` / `CLI` / `app` / `SDK`，并兼容 monorepo。

## 何时触发

当用户说类似下面的话时：

- "分析这个开源项目"
- "生成一份项目教程"
- "写一本 X 项目的课程书"
- "帮我理解这个项目"
- "做一份 X 的学习材料"

**前置条件：** 用户必须提供一个**本地路径**。本 Skill 不接受 URL，也不会联网 clone 仓库。

## 参数

| 参数 | 取值 | 默认 | 说明 |
|---|---|---|---|
| `project_path` | 本地路径（必填） | — | 必须存在且非空 |
| `mode` | `interactive` / `auto` | `interactive` | 交互式分阶段确认 / 全自动一次性 |
| `depth` | `quick` / `standard` / `deep` | `standard` | 3-5 篇 / 8-12 篇 / 15+ 篇 |
| `output` | 任意路径 | `./<项目名>-course-book/` | 输出目录 |
| `language` | 固定 `zh` | `zh` | 当前版本仅支持中文，参数预留 |
| `focus` | 子包路径 | 无 | monorepo 选主包时由用户交互填入，也可直接传入 |

## 五阶段工作流

1. **扫描识别** — 读 README / 清单 / CONTRIBUTING / docs，检测 monorepo，判定项目类型，产出 `.meta/scan-report.md`
2. **大纲生成** — 基于 `templates/book-structure.yaml` + 类型专属章节，产出 `.meta/outline.md`
3. **分章写作** — 按大纲逐章生成 markdown，遵循 `references/writing-style.md`，鼓励派子 Agent 深入源码
4. **整合收尾** — 生成顶层 `README.md`、`GLOSSARY.md`、`.meta/book-manifest.json`
5. **自检交付** — 检查占位符、交叉引用、mermaid 语法，输出最终交付清单

## 输出结构

```
<output>/
├── README.md              # 课程书导航 + 学习路径
├── GLOSSARY.md            # 术语表（中英对照）
├── 01-quick-start/        # 快速上手
├── 02-usage-guide/        # 使用指南
├── 03-architecture/       # 架构解析
├── 04-core-flows/         # 核心流程
├── 05-contributing/       # 开发贡献
└── .meta/
    ├── scan-report.md
    ├── outline.md
    └── book-manifest.json
```

## 目录

```
open-source-course-book/
├── SKILL.md                       # Skill 主入口（流程编排）
├── references/
│   ├── analysis-checklist.md      # 扫描清单 + scan-report 模板
│   ├── monorepo.md                # monorepo 处理规则
│   ├── writing-style.md           # 写作规范
│   ├── section-templates.md       # 章节结构模板
│   └── project-types/             # 5 种项目类型专属章节
├── templates/
│   └── book-structure.yaml        # 5 大部分 × 三档深度骨架
└── examples/
    ├── sample-outline.md
    └── test-projects.md
```

## 范围与限制

- ✅ 纯静态分析，不执行原项目代码（不做 `npm install` / `go build`）
- ✅ 仅接受本地路径，不联网 clone
- ✅ 当前仅生成中文版（英文参数预留）
- ✅ 产出为本地 markdown，不自动发布、不做可交互站点
- ✅ 聚焦单个项目，不做跨项目对比

## 许可证

MIT
