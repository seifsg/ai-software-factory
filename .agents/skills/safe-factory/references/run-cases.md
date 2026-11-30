# Run cases

Run rules that apply only in the case each section names.

## Review loops

One round = review, fixes, fresh review.

- Apply `deep-review`'s worth-it rounds before fixing. Mandatory findings keep loop open; optional polish needs a worthwhile selection or authorized finishing batch.
- Caps, for every loop (review, gate checker, fix): each non-ready verdict or FAIL handback is a failed round.
- 3 failed rounds, no open `CRITICAL: <finding>` in current step's block or last handback: loop passes as `Gate <X>: PASS (cap, 3 rounds, no CRITICAL) @<sha>` or `Review: ready (cap, 3 rounds, no CRITICAL) @<sha>`, never a stop; rest goes to ticket's follow-ups and the PR.
- Open CRITICAL: rounds 4 and 5 run ([run file](run-file.md)). Open after 5: stop, `Waiting: owner:`, packet under current step: findings per round, shared cause, options (extend, amend scope, cancel).
- Guard takes a cap line only after 3 failed handbacks in subagent files; a halted run waits for owner's `clear`.

## Factory fault

A skill or hook misbehaves, or a factory improvement shows up:

1. Document it: observed, expected, example, factory version.
2. Open an issue in the factory's own repository asking for help. Mark it unverified.
3. Do not run `improve-factory`: the owner verifies the issue, then may start a session running it on that issue in a factory checkout, given this project's absolute path and whether its run is open. Product bugs stay in delivery.

## Resume

Read run file and ticket, load `Next:` skill fresh, continue there. Outside run's folder: first turn ends on a message opening with `Next:`'s heading and `**Workspace:**`. Run file and ticket disagree: test both against checkout, keep what holds; log correction in ticket's activity. `Next:` past a gate without its PASS: run that gate's checker first. Never restart a run.

## New project

Owner named a project folder: create if missing; run and code live there, even when session cannot move. None named: create one beside owner's other projects (parent of current project, else current folder), named for product in kebab-case, report its absolute path. No Git: `git init`, first commit on default branch, then feature branch. No remote: `ticketing` creates it, unless owner said none.

## Another session

Work for another session launches the factory, not a bare task: record in its ticket, then a prompt opening with your agent's invoke form of `safe-factory`, naming mode, kind, ticket, project's absolute path, a worktree the session creates; authority limited to that ticket. That session ends a turn (waking you) only when done, blocked or with owner proof.

## Update notice

Update notice, new run: before the run file, tell owner, link what's new, ask update or continue (owner-reserved); end turn, no block. Update: notice's command, new session. Resume or night: one line in current block; never wait or update mid-run.

## Guard not live

Step 1 finds no `.factory/guard/state` on a host with hooks: `safe-factory Resume <run folder>` in a fresh session, then stop; still none: `Waiting: owner:` with the cause.

## Small tier

The plan's test map says `Tier: small` (`get-ready-to-code`). Medium and large run every rule as written. A small run changes these:

