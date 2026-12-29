# Project Progress - SAM_SolarCalculator (2026-Q4)

## Q4 release merged into master (SAM_SolarCalculator#33) - 2026-12-29

- **PR/status:** [SAM_SolarCalculator#33](https://github.com/SAM-BIM/SAM_SolarCalculator/pull/33) merged into `master` at `387121eb2e7b7f32da005884103d7dde10e87e17` on 2026-12-29.
- **Work:** promoted `release/2026-Q4` (`fac8083d8937a0adfa1549b2d4f1a5cf4615e545`) into `master` with a merge commit. The merge tree equals the release tree.
- **Decisions:** the release branch is `sow/2026-Q4` without the internal agent and continuity files; other internal-looking documentation is retained, and non-essential documentation housekeeping is deferred to Q1 (owner, 2026-12-29).
- **Validation:** push-to-`master` runs on the merge commit: [Long-running tests (Windows) success](https://github.com/SAM-BIM/SAM_SolarCalculator/actions/runs/52542462794), [Build (Windows) success](https://github.com/SAM-BIM/SAM_SolarCalculator/actions/runs/52542462766).
- **Remaining gaps:** Not done, as instructed: installer, tags, publication, deployment, quarter freeze, Q1 bootstrap. `sow/2026-Q4` and `release/2026-Q4` are kept.
- **Follow-up:** none for this merge. Installer, tags and publication remain a separate owner decision.

## Q4 agent instructions rollout closeout - 2026-10-12

- SAM-BIM/SAM_SolarCalculator#31 merged as `fcae53d81c0ddc4193e768e9e7e078bf8fda53a0` (merge commit pinned to approved head `8d46c0a3d89ee96723ee44e63ea69d2a52871410`; base `sow/2026-Q4` `0e4a5ec8102d955370e21c53f9bdfa4a7efa8f00`; validated content `82d6875b44a29648da2e0fd9e5d18c3ee86734a1`). Owner-authorized 2026-10-12 after an independent review (`AGENT_ROLLOUT_REVIEW_2026-10-12.md`, local to the owner's workspace, not committed).
- Docs only: AGENTS.md, CLAUDE.md, plus the rollout record `documentation/Agent-Continuity-Rollout-Q4.md`. No product code, build, workflow, dependency pin or tool changed; this closeout is the only `PROJECT_PROGRESS.md` change.
- Validation: local documentation checks and commands are in `documentation/Agent-Continuity-Rollout-Q4.md` (`git diff --check`, file scope, UTF-8/LF/no BOM, import). Hosted checks at the approved head: build success (run 38258095812); spdx success (run 38258095814). Dependency selection: dependency clones in the build log: SAM @ sow/2026-Q4.
- Cleanup: remote docs/agent-instructions-rollout-q4 deleted with an expected-SHA lease on 8d46c0a3d89ee96723ee44e63ea69d2a52871410 after confirming it is contained in sow/2026-Q4 and no open PR uses it as head or base; the local branch and its worktree are preserved (worktree in use). Other branches, worktrees and the frozen quarters were not touched.
- Remaining gaps: no agent-client behaviour or token benchmark has been run.
- Exact next step: Continue from the shared `AGENTS.md`. Open item carried from the pilots: verify on each installed agent client, in a fresh Q4 session, that it follows the instructions without loading the full progress history, and record the result.

## Icon migration closeout — 2026-10-11

- [SAM_SolarCalculator#30](https://github.com/SAM-BIM/SAM_SolarCalculator/pull/30) merged as `8ffe4cff28d558b50ed7e25ea3d9e43292e967da`; owner authorized merging after green/safe validation. Feature branch preserved.
- Completed frozen SAM#179 glyph/palette/badge migration; component GUIDs, APIs, namespaces, metadata and behavior preserved. Icon resources, manifests/generation kit, token assignments and PR validation record changed; no unrelated production refactor.
- Fresh local `Release` build PASS; source guard 24 token swaps / 0 non-icon C# changes (standard SPDX headers and additive resource properties excepted); 24 resource references / 0 errors. Final-head GitHub checks passed before merge. Available regression test results are recorded in `documentation/Icon-Migration-Validation-2026-10-11.md`; hosted Rhino smoke is not claimed as a fresh pass.
- Revit-family additional builds: 2025/2027 passed where applicable. OCCT native build and native integration cases were not required for resource-only changes; skips remain documented.
- CI retry evidence: initial required suite failed only `Pruning_Actually_Saves_Work_Where_There_Is_Work_To_Save` (complete40.4ms / pruned48.3ms wall-clock comparison). One failed-job retry at the unchanged head passed; no production/test/threshold modification. Local required suite519 pass/1 skip. Timing sensitivity remains a test risk, not an icon-source change.
- Remaining: no known blocker for this merged icon PR. SAM_Building and separate local test/environment failures elsewhere remain tracked in the organisation audit; unrelated PR9 is not merged by this task. All network operations target SAM-BIM; historical external integration/attribution text is unchanged.
- Exact next step: owner visual review of merged icons in the installed host, then continue other work from current Q4. No installer/submodule repin is included in this closeout.


## Branch

`sow/2026-Q4` - bootstrapped 2026-10-06 from `master` `9f50c91f`. Frozen Q3 record: `sow/2026-Q3` @ `9c70f7a7` (not modified).

## Last updated

2026-10-06 (Q4 icon-redesign migration).

## Current status

Q4 branch cut from `master` `9f50c91f`, which is the exact commit pinned in SAM_Deploy's frozen Q3 baseline (`v20261006.1`). Bootstrap added only internal docs (this file, `AGENTS.md`). No product source changed. No Q4 product work has started.

## Q4 priorities

Not yet set by the owner. Record them here at the first Q4 planning pass. Known carry-over work is listed below.

## Known carry-over work

- **SAM Grasshopper icon redesign - PR #28** (`feature/sam-gh-icon-redesign` @ `ba81df8b`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 5 icon-only commits (`455dfb4`, `78818b1`, `dea5b36`, `14636ce`, `ba81df8`) on top of Q3 commit `9b833996`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 134 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `4216a56f` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed. **Update:** migrated; replacement Q4 PR SAM_SolarCalculator#30 (see the icon-redesign migration section); this old PR stays open for now.

## Repository-specific next steps

- Await Q4 planning. Open PRs for Q4 work against `sow/2026-Q4`.
- Follow the continuity convention in `AGENTS.md` for every PR and closeout.

## Decisions / assumptions

- Q4 base is `master` `9f50c91f`; the internal files were recovered from `sow/2026-Q3` into this branch only, never onto `master`.
- Q4 history intentionally does not contain the Q3 branch history (the maintained `master` is the promoted Q3 line, which is not a descendant of `sow/2026-Q3`); the frozen `sow/2026-Q3` branch is the permanent record.
- Historical Q2/Q3 content below is kept as evidence; its branch names, SHAs and next steps describe Q3 and are not current instructions.

## Validation

- Bootstrap verified 2026-10-06: `sow/2026-Q4` was created at exactly `9f50c91f` and the push was a normal (non-forced) branch creation.

## Issues / blockers

- None at bootstrap.

## Next step

- Owner to set Q4 priorities; then start the first Q4 task from this branch.

## Q4 operational cleanup (2026-10-06)

- Reviewed every active Q2/Q3 reference in this repository on `sow/2026-Q4` (workflow branch filters, dependency-branch resolution, `.gitmodules`/validation, docs). Historical Q2/Q3 mentions (feature documentation records, the frozen Q3 section below) are intentionally unchanged.
- Changed (`4216a56`): the non-default-branch quarterly fallback in `build.yml` and `long-running-tests.yml` was the dead `sow/2026-Q2`; kept the documented behaviour (quarterly fallback except on default-branch builds) but it now resolves the newest `sow/YYYY-Qn` branch the dependency has. Effect: a non-sow, non-default build here now follows the active quarter instead of the default branch.
- Checked, no action: the `github.repository_owner == 'SAM-BIM'` build guard (intentional; its comment names HoareLea only to explain why the guard exists), CODEOWNERS (SAM-BIM owners), and workflow secrets (no HoareLea-named secret). The local `upstream` (HoareLea) remote is preserved.
- Carry-over: **SAM Grasshopper icon redesign - PR #28** (`feature/sam-gh-icon-redesign` @ `ba81df8b`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 5 icon-only commits (`455dfb4`, `78818b1`, `dea5b36`, `14636ce`, `ba81df8`) on top of Q3 commit `9b833996`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 134 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `4216a56f` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed.
- Full cross-repository record, migration table and owner decisions: `SAM_Deploy:sow/2026-Q4` `PROJECT_PROGRESS.md`.

## Q4 icon-redesign migration (2026-10-06)

- Old PR: SAM-BIM/SAM_SolarCalculator#28 (`feature/sam-gh-icon-redesign` @ `ba81df8b`, base `sow/2026-Q3`) - **preserved, open, untouched**.
- New branch `feature/sam-gh-icon-redesign-q4` cut from `sow/2026-Q4` @ `99eabe12`; new PR **SAM-BIM/SAM_SolarCalculator#30** (base `sow/2026-Q4`), feature head `4443befd`. **Not merged.**
- Replayed (old -> new, `cherry-pick -x`; commit set taken from the GitHub PR metadata): `455dfb4`->`f9d7385`, `78818b1`->`4be8cfa`, `dea5b36`->`5845acd`, `14636ce`->`1d3877c`, `ba81df8`->`4ec5caf`; replay-only tip `4ec5caf7`; plus one new docs commit `4443bef` pointing the PR record at the new PR. No Q3 history imported.
- Verified at the replay-only tip, before the record commit: result tree identical to the net-diff merge of the old feature onto Q4 (`90da8d87d9`); same aggregate and per-commit `git patch-id`, file set (122 files), numstat and blobs as the old PR; no workflow/`.gitmodules`/`AGENTS.md`/`PROJECT_PROGRESS.md`/solution changes. The final PR head is not tree-identical to the old feature by design (extra documentation-only commit).
- Validation: `check_source.py origin/sow/2026-Q4` OK, `check_assemblies.py` OK, local build 0 errors, relevant tests green (see the PR body); PR CI `build` success, `spdx` success; mergeable: mergeable.
- Next: owner decides whether/when to close the old PR; merge remains the maintainer's call.

---

# Historical record - 2026-Q3 (frozen)

Source: last revision of the file on `sow/2026-Q3`, commit `9d2c131` (the file was removed from the Q3 tip by `235589b`; `sow/2026-Q3` tip is `9c70f7a7`). Preserved verbatim except that heading levels are shifted down one. Everything below describes Q3 and is not a current instruction.

## Project Progress

### Branch
`sow/2026-Q3`

### Last updated
2026-09-22 - app.config cleanup merged

### Current status
Part of the repo-family .NET Framework `app.config` cleanup: base [SAM#126](https://github.com/SAM-BIM/SAM/pull/126) plus 17 sibling PRs, all merged into `sow/2026-Q3` on 2026-09-22 (SAM first), with their branches deleted.

### Completed
- [SAM_SolarCalculator#26](https://github.com/SAM-BIM/SAM_SolarCalculator/pull/26) merged as `cc95230d`: removed dead .NET Framework `app.config` files.

### Decisions / assumptions
- Every project here targets `netstandard2.0` or `net8.0(-windows)` and is an `OutputType Library`. Library `.dll.config` files are never read at runtime (only the host `Rhino.exe`/`Revit.exe` config is), so the net472-era binding redirects, `<supportedRuntime>` and `loadFromRemoteSources` were inert. They only emitted stale `.dll.config` files into `build/` and `%APPDATA%\SAM`.
- No `ConfigurationManager`/`AppSettings` use in the repo; deleted files held binding/runtime config only.

### Files changed
- `Grasshopper/SAM.Analytical.Grasshopper.SolarCalculator/app.config` (deleted)
- `SAM_SolarCalculator/SAM.Analytical.SolarCalculator/app.config` (deleted)

### Validation
- Before merge, full `BuildAlls_v4.bat` (Debug Restore;Clean;Rebuild of every repo, starting from an emptied `%APPDATA%\SAM`): exit 0, 0 errors. The redeployed `%APPDATA%\SAM` has no `SAM.*.dll.config`.
- CI on the PR: build + spdx pass.

### Issues / blockers
- None known for this cleanup.

### Next step
- None for this cleanup. Continue with the next planned task on `sow/2026-Q3`.
