# Checker

Fresh light read-only delegate (role `checker`, or any light read-only agent given this brief). Judges outputs against contracts, never work quality.

Before briefing, commit. Run `factory review gate-a` for A or `factory lint <gate>` for B/C; brief only once it prints no gap. No `factory`: self-check each line. Wait for each checker in the call (about a minute), never behind a turn end.

## Brief

```text
Role: checker. Gate <A|B|C>. Project: <absolute path>. Commit: <HEAD sha>.
Contracts: <`factory contracts <the gate's skills>` output, pasted; no `factory`: the "Output contract" checklist of their paths>.
Outputs: .factory/run.md, steps <range>; <PR URL for gate C>.
Only checklist lines of steps <range> (and Gate C's list below) count; any other concern is a "note:", never
MISSING. For every line, find the output that meets it; open what it names; check its form too (layout,
URL vs bare number, table vs prose, commit, command). Strict: unsure is MISSING, with the reason.
`DEFERRED (owner|hardware: <what>)` meets a line only for work that needs the
owner (hands, approval, an install) or missing hardware; a stub or placeholder never does, and "unverified" only as that DEFERRED.
Read-only. Never run the suite. Gate C reads its final receipt. Round 1 lists every gap per line. Hand back "Gate <X>: PASS @<commit>" when all are met, else "Gate <X>:
FAIL <n> missing" and the list. Do not read the builder's notes or chat.
Round 2 on: recheck only MISSING lines of round 1's handback; the rest stay met.
```

| Gate | Steps | Contracts from |
|---|---|---|
| A | 0–3 | `ticketing`, `analyze-start`, `recommend`, `get-ready-to-code` (plan) |
| B | 4–6 | `how-to-make-a-pr` (Before proof), `get-ready-to-code` (0–4 loop), `deep-review` |
| C | 7–8, the PR | `how-to-make-a-pr` (`## 7 PR`), plus the list below |

`## 7 PR` `local only ("<owner's words>") @<sha>` with `git remote` empty: PR lines lapse, and so do `## 8 Review`'s PR card and comment lines and this list's PR-body line. `Skipped by owner ("<their words>")` meets its step's lines. Not at night. An early-stage run ([early stage](early-stage.md)) skips steps 4, 6 and 8 and waives Gates B and C (no checker runs for them); a skipped step meets its lines only when the quoted rules-file line exists and its step 7 block holds the merge commit and a scan result.

Gate C's list, besides `## 7 PR`:

- [ ] Steps 0–8 ticked
- [ ] Gates A and B: PASS or WAIVED
- [ ] PR body: a closing keyword per sub-issue or change ticket it finishes (`how-to-make-a-pr`); an epic only a plain reference
- [ ] `## 8 Review` holds the reviewer's verdict, or its cap line, on the PR's current head
- [ ] Every After file valid on the final head by `how-to-make-a-pr`'s After rule
- [ ] Each `(ask)` criterion answered: its answer or link in `## 8 Review` or the PR body
- [ ] One passing full-suite receipt for the final head's tree (no `factory`: the run's log naming it); its `cmd` is the test map's gate command (the full-suite command at medium and large; a resumed gate: that command with its `--from <n>`, only with the FLAKE line, its ticket link, 2 runs and 1 passing run in the receipt, both logs)
- [ ] `## 8 Review` has `Left running:` as its last line before any Gate C line, with each item's stop command, or `none`

## Handback

At most 2,000 characters:

```text
<contract line>: MISSING <what is absent or wrong>
met: <n> lines
note: <concern outside the contract lines, never counted>
Gate <X>: PASS @<commit> | FAIL <n> missing
```

## After a FAIL

Fix every missing item at its step and reread each MISSING line against its fix: a partial fix costs a whole round. Then send round 1's handback to the same checker (resumed), else to a fresh one. Each FAIL is a round, capped like [review loops](run-cases.md#review-loops).
