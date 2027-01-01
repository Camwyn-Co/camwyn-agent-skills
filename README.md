# Camwyn Agent Skills

> A curated collection of custom AI agent skills for Claude Code, Cursor, and other SKILL.md-aware agents, built around an Obsidian vault as persistent agent memory.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

## 🧭 Overview

**`camwyn-agent-skills`** is the central, unified repository for all custom AI agent skills, plugins, and workflow suites created by Camwyn.

All skills in this repository can be installed or live-linked (via NTFS Directory Junctions on Windows or symlinks on Unix) into `~/.agents/skills/` and, when Claude Code is installed, `~/.claude/skills/`.

---

## 📦 Skills Directory Structure

```
camwyn-agent-skills/
├── README.md
├── LICENSE
├── install.ps1                    # Master recursive installer
├── install.sh                     # Master recursive installer (bash)
│
├── bin/                           # Standalone CLI companion tools
│   ├── obsidian-sync              # POSIX shell CLI launcher
│   ├── obsidian-sync.cmd          # Windows CMD CLI launcher
│   └── obsidian-sync.ps1          # Cross-platform PowerShell sync engine
│
├── rules/                         # Autonomous agent behavioral rules
│   ├── obsidian-live-sync.md      # Auto-sync on commits, tasks, and decisions
│   ├── content-mirror-sync.md     # Keep declared repo<->vault content mirrors from drifting
│   ├── git-writing.md             # Commit/PR voice: Conventional Commits, no AI slop
│   ├── atomic-commit-workflow.md  # Docs -> scaffold -> red -> green -> refactor commit order
│   ├── file-edit-hygiene.md       # Preserve encoding and line endings in scripted rewrites
│   ├── frontend-reactive-state.md # Native CSS first; prop-for-that for runtime state
│   ├── pre-launch-ux-gate.md      # Run website-audit before calling UI work done
│   ├── publishing-calendar-cadence.md # Surface due calendar rows (publishing_calendar.path)
│   └── site-audit-cadence.md      # Catch-up site audits for site_audit.sites
│
├── hooks/                         # Claude Code hook adapters (wire into ~/.claude/settings.json)
│   ├── cc-session-start.ps1       # SessionStart: briefing + auto-drain the live-sync queue
│   └── cc-post-bash.ps1           # PostToolUse:Bash: queue a milestone after `git commit`
│
├── scripts/                       # Sync engines invoked by the CLI, hooks, and git hooks
│
├── retired/                       # Skills and scripts no longer installed (kept for reference)
│
└── skills/
    ├── wrap/                      # End-of-day close-out; extends handoff, distills to vault
    │   └── SKILL.md
    │
    └── obsidian-rag/              # Unified Obsidian Suite
        ├── obsidian-config.json.example
        ├── templates/
        │   └── AI-CONTEXT.md.example  # The AI Constitution: voice, banned vocabulary, guardrails
        ├── obsidian-setup/        # Onboarding wizard & vault configuration
        │   └── SKILL.md
        ├── obsidian-project-init/ # Project scanner & note bootstrapper
        │   └── SKILL.md
        ├── obsidian-rag-grounding/# Knowledge base grounding with cascading overrides
        │   └── SKILL.md
        ├── obsidian-decision-sync/# Concurrency-safe ADR decision capture
        │   └── SKILL.md
        ├── obsidian-auto-sync/    # Autonomous commit, task, and decision logger
        │   └── SKILL.md
        ├── obsidian-index/        # Master PARA Map of Content (MOC) generator
        │   └── SKILL.md
        ├── obsidian-vault-audit/  # Vault health, link integrity, mirror-drift & inbox-backlog diagnostic auditor
        │   └── SKILL.md
        └── obsidian-mirror/       # Establish/re-sync a repo<->vault content mirror pair
            └── SKILL.md
```

---

## 🧠 Obsidian Knowledge Base Suite (`skills/obsidian-rag/`)

Bi-directional sync, RAG grounding, and structured Architectural Decision Records (ADRs) using Obsidian as persistent agent memory.

