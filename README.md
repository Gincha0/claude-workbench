# claude-workbench

A plugin marketplace, `workbench-tools`, that packages one developer's AI-assisted workflow for claude.ai (chat and Cowork) and Claude Code. The design is planned and approved before any code is written; Claude Code then builds it test-first with automatic checks, and a human reviews every change before it is pushed.

## How the workflow runs

This is the workflow for any project. It ends with the push to the project's repo. What follows a push (CI, deployment, a marketplace update) differs per project and is not part of it.

```mermaid
flowchart LR
  subgraph PLAN["Plan — claude.ai chat and Cowork"]
    direction TB
    A["Idea or task"] --> B["tool-scout<br/>scope · tool check · sources · research depth"]
    B --> C["Decisions and tools registers<br/>private planning repo"]
    C --> D["handoff skill, coding mode<br/>scope questions · code read · template · builder check"]
  end
  D --> E{{"Human approval<br/>handoff marked approved"}}
  subgraph BUILD["Build — Claude Code"]
    direction TB
    F["Tier · code check · plan · pre-flight<br/>superpowers"] --> G["Implement: one subagent per task<br/>test first · smallest complete change<br/>superpowers + ponytail"]
    G --> H["Task review and final review<br/>superpowers · ponytail · web-dev-review"]
    H --> I["Commits · end-of-run report"]
  end
  E --> F
  I --> J{{"Human review, then push<br/>to the project's repo"}}
  S["Monthly tools scan<br/>scheduled, report only"] -.-> C
```

Diagram in words: plan in chat or Cowork, human approval of the handoff, build in Claude Code, human review, push.

**Plan.** In chat or Cowork, tool-scout sets the scope, checks the tools and the sources, and picks the research depth. Tool verdicts go into the tools registers. A private planning repo holds the rules, the decision logs, the tools registers and the handoffs. A scheduled monthly scan looks for new tools and only reports them. The handoff skill, in coding mode, asks the open scope questions, reads the code, fills a fixed template and checks it as a builder who has not seen the chat.

**Approval.** A human marks the handoff approved. Claude Code stops on any open scope question in it.

**Build.** Claude Code sizes the change (trivial or non-trivial), checks the handoff against the code, plans the implementation and checks the plan's tasks against each other (pre-flight). It then works through the plan with one subagent per task, test first, making the smallest complete change. Each task gets a review, then the whole change gets a final review. The run ends with commits and an end-of-run report.

**Review.** A human reviews the result and pushes it to the project's repo.

## What acts during a Claude Code run

```mermaid
flowchart LR
  E1["File edited"] --> T1["typescript-lsp · pyright-lsp<br/>type errors back to the agent"]
  E1 --> T2["security-guidance<br/>pattern warnings"]
  E2["git commit"] --> T3["security-guidance<br/>agentic security review"]
  E3["Page rendering changed"] --> T4["Lighthouse CLI, by rule<br/>accessibility · SEO · best practices"]
  E4["Flow or form to walk through"] --> T5["Playwright MCP<br/>drives the browser"]
  E5["Browser fault the code<br/>doesn't explain"] --> T6["Chrome DevTools MCP, on demand<br/>console · network · performance · memory"]
```

Diagram in words: each trigger on the left starts the tool on the right.

- Type errors and security warnings come back at each edit.
- A security review runs on each commit and push.
- A Lighthouse CLI audit (accessibility, SEO, best practices) runs once per changed page, before the final review. A rule in the always-on rules file starts it, not a plugin. The scores and failing audits go into the end-of-run report.
- Playwright drives the browser. Chrome DevTools MCP is used on demand, for faults the code does not explain.

## Principles

The always-on rules live in claude.ai saved preferences (chat and Cowork) and in a rules file imported from `~/.claude/CLAUDE.md` (Claude Code). These are the principles in them.

- Never guess scope. Ask.
- Fact or omit: claims link to primary, dated sources.
- The design is decided and approved before code. Claude Code plans only the implementation.
- Test first. Make the smallest complete change.
- A human approves the handoff and reviews before any push.
- Use only tools that fold into the process without a manual start. Debugging tools run on demand.
- Read every third-party part in full before use. Pin it to a reviewed commit or version.
- Watch usage cost. The end-of-run report counts subagents.

## Supporting skills

- humanizer rewrites AI-sounding text.
- socratic-tutor gives structured tutoring to mastery.
- rederive teaches a codebase by having you re-derive its design decisions.
- archify makes architecture and workflow diagrams as standalone HTML, on demand.
- plugin-dev gives skills and validator agents for building plugins, hooks, skills and MCP servers.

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

## Install

### What each PC needs

- `npm install -g typescript-language-server typescript` (typescript-lsp).
- `npm install -g pyright` (pyright-lsp; Python PC only).
- Python 3.10 or newer on PATH (security-guidance: its commit and push reviews need 3.10+; on older Python only the pattern warnings run).
- Google Chrome stable (Lighthouse CLI, Chrome DevTools MCP).
- Node 22.19 or newer (Lighthouse CLI). Chrome DevTools MCP needs Node 20.19+ or 22.12+.
- This `env` block in the `settings.json` of every Claude Code config folder on the PC, including a second config folder, if one exists:

```json
"env": { "ENABLE_STOP_REVIEW": "0", "MAX_COMMIT_REVIEWS_PER_HOUR": "5" }
```

Why: the per-turn review is off because subagent runs share one worktree. Commit and push reviews run on the Claude Code sign-in and use its usage limits, so they are capped. At most 5 commit reviews and 5 push reviews an hour per session; past the cap, a commit or push goes through with no review and no message.

### Install the plugins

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

## Third-party parts

Origins, pinned commits, licences and changes: [THIRD_PARTY.md](THIRD_PARTY.md).

### Update a pinned plugin

1. Read what changed since the pinned commit: hooks and scripts first.
2. Change the commit in `.claude-plugin/marketplace.json` (the `sha` for humanizer and for the `git-subdir` entries; the commit at the end of the zip URL for ponytail and superpowers) and the row in `THIRD_PARTY.md`.
3. Commit and push, then refresh the marketplace: Cowork → Check for updates; Claude Code → `/plugin` → Marketplaces.

## Licence

MIT for own files: see [LICENSE](LICENSE). Third-party parts keep their own licences, listed in THIRD_PARTY.md.
