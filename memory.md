# Test Improver Memory

## Commands (validated with YARN_IGNORE_ENGINES=true)
- Unit tests: `YARN_IGNORE_ENGINES=true yarn test:ci` (Jest+coverage)
- Single file: `YARN_IGNORE_ENGINES=true yarn test:ci <path>`
- Lint: `YARN_IGNORE_ENGINES=true yarn lint` (ESLint, 0 warnings)
- Framework: Jest (ts-jest), jsdom; Cypress for E2E
- Note: Runner has Node 20; repo requires Node >=24; use YARN_IGNORE_ENGINES=true
- node_modules not pre-installed; run `YARN_IGNORE_ENGINES=true yarn install --frozen-lockfile` first

## Test Conventions
- `toStrictEqual`, `toHaveBeenCalledWith`, `it.each`
- TypeScript, `shell/utils/__tests__/<name>.test.ts`
- Never overwrite existing test files

## Maintainer Signal — IMPORTANT (DO NOT IGNORE)
- 2026-04-29: Maintainer closed ALL open Test Improver PRs (#72,#113,#123,#132,#154,#185,#198,#207,#212,#220,#221) and monthly activity issues (#114,#155,#170,#199) as "not_planned".
- Signal: maintainer does NOT want Test Improver activity.
- Stand down — do nothing unless maintainer explicitly re-enables.

## Round-Robin (stood down since 2026-04-29)
- Last runs: 2026-04-29 through 2026-05-30 — all stood down, no re-enable signal.

## Checked Off Items
None

## Round-Robin Log
- 2026-09-24: Stood down — re-verified: 0 open bot/daily-test-improver issues/PRs, last Monthly Activity issue (#199) still closed not_planned since 2026-04-29, no reopen or new comments found. No maintainer re-enable signal. No action taken (no new Monthly Activity issue created, per stand-down policy).
- 2026-09-23: Stood down — re-verified: all 13 historical Test Improver PRs closed, 0 open bot/daily-test-improver issues, last Monthly Activity issue (#199) closed not_planned 2026-04-29, no newer monthly issue exists and none created (per stand-down). No maintainer re-enable signal found.
- 2026-08-04: Stood down — maintainer signal still active (no re-enable observed).
- 2026-07-08: Stood down — maintainer signal still active (no re-enable observed).
- 2026-05-31: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-05: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-06: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-07: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-10: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-11: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-12: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-13: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-14: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-17: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-18: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-19: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-20: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-21: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-24: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-25: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-27: Stood down — maintainer signal still active (no re-enable observed).
- 2026-08-28: Stood down — maintainer signal still active (no re-enable observed).
- 2026-09-01: Stood down — maintainer signal still active (no re-enable observed).
- 2026-09-25: Stood down — re-verified: all 13 historical Test Improver PRs closed (#11,#44,#72,#113,#123,#132,#154,#185,#198,#207,#212,#220,#221), 0 open bot/daily-test-improver issues, last Monthly Activity issue (#199) still closed not_planned since 2026-04-29 with only automated issue-grooming bot comments (no maintainer re-enable signal). No new monthly issue created, per stand-down policy. No action taken.
- 2026-09-28: Stood down — memory signal unchanged; no action taken.
- 2026-09-29: Stood down — memory signal unchanged; no action taken.
- 2026-09-30: Stood down — memory signal unchanged; no action taken.
- 2026-10-02: Stood down — memory signal unchanged; no action taken.
- 2026-10-08: Stood down — memory signal unchanged; no action taken.
- 2026-11-24: Stood down — memory signal unchanged; 0 open bot issues; no action taken.
- 2026-11-25: Stood down — memory signal unchanged; no action taken.
- 2026-11-27: Stood down — memory signal unchanged; no action taken.
- 2026-12-03: Stood down — memory signal unchanged; no action taken.
- 2026-12-08: Stood down — memory signal unchanged; no action taken.
- 2026-12-10: Stood down — memory signal unchanged; no action taken.
- 2026-12-11: Stood down — memory signal unchanged; 0 open Test Improver PRs; no action taken.
- 2026-12-17: Stood down — memory signal unchanged; no action taken.
- 2026-12-21: Stood down — 0 open Test Improver PRs; #231 has only bot comments; no re-enable signal.
- 2026-12-22: Stood down — no bot/daily-test-improver issues/PRs updated since 12-21; no re-enable signal.
- 2026-12-23: Stood down — issue search for "Test Improver" updated since 12-22 returned nothing; no re-enable signal.
- 2026-12-24: Stood down — no "Test Improver" issues updated since 12-23, 0 open Test Improver PRs; no re-enable signal.
- 2026-12-25: Stood down — no "Test Improver" issues updated since 12-24, 0 open Test Improver PRs; no re-enable signal.
- 2026-12-28: Stood down — no "Test Improver" issues updated since 12-25, 0 open Test Improver PRs; no re-enable signal.
- 2026-12-29: Stood down — 0 open Test Improver PRs; open search hits are only old [aw] failure reports (latest update 09-02); no re-enable signal.
- 2026-12-30: Stood down — no "Test Improver" issues updated since 12-29, 0 open Test Improver PRs; no re-enable signal.
- 2026-12-31: Stood down — 0 open Test Improver PRs; latest open search hit still 09-02 [aw] failure report; no re-enable signal.
- 2027-01-01: Stood down — 0 open Test Improver PRs; latest open search hit still 09-02 [aw] failure report; no re-enable signal.
