# Changing a workflow

Read this before a pull request that touches `.github/workflows/`. What a workflow must contain is in [repo-standards.md](repo-standards.md#checks).

## Run each changed job locally first

A step that fails in CI's container should fail on your machine first. Before the push, run each job the change touches with [act](https://github.com/nektos/act) on the local Podman. The Podman machine may be stopped between jobs: start it first, with `podman machine start` or through the host's own wrapper where it has one.

```sh
export DOCKER_HOST=unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')
act <event> -j <job> --rm --container-architecture linux/arm64 \
  -P ubuntu-latest=catthehacker/ubuntu:runner-latest \
  --container-options '--security-opt label=disable --init' --container-daemon-socket -
```

Expect exit 0. Run it from a plain clone: in a linked worktree `.git` is a file that points at a host path, which the container can't follow ([nektos/act#6074](https://github.com/nektos/act/issues/6074)).

Run one `act` at a time on a machine: put `lockf -k /tmp/act.lock` before it (`flock /tmp/act.lock` on Linux), and it waits for its turn. act names a job's container after the workflow and the job, and nearly every repository has a `CI` with a `test`. A second run removes the first one's container, and the first stops with "No such container" ([nektos/act#6061](https://github.com/nektos/act/issues/6061)).

Why each option is there:

- `runner-latest` runs steps as `runner` with passwordless sudo, as CI's runners do. As root, a test that expects a permission error can't pass.
- `--rm` removes the container of a failed job too. Without it act leaves that container running, and the Podman machine stays up with it.
- `--init` adds an init process that reaps killed children. Without it, a test that checks a killed process is gone fails.
- `--security-opt label=disable` turns off SELinux labels for that throwaway container only. Without it, act's keep-alive command (`tail -f /dev/null`) is denied on the Podman machine under Ubuntu 26.04, and the job's container exits at start.

When a job is red here, look first whether the container is the cause. Of nine repositories run on 2026-12-25, four were red for these reasons and green in CI:

- **A tool is missing** that GitHub's image has, like `gh` or `rsync`. Build an image with it on top of `runner-latest`, name it in `-P`, and add `--pull=false`.
- **A repository variable is missing.** Pass it: `--var NAME=value`.
- **The step can't run here:** an x86 program in the ARM container, or `actions/upload-artifact`, which act's own artifact store refuses at v7. Name the step in the pull request as not run.
- **Several jobs fetch the same new Node version at once** into the tool cache they share, and "Setup Node.js" fails with `ENOENT`. Run one job alone first.

What a green run doesn't tell you:

- **That a tool exists on the runner.** act's image has more tools than the [ARC runner image](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller), which is minimal by design. A step installs what it calls, or uses a setup action.
- **That other changes pass on Linux.** This run is required only for a workflow change, so a test that passes on macOS and fails only on Linux is usually first caught by CI.
- **Anything about a job act can't run,** like a macOS job. Name it in the pull request, with how you checked it instead.

Jobs with `container:` differ in two ways: neither the `runner-latest` image nor the container options above reach them, and act can't run JavaScript actions inside them ([nektos/act#732](https://github.com/nektos/act/issues/732)). A step there that only speeds CI up, like `actions/cache`, sets `if: ${{ !env.ACT }}`.

## Rename a workflow

Required checks match job names, not workflow names. So only update what listens for the old workflow name (`workflow_run` triggers, docs), in the same pull request.

## Rename a job that a ruleset requires

This takes two pull requests, because a required check that stops reporting blocks every pull request with "Waiting for status to be reported".

1. Keep the old job and add the renamed one beside it. Anything that listens for it accepts both names. Merge.
2. Wait until the new name has run on `main` (GitHub only offers checks that passed in the last seven days). Then ask the maintainer to add it to the ruleset: only the maintainer applies rulesets ([Branch protection](repo-standards.md#branch-protection)). Go on when `gh api repos/<owner/repo>/rulesets/<id>` lists both names as required, and a new pull request shows both passing.
3. Ask the maintainer to remove the old name from the ruleset. Go on when the same command still lists the new name and no longer the old one. Until then, keep the old job: a pull request that deletes it could never merge.
4. Delete the old job and every reference to its name. Merge, then compare the ruleset with `ci.yml`.
