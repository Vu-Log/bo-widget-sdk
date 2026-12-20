# bo-widget-sdk

SDK, tooling and templates to build Vulog back office (BO) widgets.

A BO widget is a page added to the Vulog back office menu, delivered either as a Web Component or in an iframe. The widgets run in both Vulog back offices: the React back office and BO V2, the light shell whose every menu entry is a widget (see [The BO V2 back office](docs/guide/back-office-v2.md) in the documentation). This monorepo holds the npm packages, published under the `@vulog` scope, that help you build, test and package one.

## Packages

| Package                                                 | Description                                                                               | Status |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------ |
| [`@vulog/bo-widget-sdk`](packages/bo-widget-sdk/)       | Framework-agnostic client of the widget protocol                                          | `0.x`  |
| [`@vulog/bo-widget-vite`](packages/bo-widget-vite/)     | Vite plugin: `widget.json`, bundle layout, fake back office in dev                        | `0.x`  |
| [`@vulog/bo-widget-react`](packages/bo-widget-react/)   | React bindings: Web Component wrapper (Shadow DOM, MUI), iframe entry, hooks              | `0.x`  |
| [`@vulog/bo-widget-cli`](packages/bo-widget-cli/)       | `bo-widget` command: validate and pack the zip to publish, dev with a token               | `0.x`  |
| [`@vulog/create-bo-widget`](packages/create-bo-widget/) | `npm create @vulog/bo-widget`: project templates (React + MUI, Svelte, Vue, Lit, vanilla) | `0.x`  |

