# .github

Shared files for this organization's repositories: the PR and issue templates, `CONTRIBUTING.md` and `SECURITY.md`, which repos without their own copy inherit. It also holds the org profile, the repo standards, the testing rules, the shared Dependabot workflow and the ruleset files.

## Get started

```sh
brew install shellcheck
scripts/check
```

## What's here

| Path | What it is |
|---|---|
| `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/` | Default templates |
| `.github/workflows/dependabot-auto-merge.yml` | The shared Dependabot auto-merge workflow |
| `scripts/check`, `.github/workflows/ci.yml` | This repo's own check: shellcheck |
| `docs/repo-standards.md` | How repos are named, set up and kept tidy |
| `docs/testing.md` | The testing rules |
| `docs/writing.md` | How to write docs, instruction files and comments |
| `docs/changing-workflows.md` | Running a workflow locally, renaming a job |
| `rulesets/` | Ruleset files and `apply.py`, which applies one to a repo |
| `profile/` | The organization profile |

## Mirror

[seriouslysean/.github](https://github.com/seriouslysean/.github) is an exact mirror of this repo, because GitHub gives a `.github` repo's default files only to repos with the same owner. Change files here only. After each merge, check out the merged `main` and push it to the mirror as a fast-forward (push `HEAD`, so what goes out is what you checked out):

```sh
git fetch origin && git switch --detach origin/main &&
  git push https://github.com/seriouslysean/.github.git HEAD:refs/heads/main
```

A push refused as not a fast-forward means the mirror drifted; find out why before doing anything else. A push stopped by the pre-push hook is a failed check: read what it printed. A user account's profile comes from its own profile repo, so `profile/` does nothing in the mirror.

## Links

- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Repo standards](docs/repo-standards.md)
- [Testing](docs/testing.md)
- [Writing](docs/writing.md)
- [Changing a workflow](docs/changing-workflows.md)
