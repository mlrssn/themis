# Themis

**A Claude Code skill: objectives end in evidence, not in "done".**

An agent that says *"done"* has told you what it believes, not what is true. The restart
command exited 0, but the service is still down. The timer is enabled, but it will never
fire. The dashboard shows a fresh number, but the number is three hours old. Themis makes
the agent write down, before it starts, what "done" will look like and **where it will
look to prove it**, and then end with a table of evidence instead of a sentence.

It is one file, `skills/themis/SKILL.md`. No code, no dependencies.

## What it makes the agent do

0. **Recall first.** Search the project's notes and code: does this already exist, was it
   already decided, is there a runbook or a known pitfall?
1. **Write acceptance criteria before touching anything.** Each one is an observable end
   state, and each names its **authority**: the thing that can actually see it (the
   service's API, the live config, the data's own timestamp), not something next to it.
2. **Plan, then do**, keeping a small ledger that survives a context compaction.
3. **Verify every criterion at its authority.** Unknown or unavailable counts as *not met*.
   A check that could not be run is *not verified*, never *met*.
4. **Bounded retries:** two correction loops per criterion, each one changing something,
   then stop that criterion as *blocked* with the reason and carry on.
5. **Report** in one fixed shape, the `THEMIS-REPORT` table, one status per row.

The heart of it is the proxy → authority table in the skill:

| Proxy (not enough) | Authority |
|---|---|
| the restart command exited 0 | the service's own API says it is running |
| `systemctl is-enabled x.timer` | `systemctl list-timers` shows a next run |
| CI is green | the deployed version endpoint reports the new build |
| a dashboard shows a fresh value | the data's own timestamp |
| a monitoring metric exists | something actually consumes it (an alert, a page) |
| one screenshot looks right | ≥ 10 spaced trials for anything intermittent |

## Install

User-wide (every project):

```bash
mkdir -p ~/.claude/skills
cp -r skills/themis ~/.claude/skills/
```

Or for one project: copy `skills/themis` into that project's `.claude/skills/`.

Claude Code loads it on its own when you give it an objective ("fix X and make sure it
works", "investigate Y and report"). You can also ask for it by name: *"use themis"*.
Quick questions and one-line edits are deliberately left alone.

## What a report looks like

An illustrative example (not from a real run):

```
THEMIS-REPORT — nightly database backup to the NAS, proven to run
Prior: nothing prior; the runbook for new timers governs
| # | Criterion | Status | Evidence |
|---|---|---|---|
| 1 | backup.timer has a next run | ✅ met | list-timers: next Tue 03:00 |
| 2 | a dump exists on the NAS and restores | ✅ met | restored into a scratch DB: 412 tables, newest row 02:59 |
| 3 | a failed run alerts someone | ✅ met | broke the NAS path on purpose → alert received 03:01, path restored |
| 4 | retention keeps 14 dumps | ⚠️ not verified | needs 15 nights; check on the 16th |
Changed: backup.service, backup.timer, alert rule backup-failed
Left: criterion 4 re-check in two weeks
```

Row 3 is the one that matters most: a guard you have never seen fail may not be able to.

## Does it help?

Measured on its author's own setup (a home lab run with Claude Code) over its first five
real objectives:

- objectives reported met and later found not met: **0 of 5**
- corrections from the human per objective: **0**
- what it caught that a plain "done" would have hidden: a cause asserted without being
  measured (the next objective proved it wrong), a reviewer finding that had to be fixed
  first, a wrong claim about a live machine in a proposed change, and an empty first query
  that would have read as "nothing to do"
- cost: about **10–15 % more time** per objective, no extra spend

Honest caveat: that is n = 5, one evening, one operator. Treat it as a reason to try it,
not as proof.

## What it deliberately does not do

- **No swarm of worker agents.** The most common real failure is "forgot what already
  exists"; a cold sub-agent with no project memory makes that worse.
- **No separate ledger files or docs tree.** Your project's own notes, task list and
  changelog stay the memory; Themis writes into what already exists.
- **No new approval rules.** Whatever your project already requires before a risky change
  still applies; Themis only asks the agent to show its criteria first for risky objectives.

## License

[MIT](LICENSE)
