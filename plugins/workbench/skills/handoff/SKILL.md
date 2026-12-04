---
name: handoff
description: Compact the current conversation into a handoff document for another session or agent to pick up, including coding handoffs for Claude Code. Use only when the user asks for a handoff, a handoff file, or to continue this work in another session or in Claude Code.
argument-hint: "What will the next session be used for?"
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save it as `<YYYY-MM-DD>-<short-topic>.md` in the `handoffs/` folder of the user's planning repo, which the user's rules (rules file or saved preferences) name. If that folder isn't reachable, give the document as a file in the chat and say where it belongs.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

If the next step is code in Claude Code, use coding mode below. Otherwise write the document free-form.

## Coding mode

Do these steps in order.

1. **Scope first.** Never guess scope. Ask the user about open points before you write. A point that stays open goes under "Open scope questions" in the template. Claude Code stops on any item there.
2. **Read the code.** If the repo folder is connected, read it (read only). Mark each file path "verified in code" or "not verified". If the repo is not connected, mark every path "not verified" and name only paths that appear in the conversation.
3. **Fill the template.** Copy it, fill every slot, and delete none. Keep the Commits line in "Global constraints" as written. Change it only when the user sets a different commit rule for this handoff in the conversation, and then quote their words. A rule from project notes or memory is not enough.
4. **Builder check.** Re-read the document as a builder who has not seen the conversation. Sort each question into one of three groups. Answered: put the answer in the document. Minor: settle it and mark it "my call". The user's: ask them all in one message.
5. **Approval.** Show the user a short summary and the list of "my call" items. After their OK, set the status line to "Approved by <user's name>, <YYYY-MM-DD>". Without their OK, the status stays "Draft".
6. **Deliver.** Save the file to the path above. Give the user this one-line prompt: "Implement the handoff at <path>."

### Template

```markdown
# <Title>

## Status
Draft

## Target
- Repo:
- Base branch:
- Suggested tier: (trivial or non-trivial)

## Intent and why

## Goals, non-goals, anti-goals
- Goals:
- Non-goals:
- Anti-goals:

## Approaches considered
- Considered:
- Pick, and why:

## Decided how

## Left to the builder

## Global constraints
(exact values)
- Commits: as in the user's rules file. Commit on the work branch as often as the work needs; no push or merge before the user's review.

## Files
| Path | Create or modify | Verified in code or not verified |
|------|------------------|----------------------------------|

## Acceptance criteria
(the behaviour each test must pin)

## Review focus
| Input or condition | Expected behaviour |
|--------------------|--------------------|

## Open scope questions
None.  (or the list. Claude Code stops on any item here and asks the user.)

## Checked and not checked
- Checked:
- Not checked:

## Sources

## Suggested skills
```
