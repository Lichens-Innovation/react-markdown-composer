---
name: update-dependencies
description: Upgrade this library's npm dependencies safely, or fix reported CVEs. Covers bun audit fix for in-range fixes, ncu dry-run with minor/patch only, grouped packages, the patch-package patches, how much consumers are exposed (dependencies are external in dist), the CI-mirroring verification, CVE baseline pruning, and commit type vs semantic-release. Use when the user asks to update/upgrade/bump dependencies, check outdated packages, run ncu, or fix a vulnerability, or when they paste a scanner/audit report (CVE or GHSA ids, "Vulnerabilities (n)", Dependabot/Snyk/Trivy output).
---

Upgrades every minor/patch-bumpable dependency in one pass, skips majors, then proves nothing broke before reporting. Never bump a major in this flow. Log it for a separate, deliberate pass.

**User pasted a CVE/scanner report or asked to fix a vulnerability only?** Go straight to [`cve-triage.md`](cve-triage.md). Come back here only if they also want a general update.

## Context that shapes every decision

- **Published library, not an app.** `vite.config.mts` marks every `dependencies` and `peerDependencies` package as external, so `dist/` ships none of their code. Consumers resolve their own tree. `bun.lock` and `overrides` only affect this repo's dev/test/build/playground. A package.json `dependencies` change is the only thing consumers see.
- **Exact pins.** `.npmrc` sets `save-exact=true`, and `lint:package` enforces it. No `^`/`~` in `dependencies`/`devDependencies`. `peerDependencies` stay ranges (`antd >=6`, `react >=18`). Never touch them in this flow.
- **Lockfile format.** `packageManager` and CI (`create-release.yml`, `bun-version`) pin bun 1.4.0, and CI runs `bun install --frozen-lockfile`. A newer local bun can rewrite `bun.lock` to `lockfileVersion: 2` when many entries re-resolve. Guard: `git diff bun.lock | grep lockfileVersion` must be empty. Bumping bun means changing `packageManager` and the CI `bun-version` together, as its own change.
- **Releases.** semantic-release on `main`: `feat` → minor, `fix`/`perf` → patch, `chore` → nothing. See step 6 for picking the type.
- **Renovate** is enabled (`renovate.json`). Before a manual pass, check open bot PRs (`gh pr list --search "author:app/renovate"`). Don't duplicate them. Tell the user which ones already cover what.

## 0. Pre-flight

On the untouched tree:

```bash
bun run security:check >/tmp/security-before.txt 2>&1; echo $?
bun audit fix --dry-run >/tmp/audit-fix-before.txt 2>&1
bun run build >/dev/null 2>&1 && cp -R dist /tmp/dist-before
```

- `security:check` non-zero → there are *pre-existing* findings. Fix them with [`cve-triage.md`](cve-triage.md) in their own commit first, or ask the user. Otherwise the pre-commit hook blocks the upgrade commit on findings it didn't cause.
- `audit-fix-before.txt` lists in-range CVE fixes that cost nothing. Apply them in that CVE commit too.
- `/tmp/dist-before` is the public-API baseline for step 3.

Run `bun audit fix` **before** any package.json edit. Once package.json differs from the lock it refuses with `bun.lock does not match package.json` until `bun install`.

Done when: pre-existing findings are fixed or the user decided, and the dist baseline exists.

## 1. Classify

```bash
bunx npm-check-updates
```

Sort each entry into a set. "Leftmost segment" means the leftmost **non-zero** segment, so `0.x` minors count as majors.

- **Safe**: leftmost segment unchanged.
- **Major**: leftmost segment changed. Skip.
- **Excluded**: listed below. Skip with a reason.

Move these together. "Identical version" groups are all-or-nothing. In "same pass" groups, a member with a major is skipped on its own while the rest still get their minor/patch (for example `eslint-plugin-unicorn` major skipped, the rest of the ESLint family bumped):

