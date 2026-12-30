# Langlo repository guidance

This isolated repository is a local implementation of Language Grammar Coach. Keep code neutral, private configuration server-only, and every learner record owner-scoped. Do not copy branding, credentials, production settings or learner data from other projects.

Use Node 24.19.0 and npm 11.9.0. Run npm ci, npm run check, npm run lint, npm run format:check, npm test, npm run test:property, npm run build and npm run test:e2e. Ordinary tests include properties and must fail with no tests. Browser tests target the built Node server with synthetic fixtures.

Write behavior tests first, record observed red and green output, and preserve unrelated work. Document evidence and pending acceptance in docs/evidence. Local checks do not prove live provider, Windows Anki, CI or release success.

Only disposable local fixture databases may be created or migrated in this phase. No real provider calls, production database, credentials, account access, paid calls, remote publication, deployment, SSH, DNS or desktop access are authorized. The one exception is the owner-approved AI review workflows `.github/workflows/adversarial-review.yml`, `.github/workflows/claude-review.yml` and `.github/workflows/rewardguard.yml`, which may call Anthropic from CI on same-repository pull requests and pushes using the `CLAUDE_CODE_OAUTH_TOKEN` repository secret (Claude subscription; `ANTHROPIC_API_KEY` is an optional fallback for `claude-review.yml` only); `rewardguard.yml` also calls the TypeSafe Jev API using the `TYPESAFE_API_KEY` repository secret; agents must not run them in CI on their own or add the secrets. T001 records Bonobo791/Langlo as the repository and PolyForm Shield 1.0.0 as the selected license, now implemented in `LICENSE` and `COMMERCIAL.md`; remote publication remains pending. Commits may be made locally; do not push.

Keep generated .svelte-kit and build files, database files, real .env files and learner data out of git. Server-only modules must stay in src/lib/server. Fork CI must have no production secrets or privileged write triggers.

CI package installations must use `--ignore-scripts`, including the npm bootstrap, `npm ci`, and auxiliary tool installs. The owner accepted one exception: `anthropics/claude-code-action` runs its own internal `bun install --production`, and bun is an approved dependency for that action. Run required validation explicitly after installation. Quality and ESLint workflows must cover pushes and pull requests on every branch without branch filters. Preserve this policy when creating or updating branch workflows.

Validator scripts under scripts/ and their test twins under tests/ are verification-layer code. When .github/CODEOWNERS exists, list each validator test twin explicitly rather than relying on name globs such as `tests/*evidence*`, which drift as files are added or renamed.

Accepted T003 export policy: the APKG generator may write synthetic feasibility exports to child directories under the resolved system temporary directory (`/tmp` in this environment). The temporary root itself is rejected. Child directories are allowed intentionally and do not need to be restricted to a dedicated per-run directory. Resolve paths before checking containment, as the current generator does.

## Before opening a PR

Fix or explicitly answer every high-severity finding before opening the PR.

## Global Rules

### Scope discipline

Change only what I explicitly ask you to change. Never remove, restyle, or "clean up" anything else (design, images, animations, layout, code, settings). If I ask for a text rewrite, touch text only. Standard development steps the repo requires (tests, evidence, checks) are expected; this rule means never changing or removing existing work based on assumptions about what I meant.

### Migration immutability

Never modify, rename, renumber, delete, regenerate, or reformat a migration after it has been created. This includes migration SQL and its Drizzle metadata snapshots and journal entries. If a schema change or migration correction is needed, leave existing migration files untouched and add a new forward migration.

### Confirm first

For any task that modifies something (files, sites, code, settings), first list exactly what you will change and what you will leave untouched, then wait for my approval before doing it.

### Testing

Test core behavior, not examples.

- Test each function or feature on its own, over many generated inputs.
- Check invariants (rules that must always hold) and metamorphic properties (change one input, check that the result moves the right way).
- Never tie a test to one specific example, record, date, seed or exact output.
- Every test must fail when the behavior it covers is broken.
- Write a few tests that cover a behavior, not many that each cover one case.

Test core mechanics, not scenarios. Test each mechanic in isolation with invariants (rules that always hold) and metamorphic properties (change one input, check the direction of the result) over generated inputs. Never assert on one named scenario, date, seed or exact outcome. Every test must fail when its mechanic is broken.
