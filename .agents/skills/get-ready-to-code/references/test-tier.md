# Test tier

The diff sizes the run's testing, proof and review. Part A item 6 records `Tier: small|medium|large` in the test map with the outputs below; later steps derive it again from the real diff. Medium and large keep every rule as written; only small changes the run.

Contents: derive, tiers, record, bumps.

## Derive

Run these at step 3 with the plan's file list standing in for the diff, then on the final diff. Record the outputs, not only the verdict.

1. Changed files: `git diff --stat <base>...HEAD` (the change's own diff, not main's merges into its branch). Units: the project's workspace members or packages, else its top-level source folders.
2. Changed public items: an export, signature, route, command, config key, schema, stored or wire format or constant that others read, whose declaration, signature or value changed (the language's tool, else `git diff` and search).
3. Consumers of each: the project's reverse-dependency tool (`cargo tree -i`, `pnpm why`, import search), else a search for the name. Reach set R = changed units plus every unit that depends on one, transitively through normal dependencies; a test-only edge adds only that unit.
4. Tests that reach R: the project's command per unit. Name the test that covers each changed function.

## Tiers

| Tier | Facts |
|---|---|
| small | every S1 to S5 holds |
| medium | not small, R under half the project's units, no shared contract changed |
| large | otherwise: R at half or more of the units, or a shared contract, schema, dependency, build or toolchain file changed |

- **S1 Reach:** R is under half the project's units (a project of one or two units: S5 alone limits the size), and no changed non-test file sits in a unit the project calls shared or core (such a unit in R only as a consumer, or with a changed test, is fine).
- **S2 No shared contract:** no changed public item is read from outside the project's own code (another repository, a plugin, a user-facing command or config, stored or wire data); no schema, migration, stored or wire format, config format (a file whose text changed but not its keys or shape is no format change), generated file, dependency, lockfile, build, CI or toolchain file changed.
- **S3 Guards stay:** a diff in money, authentication, authorization, security, privacy, personal data or stored data runs the tests that guard that area (they are in R). None exist: not small. A guard test deleted or skipped, or an assertion of a guarded property removed, loosened or with its expected value changed (read `git diff <base> -- <its files>`), is not small unless the new code asserts the same property over every input the new code reads: the step-8 reviewer reads that test diff and says so in its audit. A narrower replacement gets a todo that widens it first. A guard test added or extended is fine.
- **S4 Tested:** a test in R (or a live test the plan names and runs) reaches every changed non-test function. A changed function with none gets a todo that adds its test first.
- **S5 Size:** at most 10 changed non-test source files and 800 changed lines outside tests, docs and specs; no public file moved or deleted.

The owner asking for the full suite, or naming an MVP or production slice, makes the run large.

## Record

Small: the test map names R's units, each unit's test command, the S3 areas with their guard tests, and one gate command: R's tests plus the project's gate in the scoped form its rules name (else the gate as it is; a gate that already runs R's tests is the gate command alone). Medium and large: as before.

## Bumps

The tier only moves up. It rises when:

- a fix round breaks an S1 to S5 limit;
- a test fails outside R, or a review finds a consumer outside R;
- an S3 area has no guard test in the map.