Start a widget with `npm create @vulog/bo-widget <widget-id>`, then follow the [documentation](https://vu-log.github.io/bo-widget-sdk/) (sources in [`docs/`](docs/), `npm run docs:dev` to preview it).

## AI coding agents

- Every generated widget project has an `AGENTS.md` (read by most coding agents) and a `CLAUDE.md` that imports it. `@vulog/bo-widget-sdk` ships its own [`AGENTS.md`](packages/bo-widget-sdk/AGENTS.md): the protocol contract, versioned with the installed SDK.
- [`plugins/bo-widget/`](plugins/bo-widget/) holds two skills in the Agent Skills format (`SKILL.md`): `bo-widget` (build, test and publish a widget) and `aima-api` (the Vulog admin API endpoints a widget can call with `authFetch`). Install them in Claude Code with `/plugin marketplace add Vu-Log/bo-widget-sdk` then `/plugin install bo-widget@bo-widget-sdk`, or in another agent with `npx skills add Vu-Log/bo-widget-sdk`.
- `aima-api` is generated from the public Vulog API reference by [`scripts/aima-api/`](scripts/aima-api/) (`npm run aima-api:generate`). The `aima-api-sync` workflow regenerates it every Monday and opens a pull request when it changed: edit the template or the configuration of the generator, never the generated files.
- The documentation site also publishes `llms.txt` and `llms-full.txt`.

## Requirements

- Node.js 22 (≥ 22.13), 24 or 26+ (`engines`, required by the dev tooling). CI and [`.nvmrc`](.nvmrc) use Node 24. The published packages run in the browser and have no Node.js requirement.
- npm (workspaces). Do not use another package manager: `package-lock.json` is the lockfile.

## Getting started

```bash
npm install
npm run build
npm test
```

## Scripts

| Script                      | What it does                                                                                                                                                                                                                                                                                                                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `npm run build`             | Builds every package (`tsc`, ESM output in `packages/*/dist`)                                                                                                                                                                                                                                                                                                                                                |
| `npm run typecheck`         | Type-checks sources, tests and Vitest configs without emitting                                                                                                                                                                                                                                                                                                                                               |
| `npm test`                  | Runs the Vitest suites of every package                                                                                                                                                                                                                                                                                                                                                                      |
| `npm run test:coverage`     | Same, with a v8 coverage report in `coverage/`; fails under 80 %                                                                                                                                                                                                                                                                                                                                             |
| `npm run check:package`     | Checks each built package as published: `publint`, `attw` (types), import of `dist`                                                                                                                                                                                                                                                                                                                          |
| `npm run lint`              | ESLint (typescript-eslint, strict)                                                                                                                                                                                                                                                                                                                                                                           |
| `npm run format`            | Formats the repository with Prettier (`format:check` only checks it)                                                                                                                                                                                                                                                                                                                                         |
| `npm run docs:dev`          | Serves the documentation site (`docs/`, VitePress) with live reload; `docs:build` builds it into `docs/.vitepress/dist` and fails on a dead link                                                                                                                                                                                                                                                             |
| `npm run aima-api:generate` | Regenerates the `aima-api` skill (`plugins/bo-widget/skills/aima-api`) from the public Vulog API reference                                                                                                                                                                                                                                                                                                   |
| `npm run changeset`         | Describes a change for the next release (see below)                                                                                                                                                                                                                                                                                                                                                          |
| `npm run version-packages`  | Applies the pending changesets (versions, changelogs), then raises the `@vulog/*` dependencies of the templates to the new versions; the release workflow runs it                                                                                                                                                                                                                                            |
| `npm run release:next:dry`  | Simulates a `next` publication: snapshot version, build, `npm publish --dry-run` of the snapshot packages and `npm pack --dry-run` of the others (already published, npm refuses them even in dry-run). It bumps `package.json` versions, writes `CHANGELOG.md` and deletes the pending changesets: run it on a throwaway copy or in CI only. It fails when no changeset is pending, or in pre-release mode. |

## Adding a package

1. Create `packages/<name>/` with a `package.json` named `@vulog/<name>`, `"type": "module"`, an `exports` map, `"files": ["dist", "src", "!src/**/*.test.ts"]` and `publishConfig.access: public`. Use [`packages/bo-widget-sdk`](packages/bo-widget-sdk/) as the reference.
2. Add `tsconfig.json`, `tsconfig.build.json`, `vitest.config.ts`, `README.md` and `LICENSE`, copied from that package (npm only packs the files of the package directory).
3. Define the `build` and `check:package` scripts: the root scripts run them in every package and fail if one is missing. They run in the order of `workspaces` in the root `package.json`, then alphabetically: a package that others build against (such as `bo-widget-sdk`) is listed first, so that its `dist` exists when they are built.
4. Colocate tests with the code: `feature.ts` → `feature.test.ts`.

## Contributing a change

Every change that affects a published package needs a changeset:

```bash
npm run changeset
```

Pick the packages and the semver bump, then write a one-line summary for the users of the package. Commit the generated `.changeset/*.md` file with your change. The `CHANGELOG.md` of each package is generated from these files by the Version Packages pull request (see below): do not edit it by hand.

The CI (`.github/workflows/ci.yml`) runs on every pull request and push to `main`: format check, lint, typecheck, tests with coverage, build, package check, then a publication dry-run on the `next` tag. Without a pending changeset, or in pre-release mode, the dry-run only packs the current versions.

## Releasing

Releases are automated by [changesets](https://changesets.dev) in `.github/workflows/release.yml`, on every push to `main`:

1. A first job, without any write permission, runs the format check, lint, typecheck, tests with coverage, the build and the package check (`check:package`), and keeps the built `dist` folders.
2. A second job, the only one allowed to publish, installs the changesets CLI without running any install script. While changesets are pending, it opens or updates a **Version Packages** pull request (version bumps and changelogs).
3. Merging that pull request publishes the `dist` built by the first job to npm under the `latest` tag (or `next`, see below), with provenance, and creates the GitHub releases.

`npm run version-packages` raises the `@vulog/*` floors of the templates to the new versions. The templates ship in `@vulog/create-bo-widget`: if their floors change while that package has no changeset, the script fails and the Version Packages pull request is not updated, so add a changeset for it.

The publishing job never runs the code of the dependencies (install scripts, tests, build): a compromised dependency cannot use its OpenID Connect token.

The workflow is skipped while the repository is private.

Publication uses [npm trusted publishing](https://docs.npmjs.com/trusted-publishers): npm authenticates the workflow through OpenID Connect, so no npm token is stored in the repository.

### Repository setup

- On npmjs, for every published package: Settings > Trusted Publisher > GitHub Actions, with `Vu-Log` / `bo-widget-sdk`, the `release.yml` workflow and `npm publish` allowed.
- `RELEASE_GITHUB_TOKEN` secret: a fine-grained personal access token (contents and pull requests: write). Pull requests opened with the default token do not trigger CI, so without it the Version Packages pull request is not checked (the workflow then logs a warning).
- Settings > Actions > General: allow GitHub Actions to create and approve pull requests (needed when `RELEASE_GITHUB_TOKEN` is not set).
- Protect `main`: pull request required, with the `Lint, test and build` and `Publish dry-run (next)` checks.

### Pre-releases on `next`

```bash
npx changeset pre enter next   # following versions are x.y.z-next.N, published under the `next` tag
# merge pull requests with their changesets as usual
npx changeset pre exit         # back to stable releases
```

Commit `.changeset/pre.json` (and later `.changeset/pre/`). `pre exit` marks the pre-release mode as ending: the next Version Packages pull request removes these files and releases stable versions. Once they are published, point the `next` tag to them too (`npm dist-tag add @vulog/<package>@<version> next`, with an npm login), so `@next` never installs an older version.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for issues and pull requests, and [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

[MIT](LICENSE) © Vulog
