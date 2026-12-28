# ci-workflows

Shared GitHub Actions workflows for the repositories of ALERTua.

## Checks

pre-commit runs actionlint and the zizmor security audit on each workflow, together with the usual file checks. Install the git hook once, then each commit runs the checks:

```bash
pre-commit install
pre-commit run --all-files
```

## docker-build

`docker-build.yml` builds the Docker image of the caller repository and pushes it to `ghcr.io/<owner>/<repository>`. If buildkit on alert-server answers through the tailnet, the build runs there and uses the layer cache of alert-server. If not, the build runs on the GitHub-hosted runner and uses the GitHub Actions cache. The summary of the run shows `Builder: alert-server` or `Builder: github`.

The workflow joins the tailnet with the GitHub OIDC token through Tailscale workload identity federation. No repository needs a secret. Pull requests from forks get no OIDC token, so they always build on the GitHub-hosted runner. Pull requests of Dependabot, and runs of `pull_request_target` and `workflow_run`, do not join the tailnet either.

To set up the same builder on your own server for another GitHub account, follow [Builder setup](docs/builder-setup.md).

### Image tags

| Event | Push | Tags |
|---|---|---|
| push to the default branch | yes | `edge` |
| push to another branch that the triggers name, for example `dev` | yes | the branch name |
| git tag `v1.2.3` or `1.2.3` | yes | `1.2.3`, `1.2`, `1`, and `latest` when it is the highest stable version of the repository |
| git tag `v0.3.1` | yes | `0.3.1`, `0.3`, and `latest` as above, but no `0` |
| pre-release `v1.3.0-rc.1` | yes | `1.3.0-rc.1` |
| pull request | no | none |
| manual run on the default branch or on a git tag | yes | as the push of the same ref |
| manual run on another branch | only with `push: true` | the branch name |

`latest` means the newest release, never the newest commit. A fix of an older line, for example `v1.0.5` after `v2.0.0`, moves `1` and `1.0` but not `latest`. With `suffix`, each tag gets the suffix, for example `edge-cuda` and `latest-cuda`.

Use it in a workflow. The triggers, `concurrency` and the tests stay in the caller, because a reusable workflow cannot have its own triggers. Do not ignore `.github/` in the `pull_request` trigger, so that the pull requests of Dependabot for the actions also run:

```yaml
on:
  workflow_dispatch:
  push:
    branches: ["main"]
    tags: ["*"]
  pull_request:
    branches: ["main"]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: ALERTua/ci-workflows/.github/workflows/docker-build.yml@v4.0.0
    permissions:
      contents: read
      packages: write
      id-token: write
```

Two stages of one Dockerfile, with a command before the build:

```yaml
jobs:
  build:
    strategy:
      matrix:
        include:
          - target: cpu
            suffix: ""
          - target: cuda
            suffix: "-cuda"
    uses: ALERTua/ci-workflows/.github/workflows/docker-build.yml@v4.0.0
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      target: ${{ matrix.target }}
      suffix: ${{ matrix.suffix }}
      free-disk-space: ${{ matrix.target == 'cuda' }}
      prepare: git clone https://huggingface.co/spaces/<owner>/<space>
```

| Input | Default | Meaning |
|---|---|---|
| `target` | empty | Dockerfile stage to build. Empty builds the last stage. It also names the GitHub Actions cache scope. |
| `suffix` | empty | Suffix for each image tag, for example `-cuda` |
| `prepare` | empty | Shell commands that run after the checkout and before the build |
| `free-disk-space` | `false` | Remove big unused tools from the GitHub-hosted runner before a build on it |
| `context` | `.` | Build context path |
| `alert-server` | `true` | Build on buildkit of alert-server when it answers. `false` always builds on the GitHub-hosted runner. |
| `push` | `false` | Push the image of a manual run on a branch other than the default branch, with the branch name as the tag |

The output `builder` is `alert-server` or `github`. Each build also keeps its result as the artifact `build-result-<target>` for one day.

## pr-report

`pr-report.yml` comments one summary of all `docker-build.yml` builds of the run on the open pull request of the branch. A tool that follows the pull request then learns that all builds ended. Call it after the build jobs:

```yaml
jobs:
  build:
    # the build job or the matrix of build jobs, as above
  report:
    needs: build
    if: always()
    uses: ALERTua/ci-workflows/.github/workflows/pr-report.yml@v4.0.0
    permissions:
      pull-requests: write
```

The comment looks like this:

| Target | Result | Builder | Build step |
|---|---|---|---|
| `cpu` | success | alert-server | 13 s |
| `cuda` | success | alert-server | 14 s |

A run on a branch without an open pull request gets no comment. A pull request from a fork gets no comment, because its token is read-only. A failed comment does not turn the run red.

These conditions must stay true:

- The Tailscale trust credential has the subject `repo:*` and the custom claim `repository_owner_id` = `8375129`, and gives `tag:github-ci`. GitHub gives older repositories the subject `repo:ALERTua/<repository>:...` and newer ones the immutable subject `repo:ALERTua@8375129/<repository>@<id>:...`, so the credential matches the account number, not the account name.
- The tailnet policy gives `tag:github-ci` only `tcp:1234` on alert-server.
- buildkit on alert-server listens on `100.76.242.86:1234`.

