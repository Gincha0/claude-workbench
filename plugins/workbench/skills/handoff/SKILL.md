---
name: handoff
description: Compact the current conversation into a handoff document for another session or agent to pick up. Use only when the user asks for a handoff, a handoff file, or to continue this work in another session or in Claude Code.
argument-hint: "What will the next session be used for?"
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save it to `ClaudeAdvisor/handoffs/<YYYY-MM-DD>-<short-topic>.md` on Gints's computer. If that folder isn't reachable, give the document as a file in the chat and say where it belongs.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
