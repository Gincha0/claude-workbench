# claude-workbench

Gints's daily working setup for Claude: one plugin marketplace, `workbench-tools`, that serves claude.ai chat, Cowork and Claude Code (terminal and VS Code).

## What's inside

| Plugin | Runs in | Contents |
|---|---|---|
| `workbench` | Chat, Cowork, Claude Code | tool-scout (the work pipeline), handoff (with a coding mode for Claude Code), socratic-tutor |
| `workbench-dev` | Claude Code only | rederive, archify, web-dev-review, Playwright MCP server, Chrome DevTools MCP server |
| `humanizer` (pinned) | Chat, Cowork, Claude Code | blader/humanizer |
| `ponytail` (pinned) | Claude Code only | DietrichGebert/ponytail |
| `superpowers` (pinned) | Claude Code only | obra/superpowers |
| `typescript-lsp` (pinned) | Claude Code only | Anthropic's TypeScript and JavaScript type errors after each edit |
| `pyright-lsp` (pinned) | Claude Code only | Anthropic's Python type errors after each edit |
| `security-guidance` (pinned) | Claude Code only | Anthropic's security warnings on edits and a security review on each commit and push |
| `plugin-dev` (pinned) | Claude Code only | Anthropic's skills and validator agents for building plugins, hooks, skills and MCP servers |

Every skill starts on its own when a task matches its description. `/<plugin>:<skill>` (for example `/workbench:handoff`) is the manual override.

Origins, pinned commits, licences and changes for third-party parts: [THIRD_PARTY.md](THIRD_PARTY.md).

### How the pipeline uses them

- Edit a file: typescript-lsp and pyright-lsp show type errors. security-guidance shows security warnings.
- Commit or push: security-guidance reviews the change.
- Change what a page renders: a Lighthouse CLI audit (accessibility, SEO, best practices) runs once per changed page, before the final review; the scores and failing audits go into the end-of-run report. A rule in the always-on rules file starts it, not a plugin.
- Browser fault: Chrome DevTools MCP investigates, on demand only.
- Drive flows and forms: Playwright MCP.
- Work on the toolkit itself (plugins, hooks, skills, MCP servers): plugin-dev.

## Install

### What each PC needs

- `npm install -g typescript-language-server typescript` (typescript-lsp).
- `npm install -g pyright` (pyright-lsp; Python PC only).
- Python 3.10 or newer on PATH (security-guidance: its commit and push reviews need 3.10+; on older Python only the pattern warnings run).
- Google Chrome stable (Lighthouse CLI, Chrome DevTools MCP).
- Node 22.19 or newer (Lighthouse CLI).
- This `env` block in the `settings.json` of every Claude Code config folder on the PC, also the separate config folder of the work login:

```json
"env": { "ENABLE_STOP_REVIEW": "0", "MAX_COMMIT_REVIEWS_PER_HOUR": "5" }
```

Why: the per-turn review is off because subagent runs share one worktree. Commit reviews use the plan's usage, so they are capped. At most 5 commit reviews and 5 push reviews an hour per session; past the cap, a commit or push goes through with no review and no message.

**Cowork** (installs to the claude.ai account; syncs to Claude Code at the next session start):

1. Customize → Plugins → Add marketplace → `Gincha0/claude-workbench`
2. Install `workbench` and `humanizer` only. The others are for Claude Code.

**Claude Code, on each PC** (stays on that machine), user scope:

```
/plugin marketplace add Gincha0/claude-workbench
/plugin install workbench-dev@workbench-tools
/plugin install ponytail@workbench-tools
/plugin install superpowers@workbench-tools
```

`workbench-dev` also installs `typescript-lsp`, `security-guidance` and `plugin-dev`. On a PC with Python work, add `pyright-lsp`:

```
/plugin install pyright-lsp@workbench-tools
```

`claude-md-management` is installed from Anthropic's official marketplace (its `claude-` name is reserved for Anthropic's marketplaces).

**Connectors** live on the claude.ai account (Customize → Connectors → add custom connector), not in this repo:

- Perplexity: `https://api.perplexity.ai/mcp` (OAuth or API key; billed to Perplexity API credit)
- Firecrawl: `https://mcp.firecrawl.dev/v2/mcp` (keyless free tier; a key only ever in a header, never in the URL)
- Context7: free plan, public library docs only (URL: see context7.com docs; not checked)

## Rules

Always-on rules live in claude.ai memory (Chat, Cowork) and in a rules file imported from `~/.claude/CLAUDE.md` on each PC (Claude Code).

## Update a pinned plugin

1. Read what changed since the pinned commit: hooks and scripts first.
2. Change the commit in `.claude-plugin/marketplace.json` (the `sha` for humanizer and for the `git-subdir` entries; the commit at the end of the zip URL for ponytail and superpowers) and the row in `THIRD_PARTY.md`.
3. Commit and push, then refresh the marketplace: Cowork → Check for updates; Claude Code → `/plugin` → Marketplaces.

## Licence

Own files have no licence yet (private repo). Pick one before making the repo public. Third-party parts keep their own licences, listed in THIRD_PARTY.md.
