# verify-tests pull request gate — 2026-12-23

## Scope and operation

The `verify-tests` job in `.github/workflows/ci.yml` runs on pull requests only.
It fails when a new or changed Vitest test runs the code it imports but detects no
fault planted in it. It uses the shared action
`Advanced-Digital-Marketing-LTDA/workflows/verify-tests` at commit
`4fc7d33477acfd26dacb8598e6ecd48d67ba27c8`, which is merged into that repository's
`main`, with this repository's `stryker.config.mjs`. No application code, tests,
thresholds or existing checks changed.

## Observed green and red evidence

Run locally with Node 24.19.0 in a throwaway copy of this branch, using the
script from the action commit above:

- `tests/library-occurrence.test.ts` treated as new (exit 0):
  `New or changed tests: 5 verified, 0 detect nothing, 0 not checked`.
- The same file plus a planted test inside a `describe` block that calls every
  export and asserts only `expect(true).toBe(true)` (exit 1):
  `New or changed tests: 5 verified, 1 detect nothing, 0 not checked`, then
  `planted useless test` `runs 4 mutant(s) and detects none`.

The planted test was not committed.

## Pending acceptance

The hosted `verify-tests` job passed on this pull request, which changes no test.
A hosted run that judges a new or changed test is still pending.
