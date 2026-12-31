# Repo standards

How repositories here are named, set up and kept tidy. Every repository follows this page by default, and leaves it only through a line under [Exceptions](#exceptions).

| When you are about to… | Read |
|---|---|
| write or change a doc, an instruction file, a comment, an issue or a pull request | [writing.md](writing.md) |
| write, change or remove a test, change how something moves or looks while it moves, or change how a game is built for testing or the store | [testing.md](testing.md) |
| change a file in `.github/workflows/`, or rename a CI job | [changing-workflows.md](changing-workflows.md) |
| contribute: branch, commit, open a pull request, act as an agent | [CONTRIBUTING.md](../CONTRIBUTING.md) |
| create, publish, set up, release or archive a repository | this page |

Other repositories name the headings of this page in words, so a heading keeps its text.

## Names

The local clone folder has the repository's name. Follow any naming rules that GitHub, or the course, site or package you use, requires. Otherwise:

- Lowercase words with hyphens.
- A website ends in `-site`: `splitleaf-site`.
- A demo, example or lesson starts with `learn-`: `learn-vue-3-usefetch`.

## Descriptions and topics

- **Description:** one short, factual sentence: "A/An <thing> for <purpose>." Framework names go in topics.
- **Topics:** 3–6 common, lowercase topics for the language, framework, platform or subject.

## Issues and pull requests

- Title commits and pull requests `type(scope): summary`. The scope is optional.

  | Type | For |
  |---|---|
  | `feat` | new behavior |
  | `fix` | a bug |
  | `refactor` | same behavior, reshaped or faster |
  | `docs` | docs only |
  | `chore` | everything else: dependencies, build, CI, tests only, settings, lint |

  These five are part of the Conventional Commits types (commitlint's `config-conventional`). Use a scope to tell kinds of `chore` apart, like `chore(deps)` or `chore(ci)`.
- Branch from `main` as `<issue>-<slug>`, or `<type>/<slug>` when there is no issue.
- File an issue for work that waits, needs a decision or a plan, or was tried or proposed and turned down. Work you start now goes straight to a pull request, without an issue. An outside contributor opens an issue first for a new feature, because the maintainer decides on features.
- The pull request's "Why" is the lasting record: the need, and what was ruled out. The squash merge puts it in the history.
- Use the issue and pull request templates. An agent that uses `gh` fills in the template and passes the file with `--body-file`.
- A repository on GitHub, public or private, tracks its work in GitHub Issues. Cairn trackers are only for repositories that live on the maintainer's machine with no GitHub remote. Revisit once Cairn can sync with GitHub.

## Labels

Only GitHub's default labels, and those Dependabot adds.

## Docs

- `README.md` at the root is the front door, and short: one sentence on what the repository is, a "Get started" block (install, and the check command), links into `docs/` with a line on each, and the license line last if there is a license. No copied tables or counts that go stale. Past about 60 lines, look for what can move to `docs/`.
- `LICENSE` (if the repository has one), `AGENTS.md` and `CLAUDE.md` sit beside it. Another file belongs at the root only when a tool requires it.
- Other docs go in `docs/`, lowercase, wherever tools allow it. A README about one code folder stays with its code.
- Track work in GitHub Issues, not in a Markdown backlog or idea file. A plan file for a build in progress says when it gets deleted.
- Release notes have one home: GitHub releases by default, or `docs/changelog.md` with `## X.Y.Z - YYYY-MM-DD` headings. `docs/` or `AGENTS.md` says which. Apps and sites don't need any.
- A repository uses the shared contributing guide, security policy and templates unless it needs its own. A local copy holds only what is different and why, and never contradicts squash merging.

## Agent instructions

[writing.md](writing.md) says what goes in `AGENTS.md` and `CLAUDE.md`. When a repository is next touched, a `CLAUDE.md` that is a symlink or holds text of its own changes to the one line `@AGENTS.md`.

## Commands

**One check command.** Every repository with code has an executable `scripts/check`, with no file extension. It is what "the checks pass" means.

- It runs everything CI runs, and every test suite the repository has: each package's tests and, in an Xcode app, every test target `xcodebuild -list` shows. A pull request that adds a suite adds it here.
- It prints one short line per step, `ok` or `FAIL`, ending with the seconds the step took: `ok   test (42 s)`. A step that runs test files itself prints the seconds of each file. That is how a slow or growing step gets noticed. It shows full output only for failures, and exits nonzero if any step failed. A check that doesn't print seconds yet adds them the next time it changes.
- It stops early, unless the whole check takes only seconds. The model is [cargo-nextest](https://nexte.st/docs/running/): after the first failure it starts no new test and lets the running ones finish, and for CI it [recommends](https://nexte.st/docs/configuration/) running them all. The quick steps (syntax, formatting, lint, types, settings, guards) come first, all run, and report together. A green result still means that everything required ran.
  - If one fails, the slow steps (tests, builds) don't start. The check says so and exits nonzero.
  - Tests for the changed files come first, where the check runs test files itself. Only the order changes.
  - Outside CI, once a test file or a slow step fails, no new one starts. Those already running finish and report. The others are listed as `NOT RUN`, with their number, never as passed. Where a test runner has its own option for this, use that, like Vitest's `--bail=1`, which counts them as skipped.
  - A test that hits its time limit makes the check red but doesn't stop the rest: that usually means a busy machine. A test runner's own option can't tell the two apart and stops anyway, which is fine.
  - In CI (`CI` is set) the quick steps come first too, but once they pass, all tests run to the end, so one run shows every failure. Jobs that run side by side on GitHub's own machines stay that way.
- A missing tool, or anything else a test needs, fails the check. It never warns and passes, and a test never skips itself because something isn't installed. Provide test dependencies (virtual environments, binaries, local fixtures), not live services. A suite that truly can't run on every push is a separate opt-in, named in `scripts/check`, never skipped silently.
- It starts by installing the packages the lockfile names, when they are missing or older than it, with CI's command, and reports that as the step `packages`. It runs from the repository's root wherever it is started. GitHub's pattern for such scripts [does the same on a developer's machine](https://github.com/github/scripts-to-rule-them-all#scripttest). A new worktree has no packages, and that refused 11 pushes in 8 repositories from 2026-12-21 to 2026-12-24.
  - Node: `[ node_modules/.package-lock.json -nt package-lock.json ] || npm ci`, which does nothing when they are current. Python: `uv sync --locked`, plus `--inexact` where people install extras of their own. Swift: `swift package --package-path BuildTools --disable-keychain resolve`.
  - What git ignores and no lockfile names, like a local settings file or a large model, is copied or linked from the main clone. Without one there, the failure names the command that makes it.
- It has at most two routes: a push that changes only Markdown may skip slow steps, except on `main` in CI, and every other push runs everything. Nothing verifies a claim that some files can't break some tests, so there are no other routes by path. An empty, unknown or failed diff runs everything. Markdown that a check reads (generated from, linted, or loaded at run time) doesn't count as docs.
  - One more skip is allowed, off CI only: a suite with its own toolchain, named in `scripts/check`, that the local change can't affect, as long as CI runs it for everything but docs.
- A pull request that changes `scripts/check` proves that each changed step can fail: make a change that breaks it, run `scripts/check`, expect a nonzero exit that names the step, and undo the change.
- Xcode apps: `scripts/check` is the full local check, with the macOS build and tests. CI runs a named part of it on Linux, like `scripts/check --portable`. That is CI's subset, not a third route.

**Before every push, the check passes on the commit you push.** A commit without a `scripts/check` gets no check from any hook: run the repository's own checks by hand first. Otherwise one of these three runs it, once ([Testing](testing.md), rule 12):

1. On the maintainer's machine, one hook serves every clone. When a pushed commit has a `scripts/check`, the hook refuses the push unless that commit is checked out and the tree is clean, then runs `scripts/check` there, with the packages installed in that clone. It is a configured hook (`hook.<name>` in git's config, git 2.54 or later), which git runs beside the hooks a repository has of its own. It is never set with `core.hooksPath`, which would replace them. Never skip it. That machine's own docs say how the hook is installed and what it is called. A repository names nothing on that machine.
   - The check runs in the working tree, so files git ignores can change the result. `git clean -Xn` lists them. CI's clean checkout has the last word.
2. An app that CI doesn't build, like an iOS app built only on a Mac, keeps its own `.githooks/pre-push` that runs `scripts/check`, because nothing else would build it for someone without that machine. Its bootstrap script sets `core.hooksPath`. On the maintainer's machine, first see that this hook is on: `git hook list pre-push` shows `hook from hookdir`. Then turn the shared hook off for that clone, so the check runs once: `git config --local hook.<name>.enabled false`, where `<name>` is the shared hook's.
3. Without either hook, on another machine, in a container or in a clone where none is on, run `scripts/check` by hand before pushing.

A repository whose CI runs `scripts/check`, or each of its steps, has no `.githooks/pre-push` of its own. One that still has a copy drops it in its next pull request, or each push runs the check twice. Commit hooks of its own (`commit-msg`, `pre-commit`) stay in `.githooks/`, and each clone turns them on once with `git config core.hooksPath .githooks` or the bootstrap script.

**Scripts and tools.**

- Scripts live in lowercase `scripts/`. No second task runner: an existing Makefile or justfile calls `scripts/check`.
- In Node repositories, `scripts/check` calls the `package.json` scripts, named `dev`, `build`, `lint`, `lint:fix`, `format`, `format:check`, `typecheck` (never `type-check`), `test` and `test:e2e` where the repository has that job.
- Install with `npm ci`, never `npm install`. OpenClaw plugins use `npm ci --ignore-scripts`.
- Tools and MCP servers that agents run are pinned to an exact version, never `@latest`.

## Settings for active repos

- **Merging:** squash only. The default commit subject is the pull request's title, the body its description. Branches are deleted after merging.
- **Off:** Projects, wiki, merge commits, rebase merging.
- **On:** Issues, "Always suggest updating pull request branches", and auto-merge for public repositories.
- **Actions:** the workflow token is read-only by default. Grant more through `permissions:` only where needed. Pin actions to full commit SHAs, with the version in a comment.
- **Public repositories:** secret scanning, push protection and private vulnerability reporting on.
- **Dependabot:** alerts on, security updates off, weekly version updates on ([Dependabot](#dependabot)). Security updates stay off because one that can't apply (a parent package pins the vulnerable dependency) fails again on every run. A minor or patch fix arrives with the weekly update once the parent allows it. A major waits for a person, like any major.
- **Set them the day the repository is created.** Nothing else does: on 2026-12-24 nine of the 18 repositories created since 2026-10-29 lacked some. With a login that administers the repository:

  ```sh
  gh repo edit <owner/repo> --enable-issues --enable-projects=false --enable-wiki=false \
    --enable-squash-merge --squash-merge-commit-message pr-title-description \
    --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge --allow-update-branch
  gh api -X PUT repos/<owner/repo>/vulnerability-alerts
  # A public one also:
  gh repo edit <owner/repo> --enable-auto-merge --enable-secret-scanning --enable-secret-scanning-push-protection
  gh api -X PUT repos/<owner/repo>/private-vulnerability-reporting
  ```

  The other two are GitHub's defaults for a new repository: a read-only workflow token and no security updates. A public one then gets its ruleset ([Branch protection](#branch-protection)), once `main` has its first commit.

## Checks

The rules for changing a workflow, and for running one locally first, are in [changing-workflows.md](changing-workflows.md).

**The workflow.**

- Every repository with code has one workflow, `.github/workflows/ci.yml`, named `CI`. Its jobs are `lint`, `typecheck` (typed code), `test` and `build` (anything that ships), plus `e2e` where there are end-to-end tests. A repository whose checks are one script runs it as one job named `test`. So does a private repository on the self-hosted runner, whatever its checks are: each job there downloads its image and installs its tools again, on a machine that runs two jobs at a time.
- Required checks and other workflows look jobs up by these ids, so a job never sets a different `name:`.
- Jobs call the repository's own scripts. They don't repeat tool commands and flags.
- It runs on pull requests and on pushes to `main`. Add `workflow_dispatch` when people or other workflows start it by hand, and never remove it without checking what starts it. A job-level `if:` allows every trigger the workflow has, except in the `automerge` and `deploy-merged` jobs ([Dependabot](#dependabot)).
- `permissions: contents: read` is at the top. A job that needs more asks for it itself. Every `actions/checkout` sets `persist-credentials: false` unless the job pushes.
- Every job sets `timeout-minutes` from how long it really takes, with room to spare. Jobs that call a reusable workflow are exempt.
- Runs of one workflow on one pull request or branch share a concurrency group: `group: ${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`. A new push to a pull request cancels the older run. On `main` the running one finishes and only the newest waiting one stays, because its commit normally contains the older ones. A rerun of an older commit takes the waiting place too, so rerun only when nothing newer waits. When a release needs the result of a commit whose run was replaced, rerun it.
- The run on `main` never takes the docs-only shortcut. A waiting run can be replaced by a newer one, so with the shortcut a code change could go untested.
- Linux jobs use `ubuntu-latest`. A private repository may write `${{ vars.RUNNER || 'ubuntu-latest' }}` for the self-hosted runner. macOS jobs pin a version, like `macos-15`.

**The tools.** Use each framework's own tools, the way it expects them, and these for each language:

| Language | Lint and format | Types and analysis |
|---|---|---|
| JavaScript, TypeScript | oxlint, oxfmt | TypeScript: its `typecheck` script, below |
| Python | ruff | pyrefly |
| Go | gofmt -s | go vet, staticcheck |
| Bash | ShellCheck, shfmt | |
| Swift | SwiftLint, SwiftFormat | |

- JavaScript and TypeScript follow the table everywhere in the repository. For the other languages it covers the code the repository ships and its tests, the tools are pinned to a version, and a repository that already gates on another tool, like mypy, keeps it until it moves over.
- A language with no row uses its ecosystem's standard lint and test tools, pinned to a version and run by `scripts/check`. `AGENTS.md` or `docs/` names them.
- A TypeScript repository has a `typecheck` script: `tsc --noEmit` in strict mode. In an Astro site it is `astro check` plus `tsc -p tsconfig.tests.json --noEmit` instead.
- oxlint and oxfmt replace ESLint and Prettier. Commit `.oxlintrc.json` with `options.denyWarnings: true`, and `.oxfmtrc.json`. `format:check` runs in the `lint` job. Prettier stays only for a file type oxfmt can't format yet, named in `AGENTS.md`.
- Unit tests use Vitest; `node:test` is fine in a repository with no dependencies. End-to-end tests use Playwright. A repository that has no tests needs none: `scripts/check` builds it, or loads it when there is no build.
- Python installs with uv and commits `uv.lock`.

**Runtime versions.**

- **Node:** `.nvmrc` or `.node-version` holds only the major version, like `24`. A security fix goes only to the newest minor of a line: none of the 37 security releases on long-term lines from October 2022 to December 2026 went to an older one. And Dependabot [doesn't update these files](https://github.com/dependabot/dependabot-core/issues/14752). Under the old rule, which wrote `24.22`, thirteen repositories still ran without the fixes of 2026-12-07 on 2026-12-24.
  - `actions/setup-node` reads the file, caches npm, and leaves `check-latest` off, its default: it takes the newest version the machine already holds. GitHub's images got a new release 8 to 18 days after it came out (August to November 2026).
  - That wait catches some bad releases, not all: six of the 52 minor releases on long-term lines since October 2022 got a bug-fix patch within 14 days, three of them within 8.
  - When a release breaks something, write the last good version, like `24.23`, and go back to `24` when the repair is out. When a fix can't wait for the image, write its full version, like `24.22.3`: `setup-node` downloads what the machine doesn't hold, while `24.22` would match an older patch that it does hold.
  - Node is 24 or newer, always a long-term line. `engines.node`, if set, is a `>=` floor on that major.
- **The others** (`.python-version`, `.go-version`, the Swift tools version) carry major.minor, never a bare major or an exact patch, so patch releases float. [Python](https://devguide.python.org/versions/) and [Go](https://go.dev/doc/devel/release) keep fixing an older minor for a time. Nothing updates these files either, so when a new minor is out, move it by hand in every repository on that line together.

## Branch protection

- Every public repository gets one ruleset on its default branch the day it is created or made public, from `rulesets/default-branch.json`: a pull request is required, with 0 approvals, squash only, no force pushes, no deleting the branch. Repository admins can bypass it.
- Its CI jobs are required status checks, not strict. Add them in the same sitting as the pull request that adds `ci.yml`, so a green check means the real jobs ran. A job left out needs a one-line reason.
- `gh api --paginate 'repos/<owner/repo>/rulesets?includes_parents=false'` lists a repository's own rulesets with their ids. `gh api repos/<owner/repo>/rulesets/<id>` shows the rules and the required checks.
- `python3 rulesets/apply.py <owner/repo> [--check NAME ...] [--drop NAME ...]` prints what it would send, and changes nothing. Only the maintainer adds `--apply`.
  - When the live ruleset requires a check you didn't name, the script stops before it prints the ruleset, and lists those checks. Repeat each with `--check` to keep it, or with `--drop` to remove it.
  - It looks for a live ruleset with the file's own name. When the live one has another name, like `main`, give `--id <id>`: that one is updated and renamed. Without the id, applying would make a second ruleset beside it.
  - Applying replaces the whole live ruleset. Other kinds of rule that the file lacks go too: the script names them, but doesn't stop for them.
- Private repositories on the Free plan can't have rulesets or protection. Public ones can.
- Auto-merge waits only for required checks. In a repository with the ruleset but no required checks, a merge that someone or something asks for doesn't wait for CI, so a workflow that merges must wait for it itself.

## Dependabot

- Every active repository with workflows or package files has `.github/dependabot.yml`: `github-actions` at `/`, plus one entry per package ecosystem at its manifest's folder. Each entry runs weekly, uses the commit prefix `chore` with the scope, and has one group, named after the ecosystem, for minor and patch updates. Major updates are not grouped.
- Dependabot moves an action pinned to a commit only when its repository has version tags ([its code](https://github.com/dependabot/dependabot-core/blob/main/github_actions/lib/dependabot/github_actions/package/package_details_fetcher.rb)). So a repository that uses only our own untagged shared workflows, like the WoW addons, needs no `github-actions` entry. splitleafhq/.github has no tags either: after a change in what a shared workflow does, move the pins in the repositories that call it.
- In an npm entry, minor and patch updates of formatters (like oxfmt) and of linters (like oxlint, stylelint and html-validate), with their shared configs, get groups of their own: `formatters` and `linters`. A new version of either can turn the check red without a change in the code, and alone it holds nothing else back.
  - They come before the `npm` group, which takes the rest and names them in its `exclude-patterns`.
  - When a formatter's pull request is red, format on Dependabot's branch and merge it once the checks are green.
  - When a linter's is red, read the findings. One that needs a code change gets an outside review like any other change.
- Ignore an update only when it can't be taken yet, with a comment saying why and when to remove it. Node repositories ignore majors of `@types/node`: it moves with `.nvmrc`, by hand.
- Dependabot's patch and minor updates merge themselves once CI is green. That is an `automerge` job in `ci.yml` that calls this repository's shared workflow, [`dependabot-auto-merge.yml`](../.github/workflows/dependabot-auto-merge.yml), pinned to a commit SHA. The header of that file shows the whole job.
  - The job's `needs:` lists every other job in the workflow, or it merges before they finish. Only jobs that run after the merge, like `deploy-merged`, are left out.
  - It never merges a major, and it merges only the commit CI tested, so a newer push can't merge untested.
  - A merge made with `GITHUB_TOKEN` starts no workflows. A repository that deploys on a push to `main` adds the `deploy-merged` job from the same header, which runs the deploy workflow when the shared workflow's `merged` output is `'true'`.

## Exceptions

- **Sites that publish by committing to `main`:** wordbug and wordbun push words directly from Add Word, so their rulesets block only deletion and force pushes, and require no checks. Engine code reaches them through the sync from occasional-wotd, which keeps the full ruleset.
- **Repositories whose readers install them as a finished add-on:** when their own `docs/` set a README shape for that kind of project and `scripts/check` enforces it, the root README follows that shape instead of the one under Docs.
- **dndb-product-ownership:** stylelint and its shared configs share one Dependabot group, majors included, because each needs the other's new major to install.
- **iOS apps:** Xcode builds and simulator tests run on the Mac, not in CI. CI runs what Linux can.
- **Contract tests against another private repository:** they need that repository, so they run by hand on the maintainer's machine when the pinned version changes, not in `scripts/check` or CI. Revisit if it goes public.
- **The repository that provides the shared pre-push hook** (runewright) keeps it as `.githooks/pre-push`. That file is the hook, not a copy.
- **runewright's `.nvmrc`** holds an exact version, because `deps.json` pins the Node that builds a page there, and a test fails when the two differ.
- **seriouslysean/.github:** an exact mirror of splitleafhq/.github, fast-forwarded after each merge there. It has no ruleset and takes no pull requests. Dependabot opens its own there, from the same file; leave them. Elsewhere it closed its own once the update was in.

## Releases and deploys

- Each repository is either versioned (released by tag) or continuous (deployed from `main`, no tags). `AGENTS.md` says which.
- A release is an annotated `vX.Y.Z` tag on a commit already on `main`, plus a GitHub release with generated notes when that is the release-notes home. A repository's first release needs the maintainer's approval.
- Releases only go forward. A bad one stays, and a new version replaces it. Versioned repositories with GitHub releases turn on immutable releases in the repository's settings, so a published release's tag and assets can't change.
- A version change arrives in a pull request. Agents never push a version bump or a tag to `main`: a workflow cuts the release from `main`, and retries a missing release even when the tag exists. A repository whose own docs give a release process with a maintainer approval step follows that instead.
- OpenClaw plugin repositories: `openclaw.build`, `openclaw.compat` and the `openclaw` peer range all name the OpenClaw version the plugin was last tested on, and a test fails when they disagree. The `openclaw` devDependency is what CI typechecks and may be newer. When the plugin is tested on a newer OpenClaw, all of them move together.
- The version is in one file. If a second copy can't be avoided, the check fails when they disagree.
- No workflow pushes to `main`. One that changes content opens a pull request, unless the maintainer grants that push a named ruleset bypass.
- Deploy workflows are separate from `ci.yml`, use the concurrency group `pages` without canceling, and say in a comment whether they wait for CI. Deploying on every push is fine only when `main` gets nothing but pull requests that passed a required check. Otherwise the deploy runs on `workflow_run`, only when CI succeeded, and checks out the commit CI tested (`${{ github.event.workflow_run.head_sha }}`).

## Hygiene

- `.gitignore` covers `.env` and `.env.*` (keeping `.env.example`), `.DS_Store` and `.claude/settings.local.json`.
- A repository that reads environment variables commits `.env.example` with every key and blank secrets.
- No tracked symlink points outside the repository.

## Outside sources

Follow the rules of the courses, sites and packages you use, including what you may publish.

## Archiving

Archive a repository that is finished but worth keeping. Delete one with nothing worth keeping.

1. Close open issues and pull requests.
2. Disable workflows and Dependabot. Delete `.github/dependabot.yml`.
3. Delete webhooks, secrets, variables, deploy keys and extra environments.
4. Keep or unpublish the Pages site. Remove unused custom domains from the Pages settings, any `CNAME` file and DNS records you control. Remove stale homepage links.
5. Archive the repository. To change it later, unarchive it, make the change and archive it again.

Don't keep forks, except one that carries an open upstream pull request or issue of ours. Delete it once that is merged or closed. A fork keeps its upstream's rules, so none of the settings above apply to it.