| Group | Rule |
| --- | --- |
| `@milkdown/crepe`, `@milkdown/kit`, `@milkdown/react` | identical version |
| `codemirror`, `@codemirror/*` | same pass |
| `eslint`, `@eslint/js`, `typescript-eslint`, `eslint-plugin-*` | same pass. `typescript-eslint` must support the `typescript` version |
| `vitest`, `@vitest/coverage-v8` | identical version |
| `react`, `react-dom`, `@types/react`, `@types/react-dom` | devDeps only. Peer ranges untouched |
| `vite`, `@vitejs/plugin-react`, `unplugin-dts` | same pass |
| `semantic-release`, `@semantic-release/*` | same pass |
| `commitlint`, `@commitlint/config-conventional` | identical version |

Excluded or special:

- **`@types/node`**: its major must match `engines.node`. A minor ahead of `engines.node` lets types accept Node APIs the declared runtime may lack. Bump it, but report the gap and suggest aligning `engines.node` (CI runs Node 26.13.1).
- **`@lichens-innovation/eslint-plugin-coding-guide`**: bump it, then run `bun run lint:ci`.
  - New **errors** that need source refactors (history: #8, #9, #10) → revert the bump and do it in its own PR.
  - Only "Unused eslint-disable directive" **warnings** → the rule got smarter. Run `bunx eslint --fix <files>` on those files only, then `bunx prettier --write <files>`. Confirm the diff only deletes the directive lines. Tell the user to restart the IDE ESLint server (VS Code: "ESLint: Restart ESLint Server"). Until they do, it keeps the old plugin in memory and flags the lines that lost their directive (for example, max-params-project's "Maximum allowed is 1" is 2.1 behaviour; 2.2.0 raised the default to 3).
- **`@lichens-innovation/ts-common`** (runtime): go to the latest within its major.
- **Prereleases** (`@uiw/react-json-view` `2.0.0-alpha.x`): ncu ignores them. Check `npm view <pkg> dist-tags`. Moving alpha → newer alpha, or alpha → stable, is a user decision.
- **Patched packages** (`patches/*.patch`, applied by `patch-package` in `prepare`): currently `braces@3.0.3` (transitive) and `eslint-plugin-react@7.37.5`. A version change orphans the patch. Exclude them. Before re-creating a patch, check whether upstream fixed what it patches. If so, delete the patch instead.
- **`bun` / `packageManager`**: skip by default. When the user asks for it, bump `packageManager` and `bun-version` in `.github/workflows/create-release.yml` together, then run `bun install`. Confirm `lockfileVersion` is unchanged and `bun install --frozen-lockfile` passes.
- **Stale version pins in config**: `eslint.config.js` hard-codes `settings.react.version`. Keep it equal to the `react` devDependency.

Done when: every ncu entry is in Safe, Major, or Excluded.

**User asks for a major anyway?** Apply it in the same pass when it's dev-only (build, test, lint). Runtime `dependencies` majors stay in their own PR, because they are a semver decision for this library.

1. Check that the new version's peers and engines fit: `npm view <pkg>@<ver> engines peerDependencies --json` (Node from `engines.node`/CI, eslint, vite, typescript).
2. Bump the whole identical-version group (for example `vitest` with `@vitest/coverage-v8`).
3. Run the full step 3. For `vitest`, also confirm that `coverage/coverage-final.json` is still written (`test:crap` reads it) and that the pre-push command works: `bun run test -- --run --changed HEAD`.

## 2. Apply

```bash
bunx npm-check-updates -u -x '/^(<major-and-excluded-pkgs>)$/'
bun install
```

Listing exclusions keeps the command idempotent, so a rerun after a partial failure is safe.

Then remove stale `overrides`. For each entry, check whether the parent's own range now resolves to a fixed version (`bun why <pkg>` shows `requires …`). If it does, delete the override, run `bun install`, and confirm with `bun audit`.

Done when: `bun install` exits 0, `git diff package.json` has no range prefixes, and `lockfileVersion` is unchanged.

## 3. Verify

Mirror CI and the git hooks. Run in order and stop on the first failure:

```bash
for s in typecheck lint:ci lint format:check lint:package lint:unused test:coverage build security:check; do
  bun run $s >/tmp/verify-$s.txt 2>&1; echo "$s => $?"
done
bunx tsc --noEmit -p tsconfig.node.json   # scripts/ + vite configs; `typecheck` skips them
bun install --frozen-lockfile             # what CI runs
diff -r /tmp/dist-before dist --exclude='*.map' -q; diff /tmp/dist-before/index.d.ts dist/index.d.ts
```

- Read each exit code from its own file. zsh has no `PIPESTATUS`, and piping into `tail` hides failures. The RTK hook rewrites some output: use `rtk proxy <cmd>` when you need it raw.
- **Failure also on `main`?** Then it's pre-existing. Report it and don't fix it in a deps pass. Check with `git stash push -u -m verify && bun run <s>; git stash pop`.
- **`dist` diff**: `.d.ts` changes mean the public API moved. Report them. JS changes in `dist/index.js` are expected only if build tooling (vite, rolldown, plugin-react) changed.
- `prettier` bumped → run `bun run format`, then confirm the diff touches only the flagged files.
- `knip` / `habit-hooks` bumped → new findings may come from detector changes. Verify each before deleting anything.
- `security:check` red → [`cve-triage.md`](cve-triage.md). Never baseline a finding just to get a pass.
- Trivial break (type signature, import path) → fix and continue. Real API break → stop and report. Never downgrade unilaterally.

Done when: everything exits 0, apart from failures shown to be pre-existing on `main`.

## 4. Shrink the CVE baseline

`--ratchet` never prunes fixed entries. A stale entry would silently accept the advisory if it came back. After a green `security:check`:

```bash
bun run security:baseline:refresh
```

It prints `Removed` (fixed) and `Added` (newly accepted) per `name@version advisoryId`, prettier-formats the file, and keeps the old file when only `createdAt` changed.

- `Added` non-empty → these findings are below the `high` gate, or the user accepted them. List each one in the report.
- Rerun `bun run security:check`. It must exit 0.

Undo: `git checkout .cve-lite/baseline.json`.

## 5. Report

- Pre-flight findings and how each was handled.
- Upgraded packages (from → to), split into `dependencies` (consumer-visible) and devDependencies.
- Skipped: majors ranked by risk, excluded packages with the reason, prereleases.
- Overrides removed, and baseline entries removed or added.
- Verification results, pre-existing failures, `dist` API diff.

Rank majors by risk, from lowest to highest:

1. Tooling-only devDeps: commitlint, husky, lint-staged, rimraf, knip, jscpd, npm-package-json-lint, semantic-release family.
2. Lint, type, and build toolchain: eslint family, prettier, typescript, vite family, vitest family.
3. Runtime `dependencies` imported in `src/`: milkdown trio, codemirror family, `handlebars`, `date-fns`, `@uiw/react-json-view`, `ts-common`. These are consumer-visible, so a major here is a semver decision for this library too.

Back the ranking with import counts: `grep -rl "from \"<pkg>" src | wc -l`.

## 6. Commit (only if the user asks)

Branch first if on `main`. Pre-commit runs typecheck, lint-staged, habit-hooks, and `security:check` when `package.json`/`bun.lock` are staged. Pre-push runs related tests. Never use `--no-verify`.

Pick the type by what consumers get:

- Only `bun.lock`, devDependencies, overrides, or the baseline changed → `chore(deps): …`. No release, and correctly so, because the published package is identical.
- A `dependencies` version changed → `fix(deps): …`. This cuts a patch release so consumers get the new floor. Use `feat` only if the library's own API changed.

Commit `package.json`, `bun.lock`, and `.cve-lite/baseline.json` together.

## Seeing every CVE

| Command | Baseline | Fails on | Use |
| --- | --- | --- | --- |
| `bun run security:check` | applied | new high/critical | gate (pre-commit) |
| `bun run security:check:all` (`bun audit`) | none | any finding | full picture |
| `bun audit --prod` | none | any finding | runtime tree only (what consumers install) |
| `bun audit fix --dry-run` | none | n/a | in-range fixes available now |
