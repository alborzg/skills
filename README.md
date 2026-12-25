# Engineering Skills

A personal library of reusable agent skills that standardize engineering practices across the full software development lifecycle — from planning and design through implementation, review, and deployment.

Skills are loaded into Claude Code and other agentic coding tools as slash commands and context guides. They encode process discipline that would otherwise be re-explained in every conversation, keeping agentic workflows consistent across all projects.

---

## Setup

```bash
git clone git@github.com:<you>/skills ~/Projects/skills
rm -rf ~/.claude/skills
ln -s ~/Projects/skills ~/.claude/skills
```

After that, every skill is available in any Claude Code session on this machine. Adding a skill is a commit and push — no reinstall needed.

---

## Skills

### Planning & Design

| Skill | Description |
|---|---|
| `visual-plan` | Produces a self-contained HTML plan file with wireframes, SVG diagrams, file maps, decision matrices, checklists, and open questions. The plan is the approval gate — no code before sign-off. |
| `visual-recap` | Turns a PR, branch, commit, or diff into an interactive HTML recap — the reverse of visual-plan. Wireframes for UI changes, split diffs for key files, schema/API summaries, and a file map. For review handoffs. |
| `html-plan` | Dark-theme HTML planning document scoped to the Project Whirlwind stack (comm-gateway, mindblossom, book-data, infra-local). Service-tagged checklists, diagrams, and decision cards. |

---

### Process & Delivery

| Skill | Description |
|---|---|
| `orchestrating-delivery` | Runs a delivery as project manager/tech lead: committed plan, issue, Sonnet subagents implementing each task, two-stage per-task review, PR, dual spec-compliance + over-engineering review, and a user-approved merge gate. |
| `handoff` | Records verified session status to a per-session file under `docs/worklog/` and next steps to `docs/WORKLOG.md` (a to-do list, never PR status) so a later session resumes without re-deriving context. |
| `next-issue` | Works a GitHub issue end to end: claim, size (direct vs orchestrated), isolated branch/worktree, two-lens review, PR, worklog, cleanup, and a paste-ready prompt naming the next unclaimed priority issue. |

---

### Writing

| Skill | Description |
|---|---|
| `unslop` | Cuts AI tells from prose (docs, PR bodies, commit messages, chat) and adds voice. Catches significance inflation, em dashes, "not just X, it's Y", filler, passive voice, and 25 other patterns. Adapted from [poteto/plugins](https://github.com/poteto/plugins/blob/main/pstack/skills/unslop/SKILL.md). |

---

### cmux — Terminal Multiplexer

Skills for operating [cmux](https://github.com/manaflow-ai/cmux) as a tool in agentic workflows.

| Skill | Description |
|---|---|
| `cmux` | Core topology control — windows, workspaces, panes, focus, moves, reorder, flash |
| `cmux-workspace` | Work inside the current workspace; socket targeting without stealing focus |
| `cmux-browser` | Browser automation via cmux webviews — open sites, interact, extract data |
| `cmux-markdown` | Open markdown in a formatted live-reload viewer panel alongside the terminal |
| `cmux-customization` | Configure `cmux.json` — actions, layouts, shortcuts, browser routing, Dock controls |
| `cmux-settings` | Read and write specific settings by JSON path in `~/.config/cmux/cmux.json` |
| `cmux-keyboard-shortcuts` | Rebind, audit, and create shortcut templates (tmux-style, Vim-style, etc.) |
| `cmux-custom-sidebar` | Author and hot-reload custom SwiftUI-style sidebars from `~/.config/cmux/sidebars/` |
| `cmux-diagnostics` | Health check for hooks, notifications, session restore, socket access, and CLI control |

---

## Adding a Skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter:

```markdown
---
name: skill-name
description: Use when [specific triggering conditions]
---
```

2. The `description` field controls when the skill is loaded — write it to answer "should I load this right now?" not to summarise the content. Start with "Use when..." and name specific symptoms and situations.

3. Add supporting files only for reusable tools or reference docs over ~100 lines.

4. Commit and push — the skill is immediately available via the symlink.

### Where skills live

| Type | Location |
|---|---|
| General / cross-project skills | This repo (`~/Projects/skills`) |
| Project-specific skills | `<project>/.claude/skills/` in the project repo |
| Third-party skills | `~/.agents/skills/<name>`, symlinked here by the installer and gitignored by name |

### Third-party skills

Installed whole from upstream, never committed here:

| Skill | Source | Use |
|---|---|---|
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | Rewrites AI-sounding prose |
| `security-audit` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Security review; `review-lens` reads its LLM guide |
| `unslop-anything` | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | Finds and fixes AI-looking UI in apps and sites |

```bash
npx skills add <owner>/<repo> -g -s <name> -a claude-code universal --symlink -y
```

`universal` puts the real directory in `~/.agents/skills`, which Zed and Codex
read. `claude-code` adds the symlink here. Add `/<name>` to `.gitignore` for each
new one.
