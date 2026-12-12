# AIExpert improvement proposal: Unattended Scout runs must check open scout branches, not just master, before logging a finding — and the 83-PR backlog needs human triage now

- Explain it like I'm 10: Imagine 83 different kids are each told "keep a diary of what's new," but every morning each kid is only handed yesterday's diary from three months ago — never each other's. Every kid ends up writing down the same few pieces of news over and over, thinking they found something new, because nobody ever let them compare notebooks. Meanwhile the teacher (the user) hasn't read any of the 83 notebooks yet, so the shared class notebook (the ledger everyone's supposed to trust) is stuck three months in the past. This proposal says: before writing something down as new, check the other kids' recent notebooks too — and, separately, somebody needs to sit down and go through the 83 notebooks now, because the pile is only getting bigger.
- Date: 2026-12-12
- Status: proposed
- Triggering evidence: `ai-expert-workspace/knowledge/ledger.md` and `playbook.md` on `master` have not been updated since 2026-09-16/17 (last merged PR: #1, `scout/2026-09-17`). Since then, **83 scheduled Scout runs** (PRs #2–#85, branches `scout/2026-09-18` through `scout/2026-12-11`, one per day) have each independently branched off that same stale `master` and opened their own unmerged PR — none reviewed, merged, or closed. A prior instance of this same proposal was raised 17 days ago (PR #70, `scout/2026-11-25`, "No new landscape findings — flags a 30-PR scout backlog with confirmed duplication") with one confirmed duplicate pair as evidence. It was never merged or acted on, and the backlog has since nearly tripled (30 → 83). This run found **three new confirmed duplicate pairs in just two consecutive days**, strengthening the case:
  - PR #83 (`scout/2026-12-09`) logged ledger entry `agent-skills-aaif-donation`; PR #84 (`scout/2026-12-10`), one day later, independently logged a second entry `agent-skills-donated-to-aaif` for the *same* 2026-10-22 event (Anthropic handing Agent Skills governance to the Agentic AI Foundation).
  - PR #83 logged `aws-madpot-autonomous-agent-mcp-breach`; PR #84, one day later, independently logged `aws-honeypot-autonomous-intrusion` for the *same* 2026-12-03 AWS honeypot/MCP-breach event.
  - PR #83 logged `gpt-6.2-preparedness-self-improvement`; PR #84, one day later, independently logged `openai-gpt-6.2-astra-self-improvement-high` for the *same* 2026-11-17 event (GPT-6.2 Astra's "High" self-improvement rating).
  Each pair is the same real-world event, independently "discovered" and logged under a different slug on consecutive days, because neither branch could see the other's unmerged work. This is strong evidence the duplication is systemic and worsening, not a one-off.
- Current limitation: The Cumulative knowledge workflow's anti-duplication step ("check for an existing entry and update it rather than duplicating it") is checked only against the current branch's view of the repo, which for an unattended run is whatever `master` has — and the Publishing Policy forbids an unattended run from committing to `master` directly. If PRs sit unmerged indefinitely, `master` goes stale indefinitely, every subsequent run re-derives "new" findings that one of the 83 open branches already logged, and the eventual human review has to manually reconcile dozens of overlapping, differently-slugged entries for the same events before the ledger can be trusted again.
- Proposed change: Two parts, one of which does not touch the agent definition:
  1. (Requires approval; not applied here) Before logging a candidate finding as new, an unattended Scout run should additionally list open `scout/*` branches/PRs (the GitHub tooling available to it already supports this) and check the most recent handful of them for an existing entry covering the same real-world event before writing a new one — the same substantive check as the existing anti-duplication step, just against a wider base than `master` alone.
  2. (No agent-file change needed; a process/human action) When the open `scout/*` PR count exceeds a small threshold (e.g., 7 — about a week of dailies), the run should say so plainly in its summary and notification, and an unattended run should stop adding net-new ledger/playbook PRs to the pile until a human has triaged the backlog — since every additional PR increases review cost faster than it adds information once duplication is this heavy. This run follows that logic itself: it adds no ledger/playbook entries, only this proposal.
- Expected benefit: Stops duplicate research spend and duplicate ledger/playbook entries; keeps the eventual human merge/triage pass tractable instead of needing to manually de-duplicate 80+ overlapping PRs; surfaces backlog buildup repeatedly and visibly rather than letting a single flagged instance (PR #70) go unnoticed for weeks.
- Risks and possible regressions: Slightly more read-only GitHub API calls per run (no new permissions needed — listing PRs is already within scope). Risk of a false "already covered" skip if a branch title looks similar but the underlying fact materially changed — mitigate by comparing actual ledger entry bodies/dates, not titles, before skipping, exactly as proposed in PR #70.
- Permission/tool implications: None. Uses GitHub read access and `Bash`/`git` access AIExpert already has in this environment. No new tools, scopes, or permissions requested.
- Rollback: Drop the added branch-comparison step and the backlog-threshold pause; revert to comparing against `master` only. Single, isolated step with no dependency on other changes.
- Validation plan: On the next Scout run after this is approved and applied, confirm it enumerates open `scout/*` PRs before researching, and — re-run against a topic known to exist in an unmerged branch (e.g. the AAIF donation or the AWS honeypot incident above) — confirm it reports "already covered in PR #N" instead of opening a duplicate entry/PR. Separately, independent of whether the agent-file change is approved: confirm a human has triaged PRs #2–#85 (merge the keepers, close the duplicates) and that `master`'s ledger/playbook reflect a current state before the next unattended run.
- Files affected: `.claude/agents/ai-expert.md` (Cumulative knowledge workflow section) — proposal only, not applied. No other files.

## Proposed patch

```diff
# Sketch only — not applied. Would add to "Cumulative knowledge workflow" in
# .claude/agents/ai-expert.md, after step 1:

  1. Check for an existing entry and update it rather than duplicating it.
+ 1a. In an unattended run where prior scout PRs may be unmerged, also check
+     open `scout/*` branches/PRs (not just the default branch) for the same
+     real-world event before logging it as new; if already covered, skip it
+     (or note in the PR body which existing PR it should be reconciled with)
+     rather than opening a duplicate entry.
+ 1b. If the number of open, unmerged `scout/*` PRs exceeds ~7, say so plainly
+     in the run's summary/notification and do not add further net-new
+     ledger/playbook entries until a human has triaged the backlog.
```

## Decision

Awaiting explicit user approval — no change applied to `.claude/agents/ai-expert.md`. Independent of that decision, the human action this proposal most directly calls for: **triage the 83-PR backlog (#2–#85)** — merge the genuinely distinct findings, close or squash the confirmed duplicates (at minimum the three pairs named above), and get `master`'s ledger/playbook current again so future scout passes stop re-discovering the same old news.
