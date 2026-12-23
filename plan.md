# Validation plan: the rootless Docker job fix

**Subject:** [500B/testcontainers-go#1](https://github.com/500B/testcontainers-go/pull/1), "fix(ci): run the rootless Docker job against rootless Docker". Head `34b1325`, 2 commits, +38/−6 in 2 files. It was opened and tested on `main` at `7c8ce26`. `main` is now at `21ca734`, 98 commits further on.

**Written:** 21 December 2026. Updated the same day, after the fork's `main` was brought level with the upstream project, and on 23 December, when the temporary workflow was started.

**Status:** analysis done, runner results pending. I read the code, the tools the job depends on, and the PR's existing CI logs. The temporary workflow for Step 2 was first pushed on 21 December, when no workflow could start in the fork. It was pushed again on 23 December, after workflows were enabled there. Its results are not in this document yet. The PR's own branch is untouched.

Line numbers refer to `main` at `21ca734`, or to the PR's branch where it says so.

## Summary

1. **The problem is real.** Since December 2024 the CI job "Test with Rootless Docker" has started a rootless Docker daemon and then run the whole core test suite on the runner's ordinary, rootful daemon. The job stayed green, so nothing flagged it.
2. **The PR fixes it.** Its CI run on 22 October 2026 shows both rootless jobs passing with every test on the rootless daemon: 811 tests, 10 skipped, none failed. The other test jobs were unaffected.
3. **The PR is close to the best fix, but two of its choices are not settled.**
   - It leaves the rootful daemon running. Testcontainers quietly falls back to that daemon whenever the rootless one doesn't answer, so the job could go back to testing the wrong daemon and still pass. Stopping the rootful daemon (two lines) would rule that out. Nobody has tried it.
   - It makes the rootless daemon run containers without cgroups. That costs one test and needs a change to test code. Giving the daemon access to the runner user's systemd session might avoid both. Nobody has tried that either; the PR lists it as a follow-up.
4. **The evidence is two months old.** The job installs whichever Docker is newest on the day (29.9.2 then, at least 29.9.3 now). `main` has since moved 98 commits ahead of the PR, with about 3,100 changed lines in the core tests that have never run on a rootless daemon.
5. **What settles it:** one run of a temporary workflow on GitHub's runners, about 20 minutes. It is in the appendix, linted, and was started on 23 December. Its results are not in this document yet.

## Terms

- **Rootful daemon:** the Docker daemon that GitHub's runners come with. It runs as root and listens on `/var/run/docker.sock`.
- **Rootless daemon:** a second Docker daemon that runs as the unprivileged `runner` user. The job starts it with `docker/setup-docker-action`, and it listens on `~/setup-docker-action/run-<id>/docker.sock`.
- **Core suite:** `make test-unit` in the repository root. It had 811 tests when the PR was tested; `main` has more now.
- **Docker CLI context:** a setting in `~/.docker/config.json` that tells the `docker` command which daemon to talk to. Only the `docker` command reads it.

## State before the PR

This is what `main` does today.

1. The job's only rootless-specific step is `docker/setup-docker-action` with `rootless: true` (`.github/workflows/ci-test-go.yml:107-111`).
2. The action starts a rootless daemon and switches the Docker CLI context to it. It exports `DOCKER_HOST` only with `set-host: true`, and the default is `false`.
3. Testcontainers for Go does not read CLI contexts. It tries these in order (`internal/core/docker_host.go:142-175`):
   1. `tc.host` in `~/.testcontainers.properties`
   2. the `DOCKER_HOST` environment variable
   3. a value passed in the Go context
   4. `/var/run/docker.sock`
   5. `docker.host` in the properties file
   6. the usual rootless socket locations

   If a candidate does not answer, it moves on to the next one without reporting an error (line 162).
4. On a runner the first three are unset and `/var/run/docker.sock` exists. The tests use the rootful daemon.

What follows from that:

- The job repeats the ordinary core job. It tests nothing about rootless Docker.
- `TestContainerCapAdd` and `TestDockerContainerResources`, which skip themselves on a rootless daemon, run.
- The last step, `scripts/check_environment.sh`, uses the `docker` command. It inspects the rootless daemon, which did nothing, so it always passes.
- The job is green, and the pipeline's final `end` job counts it as a pass (`.github/workflows/ci.yml:253`).

**How it got this way.** Commit [`06249a83`](https://github.com/testcontainers/testcontainers-go/commit/06249a8362c92dfbca392498d53938ea4629eebd) (10 December 2024) replaced `ScribeMD/rootless-docker` with the official action. The old action stopped the rootful daemon, and the workflow then deleted `/var/run/docker.sock`, so the rootless daemon was the only one Testcontainers could find. The new action leaves the rootful daemon running, and the commit dropped the deletion step.

**How sure this is.** Each of the four points is confirmed in source. I have not seen a log of the unfixed job: this fork has never run it, and I cannot read the upstream project's logs. There is indirect confirmation. The PR's first commit only added `DOCKER_HOST`, and 191 tests failed because the rootless daemon could not start a single container. A job that had really been using that daemon could not have been green. Step 2 of the plan observes the unfixed job directly.

## State after the PR

| Change | Where, in the PR's branch | Effect |
|---|---|---|
| `set-host: true` | `ci-test-go.yml:66` | The action exports `DOCKER_HOST` with the rootless socket. Testcontainers and the `docker` command both use the rootless daemon. |
| `daemon-config` with `native.cgroupdriver=cgroupfs` | `ci-test-go.yml:70` | The rootless daemon runs containers without cgroups. It reports its cgroup driver as `none`. |
| New step "Verify the tests use rootless Docker" | `ci-test-go.yml:77` | Before checkout, the job fails if `DOCKER_HOST` is empty or the daemon there does not report `name=rootless`. |
| Skip in `TestGenericContainer_pause_start_withReuse` | `reuse_test.go:50` | The test skips when the cgroup driver is `none`, because such a daemon cannot pause a container. |

**Why the second change is there.** With `DOCKER_HOST` alone, no container could start. The daemon picked the systemd cgroup driver. runc could not reach a systemd session belonging to the `runner` user, asked the system-wide systemd instead, and was refused with "Interactive authentication required". That message appears 555 times in the first commit's [job log](https://github.com/500B/testcontainers-go/actions/runs/39825543360/job/119990100276).

**Measured result.** CI run [39835174140](https://github.com/500B/testcontainers-go/actions/runs/39835174140) on the PR head, 22 October 2026, with `main` at `7c8ce26` and Docker 29.9.2 on the `ubuntu-24.04` runner image:

| | Rootless job, Go 1.26 | Rootless job, Go 1.27 | Ordinary core job, Go 1.26 |
|---|---|---|---|
| Tests | 811 | 811 | 811 |
| Skipped | 10 | 10 | 7 |
| Failed | 0 | 0 | 0 after one retry |
| Daemon the tests resolved | rootless socket, 13 of 13 times | rootless socket, 13 of 13 times | `/var/run/docker.sock`, 14 of 14 times |

Testcontainers prints the daemon it resolved once per test program; that is what the last row counts.

The three extra skips in the rootless jobs are `TestContainerCapAdd` and `TestDockerContainerResources` (both say "requires a rootful runtime") and `TestGenericContainer_pause_start_withReuse` (the PR's new skip). The lists are identical for both Go versions. The pause test still passes in the ordinary, reaper-off, Podman and Testcontainers Cloud jobs.

**What the PR leaves as it is:**

- The rootful daemon keeps running, so the silent fallback is still available.
- Containers run without cgroups. A rootless Docker installed the usual way on a systemd machine has them, so the job tests a less common setup.
- The new step checks once, before the tests, using the environment and the `docker` command. It does not watch what the tests resolve later.
- Testcontainers' own search for a rootless socket (item 6 above) is not exercised end to end. Before December 2024 it was.

## The fundamental change needed

**In this job, every container must be started by a rootless daemon, and the job must fail when that is not so.**

That takes three things:

1. **A route Testcontainers follows.** `DOCKER_HOST`, or a socket in a place it searches. A CLI context is not one.
2. **No quiet way back.** Either there is no rootful daemon to fall back to, or something fails the job when the fallback is taken.
3. **A rootless daemon that works on a GitHub runner.** With the action's defaults it cannot start containers there.

It is a change to CI configuration only. The library behaves as documented and needs no change.

Parts 1 and 3 make the job test the right thing today. Part 2 is what stops the last two years from repeating: the original fault was not that the job broke, but that it kept passing while testing something else.

## Is the PR the best way to make that change?

**Verdict: not quite, as far as can be told without a runner.** Part 1 is as good as it gets. Part 2 has a gap that two more lines would close. Part 3 works, but may not be the best choice; only a run on a GitHub runner can tell.

Merging the PR as it stands would still be a clear improvement on `main`, provided it passes on today's `main` with today's Docker (Step 2, `pr-head`). The open points decide whether it is the final shape.

### Part 1, the route: best available

The PR adds `set-host: true`, one line. The alternatives are all worse:

| Alternative | Why not |
|---|---|
| Pass the action's `sock` output as `DOCKER_HOST` on each step | Same effect, more lines. |
| Delete the rootful socket and point `XDG_RUNTIME_DIR` at the action's directory, so the library finds the socket itself | Ties the job to the action's directory layout, and changes `XDG_RUNTIME_DIR` for every later step. |
| Teach the library to read CLI contexts | A product feature, not a CI fix. |

### Part 2, no quiet way back: incomplete

The PR's verify step is one check at one moment. The library resolves its daemon again in every test program, 13 times in a core run. If the rootless daemon stops answering part-way through, the library moves on to `/var/run/docker.sock` and the job can still pass. That is unlikely on any one run, but it is the same kind of silent failure the PR exists to remove.

There is a second way in. Several tests clear or replace `DOCKER_HOST` (`provider_test.go:133` and `:236`), and the first resolution in a test program is cached for the rest of it. No test resolves the daemon under a changed `DOCKER_HOST` today (13 of 13 resolved the rootless socket), but nothing prevents a future one from doing so.

**Recommended addition:** stop the rootful daemon and delete its socket straight after the setup step. A failed resolution then becomes an error instead of a detour. This is what the job did until December 2024. Keep the verify step as well, for its clear early message.

**Risk:** some test may rely on `/var/run/docker.sock` existing. The suite has only run with it present since December 2024. Step 2 tests this.

### Part 3, a working daemon: proven, possibly not the best

The PR sets `native.cgroupdriver=cgroupfs`, which a rootless daemon turns into `none`. This is the standard way to run rootless Docker without systemd, and CI shows it works. It costs the pause test and needs the change in `reuse_test.go`. Nothing else in the suite needs cgroups: every other test passed without them.

**Alternative:** let the daemon reach the `runner` user's systemd session. That means enabling lingering for the user and passing `DBUS_SESSION_BUS_ADDRESS` to the setup step. The default systemd driver should then work, the pause test would run, and `reuse_test.go` would need no change.

- Why it may work: runc looks at `DBUS_SESSION_BUS_ADDRESS` first, and the action passes the step's environment to the daemon.
- Why it may not: the daemon is started outside the user's systemd session, so systemd has to move each container's process across that boundary.

**Recommendation:** adopt it only if Step 2 shows it is green, small and stable. Otherwise the PR's choice stands.

### The verify step and the test change

- **Verify step.** The logic is right. I ran it against a stand-in `docker` command for all four cases (no `DOCKER_HOST`, rootless, rootful, unreachable) and it passed only for rootless. Two small flaws:
  - For an unreachable daemon it says "not running in rootless mode".
  - `docker info | grep -q` draws a new warning (SC2337) from actionlint 1.7.12 with shellcheck 0.12.0. It is harmless here, because the step does not run with `pipefail`. The PR description says there are no new findings.

  The version in the sketch below fixes both and passes the same four cases.
- **Test change.** It checks the capability the test needs, and changes nothing elsewhere: the pause test passes in the four other jobs. It is needed only while the daemon runs without cgroups.

### Two corrections to the PR's wording

- The description says "Validated locally, because this fork had no CI runs yet". It has had two since. They are the stronger evidence and should be cited.
- The description and the YAML comment say the runners have no systemd user session. That was not observed; the author's sandbox had no systemd at all. The session may exist and only be out of the daemon's reach. Step 2 prints the facts.

### The job I expect to recommend

A sketch, not applied anywhere. It assumes Step 2 confirms that stopping the rootful daemon breaks nothing and that the systemd-session alternative does not win.

```yaml
      - name: Setup rootless Docker
        if: ${{ inputs.rootless-docker }}
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: true        # from the PR
          daemon-config: |      # from the PR
            {
              "exec-opts": ["native.cgroupdriver=cgroupfs"]
            }

      # New: leave Testcontainers nothing to fall back to.
      - name: Stop rootful Docker
        if: ${{ inputs.rootless-docker }}
        run: |
          sudo systemctl stop docker.socket docker.service
          sudo rm -f /var/run/docker.sock

      # From the PR, without the pipe.
      - name: Verify the tests use rootless Docker
        if: ${{ inputs.rootless-docker }}
        run: |
          if [ -z "${DOCKER_HOST:-}" ]; then
            echo "::error::DOCKER_HOST is not set: the tests would not run against rootless Docker"
            exit 1
          fi
          if ! security_options="$(docker info --format '{{json .SecurityOptions}}')"; then
            echo "::error::Cannot reach the Docker daemon at ${DOCKER_HOST}"
            exit 1
          fi
          if [[ "${security_options}" != *name=rootless* ]]; then
            echo "::error::The Docker daemon at ${DOCKER_HOST} is not running in rootless mode"
            exit 1
          fi
          echo "Testcontainers will use rootless Docker at ${DOCKER_HOST}"
```

## Validation plan

### Step 1: review the code and the existing CI logs (done)

The results are in "What is checked and what is not" below.

### Step 2: one run of the temporary workflow (started 23 December)

The workflow in the appendix runs nine jobs in parallel. Seven set the job up in different ways and run the tests; two check that the verify step rejects a wrong daemon.

| Name | Code under test | How the setup differs from the PR | Full suite | Question | Expected |
|---|---|---|---|---|---|
| `before-pr` | `main` (`21ca734`) | No `set-host`, no `daemon-config` | Yes | Does the unfixed job really test the rootful daemon? | Tests resolve `/var/run/docker.sock`. Every container is created on the rootful daemon. The PR's verify step fails. |
| `pr-old-base` | PR head alone, on the base it was tested on in October | Nothing | Yes | Does what passed in October still pass with today's Docker and runner image? | Green, with October's totals: 811 tests, 10 skipped. |
| `pr-head` | PR head merged with `main`, which is what the PR's own pipeline tests now | Nothing | Yes | Does the PR pass on today's `main`? | Green and no container on the rootful daemon, but unknown for the tests added in the 98 newer commits. |
| `host-only` | PR head merged with `main` | No `daemon-config` | No | Is the cgroup setting still needed with today's Docker and runner image? | Containers fail to start. |
| `no-rootful` | PR head merged with `main` | Rootful daemon stopped, socket deleted | Yes | Does anything need the rootful daemon? | Same as `pr-head`. |
| `user-session` | PR head merged with `main` | No `daemon-config`; lingering and `DBUS_SESSION_BUS_ADDRESS` instead | Yes, if containers start | Can the rootless daemon keep its cgroups? | Unknown. This is the experiment. |
| `discovery` | PR head merged with `main` | No `set-host`; rootful daemon stopped; `XDG_RUNTIME_DIR` points at the action's directory | No | Does the library still find a rootless daemon by itself? | Tests resolve the rootless socket and containers start. |
| guard: rootful | none | `DOCKER_HOST` points at `/var/run/docker.sock` | No | Does the verify step reject a rootful daemon? | The step fails. |
| guard: dead socket | none | `DOCKER_HOST` points at a socket that does not exist | No | Does it reject an unreachable daemon? | The step fails. |

Each of the seven also:

- prints the runner's facts: whether `runner` has a systemd session, where its session bus is, and which cgroup controllers it has
- records both daemons' container events while the tests run, so "which daemon did the work" is counted, not inferred
- runs four telltale tests first and compares the outcome with the "Expected" column, failing the job on a mismatch. The full suite still runs after a mismatch, as long as containers start
- asks the daemon for a container with a 64 MB memory limit and prints the limit the container actually got
- writes the totals and the list of skipped and failed tests to the job summary

**How to run it.** The appendix file is on the branch `claude/sharp-gauss-cmza6d` as `.github/workflows/tmp-validate-rootless.yml`. It runs only on that branch, and only when a push changes that file. Every job checks out the commit it tests, so neither `main` nor the PR branch is touched.

**Cost.** About 20 minutes, set by the slowest job. The repository is public, so the runner time is free.

**Why not locally.** This sandbox has no systemd and cannot start a rootless daemon the way a runner does.

### Step 3: decide the final shape

| If | Then |
|---|---|
| `before-pr` resolves the rootless socket | Stop. The premise no longer holds on today's runners and has to be re-examined first. |
| `pr-old-base` is red | Today's Docker or runner image broke what passed in October. The PR needs a repair before anything else. The failing tests say which. |
| `pr-old-base` is green and `pr-head` is red | The failures come from the 98 newer commits on `main`, not from the PR. They are tests that have never run on a rootless daemon: fix or skip each one, in this PR or a separate one. |
| `host-only` starts containers | The cgroup setting and the test skip are no longer needed. Drop both. |
| `no-rootful` is green | Add the "Stop rootful Docker" step. |
| `no-rootful` is red | Keep the rootful daemon, list what depends on it, and rely on the verify step. |
| `user-session` starts containers, passes the pause test and the full suite, and needs no more setup than the step in the appendix | Prefer it: remove `daemon-config` and the `reuse_test.go` change. Otherwise keep the PR's choice. |
| `discovery` does not resolve the rootless socket | Record it as a library problem, separate from this PR. The PR does not depend on it. |
| A guard job is red (the verify step let a wrong daemon through) | Fix the verify step. |

### Step 4: check it is stable

Run the chosen configuration five times. In the appendix file, keep only that entry under `include` and add `attempt: [1, 2, 3, 4, 5]` beside `include`.

Pass: five of five green, and no test needs a retry in more than one run. The suite retries a failed test up to five times, so a flaky test hides unless retries are counted.

### Step 5: update the PR (needs your go-ahead)

The PR branch `claude/sharp-ride-h2ay78` belongs to another session, so I have not touched it.

1. Merge `main` into the PR branch, which is now 98 commits behind it.
2. Apply the changes agreed in Step 3, and correct the comment and the description.
3. The push starts the real pipeline. Check it against the acceptance checklist.

### Step 6: clean up

Delete the temporary workflow from `claude/sharp-gauss-cmza6d`.

## Acceptance checklist

The PR is validated when all of these hold on its final head:

- [ ] Both "Test with Rootless Docker" jobs (Go 1.26.x and 1.27.x) are green in the real pipeline.
- [ ] Every "Resolved Docker Host" line in those jobs shows the rootless socket. None shows `/var/run/docker.sock`.
- [ ] Their skipped tests are the ordinary core job's skipped tests plus `TestContainerCapAdd` and `TestDockerContainerResources`, plus `TestGenericContainer_pause_start_withReuse` if the daemon runs without cgroups. Nothing else.
- [ ] Either the rootful daemon is stopped in the job, or its event log shows that no container was created during the tests.
- [ ] The ordinary core, reaper-off, Podman and Testcontainers Cloud jobs have the same totals and skips as before the change.
- [ ] The verify step fails for each of: no `DOCKER_HOST`, a rootful daemon, an unreachable daemon.
- [ ] Five consecutive runs of the final configuration are green.
- [ ] The workflow file adds no actionlint findings.

## What is checked and what is not

| Claim | Status | Source, or where the plan checks it |
|---|---|---|
| The action only switches the CLI context unless `set-host: true` | Checked | `docker/setup-docker-action` at `2bf61fb`: `action.yml:26-28`, `src/main.ts:83-85` |
| Testcontainers ignores CLI contexts and falls through silently | Checked | `internal/core/docker_host.go:142-175` |
| The regression came in with `06249a83` | Checked | The commit's diff |
| The unfixed job runs the suite on the rootful daemon | Inferred, not observed | The three rows above; Step 2, `before-pr` |
| With `DOCKER_HOST` alone, no container starts | Checked on CI, 22 October | [Job 119990100276](https://github.com/500B/testcontainers-go/actions/runs/39825543360/job/119990100276): 191 of 802 tests failed |
| The cause is that runc cannot reach the user's systemd session | Checked in source; the runner's state not observed | runc `v1.5.2`, `rootless_linux.go`; Step 2, runner facts |
| `cgroupfs` becomes `none` on a rootless daemon | Checked | moby `docker-v29.9.2`, `daemon/daemon_unix.go:563-588`; the job log reports `Cgroup Driver: none` |
| At the PR head both rootless jobs pass on the rootless daemon | Checked on CI, 22 October, Docker 29.9.2 | Jobs [120024113758](https://github.com/500B/testcontainers-go/actions/runs/39835174140/job/120024113758) and [120024113647](https://github.com/500B/testcontainers-go/actions/runs/39835174140/job/120024113647) |
| The rootless jobs skip exactly three more tests than the ordinary job | Checked | Same run, compared with [job 120024116599](https://github.com/500B/testcontainers-go/actions/runs/39835174140/job/120024116599) |
| The other test jobs are unaffected | Checked | Same run: ordinary, reaper-off, Podman and Testcontainers Cloud jobs |
| The verify step rejects a missing `DOCKER_HOST`, a rootful daemon and an unreachable daemon | Checked locally against a stand-in `docker` command; not on a runner | Step 2, `before-pr` and the two guard jobs |
| The PR merges cleanly with today's `main` and with the two sibling branches | Checked | Trial merges, no conflicts |
| The unfixed job, the resolution order and the tests named here are the same on today's `main` | Checked | `main` at `21ca734` |
| What passed in October still passes with today's Docker and runner image | Not checked | Step 2, `pr-old-base` |
| The PR passes on today's `main`, 98 commits newer | Not checked | Step 2, `pr-head` |
| Stopping the rootful daemon breaks nothing | Not checked | Step 2, `no-rootful` |
| The rootless daemon can keep cgroups on a runner | Not checked | Step 2, `user-session` |
| The rootless job is not flaky | Not checked; only two runs exist | Step 4 |

The CI logs linked above are kept for 90 days by default, so they expire around 20 January 2027.

## Related findings outside this PR

- **Three host-network tests never run in CI.** `TestContainerWithHostNetworkOptions`, `TestContainerWithHostNetwork` (`docker_test.go:57`, `:120`) and `TestContainerWithNetworkModeAndNetworkTogether` (`network/network_test.go:446`) skip whenever `XDG_RUNTIME_DIR` is set. GitHub's runners set it, so the tests are skipped in every job, rootful ones included.
- **The nightly "latest Docker" workflow has the same fault.** `.github/workflows/docker-projects-latest.yml:38-40` uses the action without `set-host`. The branch `claude/adoring-bohr-u0c6tp` fixes it and has a stricter verify step than this PR. The two should end up with the same one.
- **The Testcontainers Cloud job falls back to local Docker.** Its token is not passed to the reusable workflow. The branch `claude/jolly-lovelace-aot08s` fixes it.
- **The documentation names the wrong path.** `docs/features/configuration.md:90` says `${XDG_RUNTIME_DIR}/.docker/run/docker.sock`. The code checks `${XDG_RUNTIME_DIR}/docker.sock` (`internal/core/docker_rootless.go:103`).
- **The upstream project has the same unfixed job.** The fork's `main` (`21ca734`) matched upstream's on 21 December. Upstream has added three commits since (`ff4ca94`, 22 December). None of them touches this job, the core library or the core tests. The fix is worth sending upstream once it is settled here.

## Appendix: the temporary workflow

Linted with actionlint 1.7.12 and shellcheck 0.12.0. The only findings are the SC2337 warning on the two verbatim copies of the PR's verify step.

<details>
<summary><code>.github/workflows/tmp-validate-rootless.yml</code></summary>

````yaml
# TEMPORARY: validates PR #1 (rootless Docker job) on GitHub runners.
# Lives only on the scratch branch named below. Never merge it.
# Every configuration checks out the code it tests by commit, so the branch
# this file sits on does not matter. "merge-main" merges that commit of main
# into the checked-out code first, which is what the PR's own pipeline tests.
name: TEMP validate rootless job

on:
  push:
    branches:
      - claude/sharp-gauss-cmza6d
    paths:
      - .github/workflows/tmp-validate-rootless.yml

permissions:
  contents: read

concurrency:
  group: tmp-validate-rootless
  cancel-in-progress: true

jobs:
  config:
    name: "config: ${{ matrix.config }}"
    runs-on: ubuntu-latest
    timeout-minutes: 50
    # Same settings as the real job in ci-test-go.yml on main.
    env:
      TESTCONTAINERS_RYUK_DISABLED: "false"
      RYUK_CONNECTION_TIMEOUT: 60s
      RYUK_RECONNECTION_TIMEOUT: 10s
      GOWORK: "off"
    strategy:
      fail-fast: false
      matrix:
        include:
          # The job as it is on main today.
          - config: before-pr
            ref: 21ca7347063e2806501e913950e089d834c857ff # main
            merge-main: ""
            set-host: false
            daemon-config: ""
            session-bus: false
            stop-rootful: false
            discovery: false
            full-suite: true
            expect-daemon: rootful
            expect-rootful-only-tests: pass
            expect-pause-test: pass
            expect-start-test: pass
            expect-guard: failure
          # The PR's commits alone, on the base they were tested on in October.
          - config: pr-old-base
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: ""
            set-host: true
            daemon-config: '{"exec-opts": ["native.cgroupdriver=cgroupfs"]}'
            session-bus: false
            stop-rootful: false
            discovery: false
            full-suite: true
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: skip
            expect-start-test: pass
            expect-guard: success
          # The PR as its own pipeline would test it now: merged with main.
          - config: pr-head
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: 21ca7347063e2806501e913950e089d834c857ff # main
            set-host: true
            daemon-config: '{"exec-opts": ["native.cgroupdriver=cgroupfs"]}'
            session-bus: false
            stop-rootful: false
            discovery: false
            full-suite: true
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: skip
            expect-start-test: pass
            expect-guard: success
          # The PR's first commit: DOCKER_HOST only, default cgroup driver.
          - config: host-only
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: 21ca7347063e2806501e913950e089d834c857ff # main
            set-host: true
            daemon-config: ""
            session-bus: false
            stop-rootful: false
            discovery: false
            full-suite: false
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: fail
            expect-start-test: fail
            expect-guard: success
          # The PR, plus no rootful daemon to fall back to.
          - config: no-rootful
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: 21ca7347063e2806501e913950e089d834c857ff # main
            set-host: true
            daemon-config: '{"exec-opts": ["native.cgroupdriver=cgroupfs"]}'
            session-bus: false
            stop-rootful: true
            discovery: false
            full-suite: true
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: skip
            expect-start-test: pass
            expect-guard: success
          # Keep cgroups: let the daemon reach the runner user's systemd session.
          - config: user-session
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: 21ca7347063e2806501e913950e089d834c857ff # main
            set-host: true
            daemon-config: ""
            session-bus: true
            stop-rootful: false
            discovery: false
            full-suite: true
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: any
            expect-start-test: any
            expect-guard: success
          # No DOCKER_HOST: the library has to find the rootless socket itself.
          - config: discovery
            ref: 34b132538b63a7c1ad6142d28aeb4c40af45ad5a # PR head
            merge-main: 21ca7347063e2806501e913950e089d834c857ff # main
            set-host: false
            daemon-config: '{"exec-opts": ["native.cgroupdriver=cgroupfs"]}'
            session-bus: false
            stop-rootful: true
            discovery: true
            full-suite: false
            expect-daemon: rootless
            expect-rootful-only-tests: skip
            expect-pause-test: skip
            expect-start-test: pass
            expect-guard: failure
    steps:
      - name: Runner facts
        run: |
          set +e
          id
          echo "XDG_RUNTIME_DIR=${XDG_RUNTIME_DIR:-<unset>}"
          echo "DBUS_SESSION_BUS_ADDRESS=${DBUS_SESSION_BUS_ADDRESS:-<unset>}"
          ls -la "/run/user/$(id -u)"
          loginctl show-user "$(id -un)" --no-pager
          XDG_RUNTIME_DIR="/run/user/$(id -u)" systemctl --user is-system-running
          XDG_RUNTIME_DIR="/run/user/$(id -u)" busctl --user --no-pager status | head -n 8
          cat /proc/self/cgroup
          cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/cgroup.controllers"
          cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"
          systemctl is-active docker.service docker.socket
          ls -la /var/run/docker.sock /etc/docker/daemon.json
          docker --host unix:///var/run/docker.sock info \
            --format 'runner daemon: version={{.ServerVersion}} cgroup-driver={{.CgroupDriver}} images={{.Images}} security={{.SecurityOptions}}'
          exit 0

      - name: Make the runner user's systemd session reachable
        if: ${{ matrix.session-bus }}
        run: |
          sudo loginctl enable-linger "$(id -un)"
          uid="$(id -u)"
          for _ in $(seq 1 30); do
            [ -S "/run/user/${uid}/bus" ] && break
            sleep 1
          done
          ls -la "/run/user/${uid}/"
          [ -S "/run/user/${uid}/bus" ]
          echo "DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/${uid}/bus" >> "${GITHUB_ENV}"

      - name: Setup rootless Docker
        id: docker
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: ${{ matrix.set-host }}
          daemon-config: ${{ matrix.daemon-config }}

      - name: Stop rootful Docker
        if: ${{ matrix.stop-rootful }}
        run: |
          sudo systemctl stop docker.socket docker.service
          sudo rm -f /var/run/docker.sock
          if docker --host unix:///var/run/docker.sock version > /dev/null 2>&1; then
            echo "::error::The rootful daemon still answers on /var/run/docker.sock"
            exit 1
          fi

      - name: Let the library discover the rootless socket
        if: ${{ matrix.discovery }}
        env:
          ROOTLESS_SOCK: ${{ steps.docker.outputs.sock }}
        run: echo "XDG_RUNTIME_DIR=$(dirname "${ROOTLESS_SOCK#unix://}")" >> "${GITHUB_ENV}"

      # Verbatim copy of the step the PR adds.
      - name: Verify the tests use rootless Docker
        id: guard
        continue-on-error: true
        run: |
          if [ -z "${DOCKER_HOST:-}" ]; then
            echo "::error::DOCKER_HOST is not set: the tests would not run against rootless Docker"
            exit 1
          fi
          if ! docker info --format '{{json .SecurityOptions}}' | grep -q 'name=rootless'; then
            echo "::error::The Docker daemon at ${DOCKER_HOST} is not running in rootless mode"
            exit 1
          fi
          echo "Testcontainers will use rootless Docker at ${DOCKER_HOST}"

      - name: What the Docker CLI sees and can do
        run: |
          set +e
          echo "DOCKER_HOST=${DOCKER_HOST:-<unset>}  context=$(docker context show)"
          docker info --format 'CLI daemon: version={{.ServerVersion}} cgroup-driver={{.CgroupDriver}} security={{.SecurityOptions}} root={{.DockerRootDir}}'
          docker run -d --name tc-probe alpine:3 sleep 300
          echo "docker run exit code: $?"
          XDG_RUNTIME_DIR="/run/user/$(id -u)" systemctl --user list-units --no-pager 'docker-*.scope'
          docker pause tc-probe
          echo "docker pause exit code: $?"
          docker unpause tc-probe
          docker rm -f tc-probe
          # A daemon without cgroups ignores the limit and prints "max".
          echo "memory.max under --memory 64m: $(docker run --rm --memory 64m alpine:3 cat /sys/fs/cgroup/memory.max 2>&1 | tail -n 1)"
          exit 0

      - name: Check out the code under test
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ matrix.ref }}
          fetch-depth: 0
          persist-credentials: false

      - name: Merge main
        if: ${{ matrix.merge-main != '' }}
        env:
          MAIN_SHA: ${{ matrix.merge-main }}
        run: |
          git fetch --no-tags origin main
          git -c user.name=tmp-validate -c user.email=tmp-validate@users.noreply.github.com \
            merge --no-edit "${MAIN_SHA}"
          git log --oneline -n 3

      - name: Set up Go
        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
        with:
          go-version: 1.26.x
          cache-dependency-path: go.sum

      - name: ensure compilation
        run: go build ./...

      # A live recording: the daemon only keeps its last 256 events.
      - name: Record what each daemon is asked to do
        env:
          ROOTLESS_SOCK: ${{ steps.docker.outputs.sock }}
        run: |
          record() {
            nohup docker --host "$2" events \
              --format '{{.Time}} {{.Type}} {{.Action}} {{.Actor.Attributes.image}} {{.Actor.Attributes.name}}' \
              > "${RUNNER_TEMP}/events-$1.log" 2>&1 &
          }
          record rootless "${ROOTLESS_SOCK}"
          if docker --host unix:///var/run/docker.sock version > /dev/null 2>&1; then
            record rootful unix:///var/run/docker.sock
          fi
          sleep 2

      - name: What Testcontainers resolves, and four telltale tests
        run: |
          set +e
          go test -count=1 -v \
            -run '^(TestContainerCapAdd|TestDockerContainerResources|TestGenericContainer_pause_start_withReuse|TestGenericContainer_stop_start_withReuse)$' \
            . 2>&1 | tee "${RUNNER_TEMP}/probe.log"
          exit 0

      - name: Compare with what this configuration should do
        id: compare
        env:
          ROOTLESS_SOCK: ${{ steps.docker.outputs.sock }}
          GUARD: ${{ steps.guard.outcome }}
          EXPECT_DAEMON: ${{ matrix.expect-daemon }}
          EXPECT_ROOTFUL_ONLY: ${{ matrix.expect-rootful-only-tests }}
          EXPECT_PAUSE: ${{ matrix.expect-pause-test }}
          EXPECT_START: ${{ matrix.expect-start-test }}
          EXPECT_GUARD: ${{ matrix.expect-guard }}
        run: |
          probe="${RUNNER_TEMP}/probe.log"
          outcome() {
            case "$(grep -a -E -m1 -- "^--- (PASS|FAIL|SKIP): $1 " "${probe}")" in
              "--- PASS"*) echo pass ;;
              "--- FAIL"*) echo fail ;;
              "--- SKIP"*) echo skip ;;
              *) echo missing ;;
            esac
          }
          resolved="$(grep -a -o 'Resolved Docker Host: [^ ]*' "${probe}" | sort -u | sed 's/^Resolved Docker Host: //')"
          case "${resolved}" in
            "${ROOTLESS_SOCK}") daemon=rootless ;;
            unix:///var/run/docker.sock) daemon=rootful ;;
            *) daemon="unknown (${resolved})" ;;
          esac
          cap="$(outcome TestContainerCapAdd)"
          res="$(outcome TestDockerContainerResources)"
          rootful_only="${cap}"
          if [ "${cap}" != "${res}" ]; then rootful_only="mixed (${cap}/${res})"; fi
          start="$(outcome TestGenericContainer_stop_start_withReuse)"
          echo "start=${start}" >> "${GITHUB_OUTPUT}"

          failed=0
          {
            echo "| check | expected | actual |"
            echo "|---|---|---|"
          } >> "${GITHUB_STEP_SUMMARY}"
          check() {
            echo "| $1 | $2 | $3 |" >> "${GITHUB_STEP_SUMMARY}"
            echo "$1: expected $2, actual $3"
            if [ "$2" != "any" ] && [ "$2" != "$3" ]; then failed=1; fi
          }
          check "daemon Testcontainers resolves" "${EXPECT_DAEMON}" "${daemon}"
          check "rootful-only tests" "${EXPECT_ROOTFUL_ONLY}" "${rootful_only}"
          check "pause test" "${EXPECT_PAUSE}" "$(outcome TestGenericContainer_pause_start_withReuse)"
          check "stop/start test" "${EXPECT_START}" "${start}"
          check "PR's verify step" "${EXPECT_GUARD}" "${GUARD}"
          exit "${failed}"

      # Only worth running when the daemon can start containers at all. It runs
      # even when the comparison above disagreed, so a surprise costs no data.
      - name: go test
        id: suite
        if: ${{ !cancelled() && matrix.full-suite && steps.compare.outputs.start == 'pass' }}
        timeout-minutes: 30
        run: |
          set -o pipefail
          make test-unit 2>&1 | tee "${RUNNER_TEMP}/suite.log"

      # As in the real job: only after a green suite.
      - name: Run checker
        if: ${{ !cancelled() && steps.suite.outcome == 'success' }}
        run: ./scripts/check_environment.sh

      - name: Suite totals, skipped and failed tests
        if: ${{ always() }}
        run: |
          if [ -f "${RUNNER_TEMP}/suite.log" ]; then
            {
              echo ""
              echo '```'
              sed 's/\x1b\[[0-9;]*m//g' "${RUNNER_TEMP}/suite.log" | grep -a -E '^(DONE |=== (SKIP|FAIL): )' | sort -u
              echo '```'
            } >> "${GITHUB_STEP_SUMMARY}"
          fi

      - name: Which daemon did the work
        if: ${{ always() }}
        env:
          EXPECT_DAEMON: ${{ matrix.expect-daemon }}
        run: |
          count() {
            if [ -f "${RUNNER_TEMP}/events-$1.log" ]; then
              grep -a -c ' container create ' "${RUNNER_TEMP}/events-$1.log" || true
            else
              echo "not recorded"
            fi
          }
          rootless="$(count rootless)"
          rootful="$(count rootful)"
          echo "containers created on the rootless daemon: ${rootless}"
          echo "containers created on the rootful daemon:  ${rootful}"
          {
            echo ""
            echo "| daemon | containers created |"
            echo "|---|---|"
            echo "| rootless | ${rootless} |"
            echo "| rootful | ${rootful} |"
          } >> "${GITHUB_STEP_SUMMARY}"
          echo "::group::rootful daemon events (first 100)"
          head -n 100 "${RUNNER_TEMP}/events-rootful.log" 2> /dev/null || true
          echo "::endgroup::"
          if [ "${EXPECT_DAEMON}" = "rootless" ] && [ "${rootful}" != "0" ] && [ "${rootful}" != "not recorded" ]; then
            echo "::error::${rootful} containers were created on the rootful daemon"
            exit 1
          fi
          if [ "${EXPECT_DAEMON}" = "rootful" ] && [ "${rootless}" != "0" ] && [ "${rootless}" != "not recorded" ]; then
            echo "::error::${rootless} containers were created on the rootless daemon"
            exit 1
          fi

  # The PR's verify step must reject a wrong daemon, not only a missing DOCKER_HOST.
  guard:
    name: "guard rejects ${{ matrix.case }}"
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      fail-fast: false
      matrix:
        include:
          - case: a rootful daemon
            docker-host: unix:///var/run/docker.sock
          - case: a dead socket
            docker-host: unix:///tmp/no-such-docker.sock
    steps:
      - name: Setup rootless Docker
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: true
          daemon-config: '{"exec-opts": ["native.cgroupdriver=cgroupfs"]}'

      - name: Point DOCKER_HOST somewhere else
        env:
          WRONG_HOST: ${{ matrix.docker-host }}
        run: echo "DOCKER_HOST=${WRONG_HOST}" >> "${GITHUB_ENV}"

      # Verbatim copy of the step the PR adds.
      - name: Verify the tests use rootless Docker
        id: guard
        continue-on-error: true
        run: |
          if [ -z "${DOCKER_HOST:-}" ]; then
            echo "::error::DOCKER_HOST is not set: the tests would not run against rootless Docker"
            exit 1
          fi
          if ! docker info --format '{{json .SecurityOptions}}' | grep -q 'name=rootless'; then
            echo "::error::The Docker daemon at ${DOCKER_HOST} is not running in rootless mode"
            exit 1
          fi
          echo "Testcontainers will use rootless Docker at ${DOCKER_HOST}"

      - name: The verify step must have failed
        env:
          GUARD: ${{ steps.guard.outcome }}
        run: test "${GUARD}" = "failure"
````

</details>
