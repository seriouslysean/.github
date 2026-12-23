# Repo standards

How repositories here are named, set up and kept tidy. This is the playbook: every repo follows it by default, and a repo leaves it only through a line under [Exceptions](#exceptions).

## Names

Follow any naming rules required by GitHub or the course, site or package you use. Otherwise:

- Use lowercase words with hyphens.
- End website names with `-site`: `splitleaf-site`.
- Start demos, examples and lessons with `learn-`: `learn-vue-3-usefetch`.

Name the local clone folder after the repo.

## Descriptions and topics

- **Description:** one short, factual sentence: "A/An <thing> for <purpose>." Framework names go in topics.
- **Topics:** 3–6 common, lowercase topics for the language, framework, platform or subject.

## Issues and pull requests

- Title commits and pull requests `type(scope): summary`. The scope is optional.
- Types:

  | Type | For |
  |---|---|
  | `feat` | new behavior |
  | `fix` | a bug |
  | `refactor` | same behavior, reshaped or faster |
  | `docs` | docs only |
  | `chore` | everything else: dependencies, build, CI, tests only, settings, lint |

  These are a subset of the Conventional Commits types (commitlint's `config-conventional`). Use a scope to tell kinds of `chore` apart, like `chore(deps)` or `chore(ci)`.
- Branch from `main` as `<issue>-<slug>`, or `<type>/<slug>` when there's no issue.
- File an issue for work that waits, needs a decision or a plan, or was tried or proposed and turned down. Work you start now goes straight to a pull request, and the template's issue line says so, like `No issue: started right away`. An outside contributor opens one first for a new feature, because that needs the owner's decision ([CONTRIBUTING.md](../CONTRIBUTING.md)).
- The pull request's "Why" is the lasting record: the need, and what was ruled out. The squash merge puts it in the history.
- Use the issue and PR templates.
- Repos on GitHub, public or private, track issues in GitHub Issues. Cairn trackers are only for repos that live on this machine with no GitHub remote. Revisit once Cairn can sync with GitHub.
- Agents using `gh`: fill out the template and pass the completed file with `--body-file`.

## Labels

Use only GitHub's default labels and labels added by Dependabot.

## Docs

- Keep a short root `README.md`: what it is, how to start and links to `docs/`.
- Put other docs in `docs/`, with a lowercase `d`, wherever tools support it.
- Keep `LICENSE` (if the repo has one), `AGENTS.md` and `CLAUDE.md` at the root. Other files belong there only when tools require it.
- Keep code-folder READMEs with their code.
- The root `README.md` has one sentence on what it is, a "Get started" block (install and the check command), links into `docs/` with a line on each, and a license line last if the repo has a license. No copied tables or counts that go stale. Keep it short; past about 60 lines, look for what can move to `docs/`.
- Track work in GitHub Issues, not Markdown backlogs or idea files. A plan file for a build in progress says when it gets deleted.
- Keep one home for release notes: GitHub release notes by default, or `docs/changelog.md` with `## X.Y.Z - YYYY-MM-DD` headings. Say which in `docs/` or `AGENTS.md`. Apps and sites don't need one.
- A repo uses the shared contributing guide, security policy and templates unless it needs its own. A local copy says only what is different and why, and never contradicts squash merging.

## Commands

- Every repo with code has one check command: an executable `scripts/check` with no file extension. It runs everything CI runs, prints one short `ok` or `FAIL` line per step, shows full output only for failures, and exits nonzero if any step failed.
- Each of those lines ends with the seconds the step took, like `ok   test (42 s)`, and a check that runs test files itself prints the seconds for each file, so a slow or growing step shows in every run's output. A check that doesn't print them yet adds them the next time its `scripts/check` changes.
- In Node repos, `scripts/check` calls the package.json scripts. Use these names where the repo has the job: `dev`, `build`, `lint`, `lint:fix`, `format`, `format:check`, `typecheck`, `test`, `test:e2e`. Never `type-check`.
- Install with `npm ci`, never `npm install`. OpenClaw plugin repos use `npm ci --ignore-scripts`.
- Keep scripts in lowercase `scripts/`. Don't add a second task runner. An existing Makefile or justfile calls `scripts/check`.
- One pre-push hook serves every clone on the owner's machine. That machine's own setup installs it as a configured hook (`hook.<name>` in git's config, git 2.54 or later), which git runs beside whatever hooks a repo has of its own. A repo names nothing on that machine. When a pushed commit has a `scripts/check`, the hook refuses the push if that commit isn't the checked-out `HEAD` or the tree has uncommitted changes, then runs `scripts/check` in that working tree, with the packages installed there. Files git ignores in the clone can change the result, so CI's clean checkout has the last word; `git clean -Xn` lists them. That run is the check before the push: don't run the full check by hand just before it, and never skip it.
- A repo whose CI runs `scripts/check`, or each of its steps, carries no `.githooks/pre-push`. One that still has a copy drops it in its next pull request, or its pushes run the check twice. Commit hooks a repo has of its own (`commit-msg`, `pre-commit`) stay in `.githooks/`, and each clone turns them on once with `git config core.hooksPath .githooks` or the repo's bootstrap script.
- An app whose CI doesn't build it, like an iOS app built only on a Mac, keeps its own `.githooks/pre-push` that runs `scripts/check`, and its bootstrap script sets `core.hooksPath`: nothing else would build the app for someone without the owner's machine. On that machine, the clone turns the shared hook off with `git config hook.runewright-check.enabled false`, so the check runs once. Today that is so-sketchy, tap-tap-baby and yesteryear.
- Without either hook, on another machine or in a container, run `scripts/check` before pushing.
- `scripts/check` has two routes at most: a push whose changed files are all Markdown may skip slow steps, and every other push runs everything. One more skip is allowed, off CI only: a suite with its own toolchain, named in `scripts/check`, that a local push can't affect, as long as CI runs it on every run that isn't docs-only. No other path routes; each one is a claim that some files can't break some tests, and nothing checks it. An empty, unknown or failed diff runs everything, and Markdown that a check reads (generated from, linted, or loaded at run time) is not doc-only. The portable part CI runs in an Xcode app (below) is CI's subset, not a route.
- Every test the full check needs runs: a missing tool or test prerequisite fails the check, never warns and passes, and a test never skips itself because a dependency is absent. Provision test dependencies (venvs, binaries, local fixtures), not live services. A suite that truly can't run on every push is named in `scripts/check` as a separate opt-in, not skipped silently.
- `scripts/check` runs every test suite the repo has: every package's tests, and in an Xcode app every test target `xcodebuild -list` shows. The pull request that adds a suite adds it to `scripts/check`.
- A pull request that changes `scripts/check` proves each changed step can fail: make a change that breaks it, run `scripts/check`, expect a nonzero exit naming that step, then undo the change.
- Xcode apps: `scripts/check` is the full local check, macOS build and tests included. CI runs a named portable part of it on Linux, like `scripts/check --portable`.

## Agent instructions

- `AGENTS.md` at the root is the one source of agent instructions. `CLAUDE.md` starts with `@AGENTS.md` and may add lines only Claude needs, never a copy of `AGENTS.md` rules. A `CLAUDE.md` symlink changes to the import when the repo is next touched. Other agent files only point to `AGENTS.md`.
- `AGENTS.md` names the install command and the command that must pass before a pull request, and says where things live.
- It links [CONTRIBUTING.md](../CONTRIBUTING.md) instead of copying the branch and pull request steps, and lists only what this repo does differently, with the reason.
- If it tells agents to commit or post, it says which account they act as.
- It holds only what an agent can't learn from the code. No personal names, dated incident notes or emoji headings. Longer reference goes in `docs/`.
- Tools and MCP servers that agents run are pinned to an exact version, never `@latest`.

## Settings for active repos

- **Merging:** squash only. Set the default commit subject to the PR title and the message body to the PR description. Delete branches after merging.
- **Off:** Projects, wiki, merge commits and rebase merging.
- **On:** Issues, auto-merge for public repos and "Always suggest updating pull request branches."
- **Actions:** set the workflow token to read-only by default. Grant extra access through `permissions:` only where needed. Pin actions to full commit SHAs, with versions in comments.
- **Public repo security:** secret scanning, push protection and private vulnerability reporting on.
- **Dependabot:** alerts on, security updates off, with weekly grouped version updates for Actions and supported packages. Security updates stay off because one that can't apply (a parent package pins the vulnerable dependency) fails again on every run. A fix in a minor or patch version arrives with the weekly update once the parent allows it; a major waits for a person, like any major.

## Checks

- Every repo with code has one workflow, `.github/workflows/ci.yml`, named `CI`. Its jobs are `lint`, `typecheck` (typed code), `test` and `build` (anything that ships), plus `e2e` where there are end-to-end tests. A repo whose checks are one script runs it as one job named `test`.
- A job never sets a `name:` that differs from its id. Required checks and other workflows key on these names.
- Jobs call the repo's own scripts instead of repeating tool commands and flags.
- A change to `.github/workflows/` runs each job it changes with [act](https://github.com/nektos/act) on the local Podman before the push, so a step that fails in CI's container fails here first. The Podman machine may be stopped between jobs: start it first (`podman machine start`), or through the host's own wrapper where it has one. Point act at Podman's socket (`DOCKER_HOST=unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')`) and run `act <event> -j <job> --container-architecture linux/arm64 -P ubuntu-latest=catthehacker/ubuntu:runner-latest --container-options '--security-opt label=disable --init' --container-daemon-socket -`.
- Without `--security-opt label=disable`, act's keep-alive command (`tail -f /dev/null`) is denied under the Podman machine's SELinux labels on Ubuntu 26.04 and the job container exits at start. The option turns off SELinux labels for that throwaway container only.
- `runner-latest` runs steps as `runner` with passwordless sudo, as CI's runners do; as root, a test that expects a permission error can't pass. `--init` adds an init that reaps killed children; without it a test that checks a killed process is gone fails. Neither option reaches a job with `container:`.
- Run act from a plain clone. In a linked worktree `.git` is a file that points at a host path, which the container can't follow ([nektos/act#6074](https://github.com/nektos/act/issues/6074)).
- act can't run JavaScript actions inside a job with `container:` ([nektos/act#732](https://github.com/nektos/act/issues/732)), so a step there that only speeds CI up, like `actions/cache`, sets `if: ${{ !env.ACT }}`. A job act can't run, like a macOS job, is named in the pull request with how it was checked instead.
- A green act run doesn't show that a tool exists on the runner. act's image has more tools than the [ARC runner image](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller), which is minimal by design, so a step installs what it calls or uses a setup action.
- A test that passes on macOS and fails only on Linux isn't caught by this check. CI is the gate for it.
- Run on pull requests and on pushes to `main`. Add `workflow_dispatch` when people or other workflows start it by hand, and never remove it without checking what starts it. A job-level `if:` must allow every trigger the workflow has, except in the `automerge` and `deploy-merged` jobs under [Dependabot](#dependabot).
- Set `permissions: contents: read` at the top. A job that needs more asks for it itself.
- Every job sets `timeout-minutes`, based on how long it really takes, with room to spare. Jobs that call a reusable workflow are exempt.
- Pull request runs share a concurrency group per workflow and pull request (`${{ github.workflow }}-${{ github.head_ref }}`) and cancel older runs. Other runs get their own group (`${{ github.run_id }}`), so a run on `main` is never replaced.
- Every `actions/checkout` sets `persist-credentials: false` unless the job pushes.
- Use one Linux runner, `ubuntu-latest`, in every Linux job. A private repo may write it `${{ vars.RUNNER || 'ubuntu-latest' }}` for the self-hosted runner. macOS jobs pin a version, like `macos-15`.
- Use each framework's own tools the way it expects, like `astro check`, `tsc`, SwiftLint, ruff, shellcheck or gofmt.
- Outside JavaScript and TypeScript, each language uses these tools, pinned to a version:

  | Language | Lint and format | Types and analysis |
  |---|---|---|
  | Python | ruff | pyrefly |
  | Go | gofmt -s | go vet, staticcheck |
  | Bash | ShellCheck, shfmt | |
  | Swift | SwiftLint, SwiftFormat | |

  Python installs with uv and commits `uv.lock`.

  The table covers code the repo ships and its tests.

  A repo that already gates on another tool, like mypy, keeps it until it moves over.

  A language with no row here, other than JavaScript and TypeScript, uses its ecosystem's standard lint and test tools, pinned to a version and run by `scripts/check`. `AGENTS.md` or `docs/` names them.
- JavaScript and TypeScript lint with oxlint and format with oxfmt, replacing ESLint and Prettier. Commit `.oxlintrc.json` with `options.denyWarnings: true` and `.oxfmtrc.json`. `format:check` runs in the `lint` job. Keep Prettier only for a file type oxfmt can't format yet, named in `AGENTS.md`.
- TypeScript repos have a `typecheck` script: `tsc --noEmit` in strict mode, or `astro check` plus `tsc -p tsconfig.tests.json --noEmit` in Astro sites.
- Unit tests use Vitest; `node:test` is fine in repos with no dependencies. End-to-end tests use Playwright. A repo with no tests yet has a smoke test: the build works and one file loads.
- Node is 24 or newer. `.nvmrc` pins major.minor (like `24.22`) and patch releases float; `engines.node`, if set, is a `>=` floor on that major. `actions/setup-node` reads `.nvmrc`, sets `check-latest: true` so CI gets patch releases the runner image hasn't cached yet, and caches npm.
- Every runtime version file carries major.minor, never a bare major or an exact patch: `.nvmrc`, `.node-version`, `.python-version`, `.go-version`, the Swift tools version. Nothing updates these files by itself (Dependabot has no ecosystem for them), so move the minor by hand when a new one is out, in every repository on that line together.
- Renaming a workflow: required checks match job names, not workflow names, so only update what listens for the old workflow name (`workflow_run` triggers, docs), in the same pull request.
- Renaming a job that a ruleset requires takes two pull requests, because a required check that stops reporting blocks every pull request with "Waiting for status to be reported":
  1. Keep the old job and add the renamed one beside it, with anything that listens for it accepting both names. Merge.
  2. Once the new name has run on `main` (GitHub only offers checks that passed in the last seven days), add it to the ruleset, check that a new pull request shows both passing, then remove the old name.
  3. Delete the old job and every reference to its name. Merge, then compare the ruleset with `ci.yml`.

## Branch protection

- Every public repo gets one ruleset on the default branch the day it is created or made public, from `rulesets/default-branch.json`: pull request required with 0 approvals, squash only, no force pushes, no deleting the branch. Repo admins can bypass.
- Add the repo's CI jobs as required status checks, not strict. Do it in the same sitting as the pull request that adds `ci.yml`, so a green check means the real jobs ran. A job left out needs a one-line reason.
- Apply it with `python3 rulesets/apply.py <owner/repo> [--check NAME ...] [--apply]`. Without `--apply` it only prints.
- Private repos on the Free plan can't have rulesets or protection. Public repos can.
- Auto-merge waits only on required checks. A repo with the ruleset but no required checks merges as soon as a pull request exists, so a workflow that merges must wait for CI itself.

## Dependabot

- Every active repo with workflows or package files has `.github/dependabot.yml`: `github-actions` at `/`, plus one entry per package ecosystem at the folder of its manifest.
- Each entry runs weekly, uses commit prefix `chore` with the scope, and has one group named after the ecosystem for minor and patch updates. Major updates are not grouped.
- In an npm entry, minor and patch updates of formatters (like oxfmt) and linters (like oxlint, stylelint and html-validate), with their shared configs, get groups of their own, `formatters` and `linters`. They come before the `npm` group, which takes the rest and names them in its `exclude-patterns`. A new version of either can turn the check red without a change in the code, and alone it holds nothing else back. When a formatter's pull request is red, format on Dependabot's branch and merge it once the checks are green. When a linter's is red, read the findings; one that needs a code change gets an outside review like any other change.
- Ignore an update only when it can't be taken yet, with a comment saying why and when to remove it.
- Node repos ignore `@types/node` major updates; it moves with `.nvmrc`, by hand.
- Dependabot auto-merge is an `automerge` job in `ci.yml` that calls this repo's shared workflow, [`dependabot-auto-merge.yml`](../.github/workflows/dependabot-auto-merge.yml), pinned to a commit SHA: `uses: splitleafhq/.github/.github/workflows/dependabot-auto-merge.yml@<sha>`. The workflow follows GitHub's documented pattern: it reads the update type with `dependabot/fetch-metadata`, never merges majors, and merges with `gh pr merge --squash --match-head-commit <sha>` so a newer push can't merge untested. The job's `needs:` lists every other job in the workflow, or it merges before they finish; the header of the shared workflow shows the full job. A merge made with `GITHUB_TOKEN` starts no workflows, so a repo that deploys on push to `main` adds a `deploy-merged` job that runs its deploy workflow when the shared workflow's `merged` output is `'true'` (also in the header).

## Exceptions

- **Sites that publish by committing to `main`:** wordbug and wordbun push words directly from Add Word, so their rulesets block only deletion and force pushes and require no checks. Engine code reaches them through the upstream sync from occasional-wotd, which keeps the full ruleset.
- **Repos whose readers install them as a finished add-on:** when their own `docs/` set a README shape for that kind of project and `scripts/check` enforces it, the root README follows that shape instead of the one under Docs.
- **dndb-product-ownership:** stylelint and its shared configs share one Dependabot group, majors included, because each needs the other's new major to install.
- **iOS apps:** Xcode builds and simulator tests run on the Mac, not in CI. CI runs what Linux can.
- **Contract tests against another private repo:** they need that repo, so they run by hand on the owner's machine when the pinned version changes, not in `scripts/check` or CI. Revisit if that repo goes public.
- **seriouslysean/.github:** an exact mirror of splitleafhq/.github, fast-forwarded after each merge there, so it has no ruleset and takes no PRs.

## Releases and deploys

- Each repo is either versioned (released by tag) or continuous (deployed from `main`, no tags). `AGENTS.md` says which.
- A release is an annotated `vX.Y.Z` tag on a commit already on `main`, with a GitHub release and generated notes when that is the release-notes home. Fix a bad release with a new version. A repo's first release needs the owner's OK.
- Versioned repos with GitHub releases turn on immutable releases in the repo settings, so a published release's tag and assets can't change. Releases only go forward: a bad one stays, and a new version replaces it.
- A version change arrives in a pull request. Agents never push a version bump or tag to `main`; a workflow cuts the release from `main` and retries a missing release even when the tag exists. A repo whose own docs give a release process with an owner approval step follows that instead.
- OpenClaw plugin repos: `openclaw.build`, `openclaw.compat` and the `openclaw` peer range all name the OpenClaw version the plugin was last tested on, and a test fails when they disagree. The `openclaw` devDependency is what CI typechecks and may be newer. When the plugin is tested on a newer OpenClaw, all of them move together.
- Keep the version in one file. If a second copy can't be avoided, the check command fails when they disagree.
- No workflow pushes to `main`. A workflow that changes content opens a pull request, unless the owner grants that push a named ruleset bypass.
- Deploy workflows are separate from `ci.yml`, use concurrency group `pages` without canceling, and say in a comment whether they wait for CI. Deploying on every push is fine only when `main` gets nothing but pull requests that passed a required check. Otherwise the deploy runs on `workflow_run` only when CI succeeded, and checks out the commit CI tested (`${{ github.event.workflow_run.head_sha }}`).

## Hygiene

- `.gitignore` covers `.env` and `.env.*` (keeping `.env.example`), `.DS_Store` and `.claude/settings.local.json`.
- A repo that reads environment variables commits `.env.example` with every key and blank secrets.
- No tracked symlink points outside the repo.

## Outside sources

Follow the rules of the courses, sites and packages you use, including what you may publish.

## Archiving

Archive repos that are finished but worth keeping:

1. Close open issues and pull requests.
2. Disable workflows and Dependabot. Delete `.github/dependabot.yml`.
3. Delete webhooks, secrets, variables, deploy keys and extra environments.
4. Keep or unpublish the Pages site. Remove unused custom domains from Pages settings, any `CNAME` file and DNS records you control. Remove stale homepage links.
5. Archive the repo.

To change an archived repo, unarchive it, make the change and archive it again. Delete repos with nothing worth keeping.

Do not keep forks, except one that carries an open upstream pull request or issue of ours. Delete it once that is merged or closed. A fork keeps its upstream's rules, so none of the settings above apply to it.
