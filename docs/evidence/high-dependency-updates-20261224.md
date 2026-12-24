# High-severity dependency updates — 2026-12-24

## Scope

- `better-auth` and `@better-auth/drizzle-adapter` 1.7.7 to 1.7.16
  (GHSA-q747-mqgr-4gh7). Langlo does not use the affected phone-number plugin.
- `ws` 8.22.0 to 8.23.4 (GHSA-37g9-w4hg-h9qr).
- `zod` 4.6.5 to 4.6.7 (GHSA-mrhx-c7xc-m3w5). `e2e` pins 4.6.1, so an override
  gives it 4.6.7 too.
- `undici` 7.30.0 to 7.30.5 (four high advisories).

The lockfile also moves packages that `better-auth` needs. The table definitions
in `@better-auth/core` are the same in both versions, so there is no migration.
No application code, tests, CI or settings changed.

## Observed evidence

Run locally with Node 24.19.0 and npm 11.9.0 after `npm ci --ignore-scripts`:

- `npm audit` before: 5 high. After: 0 high and 0 critical.
- `npm ls @better-auth/core` shows one copy, 1.7.16.
- `npm run check`, `lint`, `format:check`, `build` and `test:property` passed.
- `npm test`: 132 files and 2,198 tests passed.

## Pending acceptance

`npm run test:e2e` was not run locally and is left to hosted CI. The 19 moderate
and 1 low advisories are not addressed here.
