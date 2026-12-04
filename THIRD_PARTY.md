# Third-party parts

Copied parts sit in the plugin folders with their licence files. Referenced plugins are fetched from upstream at the pinned commit and are not stored here.

## Copied (vendored)

| Skill | Upstream | Commit (date) | Licence | Changes |
|---|---|---|---|---|
| handoff | [mattpocock/skills](https://github.com/mattpocock/skills) `skills/productivity/handoff` | `6f7f7831a625f040a8e06a0e7954826b87ce775a` (25 Nov 2026) | MIT | Description narrowed to explicit requests; model invocation allowed; saves to the planning repo's `handoffs/` folder; `agents/openai.yaml` not copied; coding mode added. See `NOTICE`. |
| socratic-tutor | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) `socratic-tutor` | `469868f4489cbdbe178c775a0af05bb6bef63689` (17 Nov 2026) | MIT | None |
| rederive | [EricJujianZou/rederive](https://github.com/EricJujianZou/rederive) `skills/rederive` | `f8f4629de73a04ba23f40fe4659b629364fa47e9` (19 Nov 2026) | MIT | End card and "Post on X" link removed; no-labels rule kept under Rules. See `NOTICE`. |
| archify | [tt-a1i/archify](https://github.com/tt-a1i/archify) `archify/` | `62f3a995eb26ee23f784bdea4a7992340078e9be` (24 Nov 2026) | Apache-2.0, with historical MIT grants | None. `LICENSE`, `LICENSE-MIT`, `NOTICE` and `THIRD_PARTY_NOTICES.md` kept. Explainer mode set to on-demand through the rules line in `RULES.md`. |

## Referenced (pinned in marketplace.json)

humanizer uses a `github` source (it installs in Cowork). ponytail and superpowers use an `archive` source: a zip of the pinned commit over HTTPS from codeload.github.com. Claude Code clones `github` sources over SSH, which fails on a PC without a GitHub SSH setup (seen on a Windows PC, 25 Nov 2026). The four Anthropic plugins use a `git-subdir` source over HTTPS: one folder of anthropics/claude-plugins-official, pinned by `sha`.

| Plugin | Upstream | Commit (date) | Licence | Runs code |
|---|---|---|---|---|
| humanizer 4.0.0 | [blader/humanizer](https://github.com/blader/humanizer) | `a32f24407364c74c812b43c15926d638bee1e072` (19 Nov 2026) | MIT | No (one SKILL.md) |
| ponytail 5.3.3 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10` (22 Nov 2026) | MIT | Node hooks at session start, subagent start and every prompt; cost band mod; task ledger in `~/.config/ponytail/band/` |
| superpowers 7.0.2 | [obra/superpowers](https://github.com/obra/superpowers) | `22f0b463e7a5e579904dd6211a520321035526f7` (3 Nov 2026) | MIT | Session-start hook |
| typescript-lsp 1.0.0 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) `plugins/typescript-lsp` | `e599fbcef8b361848e833ec5e3f5de10f450dac7` (2 Dec 2026) | Apache-2.0 | Starts `typescript-language-server --stdio` (installed separately) |
| pyright-lsp 1.0.0 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) `plugins/pyright-lsp` | `e599fbcef8b361848e833ec5e3f5de10f450dac7` (2 Dec 2026) | Apache-2.0 | Starts `pyright-langserver --stdio` (installed separately) |
| security-guidance 2.0.21 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) `plugins/security-guidance` | `e599fbcef8b361848e833ec5e3f5de10f450dac7` (2 Dec 2026) | Apache-2.0 | Python hooks on session start (creates a venv in `~/.claude/security/` and pip-installs the Claude Agent SDK), on every prompt, after edits, after Bash or PowerShell `git commit` and `git push`, and on Stop; LLM reviews on the Claude Code sign-in |
| plugin-dev 0.1.2 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) `plugins/plugin-dev` | `e599fbcef8b361848e833ec5e3f5de10f450dac7` (2 Dec 2026) | Apache-2.0 | Skills and validator agents for building plugins, hooks, skills and MCP servers; shell scripts in its skills run only when a skill calls them |

## Launched, not copied

| Component | Source | Version | Notes |
|---|---|---|---|
| Playwright MCP server | npm `@playwright/mcp` (Microsoft) | 0.0.86, pinned in `plugins/workbench-dev/.mcp.json` | Started with `npx`; needs Node and Playwright's browser downloads on each PC |
| Chrome DevTools MCP server | npm `chrome-devtools-mcp` (Google, Apache-2.0) | 1.15.0, pinned in `plugins/workbench-dev/.mcp.json` | Started with `npx` with flags `--no-usage-statistics --no-performance-crux`; all default tool categories, memory included; needs Node 20.19+ or 22.12+ (npm engines `^20.19.0 || ^22.12.0 || >=23`) and Google Chrome stable; keeps its own browser profile in `~/.cache/chrome-devtools-mcp/` |
| Lighthouse CLI | npm `lighthouse` (Google, Apache-2.0) | 13.7.0 | Run with `npx` by the browser-check rule in the always-on rules file; not part of a plugin; needs Node 22.19 or newer and Google Chrome |
