# Builder setup

This guide sets up a Docker image builder for the GitHub repositories of one GitHub account. buildkit is the build engine of Docker. It runs on a server of your own. A tailnet is a private network of Tailscale. A GitHub-hosted runner joins your tailnet without a secret and sends the build to buildkit on the server. buildkit runs the build steps with its own layer cache and pushes the image to ghcr.io. When the server does not answer, the build runs on the GitHub-hosted runner with the GitHub Actions cache.

The [docker-build](../README.md#docker-build) section of the README gives the inputs, the image tags and the examples of `docker-build.yml`. This guide does not repeat them.

## Values to fill in

| Placeholder | Meaning | How to get it |
|---|---|---|
| `<owner>` | GitHub account that owns the repositories | the account name |
| `<owner-id>` | number of that account | `gh api users/<owner> --jq .id` |
| `<server>` | Tailscale name of the server | `tailscale status` |
| `<server-ip>` | Tailscale IPv4 address of the server | `tailscale ip -4` on the server |
| `<state-path>` | folder on the server for the buildkit cache | step 1 |
| `<client-id>`, `<audience>` | identifiers of the Tailscale trust credential | step 4 |

## How a build runs

- The job of `docker-build.yml` joins the tailnet in the step "Join the tailnet without a key". OIDC (OpenID Connect) lets GitHub give each job a signed token that names the repository. Tailscale workload identity federation accepts this token in place of a key. The job joins with the tag `tag:github-ci`.
- If the join fails, the log of that step shows `token exchange failed with status 403`. The step has `continue-on-error`, so the GitHub API shows the step as `success`. The page of the trust credential in the Tailscale admin console shows the last error of the exchange.
- The step "Check whether buildkit on alert-server answers" tries the buildkit port for 15 seconds. The route through the tailnet can need a few seconds after the join.
- If the port answers, the step "Use buildkit on alert-server" connects the `remote` driver of `docker/setup-buildx-action` to the server.
- If the port does not answer, or the `remote` driver fails, the step "Use a builder on this runner" makes a builder on the GitHub-hosted runner. The build then runs on GitHub.
- If the server fails during a build, that build fails. It does not move to GitHub.
- buildkit pushes the image from the server to ghcr.io. It uses the login that the step "Log in to ghcr.io" makes in the job.
- buildkit keeps its own layer cache on the server. Thus a build on the server uses no `type=gha` cache.
- The summary of the run shows `Builder: alert-server` or `Builder: github`. The output `builder` gives the same value.

### The subject of the token

The subject is the `sub` claim of the GitHub OIDC token. GitHub gives it in two formats:

- An older repository has `repo:<owner>/<repository>:...`.
- A newer repository has the immutable format `repo:<owner>@<owner-id>/<repository>@<id>:...`.

The trust credential has the subject `repo:*` and the custom claim `repository_owner_id` with the value `<owner-id>`. Thus it accepts both formats, and only the repositories of your account. Do not narrow the subject to one of the two formats. The account name is not a safe match, because another account can have a name that starts with the same letters.

## 1. Server and storage

- The server needs Linux, Docker Engine with Compose v2, and Tailscale on the host with an IPv4 address in the tailnet.
- buildkit needs overlayfs on `<state-path>`. ext4, xfs, btrfs and ZFS 2.2 or later work. A FUSE file system does not work. On Unraid, `/mnt/user/...` is FUSE, so use a pool path such as `/mnt/<pool>/...`.
- To make sure that overlayfs works, run this test as root in an empty folder on the same file system:

```bash
mkdir -p t/l t/u t/w t/m
mount -t overlay overlay -o lowerdir=t/l,upperdir=t/u,workdir=t/w t/m
umount t/m
rm -rf t
```

- On Unraid, give the share of `<state-path>` the setting `Secondary storage: None`. With an array as secondary storage, the mover moves the cache to the array and breaks buildkit.
- On a ZFS array disk of Unraid, a top-level share folder is a ZFS dataset. `rmdir` on it fails with `Device or resource busy`. To remove an empty one, run `zfs destroy <disk>/<share>`.

## 2. The buildkit stack

Make a folder on the server with these two files. Replace `<server-ip>` and `<state-path>`.

`compose.yaml`:

```yaml
services:
  buildkitd:
    # https://hub.docker.com/r/moby/buildkit/tags
    image: moby/buildkit:buildx-stable-1
    container_name: buildkitd
    restart: unless-stopped
    # rootful buildkitd needs privileged mode for overlay mounts and build containers
    privileged: true
    command: ["--config", "/etc/buildkit/buildkitd.toml"]
    ports:
      # Tailscale address only, no TLS: the Tailscale policy decides who can send builds.
      - <server-ip>:1234:1234
    volumes:
      - ./buildkitd.toml:/etc/buildkit/buildkitd.toml:ro
      - <state-path>:/var/lib/buildkit
    # No networks key: the stack gets its own network. Build steps run third-party code,
    # so they must not reach the other containers of the server.
    healthcheck:
      test: ["CMD", "nc", "-z", "127.0.0.1", "1234"]
      interval: 30s
      timeout: 5s
      start_period: 10s
      retries: 3
```

`buildkitd.toml`:

```toml
[grpc]
  # compose.yaml publishes the port only on the Tailscale address. The unix socket is for buildctl.
  address = ["tcp://0.0.0.0:1234", "unix:///run/buildkit/buildkitd.sock"]

# No insecure-entitlements: build steps never get the privileges of the host.

[worker.oci]
  enabled = true
  # fail at start instead of a silent fallback to the slow native snapshotter
  snapshotter = "overlayfs"
  gc = true

# buildkitd runs these policies in order at start and after each build, at most once a minute.
# A policy without size values deletes each record that it selects. A policy with size values deletes
# the least recently and least often used records until the whole cache fits.
[[worker.oci.gcpolicy]]
  filters = ["type==source.local", "type==source.git.checkout"]
  keepDuration = "48h"

[[worker.oci.gcpolicy]]
  keepDuration = "4320h"

[[worker.oci.gcpolicy]]
  reservedSpace = "10GB"
  maxUsedSpace = "200GB"
  minFreeSpace = "100GB"

[[worker.oci.gcpolicy]]
  all = true
  reservedSpace = "10GB"
  maxUsedSpace = "200GB"
  minFreeSpace = "100GB"

[worker.containerd]
  enabled = false
```

The garbage collection keeps the cache that a build used in the last half year, and at most 200 GB of cache. Change `maxUsedSpace` and `minFreeSpace` to fit the disk. buildkit reads `200GB` as 200 GiB.

Start Tailscale on the server first. Then start the stack with `docker compose up -d` in that folder. Then make sure of three things:

- `docker logs buildkitd` shows `snapshotter:overlayfs` and `running server on [::]:1234`.
- `ss -ltn | grep 1234` shows only `<server-ip>:1234`.
- `docker exec buildkitd buildctl debug workers -v` shows the 4 GC policies.

### Traps of a running stack

- Docker can publish the port only when the Tailscale address exists. If `buildkitd` does not start after a reboot of the server, start the stack again after Tailscale is up.
- The stack has its own bridge network. `docker inspect buildkitd` shows that network mode. A `RUN` step reaches the internet and the LAN through the gateway of that network. It does not reach the containers of the other Docker networks of the server.
- A `RUN --mount=type=cache` mount cannot use a host folder. The cache mounts stay in the buildkit state in `<state-path>`.

## 3. Test from a tailnet device

On another device in the tailnet, run:

```bash
docker buildx create --name bk-test --driver remote tcp://<server-ip>:1234
docker buildx inspect --bootstrap bk-test
printf 'FROM alpine\nRUN echo ok\n' | docker buildx build --builder bk-test -
docker buildx rm bk-test
```

The LAN address of the server must not answer on port 1234.

## 4. Tailscale

Add these parts to the tailnet policy file. The editor runs the `tests` at each save and refuses a policy that fails them.

```hujson
"tagOwners": {
	"tag:github-ci": ["autogroup:admin"],
},
"hosts": {
	"<server>": "<server-ip>",
},
"grants": [
	// GitHub Actions jobs reach only buildkit on the server
	{
		"src": ["tag:github-ci"],
		"dst": ["host:<server>"],
		"ip":  ["tcp:1234"],
	},
],
"tests": [
	{
		"src":    "tag:github-ci",
		"accept": ["<server>:1234"],
		"deny":   ["<server>:22"],
	},
],
```

The policy has no deny rule. Thus each other grant must leave `tag:github-ci` out. A grant with `"src": ["*"]` also covers `tag:github-ci`. In such a grant, list the sources one by one instead of `*`.

Make the trust credential in the admin console: Settings, Trust credentials, Credential, OpenID Connect.

- Issuer: GitHub.
- Subject: `repo:*`.
- Custom claim: key `repository_owner_id`, value `<owner-id>`.
- Scope: Auth keys, write. Tag: `tag:github-ci`.

Copy the Client ID into `<client-id>` and the Audience into `<audience>`. They are identifiers, not secrets. They stay in the workflow file. The section [The subject of the token](#the-subject-of-the-token) gives the reason for `repo:*`.

## 5. The shared workflow repository

1. Create the public repository `<owner>/ci-workflows`. Each repository of the account, also a private one, can call a workflow of a public repository.
2. Find the newest version tag of `https://github.com/ALERTua/ci-workflows`. `gh release list -R ALERTua/ci-workflows` or `git ls-remote --tags https://github.com/ALERTua/ci-workflows` shows it. This guide calls it `<version tag>`.
3. Copy `.github/workflows/docker-build.yml`, `.github/workflows/pr-report.yml`, `.pre-commit-config.yaml` and `README.md` from that repository at `<version tag>`. The other workflows of the repository do not need the builder. Copy them only if you want them.
4. In `docker-build.yml`, set the `env` block: `TS_CLIENT_ID` to `<client-id>`, `TS_AUDIENCE` to `<audience>`, `BUILDKIT_HOST` to `<server-ip>`. Keep `BUILDKIT_PORT` at `"1234"`, or change it together with `compose.yaml` and the Tailscale grant.
5. Replace `ALERTua` with `<owner>` in the examples of the workflow and of the README. In the README, also replace the account number and the IP address in the list of conditions that must stay true.
6. The workflow calls the server `alert-server` in the input name, in the output value, in the step names and in the summary. You can rename the output value and the summary text. If you rename the input, rename it in each caller too.
7. Run `pre-commit run --all-files`, commit, and push. Then make your first version tag, for example `v1.0.0`, and push it.
8. Give each later release a new version tag. Never move a tag, because the callers refer to the tags.

A push of a file in `.github/workflows` needs a token with the `workflow` scope. `gh` with a token that has only the `repo` scope fails. A plain `git push` through Git Credential Manager works.

## 6. Connect a repository

Replace the build job of the repository with a job that calls the shared workflow. Keep the triggers, `concurrency` and the tests in the repository, because a reusable workflow cannot have its own triggers. Replace `<version tag>` with the newest version tag of `<owner>/ci-workflows`.

```yaml
on:
  workflow_dispatch:
    inputs:
      alert-server:
        description: Build on the server when it answers. Off builds on GitHub.
        type: boolean
        default: true
      push:
        description: Push the image of a manual run on a branch other than the default branch
        type: boolean
        default: false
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
    uses: <owner>/ci-workflows/.github/workflows/docker-build.yml@<version tag>
    permissions:
      contents: read # checkout
      packages: write # push of the image to ghcr.io
      id-token: write # Tailscale accepts the GitHub OIDC token instead of a key
    with:
      alert-server: ${{ github.event_name != 'workflow_dispatch' || inputs.alert-server }}
      push: ${{ github.event_name == 'workflow_dispatch' && inputs.push }}
```

The [docker-build](../README.md#docker-build) section of the README gives the other inputs: `target`, `suffix`, `prepare`, `free-disk-space` and `context`.

The job below is optional. It comments one table of all builds of the run on the open pull request of the branch. Add it after the build jobs while you work on the repository. Remove it when the work ends.

```yaml
  report:
    needs: build
    if: always()
    uses: <owner>/ci-workflows/.github/workflows/pr-report.yml@<version tag>
    permissions:
      pull-requests: write # comment of the build results on the pull request
```

Add Dependabot for `github-actions` in each repository. Pin each third-party action by its full commit SHA, with the version in a comment, as `docker-build.yml` does. Dependabot then updates the SHA and the comment together. Refer to `<owner>/ci-workflows` by its version tag, and Dependabot proposes each newer tag.

## 7. Make sure that it works

1. Start the workflow by hand on a branch with `alert-server` on.
2. Make sure that the summary of the run shows `Builder: alert-server`.
3. Make sure that the log of the step "Join the tailnet without a key" has no `403`.
4. Start a second run on the same branch. It builds in seconds, because buildkit keeps the layers.
5. Start a run with `alert-server` off. Make sure that the summary shows `Builder: github`.

## Security

- A pull request from a fork gets no OIDC token. Thus its code never reaches the server. An approval of the runs of outside contributors does not protect the server.
- `pull_request_target` and `workflow_run` run with the rights of the repository and get an OIDC token. `docker-build.yml` does not join the tailnet for these two events. Do not join the tailnet with the trust credential in another workflow that runs the code of a pull request under such an event.
- A pull request of Dependabot builds on GitHub only. Its code is new dependency versions that nobody reviewed yet.
- A build step runs the code of each package that the Dockerfile installs. buildkit has its own Docker network, so a build step does not reach the other containers of the server. A build step reaches the internet and the LAN.
- `buildkitd.toml` has no `insecure-entitlements`. Thus a build step never gets the privileges of the host.
- The grant for `tag:github-ci` is the only rule for CI jobs. Each member of the tailnet and each tag that has access to all ports can also send builds to port 1234.

## Traps

- Call `docker-build.yml` from a job that gives `contents: read`, `packages: write` and `id-token: write`. Without `id-token: write`, the job cannot join the tailnet, and the build runs on GitHub.
- To build on GitHub, for example to compare the build time, set `alert-server: false`. Do not stop the buildkit stack for this.
- GitHub checks the `permissions` block of a job before its `if` condition. A job that requests `pull-requests: write` fails for each caller that does not give it, also when the job does not run. For this reason, the comment is in its own workflow `pr-report.yml`.
- A token that the caller passes as a secret into a reusable workflow cannot comment. The error is `Resource not accessible by integration (addComment)`.
- Each build keeps its result as the artifact `build-result-<target>` for one day. `pr-report.yml` reads these artifacts.
- Each build that pushes leaves 3 versions of each image on ghcr.io: the index with the tags, the platform manifest and the attestation manifest. When a later build takes the tag, the old 3 versions stay without a tag.
- `cancel-in-progress: true` cancels a running build when you start a second run on the same branch.
- GitHub keeps at most 10 GB of Actions cache for one repository. A big image on the GitHub-hosted runner often builds without its cache.
