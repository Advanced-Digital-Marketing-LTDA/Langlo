# Critical dependency updates — 2026-12-23

## Scope

- `vite` 8.3.3 to 8.3.7 (GHSA-p4f5-76q4-ffq7, critical).
- `cross-spawn` 7.0.6 to 7.1.2 (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and
  GHSA-w3gc-668g-rf8f).
- `@sveltejs/kit` 3.0.1 to 3.1.1 (GHSA-m9j8-jcmv-hp69 and the other advisories
  fixed in 3.1.1).

The lockfile also moves packages that Vite needs, such as `rolldown` and
`postcss`. No application code, tests, CI or settings changed.

## Observed evidence

Run locally with Node 24.19.0 and npm 11.9.0 after `npm ci --ignore-scripts`:

- `npm audit` before: 2 critical and 6 high. After: 0 critical and 5 high.
- `npm run check`, `lint`, `format:check`, `build` and `test:property` passed.
- `npm test`: 132 files and 2,196 tests passed.

## Pending acceptance

`npm run test:e2e` was not run locally and is left to hosted CI. The 5 remaining
high advisories are not addressed here.
