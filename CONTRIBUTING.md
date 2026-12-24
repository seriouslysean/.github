# Contributing

Thanks for helping out! A bug fix or a small change can go straight to a pull request. Open an issue before you build a new feature, or when you aren't sure a change is wanted. The maintainer decides there, so you don't build something we turn down.

1. **Look for an issue.** Open one for a new feature, or for work you aren't starting now. Use the bug or feature template.
2. **Branch from `main`.** Name it after the issue, like `14-menu-closes-early`, or `<type>/<slug>` with no issue, like `chore/bump-node`. Fork first if you can't push here.
3. **Make the change and check it.** A bug fix gets a test that fails without it. How tests are written: [docs/testing.md](https://github.com/splitleafhq/.github/blob/main/docs/testing.md). Run the tests and lint, and update docs if something works differently.
4. **Open a pull request.** Fill in the template and add `Closes #14`, or delete that line when there is no issue. The "Why" is the lasting record: what was wrong or missing, and what you ruled out.
5. **Title it `type(scope): summary`,** like `fix: keep the menu open` or `chore(deps): bump astro`. Types: `feat`, `fix`, `refactor`, `docs`, `chore`; the scope is optional. Pull requests are squash-merged, so the title and description become the commit.

**Labels:** only GitHub's built-in ones, like `bug`, `enhancement` and `documentation`, and those Dependabot adds.

**Privacy:** keep secrets and private details out of code, issues and pull requests. Use paths relative to the repo.

**Using `gh`:** `--body` and `--body-file` skip the templates, so fill in the template yourself and pass it with `--body-file`, adding labels with `--label`. If a repo has no templates of its own, they're in [splitleafhq/.github](https://github.com/splitleafhq/.github).

**Agents:** an agent works through its own machine account and login, never a person's. Posting as an account is not permission to post: a person's explicit request covers that one post. Merging needs the maintainer's approval unless the repo's own rules say otherwise.

**Standards:** how repos here are named, set up and documented is in [docs/repo-standards.md](https://github.com/splitleafhq/.github/blob/main/docs/repo-standards.md). How text is written: [docs/writing.md](https://github.com/splitleafhq/.github/blob/main/docs/writing.md).

Found a security problem? See [SECURITY.md](SECURITY.md) instead of opening an issue or pull request.
