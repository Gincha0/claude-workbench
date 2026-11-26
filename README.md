# claude-workbench

Gints's daily working setup for Claude: one plugin marketplace, `workbench-tools`, that serves claude.ai chat, Cowork and Claude Code (terminal and VS Code).

## What's inside

| Plugin | Runs in | Contents |
|---|---|---|
| `workbench` | Chat, Cowork, Claude Code | tool-scout (the work pipeline), handoff (with a coding mode for Claude Code), socratic-tutor |
| `workbench-dev` | Claude Code only | rederive, archify, web-dev-review, Playwright MCP server |
| `humanizer` (pinned) | Chat, Cowork, Claude Code | blader/humanizer |
| `ponytail` (pinned) | Claude Code only | DietrichGebert/ponytail |
| `superpowers` (pinned) | Claude Code only | obra/superpowers |

Every skill starts on its own when a task matches its description. `/<plugin>:<skill>` (for example `/workbench:handoff`) is the manual override.

Origins, pinned commits, licences and changes for third-party parts: [THIRD_PARTY.md](THIRD_PARTY.md).

## Install

**Cowork** (installs to the claude.ai account; syncs to Claude Code at the next session start):

1. Customize → Plugins → Add marketplace → `Gincha0/claude-workbench`
2. Install `workbench` and `humanizer` only. The other three are for Claude Code.

**Claude Code, on each PC** (stays on that machine), user scope:

```
/plugin marketplace add Gincha0/claude-workbench
/plugin install workbench-dev@workbench-tools
/plugin install ponytail@workbench-tools
/plugin install superpowers@workbench-tools
```

Also from Anthropic's official marketplace: `typescript-lsp` and `claude-md-management` (check the exact names under `/plugin` → Discover).

**Connectors** live on the claude.ai account (Customize → Connectors → add custom connector), not in this repo:

- Perplexity: `https://api.perplexity.ai/mcp` (OAuth or API key; billed to Perplexity API credit)
- Firecrawl: `https://mcp.firecrawl.dev/v2/mcp` (keyless free tier; a key only ever in a header, never in the URL)
- Context7: free plan, public library docs only (URL: see context7.com docs; not checked)

## Rules

Always-on rules live in claude.ai memory (Chat, Cowork) and in a rules file imported from `~/.claude/CLAUDE.md` on each PC (Claude Code).

## Update a pinned plugin

1. Read what changed since the pinned commit: hooks and scripts first.
2. Change the commit in `.claude-plugin/marketplace.json` (the `sha` for humanizer; the commit at the end of the zip URL for ponytail and superpowers) and the row in `THIRD_PARTY.md`.
3. Commit and push, then refresh the marketplace: Cowork → Check for updates; Claude Code → `/plugin` → Marketplaces.

## Licence

Own files have no licence yet (private repo). Pick one before making the repo public. Third-party parts keep their own licences, listed in THIRD_PARTY.md.
