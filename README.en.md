# open-source-course-book

> A Claude Code Skill that turns any local open-source project into a structured, progressive Chinese course book (multi-file markdown).

## What it is

`open-source-course-book` is the orchestration core for generating a full course book. It converts a local open-source project into a structured, progressive Chinese markdown course book across 5 sections: **Quick Start / Usage Guide / Architecture / Core Flows / Contributing**.

Supports 5 project types: `library` / `framework` / `CLI` / `app` / `SDK`, and handles monorepo.

## When it triggers

When the user says things like:

- "分析这个开源项目" (analyze this open-source project)
- "生成一份项目教程" (generate a project tutorial)
- "写一本 X 项目的课程书" (write a course book for project X)
- "帮我理解这个项目" (help me understand this project)
- "做一份 X 的学习材料" (make learning materials for X)

**Prerequisite:** The user must provide a **local path**. This Skill does not accept URLs and will not clone repositories.

## Parameters

| Param | Values | Default | Description |
|---|---|---|---|
| `project_path` | local path (required) | — | must exist and be non-empty |
| `mode` | `interactive` / `auto` | `interactive` | staged confirmation / one-shot |
| `depth` | `quick` / `standard` / `deep` | `standard` | 3-5 / 8-12 / 15+ chapters |
| `output` | any path | `./<name>-course-book/` | output directory |
| `language` | fixed `zh` | `zh` | Chinese only (param reserved) |
| `focus` | sub-package path | — | for monorepo main-package selection |

## 5-stage workflow

1. **Scan & identify** — read README / manifests / CONTRIBUTING / docs, detect monorepo, classify project type, produce `.meta/scan-report.md`
2. **Outline generation** — based on `templates/book-structure.yaml` + type-specific sections, produce `.meta/outline.md`
3. **Chapter writing** — generate markdown chapter by chapter following `references/writing-style.md`; sub-agents encouraged for deep source-code reading
4. **Integration** — top-level `README.md`, `GLOSSARY.md`, `.meta/book-manifest.json`
5. **Self-check & delivery** — verify no placeholders, valid cross-references, valid mermaid syntax; output delivery manifest

## Output structure

```
<output>/
├── README.md              # navigation + learning path
├── GLOSSARY.md            # bilingual glossary
├── 01-quick-start/
├── 02-usage-guide/
├── 03-architecture/
├── 04-core-flows/
├── 05-contributing/
└── .meta/
    ├── scan-report.md
    ├── outline.md
    └── book-manifest.json
```

## Layout

```
open-source-course-book/
├── SKILL.md                       # main entry (orchestration)
├── references/
│   ├── analysis-checklist.md      # scan checklist + scan-report template
│   ├── monorepo.md                # monorepo handling rules
│   ├── writing-style.md           # writing conventions
│   ├── section-templates.md       # section structure templates
│   └── project-types/             # type-specific sections for 5 project types
├── templates/
│   └── book-structure.yaml        # 5 sections x 3 depth levels skeleton
└── examples/
    ├── sample-outline.md
    └── test-projects.md
```

## Scope & limits

- ✅ Static analysis only — never runs the original project's code (`npm install` / `go build` etc.)
- ✅ Local paths only — no network cloning
- ✅ Chinese output only (English parameter reserved for future)
- ✅ Output is local markdown — no auto-publish, no interactive site generation
- ✅ Single-project focus — no cross-project comparisons

## License

MIT
