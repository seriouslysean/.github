# Writing for people and agents

For everything a person or an agent reads: docs, READMEs, instruction files, skills, comments, docstrings, issues, pull requests, commits. How repositories are set up is in [repo-standards.md](repo-standards.md).

## How readers arrive

An agent starts with its global instructions and those of the folder it was started in. A link is only text, which it may not open. Some start in their own folder, without the repository's files. So:

- `AGENTS.md` at the root is the one instruction file. `CLAUDE.md` holds one line, `@AGENTS.md`, which only Claude Code expands, so `AGENTS.md` itself never imports. What only Claude Code needs goes in `.claude/rules/`. Any other agent file only points to `AGENTS.md`.
- A rule that must hold even if no other page is opened is a full sentence in `AGENTS.md`.
- Everything else is reached through one table: **When you are about to… | Read**. The left side names the work in everyday words.
- A page starts with what it is for and links to its start page.

## What earns a line in `AGENTS.md`

A wrong move an agent would make without it. Not what the code, `--help` or a failing check says.

It names the install command, the command that must pass before a pull request, and where things live. If it tells agents to commit or post, it says which account they act as. It links the contributing guide and gives only what differs, and why. No personal names, dated incidents or emoji headings. Longer reference goes in `docs/`: some readers cut long files.

## One home for each fact

- Write a fact once. Elsewhere, link to it. Repeat only what a reader of one page must see: the install and check commands, in both `README.md` and `AGENTS.md`, and the rules `AGENTS.md` holds as full sentences.
- A change rewrites the lines it makes untrue, in the same pull request. It never adds a correction beside them.
- Before a merge that changes code, search the docs for each path, flag, default, limit and step the change touched. Check what they say about the code, and what you add about it, against the line of code that shows it.
- A page says how things work now. History, who decided, quotes and rejected tries go in a decision record, and the page cites it. In a repository without decision records, the pull request's "Why" is that record.
- A heading that a program or another page names keeps its words.

## Say how to find it

- A value that changes (a version, a schedule) goes stale. Write the command that prints it and what to expect.
- Describe the kind of thing, not the product or model in that role today: "the model server". Name the product where it is set up, and in commands.
- On a page, keep what no command prints: a reason, a limit and why it is that number, a measurement with its date and version, a known gap with who can reach it.

## Principles before rules

- Give the aim and the reason, for the case nobody listed.
- Write several rules with one reason as one principle, and keep the cases a reader would get wrong.
- Keep each rule as strong and as wide as it was: must, may or never, and for whom.

## Words

- Write for a new colleague and a small model: short, whole sentences, one idea each. Tell the reader what to do. Cut what no reader needs.
- Write commands, flags, paths, exit codes and labels exactly.
- Lists first. Steps that run a command are numbered, with the command and the result to expect. A table only when rows share columns, one line a cell. Two levels of bullets at most. No chains of semicolons, no brackets in brackets.
- Write only what was asked. Propose an addition; never slip it in.

Never cut to save words: a rule's condition, exception or reason, who may do a step, an exit code, a limit, a known gap, a privacy note, or text a program or a model reads.

## Comments

A comment says what the code can't: why this and not the obvious thing, a measured number with its version, a trap. No history: no dates, item ids, quotes, names or review findings. A docstring says in a sentence or two what the function does or returns; the README holds the rules. One that a program prints or sends to a model is behavior: change it with its test. Leave tool directives, the first line and a script's usage header alone. This section doesn't cover tests and third-party code.

## Example

Before:

> The assistant runs on BarServe 2.1, with 27 jobs. Ask the maintainer before restarting BarServe, unless it is down. Don't restart it while a job runs, it kills the job. Don't restart the queue on Fridays: the weekly report is built then.

After:

> `status --json` names the model server and lists the running jobs.
>
> - Restart the model server only with the maintainer's approval, unless it is down.
> - Restart it only while no job runs: a restart ends the job.
> - Never restart the queue on a Friday. The weekly report is built then.

Gone: what the command prints. Kept: who decides, and each condition, exception and reason.

## Before the pull request

- Name what the change deletes, and where each fact went. A reviewer refuses a line added where a rewrite was due.
- Point out every change to a rule that agents follow. Those need the maintainer's approval.
- Check a claim against the code before you copy it: it may be wrong.