| Skill | Trigger / Command | Description |
|---|---|---|
| **[`obsidian-setup`](skills/obsidian-rag/obsidian-setup/SKILL.md)** | `/obsidian-setup` | Interactive setup wizard. Discovers vaults, sets default vault preferences, validates the **PARA** folder structure (`Projects/`, `Areas/`, `Resources/`, `Archives/`), and configures live-sync. |
| **[`obsidian-project-init`](skills/obsidian-rag/obsidian-project-init/SKILL.md)** | `/obsidian-init` | Scans vault for current repo, initializes plain-markdown `Projects/<Name>/Overview.md` and `Decisions.md`, and reconciles drift across 4 vectors. |
| **[`obsidian-rag-grounding`](skills/obsidian-rag/obsidian-rag-grounding/SKILL.md)** | `/obsidian-rag` | Ingests project overview, recent ADRs, `Areas/` system guidelines, and `Resources/` references with cascading project overrides to ground creative, UI, and coding tasks. |
| **[`obsidian-decision-sync`](skills/obsidian-rag/obsidian-decision-sync/SKILL.md)** | `/obsidian-decision` | Formats choices into structured ADRs (*Chosen, Rationale, Rejected Alternatives*) with automated superseding detection and bidirectional links. |
| **[`obsidian-auto-sync`](skills/obsidian-rag/obsidian-auto-sync/SKILL.md)** | Autonomous / `/obsidian-flush` | Automatically records commits to `Worklog.md` (with 1,000-line milestone rotation), tickets to `Tasks.md`, and ADRs to `Decisions.md` with zero-data-loss replay queue. |
| **[`obsidian-index`](skills/obsidian-rag/obsidian-index/SKILL.md)** | `/obsidian-index` | Compiles an authoritative master Map of Content (`PARA-Index.md`) across all 4 PARA pillars. |
| **[`obsidian-vault-audit`](skills/obsidian-rag/obsidian-vault-audit/SKILL.md)** | `/audit-vault` | Multi-vector diagnostic scanner. Audits broken wikilinks, orphan notes, project companion completeness (`Overview`, `Tasks`, `Worklog`, `Decisions`), frontmatter schemas, drifted content mirrors, and a stale inbox backlog, with auto-remediation. |
| **[`obsidian-mirror`](skills/obsidian-rag/obsidian-mirror/SKILL.md)** | `/obsidian-mirror` | Establishes or re-syncs a declared repo↔vault content mirror — two full, independent, kept-in-sync copies (e.g. a blog post and its vault dispatch), not a canonical-plus-stub pair. |

---

### 🧭 The AI Constitution (`AI-CONTEXT.md`)

At the root of your vault sits one short note every downstream skill reads first —
`obsidian-rag-grounding` treats it as authoritative before it starts cascading through
`Areas/`. It carries the operating thesis, banned vocabulary, editorial archetypes, and
operational guardrails in a single fact-dense file, so voice and guardrail drift can't hide
behind five separate lookups. Bootstrap it via `/obsidian-setup` from
`skills/obsidian-rag/templates/AI-CONTEXT.md.example`.

### 🪶 Plain Markdown Only

Every note the suite writes is plain markdown: no Canvas boards, Mermaid diagrams, or Dataview
queries. An agent reading a note over MCP gets nothing from JSON it can't render or a diagram it
can't see, and pays full token price for it on every read.

### 🏛️ The PARA & BASB (CODE) Architecture

The suite adopts Tiago Forte's **Building a Second Brain (BASB)** and **PARA** methods by default:

* **P — Projects (`Projects/`)**: Active repositories, deliverables, and goal-oriented initiatives (`Overview.md`, `Worklog.md`, `Tasks.md`, `Decisions.md`).
* **A — Areas (`Areas/`)**: Ongoing standards and directives without a fixed end date (`Tone and Voice.md`, `Design Tokens.md`, `Architecture Principles.md`). *(Legacy `System/` folders are automatically supported as fallbacks)*.
* **R — Resources (`Resources/`)**: Reusable technical cheat-sheets, third-party API contracts, prompt packs, and reference guides.
* **A — Archives (`Archives/`)**: Completed projects, deprecated architecture logs, and yearly rotated worklogs (`Archives/Worklogs/`).