## changes

`changes.yml` tells whether a push changes code, so that the caller skips its tests and builds for a push of only docs. `paths-ignore` of the `pull_request` trigger looks at the whole diff of the pull request. When a pull request already changes code, a later push of only `.md` files still runs everything. `changes.yml` compares the push with the head of the pull request before it.

```yaml
jobs:
  changes:
    uses: ALERTua/ci-workflows/.github/workflows/changes.yml@v4.2.0
    permissions:
      contents: read
  test:
    needs: changes
    if: needs.changes.outputs.code == 'true'
    # the steps of the tests
  build:
    needs: test
    # docker-build.yml as above; it is skipped when test is skipped
```

| Input | Default | Meaning |
|---|---|---|
| `ignore` | `\.md$` | Extended regular expression. A push whose changed files all match it does not change code. |

The output `code` is `false` only for a later push to a pull request that changes only files that match `ignore`. A new pull request, a force push whose old head is gone, a push to a branch, a tag and a manual run give `true`. A skipped job does not block a merge, unless a ruleset or a branch protection requires that check.

## dependabot-merge

`dependabot-merge.yml` merges a pull request of Dependabot after the checks of the caller pass. The caller runs it as a job that needs the check jobs, so the repository needs no branch protection and no auto-merge setting. By default it merges patch and minor updates with a squash. A major update, and an update without a semver type, for example a submodule commit, stay open for a person.

```yaml
on:
  pull_request:

jobs:
  checks:
    # the checks of the repository
  dependabot-merge:
    needs: checks
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    uses: ALERTua/ci-workflows/.github/workflows/dependabot-merge.yml@v4.3.0
    permissions:
      contents: write
      pull-requests: write
```

| Input | Default | Meaning |
|---|---|---|
| `update-types` | `version-update:semver-patch version-update:semver-minor` | Space-separated update types to merge, as the `update-type` output of `dependabot/fetch-metadata` |
| `merge-method` | `squash` | `merge`, `squash` or `rebase` |

The merge uses the `GITHUB_TOKEN` of the run. GitHub starts no workflow for a push that this token makes, so the push of the merge to the default branch runs no CI and no Release Drafter. The next push of a person runs them again. To run a workflow after the merge, for example the Docker build of the default branch, use `dispatch-workflows.yml` below.

| Output | Meaning |
|---|---|
| `merged` | `true` when the run merged the pull request. Empty when the update type stays for a person. |

## dispatch-workflows

`dispatch-workflows.yml` starts workflows of the caller repository with `workflow_dispatch`. GitHub starts a `workflow_dispatch` run also for the `GITHUB_TOKEN`, so this workflow brings back the runs that the merge of `dependabot-merge.yml` does not start. Each started workflow needs the `workflow_dispatch` trigger.

```yaml
jobs:
  dependabot-merge:
    # as above
  dependabot-dispatch:
    needs: dependabot-merge
    if: needs.dependabot-merge.outputs.merged == 'true'
    uses: ALERTua/ci-workflows/.github/workflows/dispatch-workflows.yml@v4.3.0
    permissions:
      actions: write
    with:
      workflows: docker-image.yml
```

| Input | Default | Meaning |
|---|---|---|
| `workflows` | none, required | Space-separated file names of the workflows to start |
| `ref` | the default branch | The branch or tag to run the workflows on |

## release-draft

`release-draft.yml` runs [Release Drafter](https://github.com/release-drafter/release-drafter). It writes an unpublished draft of the next release from the merged pull requests of the caller. The caller keeps its triggers:

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

jobs:
  release-draft:
    uses: ALERTua/ci-workflows/.github/workflows/release-draft.yml@v4.4.0
    permissions:
      contents: write
      pull-requests: read
```

| Input | Default | Meaning |
|---|---|---|
| `dry-run` | `false` | Write the draft only to the log of the run |
| `from` | the last published release | Tag, branch or commit to compare with |

The caller also needs the file `.github/release-drafter.yml`. It extends the [shared configuration](.github/release-drafter.yml) and holds only the keys that differ. A key of the caller replaces the shared key:

```yaml
_extends: ci-workflows:release-drafter.yml

name-template: 'v$NEXT_PATCH_VERSION'
tag-template: 'v$NEXT_PATCH_VERSION'

header: |
  ![](/images/icon.png)
footer: |

  A text after the list of changes.
```

`header` and `footer` join the shared text without a separator, so start `footer` with an empty line.

The two parts reach the callers in different ways:

- The workflow, with the version of Release Drafter, comes with a new tag of this repository. Dependabot of the caller proposes the update.
- The shared configuration comes from the default branch. A change of it works in all callers at their next run, also in a caller with an old tag. Before you merge such a change, make sure that the older version of Release Drafter accepts it too.

`release-draft-test.yml` makes a dry run for each pull request that changes the workflow or the shared configuration. It fails when a new version of Release Drafter refuses the shared configuration. It does not test the keys that a caller adds.
