# Early stage

The owner's opt-in for a project that runs only on the owner's machine and ships to no one: build, merge straight to the default branch, test the merged result once, pooled. Never a default, never inferred from a request or a size.

## The setting

- The project's rules file (`AGENTS.md` or its equivalent) holds the line `Factory stage: early` with its date and the owner's words. It means: local only, nothing served to users. Only the owner writes or removes it; a run never adds, edits or copies it. Its wording never widens the limits below.
- Step 0 reads it and records `**Stage:** early (<file>:<line>)`, else `**Stage:** normal`. Absent, unclear or in doubt: normal.
- Never early: a run the owner named an MVP or production slice ([sizes](sizes.md)), a night run.
- **Leaving early stage:** anything shipped to users (release, deploy, a public link, real users) ends it. A request to ship is not authority to ship: a run asked to ship, or that finds the project shipped, merges nothing more, takes `Waiting: owner: leave early stage?` over any other reason (the rest under `Parked:`), and the owner removes the line; every per-PR check applies again to runs started after. A release or deploy needs one pooled round on the release head with every early run at PASS, and its full suite.

## An early run

Steps 0 to 3 and Gate A as written. Step 5's 0-4 loop stays: each todo's use-check is how the work is known done. Step 3 splits the plan: work the limits below exclude (a todo or a request) is a separate ticket and PR under normal rules, never in the early PR; the run files its ticket and opens no PR; the block holds night mode's `Parked: <item>, needs <what>`. Gate A sees the split plan. Then:

- **Skipped:** steps 4, 6 and 8, each posted like any step with the block `Skipped by owner ("Factory stage: early, <file>:<line>")`: the owner's standing words are the setting line.
- **Waived:** `Gate B: WAIVED by owner ("Factory stage: early, <file>:<line>")`, the same for Gate C; no checker runs for them. WAIVED counts as PASS for the no-edit and no-PR rules. Gate A stays a checker's PASS.
- **No CI, no suite:** no full suite, no remote CI, before merge. Never wait on, trigger or rerun a remote check.
- **Step 7:** PR text short: ticket link, what changed, criteria, `Unverified: everything, until the pooled round`. The PR opens ready, never draft, and the run merges it with a plain merge (never an auto-merge that waits on checks). These override the step table's draft PR and no-PR-before-Gate-B lines. A merge the project's protection refuses stops the run (`Waiting: owner:`); never bypass or admin-merge. The secrets scan (the one step 6 names) runs once on the diff first: its result and the PR link and merge commit go in the block; a finding stops the merge (`Waiting: owner: <finding>`).
- **Excluded, never merged by an early run:** a release, a deploy, spend, a migration that rewrites or deletes real data, a change to the setting or the rules file, a diff that touches secrets. They keep normal rules and the owner's explicit words.
- After step 7 the run ends its turn: `Status: open`, `Next: none (pooled round pending)`, `Waiting: owner: pooled round` (one reason only, the rest under `Parked:`). The ticket moves to ready for QA (else a comment) with the merge commit. `Status: closed` comes from its pooled PASS, not from step 8; "PRs stay draft" and "ask owner to verify and merge" do not apply.

## The pooled round

Runs on the owner's machine: real use of the merged app there, the suite there. It opens only when the owner or the coordinating session names the default-branch head to test; a run never starts one, never polls for one. Rounds are numbered per run: its third FAIL is its cap.

1. **Head:** each open run checks out that head, never its own branch.
2. **Suite:** one full-suite run per head. The first run to start takes it (`factory receipt run --suite full -- <command>`, `docs/receipts.md`); the others wait with `factory receipt check --wait` and read its log. No open run to start it: the coordinating session does. A suite already run on that tree is reused.
3. **Own part:** each run tests what it built: its ticket's criteria and proof ids by real use on that head, plus the tests that cover its merged files. Nothing else.
4. **Owner of a failure:** the run whose merged files the failing test or journey covers (`git log` on those files). Several runs: the earliest merge owns it; later co-owners' results leave it out, and the next takes it only if it still fails next round. No owner found, or its run already closed: the finder reports it and `Waiting: owner:` (the owner reopens that run).
5. **Result** under `## 7 PR`, and on the ticket: `Pool: round <n> @<head> PASS` (every test and journey the run owns works; failures it does not own are not its result) or `Pool: round <n> @<head> FAIL <ids>`. PASS: `Status: closed`, nothing more, never waiting on other runs. FAIL: a fix PR for its own failures only, under every limit above, merged the same way; then `Waiting: owner: next round`.
6. **Cap:** a part still failing after round 3: `Waiting: owner: <ids still failing>`. No fourth round without the owner.

A run that finds a failure it does not own reports it to the coordinating session and the ticket and stops; it never edits another run's part. Its final message names the merge commit, the scan result and `Unverified`; after a round, the round and result. Never "tested" before its PASS.
