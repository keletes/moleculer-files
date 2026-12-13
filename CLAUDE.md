# moleculer-files

`moleculer-files`: Moleculer mixin that exposes file streams (`find`, `count`, `list`, `save`, `get`, `update`, `remove` actions) over a pluggable storage driver. Drivers live in separate repos: `moleculer-files-gridfs`, `moleculer-files-s3` (used by the fleet) and `moleculer-files-filesystem` (not used, not modernised). Design and usage are in `README.md`.

## Shape of this repo (like `@keletes/moleculer-db-adapter-mongo`)

- **Published to GitHub Packages as `@keletes/moleculer-files`** (https://npm.pkg.github.com). Consumers depend on `"@keletes/moleculer-files": "^X.Y.Z"` and import `@keletes/moleculer-files` directly (no alias of the old name).
- **`dist/` is built by the release only** (`@semantic-release/exec` runs `yarn build` before publish) and ships in the package. It is gitignored: never commit it.
- `yarn.lock` is committed (CI installs with `--frozen-lockfile`). `moleculer` is a peer dependency.
- **DRY:** reuse or extend an existing helper, component or pattern of this repo before writing a new block; extract a shared one rather than copying a block a second time; when deduplicating a delicate path, write tests that pin its current behaviour first. Every behaviour change ships with tests that would fail without it.

## Commands

```
yarn verify   # typecheck + lint
yarn test     # jest; in-memory storage driver, no external infrastructure
yarn build    # tsc -> dist/
```

CI (`verify.yml`): `verify` (typecheck, lint, build, audit) and `test` are the required checks on `master`. Dependabot (`.github/dependabot.yml`) is security-only (limit 0), grouped into one PR per ecosystem (minor and patch; majors separate), with titles `fix(deps)`/`chore(deps)`.

## Gotchas

- `findFiles({ prefix, filter }, { stat, concurrency })` and `removeFiles(ids, { concurrency })` are mixin methods, not actions: `findFiles` is one `find` (entries mapped to `{ id, filename, size }`), plus a bounded `stat` per file only with `stat: true`; `removeFiles` is one `removeMany` when the driver has it, else bounded `removeById`. They use the raw `idField` value of the listed entries as the id, so a driver must list entries whose id is what its `stat`/`removeById` take.

- Moleculer merges the service schema when it creates the service, so `service.adapter` is a copy of the instance in the schema: in tests reach the driver through the service, not through the instance you passed.
- The mixin's `this` type is `FilesService`; drivers implement `AdapterSchema` (exported), `init` and `connect` are required.

## Releases: trunk-based, Conventional Commits

**Every PR title must follow [Conventional Commits](https://www.conventionalcommits.org/)** (`.github/workflows/pr-title.yml`). Squash-merge uses the PR title as the `master` commit message, which `tag.yml` feeds to `semantic-release`:

| Prefix | Effect |
|---|---|
| `fix:` | patch |
| `feat:` | minor |
| `feat!:` or `BREAKING CHANGE:` footer | major |
| `chore:`, `docs:`, `style:`, `refactor:`, `perf:`, `test:`, `ci:`, `build:` | no release |

On a release, semantic-release builds `dist/`, publishes `@keletes/moleculer-files` to GitHub Packages, tags `vX.Y.Z` and publishes a GitHub Release. No release commit is pushed back; `package.json` `version` is the placeholder `0.0.0-development`. **Never bump the version or push a `v*` tag by hand.**

`tag.yml` creates the tag and release with the GitHub App token (org secrets `DEPLOY_APP_ID`, `DEPLOY_APP_PRIVATE_KEY`; the app must be installed on this repo) and publishes with the job's `GITHUB_TOKEN` (`packages: write`). Node 22 is required for `yarn install`.

## Branching: check merge status first

*Always* check whether the current branch has already been merged into `master` before starting work: `git fetch origin`, `git branch -r --merged origin/master`, `git cherry origin/master`, and (squash merges) `gh pr list --head <branch> --state merged`. If merged, branch from an up-to-date `origin/master`. Every change goes through a feature branch and PR; `master` is protected. After a PR merges, check `master` out and fast-forward it before starting anything else.