**The CODE Operating Cycle**:
1. **Capture**: Intercept git commits, tickets, and architectural trade-offs automatically via live-sync hooks.
2. **Organize**: Route entities directly into their proper PARA bucket.
3. **Distill**: Consolidate micro-commits into **1 Milestone per Rollup**, extract concise ADRs, and prune noise.
4. **Express**: Verified production code, grounded in notes an agent can read as plain text.

Generated notes share one frontmatter schema (`pillar`, `type`, `status`, `tech_stack`, `created_at`, `updated_at`, `tags`).

---

## 🌙 Session Lifecycle (`skills/wrap/`)

| Skill | Trigger / Command | Description |
|---|---|---|
| **[`wrap`](skills/wrap/SKILL.md)** | `/wrap`, "wrap up", "end of day" | End-of-day close-out. Extends `handoff`: snapshots repo state, distills `.ai/` + `.scratch/` outcomes into the vault `Overview`/`Tasks`/`Worklog`/`Decisions`, drains the live-sync queue, writes a rolling `_Resume.md`, and reports where things stand. Never commits, never pushes. Honors the **Record Ownership** boundary in `rules/obsidian-live-sync.md`. |

Its last step appends a dated block (project, what moved, what's next) to a Daily Inbox note, `00-INBOX/Daily Inbox.md` unless `daily_inbox.path` in `obsidian-config.json` says otherwise.

---

## 🚀 Installation & Live Linking

Running the install script automatically discovers all skills recursively and creates live directory links (junctions on Windows, symlinks on Unix):

#### Windows (PowerShell)
```powershell
./install.ps1
```

#### macOS / Linux (Bash)
```bash
chmod +x install.sh
./install.sh
```

*(The installer also automatically links `.git/hooks/post-commit` into your local git repository to queue commits created via manual CLI or external IDEs).*

---

### 🪝 Standalone Git Post-Commit Hook

If you make commits directly in terminal, VS Code Source Control panel, or GitKraken outside an active AI agent session, the included post-commit hook ensures no milestones are missed:
1. When you run `git commit`, `.git/hooks/post-commit` runs `scripts/obsidian-post-commit.ps1` (or `scripts/obsidian-post-commit.sh`).
2. If the commit meets the **Threshold of Significance** (`milestones_only`), it queues the metadata into `.agents/pending-sync.json`.
3. When your AI agent opens next (or on `/obsidian-flush`), all queued commits are rolled up into `Projects/<ProjectName>/Worklog.md`.

---

### 🪝 Claude Code Hook Adapters (`hooks/`)

`install` copies two adapters into `~/.agents/hooks/`. They do nothing until you reference them from `~/.claude/settings.json`:

| Adapter | Event | What it does |
|---|---|---|
| `cc-post-bash.ps1` | `PostToolUse` (matcher `Bash`) | After a real `git commit`, runs `obsidian-post-commit.ps1` to queue the milestone. Non-blocking. |
| `cc-session-start.ps1` | `SessionStart` | Auto-drains a pending `.agents/pending-sync.json` into the vault Worklog (unless `auto_sync.flush_on_session_start` is `false`), and — only if `site_audit.sites` is configured — flags stale site-health reports. Also opt-in: overdue rows in a Publishing Calendar note (`publishing_calendar.path`) and Syncthing vault-sync problems such as a disconnected peer or folder errors (`syncthing_health.enabled`). Prints nothing when all is current. |

```jsonc
// ~/.claude/settings.json
"hooks": {
  "SessionStart": [ { "hooks": [ { "type": "command",
    "command": "powershell -NoProfile -ExecutionPolicy Bypass -File \"C:/Users/<you>/.agents/hooks/cc-session-start.ps1\"" } ] } ],
  "PostToolUse": [ { "matcher": "Bash", "hooks": [ { "type": "command",
    "command": "powershell -NoProfile -ExecutionPolicy Bypass -File \"C:/Users/<you>/.agents/hooks/cc-post-bash.ps1\"" } ] } ]
}
```

**Config keys these rely on** (`~/.agents/obsidian-config.json`):

| Key | Purpose |
|---|---|
| `vault_path` | Absolute path to the Obsidian vault on disk. Also settable via `$env:OBSIDIAN_VAULT_PATH`. Required for any filesystem sync (CLI, hooks, audit). |
| `project_aliases` | `{ "<repo folder name>": "<vault project folder>" }` — for nested repos, monorepo subprojects, or renamed repos so commits log to the right project. |
| `auto_sync.flush_on_session_start` | `false` disables the SessionStart auto-drain. |
| `site_audit` | `{ "reports_dir", "cadence_days", "sites": { "<domain>": "<report slug>" } }` — opt-in staleness reminders. Empty `sites` = feature off. |
| `publishing_calendar.path` | Vault-relative note whose queue table rows (`\| **Tue, Sep 15, 2026** \| … \| **Title** \| …`) are flagged when due and not marked Published. Unset = feature off. |
| `syncthing_health` | `{ "enabled", "peer_name", "runbook" }` — checks the local Syncthing API (Windows) for the named peer and folder errors. `runbook` is an optional vault note named in problem messages. Off by default. |

---

### 🖥️ Standalone CLI / CI Sync Companion (`obsidian-sync`)

In addition to interactive agent chat triggers (`/obsidian-flush`, `/audit-vault`), the suite includes a standalone, zero-dependency command-line utility in `bin/obsidian-sync` (executable via PowerShell, CMD, or POSIX bash). It is automatically deployed into `~/.agents/bin` by `install.ps1` and `install.sh`.

#### Available Commands:
```bash
# Check configuration, connectivity, queue size, and vault statistics
obsidian-sync status

# Drain pending offline commits from .agents/pending-sync.json into vault Worklogs
obsidian-sync flush

# Run multi-vector vault diagnostic audit (broken links, orphans, companion notes)
obsidian-sync audit
obsidian-sync audit -ScaffoldMissing

# Display command-line usage reference
obsidian-sync help
```

#### CI/CD Pipelines & Background Schedulers
Because `obsidian-sync` requires zero npm/node runtime dependencies beyond native PowerShell / shell utilities, it can be run directly inside GitHub Actions workflows, pre-push git hooks, or local OS cron jobs to keep the vault healthy and the queue drained.

---

### 🔌 Prerequisites: the Obsidian MCP Server

The suite reaches your vault through the headless [`obsidian-mcp`](https://github.com/StevenStavrakis/obsidian-mcp) server, which works on the vault's files directly. The Obsidian desktop app doesn't need to be running.

##### Claude Desktop / Claude Code
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "-y",
        "obsidian-mcp",
        "serve",
        "--vault",
        "<vault_name>=<path_to_vault>"
      ]
    }
  }
}
```
*(On Windows, use `"command": "cmd.exe"` with `"args": ["/c", "npx", ...]`)*.

##### Cursor
Under **Cursor Settings > Features > MCP Servers**, add a new server:
- **Name**: `obsidian`
- **Type**: `command`
- **Command**: `npx -y obsidian-mcp serve --vault <vault_name>=<path_to_vault>`

---

### ⚙️ Post-Install Configuration

Once installed, configure your Obsidian vault preferences:

1. **Interactive Wizard (Recommended)**:
   In any agent chat session, run:
   ```text
   /obsidian-setup
   ```
   The wizard will discover available vaults via the Obsidian MCP server, prompt you to select your default vault, verify folder structure (`Projects/`, `System/`), and bootstrap foundational system directives (`Tone and Voice.md`, `Design Tokens.md`, `Architecture Principles.md`).

2. **Manual / Headless Configuration**:
   The installer creates a local configuration file at:
   - `~/.agents/obsidian-config.json`

   You can open this file and set `"default_vault"` directly to your preferred vault name without modifying any repository files or git-tracked skills.

---

## 🛠️ Adding New Skills

1. Add your skill folder anywhere under `skills/` (either flat or grouped inside a suite folder like `skills/my-suite/my-skill/`).
2. Include a `SKILL.md` file with standard YAML frontmatter.
3. Run `./install.ps1` to link it to your agent skills folder.
4. Commit your changes to Git.

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
