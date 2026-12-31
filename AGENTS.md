# AGENTS.md

This repository holds what the others share: templates, community files, the standards and the ruleset files. [README.md](README.md) shows the layout. A change here reaches every repository, so keep pages plain and short.

`scripts/check` must pass before a pull request. It needs ShellCheck (`brew install shellcheck`). The repository is continuous: the others read its `main`, and pin the shared workflow to a commit.

| When you are about to… | Read |
|---|---|
| branch, commit or open a pull request | [CONTRIBUTING.md](CONTRIBUTING.md) |
| change how repositories are named, set up, checked or released | [docs/repo-standards.md](docs/repo-standards.md) |
| write or change any text | [docs/writing.md](docs/writing.md) |
| write, change or remove a test, change how something moves or looks while it moves, or change how a game is built for testing or the store | [docs/testing.md](docs/testing.md) |
| touch `.github/workflows/` | [docs/changing-workflows.md](docs/changing-workflows.md) |
| update the mirror after a merge | [README.md](README.md#mirror) |

- **Act as the machine account, never as a person.** That goes for every commit, push, issue, pull request and API call, the push to the mirror included. The account is not permission: a person's explicit request covers one post, and merging needs the maintainer's approval unless the repository's own rules say otherwise ([CONTRIBUTING.md](CONTRIBUTING.md), "Agents").
- **Never pass `--apply` to `rulesets/apply.py`.** The maintainer applies rulesets. Without it, the script prints what it would send, or stops and names the live checks you must keep or drop ([docs/repo-standards.md](docs/repo-standards.md#branch-protection)).
- **Never open a pull request in seriouslysean/.github.** It mirrors this repository. After each merge here, fast-forward its `main` as the README says.
- Other repositories name the pages and headings in `docs/` in words. Search them before you rename one.
