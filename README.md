# Agent Goodies

Portable agent skills and plugins for skills.sh, Codex/ChatGPT, and Claude
Code.

[![Validate](https://github.com/gordon1210/agent-goodies/actions/workflows/validate.yml/badge.svg)](https://github.com/gordon1210/agent-goodies/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Skills and plugins

### Add Tauri Native Window Effects

`add-tauri-native-window-effects` implements and diagnoses native window
materials in Tauri 2 apps. It covers macOS vibrancy and Liquid Glass, Windows
Mica and Acrylic, the shared WebView transparency stack, and a safe opaque
fallback for unsupported platforms. Its canonical package lives at
`skills/add-tauri-native-window-effects`, which makes it directly discoverable
by the skills CLI while Claude Code's marketplace references that same
directory directly.

### Handoff

`handoff` keeps compact, repo-local continuity state so substantial work can
survive agent and session changes. Its canonical package lives at
`skills/handoff`, which makes it directly discoverable by the skills CLI while
Claude Code's marketplace references that same directory directly. Codex users
install this standalone skill through the skills CLI. It activates for existing
handoff repositories, explicit continuity requests, and agent/session
transitions; initializing handoff state in a new repository remains opt-in.

### Agent CLI Grok

`agent-cli-grok` orchestrates xAI Grok Build as a bounded coding collaborator. It
covers the interactive CLI, headless `grok -p` automation, structured output,
sessions, ACP through `grok agent`, configuration, permissions, sandboxing, and
extensions, with detailed patterns for delegation, agent pairing, consulting,
rubber-duck dialogue, and independent review. A dependency-free Python bridge
adds live ACP status, steering, cancellation, and permission handling. Its
canonical package lives at `skills/agent-cli-grok`, which makes it directly
discoverable by the skills CLI while Claude Code's marketplace references that
same directory directly.

### Rust Codebase Excellence

`rust-codebase-excellence` guides production-grade Rust design, implementation,
review, testing, security, performance, and release work while preserving
repository contracts and avoiding speculative complexity. Its canonical package
lives at `skills/rust-codebase-excellence`, which makes it directly discoverable
by the skills CLI while Claude Code's marketplace references that same
directory directly.

### Deep Code Review

`deep-code-review` performs evidence-driven reviews of pull requests, commits,
patches, and working-tree changes. It traces changed behavior through callers,
state, data flows, trust boundaries, tests, configuration, and deployment
contracts while aggressively filtering speculative findings. Its canonical
package lives at `skills/deep-code-review`, which makes it directly discoverable
by the skills CLI while Claude Code's marketplace references that same directory
directly.

### Design & UI Excellence

`design-ui-excellence` guides design strategy, messaging and SEO, campaigns,
brand and design systems, and UX planning across screens. It also supports
website and product-interface delivery when used on its own or explicitly
selected. Its canonical package lives at
`skills/design-ui-excellence`, which makes it directly discoverable by the
skills CLI while Claude Code's marketplace references that same directory
directly.

### React Codebase Excellence

`react-codebase-excellence` guides production-grade React 18 and 19 design,
implementation, review, testing, accessibility, security, performance, and
upgrades while preserving exact repository and framework contracts. Its
canonical package lives at `skills/react-codebase-excellence`, which makes it
directly discoverable by the skills CLI while Claude Code's marketplace
references that same directory directly.

### TypeScript Codebase Excellence

`typescript-codebase-excellence` guides production-grade TypeScript design,
implementation, review, testing, security, performance, packaging, and
TypeScript 6/7 migration work without speculative architecture or incidental
toolchain changes. Its canonical package lives at
`skills/typescript-codebase-excellence`, which makes it directly discoverable
by the skills CLI while Claude Code's marketplace references that same
directory directly.

### Godot Engineering Suite

`godot-engineering-suite` routes Godot 4 engineering tasks through focused
guidance for scenes, resources, gameplay, scripting, networking, testing,
performance, and platform exports. It includes project-inspection and validation
helpers. Its canonical package lives at `skills/godot-engineering-suite`,
discoverable by the skills CLI and referenced directly by Claude Code's
marketplace.

### Godot UI Design Excellence

`godot-ui-design-excellence` guides game-interface art direction, HUDs, menus,
inventories, typography, motion, controller navigation, accessibility, and
in-engine visual review. It includes design templates, evaluation cases, and
local package and contrast checks. Its canonical package lives at
`skills/godot-ui-design-excellence`, discoverable by the skills CLI and referenced
directly by Claude Code's marketplace. Use it for interface design and craft;
the Engineering Suite covers broader engine and gameplay work.

### Webdesign Excellence

`webdesign-excellence` guides website and web-interface design, implementation,
refinement, and review through focused page routes, 12 visual styles, and 18
optional techniques. It includes choreography, 3D art direction and production,
existing-video integration, data visualization, responsive layouts, accessibility,
and verification, plus original runnable examples and a local package validator.
Its canonical package lives at
`skills/webdesign-excellence`, discoverable by the skills CLI and referenced
directly by Claude Code's marketplace.

When both design skills are available, use `webdesign-excellence` for concrete
web pages, components, charts, and visual refinement. Use `design-ui-excellence`
for strategy, content, campaigns, systems, and UX planning across screens.
An explicit skill choice takes precedence. Both work independently; mixed
projects can pass existing decisions between phases without loading both full
workflows or repeating discovery.

### Agent Council

`agent-council` coordinates a bounded discussion between the current host agent,
Grok Build CLI, and Claude Code CLI. It preserves full shared history, exact peer
sessions, host participation, final assessments, and crash-recovery artifacts.
Its self-contained Python helpers support tool-free discussion; live provider
calls require authorization and installed, authenticated CLIs. Its canonical
package lives at `skills/agent-council`, discoverable by the skills CLI and
referenced directly by Claude Code's marketplace.

### Agent CLI Claude

`agent-cli-claude` provides a standard-library Python wrapper for bounded Claude Code
headless consultations, structured results, stdin prompts, and exact-session
follow-ups. It defaults to tool-free consultation and retains call artifacts for
host-side verification. Its canonical package lives at `skills/agent-cli-claude`,
discoverable by the skills CLI and referenced directly by Claude Code's
marketplace. Use Agent Council for a discussion involving both Claude and Grok.

### Agent Team Retrospective

`agent-team-retrospective` runs blameless, evidence-based retrospectives for
teams of agent sessions. A separate moderator session handles transport,
deadlines and sealed notes and votes, and can forward the facilitation to a
model with a clean context. A per-team briefing sets the round plan, decision
authority, data rules and who keeps the result. It also covers single-provider
teams and harnesses without session messaging. Its canonical package lives at
`skills/agent-team-retrospective`, discoverable by the skills CLI and
referenced directly by Claude Code's marketplace.

### Idea Workbench

`idea-workbench` turns a rough vision into a reviewed design and an
implementation-ready plan. Its skills form one composable path, but each can
also start from an existing artifact:

```text
rough vision
    -> shape-idea -> idea brief
    -> explore-options -> chosen direction
    -> write-design-doc -> design document
    -> review-design-doc -> readiness review
    -> plan-implementation -> delivery plan
```

Use `develop-idea` when the right starting stage is unclear. It routes to one
of the five artifact-producing skills without owning another document.

The workflow adapts to greenfield projects, changes to existing systems, and
hybrid work that connects something new to an established system. See the
[Idea Workbench guide](plugins/idea-workbench/README.md) for usage examples and
entry points.

## Repository layout

```text
.
├── .agents/
│   └── plugins/
│       └── marketplace.json
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── idea-workbench/
│       ├── .codex-plugin/plugin.json
│       ├── .claude-plugin/plugin.json
│       └── skills/
└── skills/
    ├── add-tauri-native-window-effects/
    │   └── SKILL.md
    ├── handoff/
    │   └── SKILL.md
    ├── agent-cli-grok/
    │   └── SKILL.md
    ├── deep-code-review/
    │   └── SKILL.md
    ├── rust-codebase-excellence/
    │   └── SKILL.md
    ├── design-ui-excellence/
    │   └── SKILL.md
    ├── react-codebase-excellence/
    │   └── SKILL.md
    ├── typescript-codebase-excellence/
    │   └── SKILL.md
    ├── godot-engineering-suite/
    │   └── SKILL.md
    ├── godot-ui-design-excellence/
    │   └── SKILL.md
    ├── webdesign-excellence/
    │   └── SKILL.md
    ├── agent-council/
    │   └── SKILL.md
    ├── agent-cli-claude/
    │   └── SKILL.md
    └── agent-team-retrospective/
        └── SKILL.md
```

The repository has independent marketplace catalogs for Codex/ChatGPT and
Claude Code. This lets each catalog expose a different set or order of
packages and use host-specific marketplace metadata. Standalone skills remain
installable through the skills CLI even when they are not wrapped as a plugin
for a host marketplace.

- `.agents/plugins/marketplace.json`: Codex/ChatGPT marketplace bucket
- `.claude-plugin/marketplace.json`: Claude Code marketplace bucket

## Add a portable plugin or skill

Use `skills/<skill-name>/SKILL.md` for a standalone skill. This is the canonical
layout discovered by the skills CLI. Claude Code can expose that directory as
a manifestless marketplace entry by setting `strict` to `false` and declaring
the skill path in the entry.

Use `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` for a plugin that
bundles several skills, needs a Codex marketplace entry, or includes other
components. Codex plugin archives currently need a real `skills/` subtree;
do not depend on symlinks inside that archive. Add each package only to the
catalogs that can load its layout:

```markdown
---
name: skill-name
description: Explain what the skill does and when it should be used.
---

Write provider-neutral instructions here.
```

Keep shared skills portable:

- Describe capabilities instead of naming host-specific tools.
- Use relative paths for references, scripts, and assets.
- Avoid Claude-only frontmatter and substitutions in shared skills.
- Avoid Codex-only channels, directives, or tool names in shared skills.
- Put genuinely host-specific behavior in host-specific configuration instead
  of branching throughout a shared skill.

## Installation

With the skills CLI, install a standalone skill globally so it is
available in every repository:

```bash
npx skills add gordon1210/agent-goodies --skill add-tauri-native-window-effects --global
npx skills add gordon1210/agent-goodies --skill handoff --global
npx skills add gordon1210/agent-goodies --skill agent-cli-grok --global
npx skills add gordon1210/agent-goodies --skill deep-code-review --global
npx skills add gordon1210/agent-goodies --skill rust-codebase-excellence --global
npx skills add gordon1210/agent-goodies --skill design-ui-excellence --global
npx skills add gordon1210/agent-goodies --skill react-codebase-excellence --global
npx skills add gordon1210/agent-goodies --skill typescript-codebase-excellence --global
npx skills add gordon1210/agent-goodies --skill godot-engineering-suite --global
npx skills add gordon1210/agent-goodies --skill godot-ui-design-excellence --global
npx skills add gordon1210/agent-goodies --skill webdesign-excellence --global
npx skills add gordon1210/agent-goodies --skill agent-council --global
npx skills add gordon1210/agent-goodies --skill agent-cli-claude --global
npx skills add gordon1210/agent-goodies --skill agent-team-retrospective --global
```

Omit `--global` for a project-scoped installation. A bundled helper, when
present, stays inside the installed skill and requires no `package.json` script
or launcher configuration. Handoff and Grok helpers require Python 3.9 or newer;
the Godot helpers, Webdesign package validator, Agent Council, and Agent CLI Claude
helpers require Python 3.10 or newer.
These helpers have no third-party Python dependencies.

Handoff writes additionally require directory-relative, no-follow filesystem
operations and POSIX file locking. Hosts without these primitives (including
native Windows Python) reject writes; read-only commands remain available.
Native Windows write support is [deferred](skills/handoff/references/HANDOFF_PROTOCOL.md#filesystem-boundary-and-failures)
for a future secure implementation and native regression testing.

For Codex/ChatGPT:

```bash
codex plugin marketplace add gordon1210/agent-goodies
```

Then install `idea-workbench` from the `agent-goodies` marketplace in the
Plugins browser. Install standalone skills with the skills CLI shown above.

For Claude Code:

```bash
claude plugin marketplace add gordon1210/agent-goodies
claude plugin install idea-workbench@agent-goodies
claude plugin install add-tauri-native-window-effects@agent-goodies
claude plugin install handoff@agent-goodies
claude plugin install agent-cli-grok@agent-goodies
claude plugin install deep-code-review@agent-goodies
claude plugin install rust-codebase-excellence@agent-goodies
claude plugin install design-ui-excellence@agent-goodies
claude plugin install react-codebase-excellence@agent-goodies
claude plugin install typescript-codebase-excellence@agent-goodies
claude plugin install godot-engineering-suite@agent-goodies
claude plugin install godot-ui-design-excellence@agent-goodies
claude plugin install webdesign-excellence@agent-goodies
claude plugin install agent-council@agent-goodies
claude plugin install agent-cli-claude@agent-goodies
claude plugin install agent-team-retrospective@agent-goodies
```

## Local development

Clone the repository, then add the local checkout as a marketplace:

```bash
codex plugin marketplace add .
claude plugin marketplace add .
```

Claude Code can also load the plugin directly while iterating:

```bash
claude --plugin-dir ./plugins/idea-workbench
```

Run the repository validator before committing:

```bash
python3 scripts/validate_repo.py
python3 -m unittest tests/test_handoff.py -v
python3 -m unittest tests/test_grok_acp.py -v
python3 skills/godot-engineering-suite/scripts/validate_skill_suite.py
python3 skills/godot-ui-design-excellence/scripts/validate_package.py
python3 -m unittest discover -s skills/godot-ui-design-excellence/tests -v
python3 skills/webdesign-excellence/scripts/validate_package.py
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s skills/webdesign-excellence/tests -v
python3 -m unittest discover -s skills/agent-council/tests -v
python3 -m unittest discover -s skills/agent-cli-claude/tests -v
cmp skills/agent-council/scripts/cli_runtime.py skills/agent-cli-claude/scripts/cli_runtime.py
```

Run the two CLI helper suites in separate Python processes: each standalone skill
packages its own `cli_runtime` module. Their executable fixtures are offline and
consume no provider quota. Live CLI smoke tests are separate opt-in checks.

## Contributing and releases

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
authoring and validation workflow.

Plugins are versioned independently. See [RELEASING.md](RELEASING.md) for the
versioning, changelog, tag, and GitHub Release process.

## License

MIT. See [LICENSE](LICENSE).
