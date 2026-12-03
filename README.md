# react-markdown-composer

Reusable React component for composing markdown.

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-blue.svg?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-26-green.svg?style=flat-square&logo=node.js)](https://nodejs.org/)
[![Vitest](https://img.shields.io/badge/Vitest-4.1-6E9F18.svg?style=flat-square&logo=vitest)](https://vitest.dev/)
[![Bun](https://img.shields.io/badge/Bun-1.4+-000000.svg?style=flat-square&logo=bun)](https://bun.sh/)

- [react-markdown-composer](#react-markdown-composer)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Development](#development)
  - [All Scripts](#all-scripts)
  - [Dependency patches](#dependency-patches)
  - [Project coding guidelines](#project-coding-guidelines)
  - [Contributions](#contributions)
  - [Library semantic versioning](#library-semantic-versioning)
  - [License](#license)
  - [References](#references)

## Installation

```bash
bun add @lichens-innovation/react-markdown-composer
```

Peer dependencies (install in the host app): `antd`, `react`, `react-dom`.

## Usage

```tsx
import { useState } from "react";
import { MarkdownComposer } from "@lichens-innovation/react-markdown-composer";

const MyComposerDialogBody = ({ inputData }) => {
  const [markdown, setMarkdown] = useState("markdown template with {{some expressions}} ");

  return (
    <MarkdownComposer
      inputData={inputData}
      markdown={markdown}
      onMarkdownChange={setMarkdown}
    />
  );
};
```

![MarkdownComposer demo](docs/images/demo-01.png)

## Development

Install [Bun](https://bun.sh/docs/installation) 1.4+ (see `packageManager` in `package.json`) and [uv](https://docs.astral.sh/uv/) (Python 3.11+, for local lint coaching), then:

```bash
bun install
```

`bun install` also installs [habit-hooks](https://github.com/habit-hooks/habit-hooks) automatically. If `uv` is not installed, install succeeds anyway — install `uv` and re-run `bun install`, or run `uv tool install "habit-hooks[typescript]"` manually.

```bash
bun start
```

Starts the Vite playground on http://localhost:3000 and opens `MarkdownComposer`.

## All Scripts

| Command                 | Description                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| `bun prepare`           | Installs husky git hooks, applies patch-package patches, installs habit-hooks (runs on `bun install`) |
| `bun habit:install`     | Installs habit-hooks for local lint coaching (runs via `prepare` on `bun install`; skipped in CI)   |
| `bun clean:node`        | Removes node_modules directories and bun.lock file                                                  |
| `bun start`             | Starts the Vite playground (MarkdownComposer)                                                       |
| `bun generate:version`  | Writes version constants from package.json (optional local helper)                                  |
| `bun typecheck`         | Checks TypeScript types without emitting files                                                      |
| `bun lint`              | Runs [habit-hooks](https://github.com/habit-hooks/habit-hooks) — linter findings as coaching guides |
| `bun lint:ci`           | Runs ESLint to check code quality                                                                   |
| `bun lint:fix`          | Runs ESLint with `--fix`                                                                            |
| `bun lint:package`      | Lints `package.json` via npm-package-json-lint                                                      |
| `bun lint:unused`       | Finds unused files, exports, and dependencies (via knip)                                            |
| `bun format`            | Formats all files using Prettier according to .prettierrc rules                                     |
| `bun format:check`      | Checks if files are formatted according to Prettier rules                                           |
| `bun security:check`    | Audits all deps for new CVEs vs baseline, fails on high severity (`cve-lite-cli`)                   |
| `bun security:check:all` | Lists every CVE, ignoring `.cve-lite/baseline.json` (`bun audit`, fails on any finding) |
| `bun habit:hooks`       | Runs habit-hooks against the `main` branch (`habit-hooks --branch main`)                            |
| `bun habit:snoozed`     | Lists the currently snoozed habit-hooks findings (`.habit-hooks/snooze.json`)                       |
| `bun build`             | Cleans `dist`, then Vite library build (`src/index.ts` → `dist/`)                                   |
| `bun test`              | Runs tests using Vitest                                                                             |
| `bun test:coverage`     | Runs tests with a Vitest coverage report                                                            |
| `bun test:crap`         | Runs tests with coverage, then generates a CRAP score report (`crap-report/`)                       |

## Dependency patches

Patches in `patches/` are applied on install by [patch-package](https://github.com/ds300/patch-package) (`prepare`).

| Package                      | Why                                                                                                                                                                                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `braces@3.0.3`               | [CVE-2026-93687](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm) (stack-overflow DoS), no fixed release yet ([braces#70](https://github.com/micromatch/braces/issues/70)). Patch backports [braces#88](https://github.com/micromatch/braces/pull/88). |
| `eslint-plugin-react@7.37.5` | ESLint 10 compatibility (`context.getFilename()` removed). Remove when upstream supports ESLint 10.                                                                                                                                                       |

`cve-lite-cli` matches by version only, so patched findings stay accepted in `.cve-lite/baseline.json` (`security:check` runs with `--ratchet`). Once a fixed release ships: upgrade, delete the patch and its baseline entry. The baseline also accepts findings with no in-range fix (e.g. `pacote` / `sigstore` bundled inside `npm` via `semantic-release`, fixed only by `semantic-release@25`).

## Project coding guidelines

Adhering to established coding guidelines is essential for developing efficient, maintainable, and scalable software. These guidelines promote consistency across codebases, making it easier for teams to collaborate and for new developers to understand existing code. By following standardized patterns, such as those outlined in the [Coding guidelines](https://github.com/amwebexpert/chrome-extensions-collection/blob/master/packages/coding-guide-helper/public/markdowns/table-of-content.md), developers can reduce errors and enhance code readability.

- [Coding guidelines](https://github.com/amwebexpert/chrome-extensions-collection/blob/master/packages/coding-guide-helper/public/markdowns/table-of-content.md)

## Contributions

Contributions to the project are made by improving the current codebase and then creating a Pull Request. When the PR is merged into `main`, the CI pipeline runs automatically. [semantic-release](https://semantic-release.gitbook.io/) determines the next version from conventional commit messages, updates `CHANGELOG.md` and `package.json`, and publishes the new version — no manual version bump required.

## Library semantic versioning

Versioning is automated by [semantic-release](https://semantic-release.gitbook.io/) using [Conventional Commits](https://www.conventionalcommits.org/). The release type is derived from commit message prefixes:

| Commit prefix                 | Release type                                    |
| ----------------------------- | ----------------------------------------------- |
| `fix:`                        | `PATCH` — backward-compatible bug fix           |
| `feat:`                       | `MINOR` — new backward-compatible functionality |
| `feat!:` / `BREAKING CHANGE:` | `MAJOR` — incompatible API change               |

Follow [Semantic Versioning](https://semver.org/#summary) (`MAJOR.MINOR.PATCH`) when writing commit messages — the tooling takes care of the rest. Commitlint requires a **scope** (e.g. `feat(composer): add toolbar`).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## References

- [habit-hooks](https://habit-hooks.com/)
