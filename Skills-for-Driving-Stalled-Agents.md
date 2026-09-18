Skills that semi-automate the boring parts of agent supervision and proactively push an agent forward when it stalls, narrates instead of acting, or keeps bringing back the same class of bug.

All of these live in the main XYZ Forge repo under [`skills/`](https://github.com/HiQS-Labs/XYZ-forge/tree/development/skills). Each one opens with a "Recite this" block the agent must echo verbatim as its first line — that recital is the tell that the skill actually loaded.

Quick picker
---

| Symptom you are seeing | Skill | What it does in one line |
|---|---|---|
| Agent is talking but nothing is moving | [`/unstuck`](#unstuck) | Blocking interrupt: freeze the machinery, re-anchor the milestone, take one goal-moving action |
| Ambiguous or multi-part problem, needs a full governed pass | [`/workhorse`](#workhorse) | 7-rung ladder from triage to verified, cross-model-checked execution |
| Same bug keeps coming back | [`/whack-a-mole`](#whack-a-mole) | Cluster 14 days of churn, find the one root cause, file one umbrella issue |
| Are we just fixing bugs? Is the plan still right? | [`/radar`](#radar) | 21-day SDLC read: flow mix, regressions, release drift, coaching memo |
| Clones and worktrees piling up, PRs unlanded | [`/merge-cleanup`](#merge-cleanup) | Sequence and land PRs in dependency order, then tear down clean clones safely |

How they chain
---

```
/workhorse  ──(stall / repeated non-zero exits)──►  /unstuck  ──(structural root cause)──►  /workhorse
/merge-cleanup ──(3rd repair attempt refused)──►  /unstuck
/whack-a-mole ──(files umbrella with Cluster signature)──►  /radar re-scores it every run and is the only thing that calls the class "solved"
```

`workhorse` and `merge-cleanup` both carry a tripwire that self-invokes `unstuck`; `unstuck` hands back to `workhorse` when the blocker turns out to be structural. `whack-a-mole` files the umbrella; `radar` measures whether it held.

---

Workhorse
---

Source: [`skills/workhorse/SKILL.md`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/workhorse/SKILL.md)

**Use when:** a task is ambiguous, multi-part, or arrives as a wall of text (agent transcript, bug dump, PR review), and you want it worked through end-to-end without the agent guessing a patch.

**Trigger:** `/workhorse <task>`, "workhorse", "tackle this", "work through this problem", "methodical progress".

**The 7-rung ladder**

```
0. Intake triage & queue        ──► split the dump into atomic P0/P1/P2 items; park the rest in canonical intake or PARKED/
1. Ground truth   (/debug-mantra)  ──► reproduce, trace the fail path, run disproofs first
2. Least mechanism (/ponytail)     ──► YAGNI, stdlib first, extend existing subsystems, shortest diff
3. Governance gate                 ──► AGENTS.md, SOP.md, GUIDING-PRINCIPLES.md, CHANGELOG parity, PDDA/releases ledger
4. Cross-model consensus (/consult) ──► Codex + Agy in parallel; surface disagreements, do not average
5. Preservation gate               ──► classify Easy / Costly / One-way door; prove nothing is lost before mutating
6. Governed execution              ──► apply minimal diff, run the runnable check, ledger closeout, loop to next item
```

**What makes it proactive**

- Anti-downgrade rail: it may not report "Done" if the primary workflow was bypassed or truncated (e.g. refused to land PRs, then ran teardown-only and declared victory). It resolves the blocker or reports the exact blocker.
- Anti-abandonment: finishing one queue item while others remain is an in-flight state, not a prompt to ask the operator what next.
- Tripwire to `/unstuck`: if a batch loop stops reducing queue depth, or tools keep exiting non-zero without a state change, it invokes `/unstuck` as a blocking interrupt instead of narrating.
- Orchestrator re-entry: when called from `merge-cleanup`, `jog`, marathon, or `/10days`, a repair is a checkpoint — it records the outcome and re-invokes the parent with `--resume`.

**Fast-track:** trivial and Easy-to-reverse work runs rungs 1, 2, 3, 5, 6 and skips consult with a one-line note. Destructive, published, Costly, or One-way-door actions never fast-track.

---

Unstuck
---

Source: [`skills/unstuck/SKILL.md`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/unstuck/SKILL.md)

**Use when:** the agent is passive, trapped in narration, halting on a tool exit code, reporting activity without milestone change, overengineering, or reopening settled decisions. It is a mid-flight interrupt, not another planning framework.

**Trigger:** `/unstuck`, "we're stuck", "rabbit hole", "stop overengineering", "the cogs are moving but the goal isn't", "get back to the plan".

**Fires on its own** — the agent must self-invoke on any of four tripwires, without waiting for the operator:

1. Two consecutive turns to the operator with no observable milestone change.
2. Tool exit code inertia: a tool exited non-zero and the agent stopped or asked what to do instead of diagnosing.
3. Passive narration: "Waiting for the run to finish…", "Should I continue?", "Let me know how to proceed" on an in-flight task.
4. False completion: about to say "Done" while a core deliverable was bypassed or unattempted.

**The governing question:** *what is the smallest action that changes the original goal's observable state?*

**Five-rung recovery**

```
1. Freeze the cogs      ──► stop adding helpers, reviews, plans; record goal / milestone / last real movement / current time sink
2. Re-anchor the goal   ──► one sentence naming the nearest observable milestone ("failing test passes", "PR exists")
3. Test the blocker     ──► "if this were fixed now, could the milestone proceed?" classify: Goal blocker / Required safety / External / Polish / Cog
4. Choose one move      ──► execute the accepted plan, fix one narrow blocker, use an existing seam, or ask one crisp question
5. Act, verify, re-drive ──► one action, check the milestone itself, re-launch the primary engine (e.g. --resume), emit the receipt
```

**Hard rules**

- No bandages: never disable tests, silence lint/type errors, weaken contracts, or patch a call site when the invariant is broken. Structural fixes hand off to `/workhorse`.
- Recurrence tripwire: the second time the same *class* of blocker appears, a narrow fix is no longer the smallest move — escalate to `/workhorse` or take the bridge once, labelled as a bridge.
- Re-drive the engine: for `merge-cleanup`, `jog`, or marathon, a micro-fix is only the first beat; the interrupt does not exit until the orchestrator is running again.
- It removes self-created process debt only. It never grants permission to push, publish, delete, spend, or bypass a gate.

**Receipt it emits**

```
UNSTUCK
Goal: <original outcome>
Stall: <what was consuming motion>
Move: <single action taken or exact decision requested>
Evidence: <observable milestone change or named blocker>
Queued: <genuine blockers filed to durable intake, or none>
Parked: <non-blocking cogs/polish, or none>
Next: <one next task state>
```

**Not for:** a fresh ambiguous problem (`/workhorse`), an unknown failure (`/debug-mantra`), or ordinary implementation trimming (`/ponytail`).

---

Merge-Cleanup
---

Source: [`skills/merge-cleanup/SKILL.md`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/merge-cleanup/SKILL.md) · scripts in [`skills/merge-cleanup/scripts/`](https://github.com/HiQS-Labs/XYZ-forge/tree/development/skills/merge-cleanup/scripts)

**Use when:** several task clones or worktrees of one repo have accumulated, their PRs are open, and you want them landed in the right order and the folders retired without losing anything or killing a live session. Complies with `WORKTREE-SAFETY.md`.

**Trigger:** "Run merge-cleanup on this repo", "Scan all clones and worktrees", "Sequence and merge open PRs", "Tear down clean task clones".

**Seven phases**

```
0. Primary on-disk checkout   ──► is the operator's own tree clean, on `development`, fast-forwardable? Reported first, by identity, never by discovery
1. Discover & inventory       ──► worktrees + sibling clones under safe roots
2. Active session inspection  ──► preserve anything with open file handles, driver locks, .tick claims, or recent edits
3. Git safety verification    ──► dirty tree, stash, unpushed commits, submodules ⇒ PRESERVE_*
4. PR matrix & toposort       ──► dependency DAG, file-collision pre-check, simulated landing
5. Execute & reconcile        ──► remote squash-merge in order, ff-only the primary, wave_reconcile / releases_app check / pdda.sh
6. Safe teardown              ──► git worktree remove, clean clones to Trash, prune dangling symlinks
```

**Drive loop (this is the semi-automation)**

```bash
# 1. dry run — Phase 0 + audit + sequence
python3 skills/merge-cleanup/scripts/merge_cleanup.py --primary "$PRIMARY" --prefix XYZ-forge

# 2. fix the primary until Phase 0 says landing-ready (a dirty primary is a blocker to FIX, not a reason to fall back to --teardown-only)

# 3. execute
python3 skills/merge-cleanup/scripts/merge_cleanup.py --primary "$PRIMARY" --prefix XYZ-forge --execute

# 4. exit 3 = handoff/park/defer: read the printed MERGE_CLEANUP_RECORD path, work the caller ladder, then
python3 skills/merge-cleanup/scripts/merge_cleanup.py --primary "$PRIMARY" --prefix XYZ-forge --resume --execute
#    repeat until exit 0

# exit 2 = diagnose first; re-run only once the named gate is fixed
```

**Caller ladder on a conflicted PR** (the script hands off; the agent repairs): `/debug-mantra` → bounded read-only `/recon` (8 files, 15 min) → `/ponytail` smallest fix (1 repair) → `/start-task`-style handoff (1 repair) → `/unstuck` when the third repair is refused. Attempts are counted in one record under one lock, so bouncing between rungs or re-cloning never resets the count.

**Done rule:** not "Done" unless Phase 5 ran to exit 0 (or exit 3 was worked and re-driven to 0), or the operator explicitly asked for `--teardown-only`, `--scan-only`, or `--prs-only`. If a permission classifier blocks `--execute`, retry the identical command once before escalating.

For the manual, prompt-only version of this workflow see [Repo Hygiene Frequently Used Prompts](Repo-Hygiene-Frequently-Used-Prompts).

---

Radar
---

Source: [`skills/radar/SKILL.md`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/radar/SKILL.md)

**Use when:** you want an honest read of the last 2–3 weeks — are we shipping or just firefighting, what keeps breaking, did we regress, is the release plan still the plan. Read-only analysis; the only writes are the two report sinks, after one confirmation.

**Trigger:** `/radar`, `/radar --arc`, "how is our development cycle going", "are we just fixing bugs", "what keeps breaking", "did we introduce any regressions", "what should we fix once to stop the bleeding", "is the plan still right", "strategic review".

**Three lenses over a 21-day window on trunk**

1. Flow distribution — commit subjects tallied and proven to sum; Run / Grow / Transform mix, with Transform only counted when declared via `rgt: transform` on the governing `PROJECT/**` doc. Harness machinery is isolated from the denominator.
2. Recurring defects and regressions — seven evidence signals, a ≥2-days / ≥2-PRs recurrence discriminator, scored targets, plus an open-PR collision check so nothing gets scheduled twice.
3. Release recalibration — reads `releases.db` and open milestones read-only, measures orphan-issue share and plan-vs-execution drift. Never tops up the ledger.

**Output:** an SDLC process-coach narrative (wins first, then process friction, then regressions), prioritized coaching action items, cited evidence, and an optional multi-week arc when ≥2 prior reports exist in `RADAR/`, `docs/radar/`, or `PROJECT/1-INBOX/`.

**Persistence (dual sinks, one confirmation):** Sink A is an immutable dated `RADAR-REPORT-*.md`; Sink B is one live `radar`-labelled issue checklist with stable target IDs across runs. No targets and no umbrella observations ⇒ writes nothing, on purpose.

**Relationship to whack-a-mole:** radar re-scores every filed umbrella's Cluster signature on each run and is the only thing that calls a bug class solved — score below 5 on two consecutive runs after the fix merged. Issue closure does not count.

**Not for:** shipped recaps (`weekly-shipped`), ranking marathon candidates (`marathon-triage`), maturity assessment (`/honest`), or executing fixes (`/10days`).

---

Whack-a-Mole
---

Source: [`skills/whack-a-mole/SKILL.md`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/whack-a-mole/SKILL.md)

**Use when:** the same bug keeps resurfacing, you have had a run of hotfixes, reverts, or reopened issues, and you want the one foundational defect named and a plan filed to remove it — instead of another symptom patch.

**Trigger:** "whack-a-mole", "this bug keeps coming back", "we keep fixing the same thing", "what's eating our time", "recurring bugs", "bug churn", "find the root cause behind these".

**Pipeline:** scan → cluster → score → understand → draft umbrella → approve → file → verify.

- **Scan** the last 14 days of issues, merged PRs, `fix`/`revert`/`hotfix` commits, and review threads, and detect the repo's own ranking system (PDDA fields, P0 labels, project fields) so the umbrella lands at the top of it.
- **Cluster** items sharing two or more independent signals (same hot file, same error string, explicit issue links, same label + component). One shared signal is "adjacent", listed but not scored.
- **Score** churn: reopens ×3, repeat fixes ×3, reverts ×4, cluster size ×1, comments ÷5, days open ÷7. Raw numbers are shown so the ranking is auditable. No cluster above 5 ⇒ "no clear pattern", stop.
- **Understand** the top cluster with `/debug-mantra` and `/recon`, name the violated invariant, and grade every claim `FACT` / `PATTERN` / `HYPOTHESIS`. "Unrelated bugs sharing a file" is a valid answer and means no umbrella.
- **Draft** the umbrella: root cause, symptoms it explains, ordered tasks (reproduce → guard → fix → sweep → verify → document), priority on the repo's own scale, not-in-scope list, and the mandatory fenced **Cluster signature** block that `radar` re-scores.
- **File** one issue only after the operator approves the exact body. Never edits, closes, or comments on existing issues. Git is read-only throughout.

**Why it matters for stalled agents:** an agent that keeps returning with "fixed it again" is usually patching a call site. This skill forces the invariant to be named and the guard to land before the fix, so the next agent has a durable target rather than a fresh symptom.

---

Related skills worth knowing
---

Not on the list above, but they are the pieces the five skills call into, or they cover the adjacent case.

| Skill | Why it belongs near this page |
|---|---|
| [`/debug-mantra`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/debug-mantra/SKILL.md) | The ground-truth engine every skill above calls: reproduce, trace the fail path, falsify the hypothesis, cross-reference breadcrumbs. Use directly when the failure is still unknown. |
| [`/ponytail`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/ponytail/SKILL.md) | Laziest solution that works. The cure for an agent inventing machinery; `unstuck` routes here when work is moving but bloated. |
| [`/consult`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/consult/SKILL.md) | One-shot second opinion from Codex + Agy in parallel. `workhorse` rung 4 and `unstuck` rung 4 both use it to break a tie without averaging. |
| [`/triangulate`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/triangulate/SKILL.md) | recon → debug-mantra → ponytail in a fixed order for one problem. Lighter than `workhorse` when you do not need governance and consult. |
| [`/jog`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/jog/SKILL.md) | Serial task-queue execution engine for "do these N things today, one at a time". One of the orchestrators `workhorse` and `unstuck` re-drive. |
| [`/start-task`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/start-task/SKILL.md) | Carries an issue from fresh clone through recon, plan QA, execution, and a ready PR. The producer side of what `merge-cleanup` lands. |
| [`/10days`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/10days/SKILL.md) | Unattended issue sweep → marathon plan → preflight → branch → execute. The "run it while I am away" driver; `radar` never executes, this does. |
| [`relay-automation`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/relay-automation/SKILL.md) / [`/relay-xyz`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/relay-xyz/SKILL.md) | Hands-free producer/reviewer loop with a liveness watchdog (`watchdog.sh`) — the automated answer to a review handoff that stalls. |
| [`/standup`](https://github.com/HiQS-Labs/XYZ-forge/blob/development/skills/standup/SKILL.md) | Under-a-screen "what did I leave open, what is rotting" read at session start. Cheaper than `radar` when you only need today. |
