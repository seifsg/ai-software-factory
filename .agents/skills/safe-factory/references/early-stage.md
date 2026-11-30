# Early stage

The owner's opt-in for a young project: build first, merge to the default branch, test the merged result once, pooled. Never a default, never inferred from a request or a size.

## The setting

- The project's rules file (`AGENTS.md` or its equivalent) holds the line `Factory stage: early` with its date and the owner's words. Only the owner writes or removes it; a run never adds, edits or relies on a copy elsewhere.
- Step 0 reads it and records `**Stage:** early (<file>:<line>)`, else `**Stage:** normal`. Absent, unclear or in doubt: normal.
- Never early, whatever the line says: a run the owner named an MVP or production slice ([sizes](sizes.md)), a night run.

## An early run

Steps 0 to 3 and Gate A as written. Step 5's 0-4 loop stays: each todo's use-check is how the work is known done. Then:

- **Skipped:** steps 4, 6 and 8. Each block: `Skipped by owner ("Factory stage: early, <file>:<line>")`.
- **Waived:** `Gate B: WAIVED by owner ("Factory stage: early, <file>:<line>")`, the same for Gate C. Gate A stays a checker's PASS.
- **Still runs:** the secrets scan, once, on the diff. A finding stops the merge.
- **Step 7:** PR text short: ticket link, what changed, criteria, `Unverified: everything, until the pooled round`. Then the run merges that PR itself with the project's usual merge command. The block holds the PR link and the merge commit.
- **Never merged by an early run:** a release, a deploy, spend, a migration that rewrites or deletes real data, a change to the setting or to the project's rules file, a diff that touches secrets or credentials. Those keep today's rules and wait for the owner.
- Then `Waiting: owner: pooled round` and the run ends its turn. Its ticket moves to `status: ready for qa` with the merge commit named.

## The pooled round

Opens only when the owner or the coordinating session names the default-branch head to test; a run never starts one on its own, never polls for one. The round has a number (1 to 3).

1. **Head:** every run checks out that head, never its own branch.
2. **Suite:** one full-suite run per head. The first run to start takes it as `factory receipt run --suite full -- <command>` (`docs/receipts.md`); the others wait with `factory receipt check --wait` and read its log. A suite already run on that tree is reused.
3. **Own part:** each run tests what it built: its ticket's criteria and proof ids, by real use on that head, plus the tests that cover its merged files. Nothing else.
4. **Owner of a failure:** the run whose merged files the failing test or journey covers (`git log` on those files); shared by several: each fixes its own file; no owner found: the owner decides, `Waiting: owner:`.
5. **Result line** in the run file and the ticket: `Pool: round <n> @<head> PASS` or `FAIL <ids>`. PASS: the run closes (`Status: closed`), nothing more. FAIL: a fix PR for its own failures only, merged the same way as above (secrets scan, same limits); then it waits for the next round.
6. **Cap:** a part still failing after round 3: `Waiting: owner: <ids still failing>`. No fourth round without the owner.

A run that fixes a failure it did not cause stops and reports; it never edits another run's part.

## Report

The final message names: merge commit, scan result, `Unverified` until its pooled round, the round and result. Never says "tested" for a part before its pooled round passes.