- **Step 6 tests:** the test map's gate command, once on the final head. The project's gate is part of it in its scoped form; no scoped form: the gate as it is.
- **Step 6 real use:** the changed behaviour once through its real entry (command, request, live test). One capture of the changed state, by the UI-check delegate, only when the diff changes what a user sees or hears; else no delegate. No regression set, other screens or roast. Scans as step 6 says, and the secrets scan always.
- **Step 6 review:** no lens analysts. The step-8 reviewer covers the diff, its consumers and every lens that applies; its brief names the test map's guard areas.
- **Proof list:** one id per changed behaviour, its After the command output or the one capture. A touched journey whose surface did not change is no id.
- **Receipt:** run the gate command as `factory receipt run --suite full -- <gate command>`. The guard reads the suite name, tree and result only, and its replies say "full suite": read that as the gate command. Gate C and the step-8 reviewer compare the receipt's `cmd` with the test map's gate command, at every tier.
- **Review rounds:** the step-8 review follows `deep-review`'s worth-it rules as usual. Its fix-set gets one delta check by a fresh reviewer: the round's fresh review, and every non-ready handback counts as a failed round as usual (3 failed rounds close the loop with a cap line). A delta finding that is HIGH or worse, makes a proof wrong, leaves a requirement unmet or is a MEDIUM whose exposure is not local is fixed and rechecked on the fix only. Any other delta finding goes to the follow-ups ticket with a deferral record citing this rule (the owner's advance delegation of LOW, and of MEDIUM while exposure stays local); a worth-it score does not pull it back.
- **Bump:** say it in the next block, rewrite the test map's gate command to the higher tier's, and run that tier's rules on the final head. The step-8 reviewer's first handback carries the audit, before the final run starts, so the one receipt is the higher tier's. A bump after that receipt needs a new final tree (a fix commit), never a second run on the same tree; with nothing to fix, set `Waiting: owner:`.
- **Audit:** the step-8 reviewer derives the tier again on the PR diff with its own commands (`get-ready-to-code`), judges any changed guard test (the same property over every input?), and compares it with the plan's tier and the receipt. Any difference is a finding and the run takes the higher tier, at least medium. A reviewer who thinks a medium run is small writes a note, never a lower tier.

## Gate failure

A gate step fails on the final candidate. Never record a failed step as passed and never change a limit to go green: a limit is the owner's decision (`Waiting: owner:` with the numbers).

1. Rerun only the failing test alone (the project's single-test form; it builds the final tree's code), twice for a budget assertion: a measured time, CPU share or memory against a limit. A size or count is deterministic, never a flake. A step that fails with no single failing test, or a gate with no resume form, is a real failure.
2. It fails alone: a real failure. Fix it; the fix is a new tree and the gate runs from step 1.
3. A budget assertion passes alone twice and `factory tree` is unchanged since the failed run: a flake. Resume once: `factory receipt run --suite full -- <gate command> --from <n>`; steps before `<n>` keep their PASS, the failed step reruns whole and must succeed. A gate that wrote no FAIL receipt gets one first (`factory receipt write --result FAIL --cmd "<gate command>"`). A failed resume is a real failure; a second resume never happens.
4. Any other test that passes alone is not a flake: a real failure of unknown cause. Find the cause (the second-failure rule in `SKILL.md`, Authority and stops); the fix is a new tree and the gate runs from step 1.
5. After a flake, record `FLAKE <test> <every in-gate value> vs <limit>, alone <values>, logs <first run> <resume>` in the Verify block and file a ticket for the test in the owner's tracker. Gate C accepts the resumed receipt (cmd `<gate command> --from <n>`, 2 runs, 1 passing run; the guard flags the repeat once) only with that FLAKE line and the ticket link.

## Live guard

No `factory` guard: one step per turn. Load its skill fresh (same skill: reread its section; steps 6 and 8: only the sections they name), do that step's work, read, search or run fresh, update run file, load `stop-check` right before the block or todo line. Any stop, even a wait, spends it.

- To stop after a check, set `Waiting:`, then quote its `may stop` line, only then.
- End turns on a block or todo line, each number once: else run ends. Step 5 takes one todo per turn.
- Host with no Stop hook: Fast chains steps in one turn, never ending one open with `Waiting: none`; Safe ends each with `Say go for step <n>`.

## Hooks

Both use `scripts/run-guard.sh` on this session's run: its binding, nearest in its checkout, then its step block's `Workspace`. Ignored: untouched 12 hours (Stop), `Status: stopped`, finished (step 8, gates A-C and review proven). State: `.factory/guard/`, never edit.

| Hook | When | Does |
|---|---|---|
| Stop guard | turn ends | unless `Waiting: owner:`, `Waiting: jobs:` or reported background tasks: blocks with a step not ticked, a line over 300 characters, the first unproven gate, else `Next:`'s prompt; a wait, once for a step not ticked. Past round 5, 6 idle turns or spent night budget: packet prompt, then halted. |
| Compact | compaction or resume | prints `Next:`, "load that skill fresh"; resume: load `safe-factory` |

Prompt Stop hook: same through `check`; place comes at next block.

Command guard: a gate or review line needs the named id's own handback, in its subagent file, on that commit.

## Escalation

Escalate, don't coach: two failed gate rounds send job and handbacks to a fresh delegate one tier up, same edit access (runner to analyst, analyst to reviewer, maker to builder). A deep job that fails twice comes back to you (Authority and stops, rule 4).

## UI check

UI check (step 2 look): step 6's UI-check delegate (no subagents: you) also lists each miss vs that look + refs on the primary platform, with the capture. A miss of the picked look = HIGH.
