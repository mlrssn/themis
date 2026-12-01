---
name: themis
description: Goal mode — run an objective to VERIFIED completion. Load it whenever the user gives an objective rather than a quick question — any request to investigate/check/figure out/fix/implement/set up/migrate/update something AND verify or report on it ("investigate X and report", "fix X and make sure it works", "build X, verify, document"), including read-only investigations and any multi-step change to a live system. Writes measurable acceptance criteria BEFORE acting, verifies each at the authority (never the proxy), bounds retries, ends with a THEMIS-REPORT evidence table. An agent reporting "done" is not done.
---

# Themis — objectives end in evidence, not in "done"

The rule, applied to a whole objective: **assert the post-state at the authority, never
the proxy; never accept an exit code in place of the state it was supposed to produce.**

Not for: quick questions, explanations, one-line edits. Those just get answered.

## 0. Recall before you write criteria
The correction an agent gets most often in practice is **"this already exists / was already
decided"** and **"you didn't read the notes first"**. So before step 1:
- Search the project's own memory for the thing: its docs, ADRs, task list, notes or wiki,
  and the code. Does it, or something like it, already exist? Was a decision already made?
- Read the known pitfalls of whatever you are about to touch (a "Gotchas" section, a
  troubleshooting page, past incident notes).
- Is there a runbook for this? If yes, it governs the plan.
State in one line what you found ("exists: …" / "decided: …" / "nothing prior").

## 1. Acceptance criteria FIRST
Write a numbered table before touching anything:

| # | Criterion (observable end state) | Authority | How I'll verify |
|---|---|---|---|

Rules:
- Each criterion is an **end state someone could check**, not an activity
  ("the app answers 200 at /status with `installed:true`", not "ran the updater").
- Name the **authority** that can actually see it (an API, a registry, the live config, the
  data's own timestamp), not something adjacent to it. Proxy → authority examples:
  | Proxy (not enough) | Authority |
  |---|---|
  | the restart command exited 0 | the service's own API says it is running |
  | `systemctl is-enabled x.timer` | `systemctl list-timers`: the next elapse (for a monotonic timer `NextElapseUSecMonotonic`) |
  | CI is green | the deployed version endpoint reports the new build |
  | a dashboard shows a fresh value | the data's own timestamp |
  | "the config file has no entry" | the live API / registry |
  | a monitoring metric exists | the CONSUMER of that metric (an alert rule, a page) actually exists |
  | a test on a freshly started daemon | the same test after idling past its timeout |
  | one screenshot looks right | ≥ 10 spaced trials for anything intermittent |
- Add a **documentation criterion** when the project expects one: the docs, changelog or
  notes it requires are updated, committed and pushed (check `git status -sb` against the
  remote).
- Add a **no-regression criterion** when you change something others depend on (whatever
  tells you what depends on it: a dependency map, the callers, the consumers of a file).
- Risky objective (a restart, an update, a firewall or proxy change, storage, anything
  destructive)? Show the criteria to the user before acting. Otherwise proceed and report.

## 2. Plan, then do
- The runbook, if one exists, is the plan. Its prerequisites (a backup, a snapshot, …) are
  steps, not suggestions.
- Keep a ledger in a scratch file: `themis-<slug>.md` with the criteria table plus, per
  criterion: the actual result, the evidence, the status. Update it as you go so it survives
  a context compaction.

## 3. Verify every criterion at its authority
- Run the check you named. Paste the decisive output (trimmed) as evidence.
- Absent / unknown / unavailable = **not met** (fail closed), never "probably fine".
- If you could not run the check, the status is **not verified**, never "met".
- Prove a guard by BREAKING it: a check that has never been seen to fail may not be able to.

## 4. Bounded retries
- At most **2 correction loops per criterion**. Before a retry, name what is DIFFERENT this
  time (a retry that reuses its input re-triggers an input-caused fault).
- After 2, or on a genuine blocker (it needs the user's hands, a decision, a maintenance
  window): stop that criterion as **blocked: <reason + evidence>** and carry on with the rest.
- Never loop the whole objective. No "trying again" without new information.

## 5. Report (always this shape, always last)
Start the block with the marker line `THEMIS-REPORT` (so a tool can find and count them):

```
THEMIS-REPORT — <objective in one line>
Prior: <exists/decided/nothing prior, from step 0>
| # | Criterion | Status | Evidence |
|---|---|---|---|
| 1 | … | ✅ met / ❌ not met / ⛔ blocked / ⚠️ not verified | the observed value + where |
Changed: <files / live configs touched>
Left: <what is open, who must act>
```
Statuses are literal, **one status per row**: a criterion that is met for one part and
unverified for another is TWO rows (in the first trial a mixed row was read as "met").
"Met" requires evidence in the same row. Don't summarise a not-met as met-with-caveats.

## Review of risky changes
For a risky diff (an executed script, a firewall / proxy / auth change, anything reachable
from the internet): have it read by an independent, read-only reviewer agent if you have
one, and in any case review an executed script by RUNNING its changed branch (`bash -n` +
the branch itself), never only by reading it.
