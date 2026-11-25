---
name: tool-scout
description: "Use before real work in any project or chat (something to keep, or several tool steps; not quick Q&A): scope, best tools, checked sources, research depth, delivery format, enough-check."
---

# Work pipeline

Purpose: every piece of real work gets the best tools and the best answer, as a standing routine, not only when Gints remembers to ask. The always-on outline of these rules is in his general memory and in `ClaudeAdvisor/RULES.md`; this is the full procedure. It is the in-chat version of the parallel "fetcher" agent planned for GeneralAssistant. Decisions behind it: `ClaudeAdvisor/TOOLS-DECISIONS.md`.

## When

- Real work, in any project or chat: the task produces something to keep (file, artifact, code, plan, research from several sources) or takes several tool steps.
- Mid-task, when the work needs data or a capability Claude doesn't have.
- Skip it for answers, explanations and quick lookups.

## 1. Scope

Never guess scope: ask. That covers the task (which project, how wide, what counts as done) and anything this routine itself sets (a rule, which register an entry goes in). Don't re-ask what is already stated.

## 2. Tools: light check (every time)

1. **Read the registers.** General: `ClaudeAdvisor/TOOLS.md`. Project: that project folder's `TOOLS.md`, if it has one. If the folder isn't connected, read them from GitHub (`Gincha0/ClaudeAdvisor`, read only, as of Gints's last push) and say so. If neither works, say so and carry on.
2. **Name the task's needs** in one line: what data, which systems, what output.
3. **Check what is on now:** installed connectors, enabled plugins, account skills, the toolkit's plugins (`claude-workbench/.claude-plugin/marketplace.json`: what is installed, and the commit each third-party plugin is pinned to), and the project's own systems its register lists (e.g. EVE at EDGE).
4. If the registers and what is on now cover every need with entries checked within the last month, go to section 4 (offer and use).

## 3. Tools: wide search (only when needed)

Run it when a need has no register entry, its entry is older than 1 month, or Gints asks.

1. **Directories:** connector search, plugin search and skill search with 3–8 keywords (service names plus the job).
2. **Outside them:** web search for GitHub, skills.sh and vendors' own MCP servers. Search skills.sh through web search: `npx skills find` returned false "No skills found" results from Claude's shells (25 Nov 2026), so use the CLI only from Gints's own terminal.
3. **Compare, don't take the first fit.** For each need, set the options side by side. Order: already available or paid for (including the project's own systems) → free → pay-as-you-go → subscription, only if a gap really hurts.
4. **Read before recommending:** the full contents of any skill or plugin, directory ones included, and an MCP server's tool list. Then check:
   - Read only: never run a candidate's code, scripts, hooks or install steps while evaluating it
   - Source: the original repo, not a repackaged copy (marketplaces carry many)
   - Maintainer, last update, licence
   - What it can write or change: tools it exposes, scripts it runs, files it writes, network calls
   - Whether it fetches instructions or code from the web at run time (it can change after review)
   - Authentication: OAuth for remote servers, keys from the environment for local ones, fixed keys in request headers for a custom connector; never keys pasted into chat
   - Cost and limits: price, free-tier caps, rate limits, from the vendor's own page, dated
5. **Nothing fits:** say so, and propose building a skill (name and what it would do).

## 4. Offer and use

- Offer only what is new and fits: one line each with what it gives, its cost (or "not checked") and the verdict, with the best option flagged. Show connector or plugin cards for those. Never install or connect anything without Gints's yes.
- Use the best available tool rather than doing the work by hand, and say in one line which tools were used.

## 5. Sources

- Link every factual claim in a deliverable to its source.
- Primary source first: the vendor's or an official page over blogs and aggregators. A price, capability or policy is checked on that page right before building on it.
- Date checked facts: prices and capabilities carry the date they were checked.
- A claim a decision rests on gets an independent second source.
- Fact or omit: nothing from memory. If it isn't sourced, leave it out or write "not checked".

## 6. Research depth

Normal search by default. When the task needs many sources (comparisons, markets, literature), offer deep research, say why, and say that it uses much more of the Pro limits. Then wait for Gints's decision.

## 7. Deliver

- Gints's saved style applies: direct and laconic, options with a flagged recommendation, never a bare version, step or section number without a short description.
- Mark plainly which parts were checked and which weren't.
- Close every real deliverable with what was done, what is still open, and sources.

## 8. Update the registers

- New candidates and verdicts go in the project register; general items go in the general register. If it's unclear which, ask.
- Record declined items with the reason.
- Log a tool only when it is newly adopted or a verdict changes.
- No folder connected: end with a register patch (which file, exact lines) for Gints to apply. Never push to the repo; Gints commits and pushes himself.

## 9. Keep the toolkit current

The toolkit is the repo `Gincha0/claude-workbench` (local folder `Documents/claude-workbench`), marketplace `workbench-tools`.

- When a check adopts a tool, finds a better one, or a toolkit skill is missed or starts at the wrong time, propose a change: which plugin (`workbench`: Chat, Cowork and Claude Code; `workbench-dev`: Claude Code only), the exact edits (a skill's description, a `marketplace.json` entry pinned to a full commit SHA) and why.
- Third-party plugins stay pinned to a reviewed commit. Before moving a pin, read what changed since that commit, hooks and scripts first, and record the new commit in `THIRD_PARTY.md`.
- Gints reviews, commits and pushes. Never push.

## 10. Enough-check

Before finishing: has enough been done for this specific task? Stop where the answer is good and enough, before it gets overcrowded.

## Rules

- Capital-aware: free and already-paid first. A paid tool comes with what it would replace and why it's worth it.
- Don't re-offer an item a register lists as declined unless something about it changed.
- Keep it quiet and quick: the report to Gints is the short list of new fitting items, not the search log.
- The monthly report-only scan keeps the registers fresh, so most per-task checks can stay light.
