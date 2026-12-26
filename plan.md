# Validation plan: the rootless Docker job fix

**Subject:** [500B/testcontainers-go#1](https://github.com/500B/testcontainers-go/pull/1), "fix(ci): run the rootless Docker job against rootless Docker". It was reviewed at head `34b1325`: 2 commits, +38/−6 in 2 files, opened and tested on `main` at `7c8ce26`. `main` is now at `21ca734`, 98 commits further on. Since Step 7 the PR's head is `1028f6e`: `main` merged in and four more commits, which leave +51/−0 in 1 file against `main`.

**Written:** 21 December 2026. Results added on 23 December 2026, after two runs of a temporary workflow on GitHub's runners and a run of the PR's own pipeline. Step 7 added on 24 December 2026. Steps 8 and 9 added on 25 December 2026. Step 10 added on 26 December 2026.

**Status:** All ten steps are done, and the acceptance checklist is complete. The PR as reviewed did not pass on today's `main`. On 23 December its branch was changed to the job recommended here, and both of its rootless jobs then passed in the real pipeline, on the rootless daemon, one of them after a test was retried for a port collision. On 24 December, with your go-ahead, the branch got a fifth step against that collision. On 25 December a temporary check reproduced the collision on GitHub's runners and showed what the step does: with 12,000 connections open on the host, 22 of 60 container starts were refused without the step and none of 120 with it. The step leaves a small remainder, the runner's own connections that were open before it; Step 8 measures it. The same day the PR's job ran from this branch on the PR's commit: ten times with the fifth step, all green with no test retried, and six times without it, all green, two of them after tests were retried for the collision. That is Step 9. **On 26 December you closed and reopened the PR, and its own pipeline ran on `1028f6e`.** Both rootless jobs are green, each with 955 tests and 9 skipped, on the rootless daemon and with no test retried. The other core jobs are as on 23 December. That is Step 10. The pipeline as a whole ended red, as it must in this fork, for reasons that have nothing to do with the PR; Steps 5 and 10 list them.

Line numbers refer to `main` at `21ca734`, or to the PR's branch where it says so.

## Summary

1. **The problem is real, and it is now observed.** On today's `main`, the CI job "Test with Rootless Docker" created 440 containers on the runner's ordinary, rootful daemon and none on the rootless daemon it had just started. It has done this since December 2024, and it stayed green.
2. **The PR fixed that in October. It fails on today's `main`.** The PR makes the rootless daemon run containers without cgroups, and such a daemon cannot pause a container. A test added to `main` since October pauses a container too. It fails on every attempt, so the PR cannot merge as it is.
3. **A different setup for the daemon does better.** The runner user has a systemd session. The rootless daemon cannot find it, because the setup action replaces the variable that points to it. Naming the session's bus in `DBUS_SESSION_BUS_ADDRESS` is enough. The daemon then keeps its cgroups, both pause tests pass, and no test code has to change.
4. **The rootful daemon can be stopped.** Nothing in the suite needs it. Stopping it removes the silent fallback that hid the fault for two years.
5. **The recommended job is stable.** Ten runs on `main` as it is, across Go 1.26 and 1.27, were all green: five as recommended, and five with the port remedy of item 6 added. Each ran 955 tests and skipped 9; no test failed and none had to be retried.
6. **One flaky failure comes from rootless Docker itself, and it reaches the PR's job.** A published port sometimes fails with "address already in use". It hit 5 of the 17 test runs on a rootless daemon that had no remedy, one of them in the PR's own pipeline, and none of the 17 runs that had one. The suite's retries absorbed every failure. Step 7 reproduced the failure on demand outside GitHub, and Step 8 on GitHub's runners. Both showed that the remedy removes its cause. The details are under "Related findings".
7. **The runner changed under the job.** `ubuntu-latest` is now Ubuntu 26.04 with Docker 29.10.2. October's run was on Ubuntu 24.04 with Docker 29.9.2. What passed in October still passes.
8. **Done on 23 December, with your go-ahead:** the PR's branch has `main` merged in and carries the recommended job, and its description is rewritten. In the PR's own pipeline both rootless jobs passed on the rootless daemon; one of them needed one retry for the port collision of item 6. That is Step 5.
9. **Done on 24 December, with your go-ahead:** the PR's branch carries the port remedy of item 6 as a fifth step, and its description says so. The PR's pipeline did not run on the new head at first: GitHub started no workflow in this fork on 24 December, and the PR had no event until you closed and reopened it on 26 December. That is Step 7. Step 9 ran the PR's job on that head from this branch in the meantime, and Step 10 has the pipeline.
10. **Checked on GitHub's runners on 25 December:** the fifth step does what it is for. With 12,000 connections open on the host, a rootless daemon refused 22 of 60 container starts without the step and none of 120 with it, whichever of the daemon and the step came first. What the step cannot move are the few connections that the runner's own programs opened before it. On six runners, none to three of them kept a port below 40000 for the six minutes watched. That leaves an estimated two or three jobs in a hundred with a retried test, against 5 runs in 17 without the step. Step 8 first said one or two; Step 9 corrects the number of ports a run publishes. A second remedy would remove that remainder too. It worked on one runner and is not in the PR. That is Step 8.
11. **Run on 25 December, from this branch: the PR's job on the PR's commit.** The PR had no new event, so its own pipeline did not start. The PR's job file ran here instead, with the inputs the pipeline gives it: ten times as it is at the PR's head, with all five steps, and six times as it was before the fifth. All sixteen runs were green, on the rootless daemon, each with 955 tests and 9 skipped. With the fifth step no test failed. Without it, two of the six runs had tests retried for the port collision, after four refused container starts. What this did not give was the PR's own checks; Step 10 has those. That is Step 9.
12. **Done on 26 December: the PR's own pipeline ran on its head.** You closed and reopened the PR, and the pipeline started. Both rootless jobs are green with all five steps: 955 tests and 9 skipped each, every test program on the rootless daemon, and no test retried. The ordinary core, reaper-off, Podman and Testcontainers Cloud jobs have the same totals and skips as on 23 December. 457 of the 462 jobs passed. The other five are the two sbx jobs, the two macOS jobs and `end`. The sbx jobs, `end` and at least one macOS job end the same way for pull request 2, which only adds this document. With that the acceptance checklist is complete. That is Step 10.

## Terms

- **Rootful daemon:** the Docker daemon that GitHub's runners come with. It runs as root and listens on `/var/run/docker.sock`.
- **Rootless daemon:** a second Docker daemon that runs as the unprivileged `runner` user. The job starts it with `docker/setup-docker-action`, and it listens on `~/setup-docker-action/run-<id>/docker.sock`.
- **Core suite:** `make test-unit` in the repository root. It had 811 tests when the PR was tested and has 955 on today's `main`.
- **Docker CLI context:** a setting in `~/.docker/config.json` that tells the `docker` command which daemon to talk to. Only the `docker` command reads it.
- **cgroups:** the kernel feature Docker uses to limit and freeze a container's processes. Pausing a container and memory limits both need it.
- **systemd user session:** the systemd instance that runs for one user. A rootless daemon asks it to create a cgroup for each container, through a socket called the session bus, at `/run/user/<uid>/bus`.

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

**Observed on 23 December.** The job [`before-pr`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632925) ran the unfixed setup on today's `main`:

- Every test program resolved `/var/run/docker.sock`: the suite's 13 and the short probe that ran before them.
- The rootful daemon created 440 containers during the tests. The rootless daemon created none.
- 955 tests ran, 7 were skipped, none failed. The job was green.
- The `docker` command, which follows the CLI context, was talking to the rootless daemon all along, and that daemon could not start a container: `docker run` exited with 125. `scripts/check_environment.sh` then passed against it.

## State after the PR

This section and the next two describe the PR as it was reviewed, at `34b1325`. Step 5 has since changed it to the job recommended below.

| Change | Where, in the PR's branch | Effect |
|---|---|---|
| `set-host: true` | `ci-test-go.yml:66` | The action exports `DOCKER_HOST` with the rootless socket. Testcontainers and the `docker` command both use the rootless daemon. |
| `daemon-config` with `native.cgroupdriver=cgroupfs` | `ci-test-go.yml:70` | The rootless daemon runs containers without cgroups. It reports its cgroup driver as `none`. |
| New step "Verify the tests use rootless Docker" | `ci-test-go.yml:77` | Before checkout, the job fails if `DOCKER_HOST` is empty or the daemon there does not report `name=rootless`. |
| Skip in `TestGenericContainer_pause_start_withReuse` | `reuse_test.go:50` | The test skips when the cgroup driver is `none`, because such a daemon cannot pause a container. |

**Why the second change is there.** With `DOCKER_HOST` alone, no container could start. The daemon picked the systemd cgroup driver. runc could not find a systemd session belonging to the `runner` user, asked the system-wide systemd instead, and was refused. In October the refusal read "Interactive authentication required", 555 times in the first commit's [job log](https://github.com/500B/testcontainers-go/actions/runs/39825543360/job/119990100276). On today's runner it reads "Access denied as the requested operation requires interactive authentication". The job [`host-only`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633084) confirmed on 23 December that it still happens.

**Measured in October.** CI run [39835174140](https://github.com/500B/testcontainers-go/actions/runs/39835174140) on the PR head, 22 October 2026, with `main` at `7c8ce26` and Docker 29.9.2 on the `ubuntu-24.04` runner image:

| | Rootless job, Go 1.26 | Rootless job, Go 1.27 | Ordinary core job, Go 1.26 |
|---|---|---|---|
| Tests | 811 | 811 | 811 |
| Skipped | 10 | 10 | 7 |
| Failed | 0 | 0 | 0 after one retry |
| Daemon the tests resolved | rootless socket, 13 of 13 times | rootless socket, 13 of 13 times | `/var/run/docker.sock`, 14 of 14 times |

Testcontainers prints the daemon it resolved once per test program; that is what the last row counts.

The three extra skips in the rootless jobs are `TestContainerCapAdd` and `TestDockerContainerResources` (both say "requires a rootful runtime") and `TestGenericContainer_pause_start_withReuse` (the PR's new skip). The lists are identical for both Go versions. The pause test still passes in the ordinary, reaper-off, Podman and Testcontainers Cloud jobs.

**Measured on 23 December.** The same setup on today's runner, which is Ubuntu 26.04 with Docker 29.10.2:

| | PR alone, on its October base ([`pr-old-base`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633135)) | PR merged with today's `main` ([`pr-head`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633197)) |
|---|---|---|
| Tests | 811 | 955 |
| Skipped | 10, the same ten as in October | 10, the same ten |
| Failed | None in the end. 3 tests failed once and passed when retried. | 1: `Test_LookupReaperKeepsPausedContainer` failed on all 6 attempts. |
| Daemon the tests resolved | rootless socket, every time | rootless socket, every time |
| Containers created, rootless / rootful daemon | 418 / 0 | 439 / 0 |
| Job | green | red |

- **The failing test** is `Test_LookupReaperKeepsPausedContainer` (`reaper_test.go:502`). It came with commit `f31e98d4` on 9 November, "fix(reaper): recover from stopped, orphaned and unready reapers". It pauses a container at line 514, and the daemon answers "cannot pause container: OCI runtime pause failed: freezer not supported". The PR's skip covers only the older pause test in `reuse_test.go`.
- **The three retried tests** all failed the same way, with "address already in use" on a published port. That is a separate matter: see "Published ports collide" under "Related findings".

**What the PR leaves as it is:**

- The rootful daemon keeps running, so the silent fallback is still available.
- Containers run without cgroups. They cannot be paused, and a memory limit is ignored: a container started with `--memory 64m` reports no limit. A rootless Docker installed the usual way on a systemd machine has cgroups, so the job tests a less common setup, and every test that needs cgroups has to carry its own skip.
- The new step checks once, before the tests, using the environment and the `docker` command. It does not watch what the tests resolve later.
- Testcontainers' own search for a rootless socket (item 6 above) is not exercised by the job. The job [`discovery`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632946) showed that the search still works.

## The fundamental change needed

**In this job, every container must be started by a rootless daemon, and the job must fail when that is not so.**

That takes three things:

1. **A route Testcontainers follows.** `DOCKER_HOST`, or a socket in a place it searches. A CLI context is not one.
2. **No quiet way back.** Either there is no rootful daemon to fall back to, or something fails the job when the fallback is taken.
3. **A rootless daemon that works on a GitHub runner.** With the action's defaults it cannot start containers there.

It is a change to CI configuration only. The library behaves as documented and needs no change.

Parts 1 and 3 make the job test the right thing today. Part 2 is what stops the last two years from repeating: the original fault was not that the job broke, but that it kept passing while testing something else.

## Is the PR the best way to make that change?

**Verdict: no. One of its three parts should be replaced and one completed.** Part 1 is right as it is. Part 2 has a gap that one short step closes. Part 3 no longer passes on `main`, and a different setup gives a better daemon without touching test code.

The PR found the fault and chose the right route to the rootless daemon. What follows could not be seen from its own CI run in October; it took the runs of 23 December to show it.

### Part 1, the route: keep it

The PR adds `set-host: true`, one line. The alternatives are all worse:

| Alternative | Why not |
|---|---|
| Pass the action's `sock` output as `DOCKER_HOST` on each step | Same effect, more lines. |
| Delete the rootful socket and point `XDG_RUNTIME_DIR` at the action's directory, so the library finds the socket itself | It works (job `discovery`), but it ties the job to the action's directory layout and changes `XDG_RUNTIME_DIR` for every later step. |
| Teach the library to read CLI contexts | A product feature, not a CI fix. |

Confirmed on 23 December: in every job that set `DOCKER_HOST`, every test program resolved the rootless socket.

### Part 2, no quiet way back: add one step

The PR's verify step is one check at one moment. The library resolves its daemon again in every test program, 13 times in a core run. If the rootless daemon stops answering part-way through, the library moves on to `/var/run/docker.sock` and the job can still pass. That is unlikely on any one run, but it is the same kind of silent failure the PR exists to remove.

There is a second way in. Several tests clear or replace `DOCKER_HOST` (`provider_test.go:133` and `:236`), and the first resolution in a test program is cached for the rest of it. No test takes the fallback today: in the three jobs of 23 December that left the rootful daemon running, it created no containers. But nothing prevents a future test from doing so.

**Recommended addition:** stop the rootful daemon and delete its socket straight after the setup step. A failed resolution then becomes an error instead of a detour. This is what the job did until December 2024. Keep the verify step as well, for its clear early message.

**Checked:** the suite does not need the rootful daemon. In `no-rootful` the only lasting failure was the pause test that Part 3 deals with. In Step 4 the rootful daemon was stopped in all ten runs, from before the tests until after them, and all ten were green.

### Part 3, a working daemon: replace the PR's choice

The PR sets `native.cgroupdriver=cgroupfs`, which a rootless daemon turns into `none`: containers run without cgroups. The alternative is to let the daemon use the `runner` user's systemd session, as a normal rootless install does. Both were run on 23 December, on the PR merged with today's `main`:

| | The PR: no cgroups ([`pr-head`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633197)) | The runner's systemd session ([`user-session`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633161)) |
|---|---|---|
| Setup in the workflow | `daemon-config`, 4 lines | One step that sets `DBUS_SESSION_BUS_ADDRESS` |
| Containers start | Yes | Yes |
| `docker pause` | Fails | Works |
| A 64 MB memory limit | Ignored | Applied |
| Core suite | 1 test fails on every attempt | 955 tests, 9 skipped, none failed, none retried |
| Skipped beyond the ordinary job's 7 | 3, and the failing test would make 4 | 2, the tests that require a rootful daemon |
| Changes to test code | `reuse_test.go`, and `reaper_test.go` would be next | None |
| Like a normal rootless install | No | Yes |

**Why the daemon could not find the session.** The session exists. On the runner, `loginctl` reports the `runner` user with `Linger=yes`, its systemd instance is `running`, and its bus is at `/run/user/1001/bus`. Programs normally find the bus through `XDG_RUNTIME_DIR`, which the runner sets to `/run/user/1001`. The setup action starts the daemon with `XDG_RUNTIME_DIR` pointing at its own directory instead, so that the daemon's socket is created there. runc looks for the bus in `DBUS_SESSION_BUS_ADDRESS` first and in `$XDG_RUNTIME_DIR/bus` second, finds neither, and falls back to the system-wide systemd, which refuses.

**The fix.** Set `DBUS_SESSION_BUS_ADDRESS` before the setup step. The action passes its environment on to the daemon. Lingering does not have to be enabled, because it already is. The `user-session` job enabled it anyway, which changed nothing; Step 4 ran without that and worked the same.

**Risk.** This relies on the runner image giving the `runner` user a systemd session. If a future image does not, the new step fails with a message that says so, and the PR's cgroup-less setting is the fallback to return to.

### The verify step and the test change

- **The PR's verify step.** It works. On a runner it rejected a missing `DOCKER_HOST` (jobs `before-pr` and `discovery`), a rootful daemon and an unreachable daemon (the two guard jobs of the first run). It has two small flaws:
  - For an unreachable daemon it says "is not running in rootless mode".
  - `docker info | grep -q` draws a warning (SC2337) from actionlint 1.7.12 with shellcheck 0.12.0. It is harmless here, because the step does not run with `pipefail`. The PR description says there are no new findings.
- **The recommended verify step,** below, fixes both. On a runner it rejected an empty `DOCKER_HOST`, a rootful daemon and an unreachable daemon, each with the right message (the three guard jobs of the second run), and it accepted the rootless daemon in all ten jobs of Step 4. It draws no lint findings.
- **The test change.** It is no longer needed. With cgroups the pause test runs and passes, so the skip never triggers. I recommend removing it, which leaves the PR changing CI configuration only.

### Corrections to the PR's wording

These applied to the description as it was. Step 5 rewrote it.

- The description says "Validated locally, because this fork had no CI runs yet". The fork has had CI runs since. They are the stronger evidence and should be cited.
- The description and the YAML comment say GitHub's runners have no systemd user session. Today's runner has one. The daemon could not find it, for the reason given under Part 3.
- The description presents the cgroup-less daemon as the fix. It becomes the fallback.

### The job I recommend

These four steps replace the PR's two. They are the steps Step 4 ran. Only the `if:` lines are added, and the `id` and `continue-on-error` that the measurements needed are left out. Step 5 put them on the PR's branch, where the setup step and the verify step also keep the comments the PR already had. Step 7 added a fifth step after them, against port collisions; it is shown there.

```yaml
      # Rootless Docker asks the user's systemd session to create a cgroup for
      # each container. The setup action replaces XDG_RUNTIME_DIR, which is how
      # that session is normally found, so name the session's bus explicitly.
      - name: Let rootless Docker reach the runner's systemd session
        if: ${{ inputs.rootless-docker }}
        run: |
          bus="/run/user/$(id -u)/bus"
          if [ ! -S "${bus}" ]; then
            echo "::error::No systemd user session for $(id -un): ${bus} is missing"
            exit 1
          fi
          echo "DBUS_SESSION_BUS_ADDRESS=unix:path=${bus}" >> "${GITHUB_ENV}"

      - name: Setup rootless Docker
        if: ${{ inputs.rootless-docker }}
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: true

      # Leave Testcontainers nothing to fall back to.
      - name: Stop rootful Docker
        if: ${{ inputs.rootless-docker }}
        run: |
          sudo systemctl stop docker.socket docker.service
          sudo rm -f /var/run/docker.sock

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

Compared with the PR's branch as it was before Step 5:

| In the PR | Recommendation |
|---|---|
| `set-host: true` | Keep. |
| `daemon-config` with `native.cgroupdriver=cgroupfs`, and its comment | Remove. Add the step "Let rootless Docker reach the runner's systemd session" before the setup step. |
| Nothing stops the rootful daemon | Add the step "Stop rootful Docker". |
| Verify step with `docker info \| grep -q` | Replace its body with the version above. |
| Skip in `reuse_test.go` | Remove. |
| Description | Rewrite to match, citing the CI runs. |
| Nothing against port collisions | Add the fifth step (Step 7). |

## Validation plan

### Step 1: review the code and the existing CI logs (done)

The results are in "What is checked and what is not" below.

### Step 2: one run comparing seven setups (done, 23 December)

[Run 51275615744](https://github.com/500B/testcontainers-go/actions/runs/51275615744) of the temporary workflow, first version. Nine jobs ran in parallel on `ubuntu-latest`. Seven set the job up in different ways and ran the tests; two checked that the PR's verify step rejects a wrong daemon.

| Name | Code under test | How the setup differs from the PR | Question | Result |
|---|---|---|---|---|
| [`before-pr`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632925) | `main` (`21ca734`) | No `set-host`, no `daemon-config` | Does the unfixed job really test the rootful daemon? | **Yes, as predicted.** Every test program resolved `/var/run/docker.sock`. 440 containers on the rootful daemon, none on the rootless one. 955 tests, 7 skipped, none failed. The PR's verify step failed, as it should. |
| [`pr-old-base`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633135) | PR head alone, on its October base | Nothing | Does what passed in October still pass on today's runner? | **Green.** 811 tests, 10 skipped, as in October. 3 tests failed once on a port collision and passed when retried. |
| [`pr-head`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633197) | PR head merged with `main` | Nothing | Does the PR pass on today's `main`? | **Red.** `Test_LookupReaperKeepsPausedContainer` fails on all 6 attempts, because the daemon cannot pause. Nothing else failed. No container on the rootful daemon. |
| [`host-only`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633084) | PR head merged with `main` | No `daemon-config` | Is some extra setting still needed? | **Yes, as predicted.** No container starts: `docker run` exits with 125. |
| [`no-rootful`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633352) | PR head merged with `main` | Rootful daemon stopped, socket deleted | Does anything need the rootful daemon? | **Red, for the same reason as `pr-head`.** The same pause test fails on all 6 attempts. Four other tests failed once and passed when retried: three on a port collision, and `TestExposeHostPorts` on a timeout. No failure points at the missing rootful daemon. |
| [`user-session`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633161) | PR head merged with `main` | No `daemon-config`; `DBUS_SESSION_BUS_ADDRESS` set instead, after `loginctl enable-linger` | Can the rootless daemon keep its cgroups? | **Yes. Green.** 955 tests, 9 skipped, none failed, none retried. Both pause tests pass. The cgroup driver is `systemd` and a memory limit is applied. No container on the rootful daemon. |
| [`discovery`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632946) | PR head merged with `main` | No `set-host`; rootful daemon stopped; `XDG_RUNTIME_DIR` points at the action's directory | Does the library still find a rootless daemon by itself? | **Yes, as predicted.** The tests resolved the rootless socket and containers started. |
| [guard: rootful](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632500) | none | `DOCKER_HOST` points at `/var/run/docker.sock` | Does the verify step reject a rootful daemon? | **Yes.** |
| [guard: dead socket](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390633092) | none | `DOCKER_HOST` points at a socket that does not exist | Does it reject an unreachable daemon? | **Yes,** with the misleading message "is not running in rootless mode". |

How the numbers were obtained. Each of the seven jobs:

- recorded both daemons' container events while the tests ran, so "which daemon did the work" is counted, not inferred
- ran four telltale tests first and compared the outcome with a prediction written into the workflow. All seven matched
- asked the daemon for a container with a 64 MB memory limit and printed the limit the container actually got
- printed the runner's facts, below

**The runner on 23 December.**

- `ubuntu-latest` is now the `ubuntu-26.04` image (version 20261214.36.1, kernel 7.0.0). In October it was `ubuntu-24.04`.
- The rootful daemon that comes with the image is Docker 29.4.2. The action installed Docker 29.10.2 for the rootless daemon; in October it was 29.9.2.
- The `runner` user (uid 1001) has a systemd session: `Linger=yes`, the user's systemd instance is `running`, and its bus is at `/run/user/1001/bus`.
- `XDG_RUNTIME_DIR` is `/run/user/1001`. `DBUS_SESSION_BUS_ADDRESS` is not set.
- The session may manage the `cpu`, `memory` and `pids` controllers.

### Step 3: decide the final shape (done)

| If | Then | What happened |
|---|---|---|
| `before-pr` resolves the rootless socket | Stop. The premise no longer holds on today's runners and has to be re-examined first. | It resolved the rootful socket. The premise holds. |
| `pr-old-base` is red | Today's Docker or runner image broke what passed in October. The PR needs a repair before anything else. | Green. |
| `pr-old-base` is green and `pr-head` is red | The failures come from the 98 newer commits on `main`, not from the PR. Fix or skip each one. | This is what happened, with one test. It needs cgroups. The `user-session` row gives the daemon cgroups, so the test needs no skip. |
| `host-only` starts containers | The cgroup setting and the test skip are no longer needed. Drop both. | It does not start containers. Something is needed; the `user-session` row says what. |
| `no-rootful` is green | Add the "Stop rootful Docker" step. | Red, but only because of the pause test. Step 4 repeated it with cgroups: green, so the step is added. |
| `no-rootful` is red | Keep the rootful daemon, list what depends on it, and rely on the verify step. | Nothing depends on it. |
| `user-session` starts containers, passes the pause test and the full suite, and needs no more setup than the step in the appendix | Prefer it: remove `daemon-config` and the `reuse_test.go` change. Otherwise keep the PR's choice. | All of it holds, and it needs less than planned, because lingering is already enabled. **Adopted.** |
| `discovery` does not resolve the rootless socket | Record it as a library problem, separate from this PR. | It resolved it. |
| A guard job is red (the verify step let a wrong daemon through) | Fix the verify step. | Both green. The step is replaced anyway, for its message and the lint warning. |

### Step 4: check it is stable (done, 23 December)

[Run 51280611414](https://github.com/500B/testcontainers-go/actions/runs/51280611414) of the temporary workflow, second version. It ran the four steps under "The job I recommend" on `main` at `21ca734`, with no change to test code, ten times:

- five times as they are (`final`)
- five times with the host's port range raised as well (`final-ports`; see "Published ports collide" under "Related findings")

Attempts 1, 3 and 5 used Go 1.26 and attempts 2 and 4 used Go 1.27, because the real job runs on both.

| Job | Go | Tests | Skipped | Failed | Retried | Containers on the rootless daemon | Suite time |
|---|---|---|---|---|---|---|---|
| [`final` 1](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086211) | 1.26 | 955 | 9 | 0 | 0 | 435 | 15m32s |
| [`final` 2](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086250) | 1.27 | 955 | 9 | 0 | 0 | 435 | 15m09s |
| [`final` 3](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086160) | 1.26 | 955 | 9 | 0 | 0 | 435 | 13m54s |
| [`final` 4](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086433) | 1.27 | 955 | 9 | 0 | 0 | 435 | 14m18s |
| [`final` 5](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086332) | 1.26 | 955 | 9 | 0 | 0 | 435 | 13m55s |
| [`final-ports` 1](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086405) | 1.26 | 955 | 9 | 0 | 0 | 439 | 17m03s |
| [`final-ports` 2](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086220) | 1.27 | 955 | 9 | 0 | 0 | 435 | 15m29s |
| [`final-ports` 3](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086459) | 1.26 | 955 | 9 | 0 | 0 | 436 | 14m27s |
| [`final-ports` 4](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086157) | 1.27 | 955 | 9 | 0 | 0 | 436 | 15m27s |
| [`final-ports` 5](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086541) | 1.26 | 955 | 9 | 0 | 0 | 435 | 13m55s |

In every one of the ten:

- every test program resolved the rootless socket: the suite's 13 and the short probe that ran before them
- the skipped tests were the ordinary job's seven plus `TestContainerCapAdd` and `TestDockerContainerResources`
- `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` passed
- the daemon's cgroup driver was `systemd`, `docker pause` worked, and a 64 MB memory limit was applied
- the rootful daemon did not answer, before the tests or after them
- the verify step and `scripts/check_environment.sh` passed

Three more jobs pointed the recommended verify step at a wrong setup. It failed each time, with the right message:

| Job | `DOCKER_HOST` | Message |
|---|---|---|
| [guard: empty](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086077) | empty | "DOCKER_HOST is not set: the tests would not run against rootless Docker" |
| [guard: rootful](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407086262) | `/var/run/docker.sock` | "The Docker daemon at unix:///var/run/docker.sock is not running in rootless mode" |
| [guard: dead socket](https://github.com/500B/testcontainers-go/actions/runs/51280611414/job/158407085794) | a socket that does not exist | "Cannot reach the Docker daemon at unix:///tmp/no-such-docker.sock" |

**Pass criterion:** five of five green, and no test needs a retry in more than one run. **Met:** ten of ten green, and no test was retried at all.

**Not covered:** the real pipeline. The temporary workflow copies the real job's test steps but not its other steps, and it does not run the other jobs. Step 5 does.

### Step 5: update the PR (done, 23 December)

You gave the go-ahead on 23 December. One push took the PR branch `claude/sharp-ride-h2ay78` from `34b1325` to `488f8ed`:

| Commit | What it does |
|---|---|
| `6185f4a` | Merges `main` (`21ca734`) into the branch. There were no conflicts. |
| `2ca23ee` | Adds the session bus step, removes `daemon-config`, and puts `reuse_test.go` back to what `main` has. |
| `b5859bb` | Adds the step that stops the rootful daemon. |
| `488f8ed` | Replaces the body of the verify step. |

Against `main` the PR then changed one file, `.github/workflows/ci-test-go.yml`, by +42/−0. Step 7 has since made that +51/−0. Checked before the push:

- The four steps are the ones Step 4 ran. A script compared them; only the `if:` lines and the comments differ.
- actionlint 1.7.12 with shellcheck 0.12.0 reports the same nine findings for the file as on `main`. None is in the new steps.
- A change to this file alone still selects the core module (`scripts/changed-modules.sh`), so the rootless jobs run.

The PR's description is rewritten to match and cites the runs in this document.

**The PR's own pipeline** is [run 51291903835](https://github.com/500B/testcontainers-go/actions/runs/51291903835). Its two rootless jobs:

| Job | Result | Tests | Skipped | Failed | Retried | Daemon the tests resolved | Suite time |
|---|---|---|---|---|---|---|---|
| [Go 1.26](https://github.com/500B/testcontainers-go/actions/runs/51291903835/job/158452920457) | Green | 955 | 9 | 0 | 0 | rootless socket, 13 of 13 times | 15m19s |
| [Go 1.27](https://github.com/500B/testcontainers-go/actions/runs/51291903835/job/158452921281) | Green | 955 | 9 | 0 after one retry | 1 | rootless socket, 14 of 14 times | 14m56s |

In both jobs:

- the four setup steps passed, and the verify step logged the rootless socket
- the skipped tests were the ordinary job's seven plus `TestContainerCapAdd` and `TestDockerContainerResources`, both with "requires a rootful runtime"
- `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` passed
- the daemon reported the `systemd` cgroup driver and Docker 29.10.2
- `scripts/check_environment.sh` passed

**The one retry.** In the Go 1.27 job `TestNetworkModeWithContainerReference` failed once with "error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:32838: bind: address already in use" and passed when retried. That is the port collision under "Related findings". Step 4 had not shown it with this setup, so the finding and its recommendation are revised there.

**The other jobs.** Pull request 2 holds only this document, so its pipeline of the same morning, [run 51284919563](https://github.com/500B/testcontainers-go/actions/runs/51284919563), is today's `main` with the unfixed job. Job for job:

| Jobs, Go 1.26 and 1.27 | Baseline | The PR's pipeline |
|---|---|---|
| Ordinary core | 955 tests, 7 skipped | The same |
| Reaper off | 955 tests, 8 skipped | The same |
| Podman | 950 tests, 8 skipped | The same |
| Testcontainers Cloud | 955 tests, 7 skipped | The same |
| Rootless | 955 tests, 7 skipped, every program on `/var/run/docker.sock` | 955 tests, 9 skipped, every program on the rootless socket |

The lists of skipped tests are identical in the first four rows. In the last row the PR's jobs add exactly the two tests that require a rootful daemon. The baseline's rootless jobs are the fault itself, seen in the real pipeline: their numbers match the ordinary core job's.

**The rest of the pipeline.** The run has 462 jobs: 458 passed, 3 failed and 1 was cancelled. The baseline has the same four numbers. The three failures are the two "Test core using sbx" jobs and the final `end` job. The cancelled job is one of the two modulegen jobs on macOS; it never got a runner. Everything else passed: all 150 lint jobs, all 298 module test jobs on Linux and Windows, and the eight other core jobs.

**Three things keep the pipeline red in this fork. None of them comes from the PR, and the baseline has all three:**

- **"Test core using sbx"** fails in its first step, because the fork has no `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets. The pipeline's final `end` job requires it.
- **One macOS job got no runner.** Each pipeline has two modulegen jobs on `macos-latest`. In each pipeline one of them waited more than 20 minutes without a runner and was then dropped: Go 1.26 in the PR's pipeline, Go 1.27 in the baseline. The `end` job counts that as a failure too.
- **"Enforce conventions"** does not start. See "Related findings".

### Step 6: clean up (done)

The temporary workflow was deleted from `claude/sharp-gauss-cmza6d` by commit `8dd985b`, which added the results of Steps 2 to 4. Both versions stay in the branch's history: the first at `f239b37d`, the second at `6e64ff78`. The second is reproduced in the appendix. Step 7 added a third version and removed it again. Step 8 ran that version and two more, and removed them. Step 9 added a sixth, with two copied files, and removed all three.

### Step 7: add the port remedy to the PR (24 December)

On 24 December you chose "Rootless job, fix retry": add the step against port collisions to the PR, update its description, and leave the fork's other red checks alone.

**The change.** One push took the PR branch `claude/sharp-ride-h2ay78` from `488f8ed` to `1028f6e`. The new commit adds a fifth step, after the verify step:

```yaml
      # Docker publishes container ports from 32768 upwards, and the host takes
      # the local ports of its own outgoing connections from the same range.
      # When the two meet, a rootless daemon does not try the next port: the
      # container fails to start with "address already in use". Move the host's
      # connections up, out of the way.
      - name: Move the host's outgoing connections off the ports Docker publishes
        if: ${{ inputs.rootless-docker }}
        run: sudo sysctl -w net.ipv4.ip_local_port_range="40000 60999"
```

Against `main` the PR now changes one file, `.github/workflows/ci-test-go.yml`, by +51/−0, in seven commits. Its description names the fifth step and no longer lists it as a follow-up. Checked before the push:

- actionlint 1.7.12 with shellcheck 0.12.0 still reports the same nine findings for the file as on `main`, and none for the new step.
- The five rootless steps are steps 3 to 7 of the job, in order, each with `if: ${{ inputs.rootless-docker }}`.
- The command is the one Step 4's five `final-ports` jobs ran.

**The failure and the remedy, reproduced.** Step 4 never caught a collision while it was recording, so the cause was an inference. I therefore ran a rootless daemon in this session's own Linux container and made the collision happen on purpose.

- *Setup.* Docker 29.9.3 and RootlessKit 3.4.0, started with Docker's own `dockerd-rootless.sh`. RootlessKit ran with the options the runner's log shows: `--net=slirp4netns --port-driver=builtin --detach-netns`. RootlessKit is the version the runner had. Docker is one minor version behind the runner's 29.10.2, and the code involved is the same in both: `git diff docker-v29.9.3 docker-v29.10.2` is empty for `daemon/libnetwork/portallocator`, `daemon/libnetwork/portmappers/nat`, `daemon/internal/rootless` and `daemon/start_linux.go`. The container has no systemd, so this daemon ran without cgroups, which play no part in publishing ports. The kernel was Linux 6.18; the runner's was 7.0.
- *Method.* A helper opens 12,000 ordinary outgoing connections on the host and keeps them open. The kernel chooses their local ports, as it does for any connection. Then 30 containers are started one after another, each publishing one port. The helper and the loop are in the second appendix.

| Trial | Daemon | Host's port range | Local ports of the 12,000 connections | Starts refused, of 30 |
|---|---|---|---|---|
| No connections open | Rootless | 32768–60999 | None | 0 |
| Default range | Rootless | 32768–60999 | 8,050 different ports, 2,051 of them below 40000 | **6** |
| Range raised after the daemon started, as in the PR | Rootless | 40000–60999 | 7,139 different ports, none below 40000 | **0** |
| Range raised before the daemon started | Rootless, started anew | 40000–60999 | 7,183 different ports, none below 40000 | **0** |
| Control | Rootful | 32768–60999 | 8,034 different ports, 2,068 of them below 40000 | 0 |

What the trials show:

- **The error is the runner's.** Each refused start failed with `failed to set up container networking: driver failed programming external connectivity on endpoint …: error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:32804: bind: address already in use`. Apart from the port, that is the text of the seven failures on the runners.
- **A refused port is a held port.** In the second trial Docker tried ports 32803 to 32832. The six it was refused, 32804, 32808, 32810, 32812, 32820 and 32824, were each the local port of one of the host's connections. None of the 24 ports it got was.
- **Docker's own range does not move.** With the host's range at 40000–60999, the daemon's network namespace still read `32768 60999`. That also held for the daemon that was started after the range was raised, and that daemon published 32768 first. So the order of the two steps does not matter, and Docker keeps publishing below 40000 while the host's new connections stay above it.
- **A rootful daemon does not have the problem.** Given the same connections in its own network namespace, it logged "Failed to allocate port" 19 times, passed over those 19 ports, each of them held by a connection, and started all 30 containers.
- **The same in small.** With three connections placed by hand on the next three ports, the rootless daemon refused three starts in a row and gave the fourth the next free port.

Limits of this reproduction:

- It did not run on a GitHub runner. It shows what the cause does and that the step's setting removes it. It does not show how often the cause occurs on a runner; that still rests on the counts under "Published ports collide". Step 8 repeated the trial on runners.
- 12,000 open connections are far more than a runner has. The number makes a collision near certain within 30 ports. On a runner one connection on the wrong port is enough.
- One connection that was open before the range was raised kept its port below 40000. The step cannot move such a connection.

**Not done on 24 December: the PR's pipeline on `1028f6e`.** It ran on 26 December; Step 10 has it. On 24 December GitHub had started no workflow in this fork since 23 December, 09:55:52 UTC:

| Event on 24 December | UTC | What the same event started on 23 December | What it started now |
|---|---|---|---|
| Push to the PR's branch (`1028f6e`) | 03:51 | Main pipeline, CodeQL, Release Drafter and Enforce conventions, within five seconds | Nothing |
| Push to this branch (`1fe18a8`, the temporary workflow described below) | 03:59 | The same four for pull request 2, and the temporary workflow | Nothing |
| Edit of the PR's description | 04:02 | Enforce conventions | Nothing |

That was the state at 04:18 UTC. The workflows are listed as active, and no run is waiting for approval. This session cannot read the fork's Actions settings, so I cannot tell a delay at GitHub from Actions being switched off for the fork. Before you enabled the workflows on 23 December it looked the same. Only you can check it, in the fork's Actions tab and settings.

A push that started nothing is not repeated by GitHub later, unless it is only delayed. If Actions was off, the pipeline needs a new event on the PR once it is on again.

On 25 December you confirmed that Actions is on. A push to this branch at 12:17 UTC then started five workflows within seconds. GitHub has started nothing for the three events in the table, so they were not just delayed. The PR has had no event since 24 December, and its pipeline has still not run on `1028f6e`. Closing and reopening the PR is such an event. This session may not do that to start CI, so it is yours to do. You did it on 26 December at 08:43 UTC.

For the pipeline on `1028f6e`, this had to hold:

- both rootless jobs are green, with the five setup steps passed
- the fifth step logs `net.ipv4.ip_local_port_range = 40000 60999`
- each job has 955 tests and 9 skipped, every banner on the rootless socket, and both pause tests passing, as in Step 5
- the other core jobs match the baseline, as in Step 5

A retry for "address already in use" is to be recorded either way. One pipeline is two runs, and two runs cannot settle a rate of about one in four.

**The check on runners** that this step prepared ran on 25 December. Step 8 has it.

**The job on `1028f6e`** ran on 25 December from this branch, ten times. The first three points of the list above held each time, and no test was retried. Step 9 has it. The fourth point and the PR's own checks waited for the PR's pipeline. It ran on 26 December, and all four points held. Step 10 has it.

### Step 8: the port step on GitHub's runners (25 December)

On 25 December you confirmed that Actions is on for the fork. A push to this branch at 12:17 UTC started five workflows within seconds, so I ran the check that Step 7 had prepared and extended it twice.

| Version | Commit | Run | What it adds |
|---|---|---|---|
| Third | `cad81fc` | [51783722847](https://github.com/500B/testcontainers-go/actions/runs/51783722847) | Three ports held by hand, in both orders of the two steps, and on `ubuntu-24.04` |
| Fourth | `02e15a6` | [51784919266](https://github.com/500B/testcontainers-go/actions/runs/51784919266) | The host's socket on every refused port, and the trial under load |
| Fifth | `25ec85a` | [51785808300](https://github.com/500B/testcontainers-go/actions/runs/51785808300) | The trial under load again, a second remedy, and what the step leaves behind |

Every job ran a copy of the PR's four setup steps, unchanged. `ubuntu-latest` was Ubuntu 26.04 (image 20261214.36.1, kernel 7.0.0-1024-azure), and the setup action installed rootless Docker 29.10.2. No job ran the test suite.

**Under load.** This is Step 7's trial, on runners: 12,000 ordinary connections stay open on the host while 30 containers start, each publishing one port. The first three setups ran twice, in the fourth and in the fifth version.

| Setup | Host's port range | Local ports of the 12,000 connections | Starts refused, of 30 |
|---|---|---|---|
| Without the fifth step | 32768–60999 | 8,086 and 8,120 different ports; 2,090 and 2,061 of them below 40000 | **12** and **10** |
| With the fifth step, as in the PR | 40000–60999 | 7,145 and 7,145 different ports; none below 40000 | **0** and **0** |
| With the step before the daemon starts | 40000–60999 | 7,157 and 7,209 different ports; none below 40000 | **0** and **0** |
| Docker's own range moved instead (one run, see below) | 32768–60999 | 8,040 different ports; 2,037 of them below 40000 | **0** |

- **The error is the pipeline's.** Every refusal read `error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:<port>: bind: address already in use`. The daemon's log had one such error for each refused start: 12 and 10.
- **A refused port is a held port.** All 22 refused ports were the local port of an open host connection. None of the 38 ports Docker got in those two jobs was.
- **With the step, nothing collides.** 120 starts in four jobs, none refused. Docker tried ports 32769 to 32798 in each of them.
- **Docker's range is not the host's.** Inside the daemon's network namespace the range read `32768 60999` in all five load jobs of the fifth version, also where the host's range had been raised before the daemon started. In the first three setups the daemon published 32768 first, in both runs. So the order of the two steps does not matter on a runner either.

**By hand.** Here three connections on the host take the three ports Docker would publish next.

- **Three held ports, three refusals.** On `ubuntu-latest`, in both orders of the two steps, the daemon refused those three starts and gave the next container the next free port (third version).
- **A connection that has just closed still blocks its port.** Each of these jobs first opens and closes 2,000 connections, to see which ports the host uses. Six starts were then refused on a port that one of those connections had used less than half a minute earlier. For four of them `ss` showed the closed connection on that port, in the `TIME-WAIT` state. A fifth port was in the list of such ports printed just before. The sixth is inferred from the lowest port of the sample.
- **The two `ubuntu-24.04` jobs ended red for that reason, not for the PR's setup.** In the third version a fourth start was refused where the check allowed three. In the fourth version the very first container was refused, on port 32768, so the check had no first port to work from.
- **Where the host's connections land.** With the runner's own range, 508 to 534 of the 2,000 connections took a port below 40000, in five jobs, all of them on even ports. With the range raised, none of 10,000 did; the lowest was 40000.

**`ubuntu-24.04`.** On that image (20261129.29.1, kernels 7.0.0-1018-aws and 7.0.0-1020-azure) the PR's four setup steps passed, the daemon reported the `systemd` cgroup driver, and a container could be paused and resumed (third version). The collision behaved as on `ubuntu-latest`. The core suite was not run there.

**What the step leaves.** The step cannot move a connection that was already open when it ran. Six jobs of the fifth version ran the PR's five steps and then listed, for six minutes, the host's TCP sockets with a local port from 32768 to 39999. Listening sockets are left out.

| Runner | Right after the step | After 1 minute | After 2 minutes | After 6 minutes |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 |
| 2 | 4 | 3 | 3 | 3 |
| 3 | 1 | 0 | 0 | 0 |
| 4 | 8 | 4 | 3 | 3 |
| 5 | 3 | 1 | 1 | 0 |
| 6 | 4 | 4 | 2 | 1 |

- **They belong to the runner.** Every one that was still open belonged to one of the runner's own programs: `Runner.Listener`, `Runner.Worker`, or one listed as `hosted-compute-`. All were opened before the step.
- **Nothing new appears below 40000.** On all six runners, no socket was there after six minutes that had not been there at the start.
- **Some stay for the whole job.** On three runners, one to three of these connections kept their port for all six minutes: seven in total, on ports from 33858 to 39758.
- **One sat on Docker's first port.** On runner 5 a connection held port 32768 for at least half a minute after the step. It was gone after a minute. In the PR's pipeline of 23 December the first container started 67 and 79 seconds after the setup. In a job of the fourth version, another such connection held port 32952.
- **Estimate.** A core run publishes about 155 ports, from 32768 up. Seven lasting connections on six runners, spread over the 7,232 ports below 40000, put the chance that one of them sits on a port a run publishes at about 2.5% for a job: 7 ÷ 6 × 155 ÷ 7,232. That is two or three jobs in a hundred. This bullet first said about a hundred ports, and so one or two jobs in a hundred; Step 9 corrects the number of ports. Without the step, 5 of 17 runs were hit. This is worked out from what the runners held. It is not a count of failures: no run of the suite with the step has met the failure, in the five runs of Step 4 or the ten of Step 9.

**A second remedy.** It leaves the host alone and moves the range Docker publishes from, inside the daemon's network namespace:

```bash
state="$(dirname "${DOCKER_HOST#unix://}")/dockerd-rootless"
nsenter -U --preserve-credentials -m -t "$(cat "${state}/child_pid")" \
  nsenter --net="${state}/netns" sysctl -w net.ipv4.ip_local_port_range="20000 29999"
```

On one runner the daemon then published 20000 first and refused none of 30 starts, while the host's connections held 2,037 ports below 40000. Docker's ports then lie outside the range from which the host gives ports to its connections, so what the fifth step leaves would be gone as well. The command needs no `sudo`. A shorter form, `docker run --rm --network host --privileged alpine:3 sysctl -w …`, failed with "Permission denied".

It has two costs. It reaches into RootlessKit's state directory beside the socket, for `child_pid` and `netns`. And it works only because the daemon reads the range when it first publishes a port (see "Published ports collide"). If the directory changes, the step fails where everyone sees it. If the daemon starts to read the range earlier, the step stops working without a sign, and the collisions come back.

**Recommendation.** Keep the PR's one-line step. It is plain, it depends on nothing inside Docker, and what it leaves is small and absorbed by the suite's retries. If you want no retry from this cause at all, the second remedy can take the fifth step's place. That is a change to the PR's branch, so it needs your go-ahead, and then a run of the real pipeline.

**Side effects.** Each push to this branch also started the pipeline of pull request 2, which carries only this document. I cancelled those "Main pipeline" runs, to keep the runners free for PR 1: 51783730437, 51784927275 and 51785815771, and the one for the commit that adds this section. The commit that adds this section also removes the temporary workflow again.

**Limits.**

- 12,000 open connections are far more than a job has. The number makes a collision near certain within 30 ports.
- The second remedy ran once.
- What the step leaves is estimated from sockets, as said above.
- When this step was written, the PR's own pipeline had not run with the fifth step. Step 9 ran the PR's job from this branch instead, and the pipeline itself ran on 26 December (Step 10).

### Step 9: the PR's job, run from this branch (25 December)

The watch for the PR's pipeline ended at 14:13 UTC. The PR had had no new event, so nothing had started. Starting it by closing and reopening the PR is not this session's to do. The job itself can run without the PR, so I ran it from this branch.

**What ran.** [Run 51798528077](https://github.com/500B/testcontainers-go/actions/runs/51798528077) of the temporary workflow, sixth version, at commit `0ccc601`. It has three files:

| File | What it is |
|---|---|
| `tmp-ci-test-go-1028f6e.yml` | `ci-test-go.yml` as it is at the PR's head, plus one line |
| `tmp-ci-test-go-488f8ed.yml` | `ci-test-go.yml` as it was at `488f8ed`, before the fifth step, plus one line |
| `tmp-validate-rootless.yml` | Calls the first file ten times (`five steps`) and the second six times (`four steps`), half of each on Go 1.26 and half on Go 1.27 |

The added line is `ref: <commit>` in the checkout step, so that each copy tests its own commit and not this branch. `diff` shows no other difference from the PR's two versions of the file. The calls pass what `test-rootless-docker` passes in `ci.yml`:

```yaml
    uses: ./.github/workflows/tmp-ci-test-go-1028f6e.yml
    with:
      go-version: ${{ matrix.go-version }}
      platforms: '["ubuntu-latest"]'
      project-directory: "."
      testcontainers-cloud: false
      rootless-docker: true
      ryuk-disabled: false
```

**How close this is to the PR's pipeline.**

- **The same:** the job file, its inputs, the runner label and the files under test. GitHub's test merge of the PR (`aee1724`) has the same tree as `1028f6e` (`331fe77`), because the branch already contains `main`. The runner image was that of 23 December, Ubuntu 26.04 `20261214.36.1`, with rootless Docker 29.10.2. As on 23 December the Go module cache was empty, and each job downloaded 58 modules.
- **Different:** the event is a push to this branch, so the PR's checks do not show the result. The pipeline's other jobs did not run. They do not use the fifth step: all five steps have `if: ${{ inputs.rootless-docker }}`, and in `ci.yml` only `test-rootless-docker` sets that input. And here one failed job does not cancel the others (`fail-fast: false`).

**With the fifth step: ten of ten green, and no test retried.**

| Job | Go | Tests | Skipped | Failed | Rounds of retries | Starts the daemon refused for a port | Suite time |
|---|---|---|---|---|---|---|---|
| [`five steps` #1](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065549) | 1.26 | 955 | 9 | 0 | 0 | 0 | 13m45s |
| [`five steps` #1](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065484) | 1.27 | 955 | 9 | 0 | 0 | 0 | 14m59s |
| [`five steps` #2](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065416) | 1.26 | 955 | 9 | 0 | 0 | 0 | 16m40s |
| [`five steps` #2](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065453) | 1.27 | 955 | 9 | 0 | 0 | 0 | 13m18s |
| [`five steps` #3](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065437) | 1.26 | 955 | 9 | 0 | 0 | 0 | 15m28s |
| [`five steps` #3](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065320) | 1.27 | 955 | 9 | 0 | 0 | 0 | 15m25s |
| [`five steps` #4](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065353) | 1.26 | 955 | 9 | 0 | 0 | 0 | 15m18s |
| [`five steps` #4](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065503) | 1.27 | 955 | 9 | 0 | 0 | 0 | 14m55s |
| [`five steps` #5](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065397) | 1.26 | 955 | 9 | 0 | 0 | 0 | 13m51s |
| [`five steps` #5](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065433) | 1.27 | 955 | 9 | 0 | 0 | 0 | 13m43s |

In every one of the ten:

- the five setup steps passed, in the PR's order, before the checkout
- the fifth step logged `net.ipv4.ip_local_port_range = 40000 60999`
- the checkout took `1028f6e`
- all 13 test programs resolved the rootless socket
- the nine skipped tests were those of Step 5: the ordinary job's seven plus `TestContainerCapAdd` and `TestDockerContainerResources`
- `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` passed
- `scripts/check_environment.sh` passed
- the daemon's log, which the setup action prints when the job ends, has no refused start

One of the ten logs has one "Failed to allocate port" warning. That is a collision inside Docker's own namespace, which Docker passes over by itself; see "Published ports collide".

**Without it: six of six green, two of them only after retries.** These six are the control. They show whether the collision still happens in the real suite.

| Job | Go | Tests | Skipped | Failed | Rounds of retries | Starts the daemon refused for a port | Suite time |
|---|---|---|---|---|---|---|---|
| [`four steps` #1](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065396) | 1.26 | 955 | 9 | 0 | 0 | 0 | 13m39s |
| [`four steps` #1](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065424) | 1.27 | 955 | 9 | 0 | 0 | 0 | 14m56s |
| [`four steps` #2](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136064993) | 1.26 | 955 | 9 | 0 | 0 | 0 | 14m03s |
| [`four steps` #2](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065352) | 1.27 | 955 | 9 | 3 | 1 | 2 (ports 32880, 32894) | 14m56s |
| [`four steps` #3](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065239) | 1.26 | 955 | 9 | 0 | 0 | 0 | 15m51s |
| [`four steps` #3](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065377) | 1.27 | 955 | 9 | 1 | 2 | 2 (ports 32916, 32922) | 14m52s |

- **[`four steps` #2 on Go 1.27](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065352).** The daemon refused two starts of the reaper's container, 16 seconds apart. `Test_ReaperFromContainerWaitsFirst` and `Test_ReaperCreatedNotStarted/orphan-is-replaced` failed, and the second took its parent test with it. All passed in the retry.
- **[`four steps` #3 on Go 1.27](https://github.com/500B/testcontainers-go/actions/runs/51798528077/job/160136065377).** `ExampleContainer_Start` was refused a port at the end of the suite, and another port nine seconds later in its first retry. The second retry passed.
- **The error is the known one.** Each of the four refusals reads `error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:<port>: bind: address already in use`, and all four ports are even. In both jobs the daemon also logged one "Failed to allocate port" a few ports away, within seconds of a refusal, as on 23 December.
- **Both Go versions have been hit.** These two jobs ran Go 1.27, and so did the affected job of the PR's pipeline. The two affected jobs of Step 2 ran Go 1.26.
- **Otherwise the six are like the ten:** the checkout took `488f8ed`, whose files differ from the PR's head only by the fifth step, every test program resolved the rootless socket, and tests, skips and pause tests are the same.

**What the sixteen runs add.**

- **The PR's job passes on the PR's commit.** Ten runs, none with a failed test.
- **The collision is still there without the step.** It hit two of these six runs.
- **The counts over both days.** Without a remedy, 5 of 17 runs of the suite on a rootless daemon were hit: 3 of 11 on 23 December and 2 of 6 on 25 December. With the remedy, none of 15: Step 4's five and this step's ten. If the step did nothing, the five affected runs would all fall among those 17 by chance about three times in a hundred (6,188 ÷ 201,376).

**A correction to Step 8's estimate.** Step 8 worked with about a hundred published ports for one run of the suite. That figure came from Step 4's recorder, which looked once a second and so missed ports that were published for less than a second. The logs give a better one. `TestShouldStartContainersInParallel` prints the ports it gets. It runs when about seven eighths of the test log are written, and in the 31 logs of the current suite on a rootless daemon, from both days, it got the 134th to the 143rd port, counted from 32768. The last refusal in this step was on the 155th, seconds before the suite ended. So one run gets through about 155 ports, and the estimate becomes 7 ÷ 6 × 155 ÷ 7,232, about 2.5%: two or three jobs in a hundred, not one or two. Fifteen clean runs fit that and cannot confirm it. At 2.5% for a job, fifteen clean runs in a row come up about two times in three.

**Side effects.** The push that added the three files started pull request 2's pipeline again. I cancelled that "Main pipeline" run, 51798533621, so that the sixteen jobs got runners. The commit that adds this section removes the three files again. Its push starts that pipeline once more, and I cancel that run too.

**Limits.**

- This is not the PR's own pipeline. The PR's checks had no pipeline result for `1028f6e` until the PR got a new event, on 26 December (Step 10).
- The pipeline's other jobs did not run on `1028f6e`. They skip the fifth step, so for them nothing has changed since `488f8ed`, where Step 5 compared them with the baseline. Step 10 ran them.
- Sixteen runs are few. They show the difference between the two versions of the job. They do not measure how rare a retry is with the step.

### Step 10: the PR's own pipeline (26 December)

You closed and reopened the PR on 26 December at 08:43 UTC. [Run 51923465658](https://github.com/500B/testcontainers-go/actions/runs/51923465658) of the main pipeline started two seconds later and ended at 09:35 UTC. It tested GitHub's merge of `1028f6e` into `main` (`aee1724`), which has the same files as `1028f6e`.

**Both rootless jobs are green, and no test was retried.**

| Job | Go | Tests | Skipped | Failed | Rounds of retries | Starts the daemon refused for a port | Suite time |
|---|---|---|---|---|---|---|---|
| [Test with Rootless Docker (1.26.x)](https://github.com/500B/testcontainers-go/actions/runs/51923465658/job/160538526278) | 1.26 | 955 | 9 | 0 | 0 | 0 | 13m48s |
| [Test with Rootless Docker (1.27.x)](https://github.com/500B/testcontainers-go/actions/runs/51923465658/job/160538526344) | 1.27 | 955 | 9 | 0 | 0 | 0 | 14m24s |

In both, as in the ten runs of Step 9:

- the five setup steps passed, in the PR's order, before the checkout
- the fifth step logged `net.ipv4.ip_local_port_range = 40000 60999`
- all 13 test programs resolved the rootless socket
- the nine skipped tests were those of Step 5
- `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` passed
- `scripts/check_environment.sh` passed
- the daemon's log has no refused start

The Go 1.26 log has one "Failed to allocate port" warning, of the kind Docker passes over by itself. The runner image and Docker were those of Steps 5 and 9: Ubuntu 26.04 `20261214.36.1` and rootless Docker 29.10.2.

**The other core jobs are as in Step 5.** Compared by log with the PR's pipeline of 23 December, [run 51291903835](https://github.com/500B/testcontainers-go/actions/runs/51291903835) at `488f8ed`:

| Jobs, on Go 1.26 and 1.27 | Tests | Skipped | Docker host | Same as on 23 December |
|---|---|---|---|---|
| Ordinary core (`test`) | 955 | 7 | `/var/run/docker.sock` | Yes |
| Reaper off | 955 | 8 | `/var/run/docker.sock` | Yes |
| Podman | 950 | 8 | `/run/podman/podman.sock` | Yes |
| Testcontainers Cloud | 955 | 7 | `/var/run/docker.sock` | Yes |

"Same" means the same totals, the same list of skipped tests, the same Docker host in every banner, and no failed test, in each of the eight jobs.

**The pipeline as a whole ended red, for the fork's own reasons.** 457 of its 462 jobs passed. The run has the same 462 job names as the one of 23 December, and one job ended differently:

| Jobs | Result | Cause | On 23 December |
|---|---|---|---|
| Test core using sbx, Go 1.26 and 1.27 | Failed in the first step | The `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets are not set in this fork | The same |
| modulegen on `macos-latest`, Go 1.26 and 1.27 | Dropped after 26 and 27 minutes in the queue | No macOS runner took them | One of the two was dropped; the Go 1.27 one got a runner |
| `end` | Failed | It requires the jobs above | The same |

CodeQL and Release Drafter passed for the PR. "Enforce conventions" ended with `startup_failure`, as on every event in this fork. "Related findings" has more on each.

**What this closes.**

- **The acceptance checklist is complete.** Its last item was the PR's own pipeline.
- **The counts.** With the remedy, 17 runs of the suite on a rootless daemon, none hit: Step 4's five, Step 9's ten and these two. Without it, 5 of 17. If the step did nothing, the five affected runs would all fall on that side by chance about two times in a hundred (6,188 ÷ 278,256).
- **The estimate stands as corrected in Step 9:** two or three jobs in a hundred may still meet the collision. Seventeen clean runs fit that and cannot confirm it.

**What is left is not validation.**

- Merging the PR is your decision. Its pipeline cannot be green in this fork while the sbx secrets are missing and the macOS jobs get no runner.
- The second remedy of Step 8 is still an option if you want no retry from this cause at all. It needs your go-ahead.
- The fix is worth sending upstream, where the job has the same fault.

**Side effects.** The commit that adds this section starts pull request 2's pipeline once more. This time I let it run: the PR's pipeline is finished, so nothing else needs the runners.

## Acceptance checklist

The PR is validated when all of these hold on its final head. The first nine held on `488f8ed` on 23 December. The head is now `1028f6e`. The tenth held there on 25 December, for the job run from this branch. The last held on 26 December, when the PR's own pipeline ran. That pipeline also showed the first six again on `1028f6e`, this time without a retry (Step 10). All eleven hold.

- [x] Both "Test with Rootless Docker" jobs (Go 1.26.x and 1.27.x) are green in the real pipeline. (Step 5. The Go 1.27 job needed one retry.)
- [x] Every "Resolved Docker Host" line in those jobs shows the rootless socket. None shows `/var/run/docker.sock`. (Step 5.)
- [x] Their skipped tests are the ordinary core job's skipped tests plus `TestContainerCapAdd` and `TestDockerContainerResources`. Nothing else. (Step 5.)
- [x] `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` pass in those jobs. (Step 5.)
- [x] The rootful daemon is stopped in those jobs. (Step 5: the step passed and no test program resolved its socket. Step 4 also checked after the tests that it did not answer.)
- [x] The ordinary core, reaper-off, Podman and Testcontainers Cloud jobs have the same totals and skips as on `main`. (Step 5.)
- [x] The verify step fails for each of: no `DOCKER_HOST`, a rootful daemon, an unreachable daemon. (Step 4's guard jobs.)
- [x] Five consecutive runs of the final configuration are green. (Step 4: ten. Step 5 adds two, Step 9 ten with the fifth step, and Step 10 two more.)
- [x] The workflow file adds no actionlint findings. (Steps 5 and 7.)
- [x] With the fifth step, on `1028f6e`: the rootless job is green on both Go versions and the step logs the raised range. (Step 9: ten runs of the PR's job from this branch, five on each Go version. This is not the PR's own pipeline.)
- [x] The PR's own pipeline has run on `1028f6e`, so that the PR's checks show the result. (Step 10: both rootless jobs are green, and no test was retried. The pipeline as a whole is red for the fork's own reasons.)

The checklist does not ask for a run without retries. Step 4 had none in ten runs; the real pipeline had one in two, before the fifth step. With the step a retry for a port collision should be rare: Steps 8 and 9 estimate two or three jobs in a hundred. One pipeline cannot show that. Step 9's ten runs with the step had no retry, and two of its six runs without the step had one. The two jobs of Step 10 had none. See "Published ports collide" under "Related findings".

## What is checked and what is not

| Claim | Status | Source |
|---|---|---|
| The action only switches the CLI context unless `set-host: true` | Checked | `docker/setup-docker-action` at `2bf61fb`: `action.yml:26-28`, `src/main.ts:83-85` |
| Testcontainers ignores CLI contexts and falls through silently | Checked | `internal/core/docker_host.go:142-175` |
| The regression came in with `06249a83` | Checked | The commit's diff |
| The unfixed job runs the suite on the rootful daemon | Checked on a runner, 23 December | Step 2, `before-pr` |
| With `DOCKER_HOST` alone, no container starts | Checked on runners, 22 October and 23 December | [Job 119990100276](https://github.com/500B/testcontainers-go/actions/runs/39825543360/job/119990100276): 191 of 802 tests failed. Step 2, `host-only` |
| The cause is that runc cannot find the user's systemd session | Checked in source and on a runner | runc `v1.5.2`, `rootless_linux.go`. Step 2: `host-only` fails, and `user-session`, which differs only by the bus address, passes |
| `cgroupfs` becomes `none` on a rootless daemon | Checked | moby `docker-v29.9.2`, `daemon/daemon_unix.go:563-588`; the job logs report `Cgroup Driver: none` |
| At the PR head both rootless jobs passed on the rootless daemon in October | Checked on CI, 22 October, Docker 29.9.2 | Jobs [120024113758](https://github.com/500B/testcontainers-go/actions/runs/39835174140/job/120024113758) and [120024113647](https://github.com/500B/testcontainers-go/actions/runs/39835174140/job/120024113647) |
| The other test jobs were unaffected by the PR | Checked on CI, 22 October | Same run: ordinary, reaper-off, Podman and Testcontainers Cloud jobs |
| What passed in October still passes with today's Docker and runner image | Checked, 23 December | Step 2, `pr-old-base` |
| The PR passes on today's `main` | Checked, 23 December: it does not | Step 2, `pr-head` |
| A rootless daemon can keep its cgroups on a runner | Checked, 23 December | Step 2, `user-session`; Step 4 |
| Stopping the rootful daemon breaks nothing | Checked, 23 December | Step 2, `no-rootful`; Step 4 |
| Both verify steps reject a missing `DOCKER_HOST`, a rootful daemon and an unreachable daemon | Checked on a runner | Step 2 for the PR's version; Step 4's guard jobs for the recommended one |
| The recommended job needs no change to test code | Checked, 23 December | Step 4 ran on `main` as it is |
| The recommended job is not flaky | Checked, 23 to 26 December: 30 of 30 runs green. Tests were retried for a port collision in three of them, all without the fifth step | Steps 4, 5, 9 and 10 |
| Why published ports sometimes collide | Checked for the mechanism: reproduced on demand outside GitHub on 24 December and on GitHub's runners on 25 December, with the error text of the failures. That the test failures of 23 and 25 December had this cause is still inferred. It fits that on 25 December they came only in the runs without the step | Steps 7, 8 and 9; "Published ports collide" below |
| Raising the host's port range keeps the host's new connections off Docker's ports, whichever of the two steps comes first | Checked on runners, 25 December: 0 of 120 starts refused with the range raised, in either order, against 22 of 60 without. Outside GitHub, 24 December: 0 of 60 against 6 of 30 | Step 8; Step 7 |
| After the step, the only connections below port 40000 are ones the runner's own programs opened before it | Checked on six runners, 25 December: none to eight right after the step, none to three for the six minutes watched, and no new one | Step 8 |
| With the step, a job still meets the failure two or three times in a hundred | Estimated from those connections, not counted. The 17 runs of the suite with the step did not meet it | Steps 8 and 9; Steps 4 and 10 |
| Moving Docker's own port range instead leaves no such remainder | Checked on one runner, 25 December: the daemon published 20000 first and refused 0 of 30 starts. Not in the PR | Step 8 |
| A rootful daemon passes over a port that a host connection holds | Checked outside GitHub, 24 December | Step 7, control |
| The PR's rootless job passes with the fifth step, on the PR's commit | Checked on runners, 25 December, outside the PR's pipeline: ten of ten runs green, each with 955 tests and 9 skipped, and no test retried | Step 9 |
| With the fifth step the suite meets the collision far less often | Checked in few runs, 23 to 26 December: none of 17 runs with the step was hit, against 5 of 17 without it | Steps 4, 9 and 10; "Published ports collide" below |
| The PR's own pipeline passes its rootless jobs with the fifth step | Checked, 26 December: both jobs green, each with 955 tests and 9 skipped, and no test retried | Step 10 |
| The recommended job passes in the real pipeline, next to the other jobs | Checked, 23 December: both jobs green, one after one retry; the other core jobs match the baseline. Checked again with the fifth step, 26 December: both green without a retry; the other core jobs match 23 December | Steps 5 and 10 |
| The recommended job works on the `ubuntu-24.04` image | Checked for the setup, 25 December: the four steps pass, the daemon has the `systemd` cgroup driver and can pause a container. The core suite was not run there | Step 8. `ubuntu-latest` no longer selects that image, and the job uses `ubuntu-latest` |

The October logs linked above are kept for 90 days by default, so they expire around 20 January 2027. The logs of 23 December expire around 23 March 2027, and those of 25 and 26 December two and three days later.

## Related findings outside this PR

- **Published ports collide with the host's own connections under rootless Docker.** Seven test failures on 23 December read "error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:<port>: bind: address already in use": three in `pr-old-base`, three in `no-rootful`, and one in the PR's own pipeline after Step 5. All seven passed when retried. They fell in 3 of the 11 runs of the core suite on a rootless daemon that had no remedy. The 5 runs with the remedy had none. On 25 December, Step 9 added six runs without the remedy and ten with it. Two of the six were hit, with four refused starts, and none of the ten. Over both days that is 5 of 17 runs without the remedy and none of 15 with it. The PR's own pipeline of 26 December added two runs with the remedy, both clean: none of 17.
  - **Mechanism.** Docker publishes host ports in sequence from the bottom of the kernel's range for outgoing connections, 32768 upwards (moby `docker-v29.10.2`, `daemon/libnetwork/portallocator/portallocator.go`). Every Step 4 job published 32768 first, and a core run publishes about 155 ports (Step 9). The host's own outgoing connections take their local ports from the same range. A port that an outgoing connection holds, or held in the last minute, cannot be listened on; I confirmed that locally on Linux 6.18, and Step 8 saw it on runners. A rootful daemon notices and quietly tries the next port (`portallocator/osallocator_linux.go:56-74`). A rootless daemon sets up container networking in a network namespace of its own (`daemon/start_linux.go:37-39`, `daemon/daemon_linux.go:232-241`). It makes the same check there, where the host's connections are invisible, and then asks RootlessKit to listen on the port on the host. If that fails, nothing retries (`portmappers/nat/mapper_linux.go:111-113`, `:158-185`). The daemon's log shows both kinds. Where it catches a collision itself it logs "Failed to allocate port" and moves on: twice in `pr-old-base` and twice in the PR's Go 1.27 job, each time within seconds of an unretried failure a few ports away.
  - **Seen on the runner.** Step 4 recorded the host's sockets on Docker's port range once a second. In each of the five `final` jobs the range held outgoing connections to between five and ten remote servers, mostly at Cloudflare and AWS addresses. The five `final-ports` jobs raise the host's range with `sudo sysctl -w net.ipv4.ip_local_port_range="40000 60999"`. There the range held no such connection apart from one that was already open before the change. Docker still published from 32768 in all five, although the host's range was raised before the first port was published. Docker reads the range on first use and inside its own namespace, which the host's setting does not reach (`portallocator/portallocator.go:70-87`, `portmappers/nat/mapper_linux.go:90`).
  - **Reproduced on 24 December.** Step 7 made the collision happen on purpose, on a rootless daemon outside GitHub. With ordinary connections open on the host, 6 of 30 container starts were refused with this error, each on a port that one of the connections held. With the host's range raised, none of 30 was refused, in either order of the two steps. A rootful daemon passed over the held ports and started every container.
  - **Reproduced on runners on 25 December.** Step 8 ran the same trial on `ubuntu-latest` with rootless Docker 29.10.2: 12 and 10 of 30 starts refused without the remedy, each on a port a host connection held, and none of 120 with it. Six more refusals fell on ports that a connection had closed on less than half a minute earlier.
  - **Not established.** No collision happened on a runner while the recorder was running, so that the seven failures had this cause is still an inference. It fits: the error text is the one Step 7 reproduced, all seven ports are even, and the kernel gives outgoing connections even ports. The four refusals of Step 9 fit in the same way, and they came only in the runs without the step. After Step 4 it looked as if only cgroup-less daemons were affected. The PR's own pipeline showed that was chance. How often a job still meets the failure with the step is estimated, not counted. Seventeen runs with it were clean, against 5 affected runs in 17 without it. If the remedy did nothing, the five affected runs would all fall on that side by chance about two times in a hundred. Steps 8 and 9 work the remaining chance out from the connections a runner holds: two or three jobs in a hundred. Seventeen clean runs fit that and cannot confirm it.
  - **Recommendation, revised after Step 5.** Add the remedy to the PR as a fifth step, after the verify step, where Step 4 ran it: `sudo sysctl -w net.ipv4.ip_local_port_range="40000 60999"`. Until Step 5 I advised waiting until "address already in use" appeared in the job's retries. It appeared in the PR's first real pipeline. The job is green either way, because the suite retries failed tests, but about three runs in ten need those retries. I also wrote that the remedy depends on the order of two steps. It does not: the host's setting never reaches Docker, as the `final-ports` jobs show. The remedy leaves two things as they are. A host connection that was open before the step keeps its port. And collisions inside Docker's own namespace still happen, but Docker retries those itself. Step 7 put the step on the PR's branch on 24 December, with your go-ahead. Step 8 measured the first of the two on runners, and tried a second remedy that would remove it; that one is not in the PR. Step 9 ran the PR's job with and without the step, side by side, and Step 10 has the PR's own pipeline with it.
- **"Enforce conventions" does not start in this fork.** Every run of 23 December ended with `startup_failure`: on each push to pull request 2 (for example [run 51275618836](https://github.com/500B/testcontainers-go/actions/runs/51275618836)), and on PR 1 for the push and for each edit of its description (for example [run 51291897484](https://github.com/500B/testcontainers-go/actions/runs/51291897484)). It last ran in October, successfully. Since then `main` has moved it to a newer commit of `amannn/action-semantic-pull-request`. That commit is the action's published tag `v6.1.3`, so the reference is valid. The cause is therefore more likely in the fork's Actions settings, for example in which actions may run. I cannot read those settings or the failure reason from here.
- **"Test core using sbx" cannot pass in this fork.** It needs the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets and fails in its first step without them. It runs for every pull request from a branch of this repository that touches the core module, and the final `end` job requires it (`.github/workflows/ci.yml`), so no such pull request can have a green pipeline here. PR 1 and pull request 2 both show it.
- **macOS jobs get no runner.** Both pipelines of 23 December have two modulegen jobs on `macos-latest`, and in each pipeline GitHub dropped one of them after more than 20 minutes in the queue: [Go 1.26 in the PR's pipeline](https://github.com/500B/testcontainers-go/actions/runs/51291903835/job/158452935979) and [Go 1.27 in the baseline](https://github.com/500B/testcontainers-go/actions/runs/51284919563/job/158425638881). The other job got a runner after two to five minutes. The `end` job reports the affected group as "abandoned" and fails. A third pipeline that day, [run 51303203588](https://github.com/500B/testcontainers-go/actions/runs/51303203588) for pull request 2, lost both macOS jobs the same way. So did the PR's pipeline of 26 December (Step 10). At first I did not know the cause. GitHub gives it in its own notes on the dropped jobs, on 23 and on 26 December: "The job was not acquired by Runner of type hosted even after multiple attempts" and "Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times." So GitHub has too few macOS runners for these jobs at the moment. Re-running a dropped job later may get one.
- **The Podman job timed out once on unchanged code.** In that third pipeline "Test core using Podman (1.26.x)" stopped at the 30-minute test timeout: `DONE 590 tests, 3 skipped, 3 failures in 1800.075s` ([job](https://github.com/500B/testcontainers-go/actions/runs/51303203588/job/158488182420)). The change under test was this document alone, so it is a flake of that job on `main`. I have not looked into it.
- **Three host-network tests never run in CI.** `TestContainerWithHostNetworkOptions`, `TestContainerWithHostNetwork` (`docker_test.go:57`, `:120`) and `TestContainerWithNetworkModeAndNetworkTogether` (`network/network_test.go:446`) skip whenever `XDG_RUNTIME_DIR` is set. GitHub's runners set it, so the tests are skipped in every job, rootful ones included. All of the 23 December jobs show these three skips.
- **The nightly "latest Docker" workflow has the same fault.** `.github/workflows/docker-projects-latest.yml:38-40` uses the action without `set-host`. The branch `claude/adoring-bohr-u0c6tp` fixes it, but with the cgroup-less daemon and the `reuse_test.go` skip that PR 1 has now dropped. It needs the same change PR 1 got in Step 5.
- **The Testcontainers Cloud job falls back to local Docker.** Its token is not passed to the reusable workflow. This fork has no token at all, and there the job passes with every test program on `/var/run/docker.sock` ([job](https://github.com/500B/testcontainers-go/actions/runs/51284919563/job/158425627236)): an empty token does not fail it. The branch `claude/jolly-lovelace-aot08s` fixes it.
- **The documentation names the wrong path.** `docs/features/configuration.md:90` says `${XDG_RUNTIME_DIR}/.docker/run/docker.sock`. The code checks `${XDG_RUNTIME_DIR}/docker.sock` (`internal/core/docker_rootless.go:103`).
- **The upstream project has the same unfixed job.** The fork's `main` (`21ca734`) matched upstream's on 21 December. Upstream has added three commits since (`ff4ca94`, 22 December). None of them touches this job, the core library or the core tests. The fix is worth sending upstream once it is settled here.

## Appendix: the temporary workflow

This is the second version, the one Step 4 ran. It is no longer on the branch (Step 6). The first version, which Step 2 ran, is at commit `f239b37d`. A third version, written for Step 7, is at commit `1fe18a8`. Step 8 ran it as `cad81fc`, and then a fourth (`02e15a6`) and a fifth (`25ec85a`). A sixth, for Step 9, is at `0ccc601`: one calling file and two copies of the PR's `ci-test-go.yml`.

One comment in it turned out to be wrong. It says the port step must come after the daemon has started. The order does not matter: see "Published ports collide" under "Related findings".

Linted with actionlint 1.7.12 and shellcheck 0.12.0: no findings.

<details>
<summary><code>.github/workflows/tmp-validate-rootless.yml</code></summary>

````yaml
# TEMPORARY: validates PR #1 (rootless Docker job) on GitHub runners.
# Lives only on the scratch branch named below. Never merge it.
# Second version, for the stability check (Step 4 of plan.md). It repeats the
# job setup the first run pointed to, on main as it is, with no test changes.
# The first version, which compared seven setups, is at commit f239b37d.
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
    name: "${{ matrix.config }} #${{ matrix.attempt }} (Go ${{ matrix.go-version }})"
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
        # final: the setup plan.md recommends.
        # final-ports: the same, plus the host's outgoing connections moved
        # away from the ports Docker publishes.
        config: [final, final-ports]
        attempt: [1, 2, 3, 4, 5]
        include:
          - config: final
            host-port-range: ""
          - config: final-ports
            host-port-range: "40000 60999"
          # The real job runs on both Go versions.
          - attempt: 1
            go-version: 1.26.x
          - attempt: 2
            go-version: 1.27.x
          - attempt: 3
            go-version: 1.26.x
          - attempt: 4
            go-version: 1.27.x
          - attempt: 5
            go-version: 1.26.x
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
          cat /proc/self/cgroup
          cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"
          systemctl is-active docker.service docker.socket
          docker --host unix:///var/run/docker.sock info \
            --format 'runner daemon: version={{.ServerVersion}} cgroup-driver={{.CgroupDriver}} images={{.Images}} security={{.SecurityOptions}}'
          exit 0

      # ---- The next four steps are the recommended job setup, as in plan.md. ----

      # Rootless Docker asks the user's systemd session to create a cgroup for
      # each container. The setup action replaces XDG_RUNTIME_DIR, which is how
      # that session is normally found, so name the session's bus explicitly.
      - name: Let rootless Docker reach the runner's systemd session
        run: |
          bus="/run/user/$(id -u)/bus"
          if [ ! -S "${bus}" ]; then
            echo "::error::No systemd user session for $(id -un): ${bus} is missing"
            exit 1
          fi
          echo "DBUS_SESSION_BUS_ADDRESS=unix:path=${bus}" >> "${GITHUB_ENV}"

      - name: Setup rootless Docker
        id: docker
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: true

      # Leave Testcontainers nothing to fall back to.
      - name: Stop rootful Docker
        run: |
          sudo systemctl stop docker.socket docker.service
          sudo rm -f /var/run/docker.sock

      - name: Verify the tests use rootless Docker
        id: guard
        continue-on-error: true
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

      # ---- End of the recommended setup. The rest is measurement. ----

      # After the daemon has started, so that Docker keeps publishing from the
      # bottom of the default range while the host's own connections move up.
      - name: Move the host's outgoing connections off the ports Docker publishes
        if: ${{ matrix.host-port-range != '' }}
        env:
          HOST_PORT_RANGE: ${{ matrix.host-port-range }}
        run: sudo sysctl -w net.ipv4.ip_local_port_range="${HOST_PORT_RANGE}"

      - name: What the Docker CLI sees and can do
        run: |
          set +e
          echo "DOCKER_HOST=${DOCKER_HOST:-<unset>}  context=$(docker context show)"
          docker info --format 'CLI daemon: version={{.ServerVersion}} cgroup-driver={{.CgroupDriver}} security={{.SecurityOptions}} root={{.DockerRootDir}}'
          if docker --host unix:///var/run/docker.sock version > /dev/null 2>&1; then
            echo "rootful daemon: still answers"
          else
            echo "rootful daemon: gone"
          fi
          docker run -d --name tc-probe -p 80 alpine:3 sleep 300
          echo "docker run exit code: $?"
          XDG_RUNTIME_DIR="/run/user/$(id -u)" systemctl --user list-units --no-pager 'docker-*.scope'
          docker pause tc-probe
          echo "docker pause exit code: $?"
          docker unpause tc-probe
          echo "host ip_local_port_range: $(cat /proc/sys/net/ipv4/ip_local_port_range)"
          first_port="$(docker port tc-probe 80/tcp | head -n 1 | sed 's/.*://')"
          echo "first published port: ${first_port:-<none>}"
          echo "PORT_BASE=${first_port:-32768}" >> "${GITHUB_ENV}"
          docker rm -f tc-probe
          # A daemon without cgroups ignores the limit and prints "max".
          echo "memory.max under --memory 64m: $(docker run --rm --memory 64m alpine:3 cat /sys/fs/cgroup/memory.max 2>&1 | tail -n 1)"
          exit 0

      - name: Check out the code under test
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: 21ca7347063e2806501e913950e089d834c857ff # main
          fetch-depth: 0
          persist-credentials: false

      - name: Set up Go
        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
        with:
          go-version: ${{ matrix.go-version }}
          cache-dependency-path: go.sum

      - name: ensure compilation
        run: go build ./...

      # A live recording: the daemon only keeps its last 256 events.
      - name: Record what the daemon is asked to do
        env:
          ROOTLESS_SOCK: ${{ steps.docker.outputs.sock }}
        run: |
          nohup docker --host "${ROOTLESS_SOCK}" events \
            --format '{{.Time}} {{.Type}} {{.Action}} {{.Actor.Attributes.image}} {{.Actor.Attributes.name}}' \
            > "${RUNNER_TEMP}/events-rootless.log" 2>&1 &
          sleep 2

      # Once a second: every TCP socket on the host whose local port is one of
      # the next 1800 ports Docker will publish. Each line is
      # "time state local-address peer-address".
      - name: Record the host's sockets on the ports Docker publishes
        run: |
          cat > "${RUNNER_TEMP}/sample-ports.sh" <<EOF
          while :; do
            now="\$(date -u +%H:%M:%S)"
            ss -Htan 'sport >= :${PORT_BASE} and sport <= :$((PORT_BASE + 1800))' | awk -v now="\${now}" '{print now, \$1, \$4, \$5}'
            sleep 1
          done
          EOF
          cat "${RUNNER_TEMP}/sample-ports.sh"
          nohup bash "${RUNNER_TEMP}/sample-ports.sh" > "${RUNNER_TEMP}/ports.log" 2>&1 &
          sleep 2
          head -n 5 "${RUNNER_TEMP}/ports.log"

      - name: What Testcontainers resolves, and four telltale tests
        run: |
          set +e
          go test -count=1 -v \
            -run '^(TestContainerCapAdd|TestDockerContainerResources|TestGenericContainer_pause_start_withReuse|TestGenericContainer_stop_start_withReuse)$' \
            . 2>&1 | tee "${RUNNER_TEMP}/probe.log"
          exit 0

      - name: Compare with what this setup should do
        id: compare
        env:
          ROOTLESS_SOCK: ${{ steps.docker.outputs.sock }}
          GUARD: ${{ steps.guard.outcome }}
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
            if [ "$2" != "$3" ]; then failed=1; fi
          }
          check "daemon Testcontainers resolves" rootless "${daemon}"
          check "rootful-only tests" skip "${rootful_only}"
          check "pause test" pass "$(outcome TestGenericContainer_pause_start_withReuse)"
          check "stop/start test" pass "${start}"
          check "verify step" success "${GUARD}"
          exit "${failed}"

      # Only worth running when the daemon can start containers at all. It runs
      # even when the comparison above disagreed, so a surprise costs no data.
      - name: go test
        id: suite
        if: ${{ !cancelled() && steps.compare.outputs.start == 'pass' }}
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
        run: |
          if [ -f "${RUNNER_TEMP}/events-rootless.log" ]; then
            echo "containers created on the rootless daemon: $(grep -a -c ' container create ' "${RUNNER_TEMP}/events-rootless.log" || true)"
          else
            echo "containers created on the rootless daemon: not recorded"
          fi
          if docker --host unix:///var/run/docker.sock version > /dev/null 2>&1; then
            echo "::error::The rootful daemon answers on /var/run/docker.sock after the tests"
            exit 1
          fi
          echo "rootful daemon: still gone"

      # A published port fails with "address already in use" when another
      # socket on the host already holds that port number.
      - name: Published-port collisions
        if: ${{ always() }}
        run: |
          suite="${RUNNER_TEMP}/suite.log"
          ports="${RUNNER_TEMP}/ports.log"
          if [ ! -f "${suite}" ] || [ ! -f "${ports}" ]; then
            echo "nothing recorded"
            exit 0
          fi
          collided="$(grep -a -o -E 'listen tcp4 0\.0\.0\.0:[0-9]+: bind: address already in use' "${suite}" | sed -E 's/.*:([0-9]+): bind.*/\1/' | sort -u | tr '\n' ' ')"
          echo "published-port collisions (distinct ports): $(echo "${collided}" | wc -w) [ ${collided}]"
          awk '$2 == "LISTEN" {print $3}' "${ports}" | sed 's/.*://' | sort -u > "${RUNNER_TEMP}/ports-listening.txt"
          awk '$2 != "LISTEN" {print $3}' "${ports}" | sed 's/.*://' | sort -u > "${RUNNER_TEMP}/ports-other.txt"
          echo "sampler: $(awk '{print $1}' "${ports}" | sort -u | wc -l) seconds with sockets, range ${PORT_BASE}-$((PORT_BASE + 1800))"
          echo "ports in that range that had a listener: $(wc -l < "${RUNNER_TEMP}/ports-listening.txt")"
          echo "ports in that range held only by sockets that were not listening: $(comm -13 "${RUNNER_TEMP}/ports-listening.txt" "${RUNNER_TEMP}/ports-other.txt" | wc -l)"
          for port in ${collided}; do
            echo "::group::sockets recorded on port ${port}"
            awk -v p=":${port}" '$3 ~ p"$"' "${ports}" | awk '{print $2, $3, $4}' | sort | uniq -c
            awk -v p=":${port}" '$3 ~ p"$"' "${ports}" | head -n 3
            awk -v p=":${port}" '$3 ~ p"$"' "${ports}" | tail -n 3
            echo "::endgroup::"
          done
          echo "::group::who the non-listening sockets talk to (top 15, state and peer address)"
          awk '$2 != "LISTEN" {sub(/:[0-9]+$/, "", $4); print $2, $4}' "${ports}" | sort | uniq -c | sort -rn | head -n 15
          echo "::endgroup::"

  # The recommended verify step must reject a wrong daemon and a missing DOCKER_HOST.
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
          - case: an empty DOCKER_HOST
            docker-host: ""
    steps:
      - name: Let rootless Docker reach the runner's systemd session
        run: |
          bus="/run/user/$(id -u)/bus"
          if [ ! -S "${bus}" ]; then
            echo "::error::No systemd user session for $(id -un): ${bus} is missing"
            exit 1
          fi
          echo "DBUS_SESSION_BUS_ADDRESS=unix:path=${bus}" >> "${GITHUB_ENV}"

      - name: Setup rootless Docker
        uses: docker/setup-docker-action@2bf61fb9464cc67f0cbdeabed6aa0380accd1c70 # v5.5.0
        with:
          rootless: true
          set-host: true

      - name: Point DOCKER_HOST somewhere else
        env:
          WRONG_HOST: ${{ matrix.docker-host }}
        run: echo "DOCKER_HOST=${WRONG_HOST}" >> "${GITHUB_ENV}"

      # Same step as in the job above.
      - name: Verify the tests use rootless Docker
        id: guard
        continue-on-error: true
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

      - name: The verify step must have failed
        env:
          GUARD: ${{ steps.guard.outcome }}
        run: test "${GUARD}" = "failure"
````

</details>

## Appendix: the port test outside GitHub

Step 7 used these. Step 8 ran the same helper and loop on runners; its copies are in the temporary workflow at commit `25ec85a`. The rootless daemon ran as an unprivileged user with subordinate uid and gid ranges, with `rootlesskit` 3.4.0, `slirp4netns` and Docker 29.9.3 on the `PATH`:

```bash
DOCKERD_ROOTLESS_ROOTLESSKIT_NET=slirp4netns XDG_RUNTIME_DIR=/tmp/rl-run \
  dockerd-rootless.sh --host=unix:///tmp/rl-run/docker.sock --exec-opt native.cgroupdriver=cgroupfs
```

The port driver `builtin` and `--detach-netns` are that script's defaults with RootlessKit 3. The control daemon was a rootful `dockerd` started inside a network namespace of its own (`unshare -n`), with the helper started in the same namespace.

<details>
<summary>The helper that holds the host's connections, and the loop that publishes ports</summary>

```python
"""Open N ordinary outgoing TCP connections on this host and keep them open.

usage: holdmany.py N PORTS_FILE READY_FILE
The kernel chooses each local port, as it does for any outgoing connection.
Two connections go to each of N/2 loopback addresses. The local ports are
written to PORTS_FILE, one per line.
"""
import os
import pathlib
import resource
import socket
import sys
import time

n, ports_file, ready = int(sys.argv[1]), sys.argv[2], sys.argv[3]
hard = resource.getrlimit(resource.RLIMIT_NOFILE)[1]
resource.setrlimit(resource.RLIMIT_NOFILE, (hard, hard))
listener = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
listener.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
listener.bind(("0.0.0.0", 20082))
listener.listen(4096)
# The accepting side runs in a child process, so that each side has its own limit of open files.
if os.fork() == 0:
    accepted = []
    while True:
        conn, _ = listener.accept()
        accepted.append(conn)
listener.close()
held = []
for i in range(n):
    k = i // 2
    addr = "127.%d.%d.%d" % (1 + k // 62500, 1 + (k // 250) % 250, 1 + k % 250)
    held.append(socket.create_connection((addr, 20082), timeout=10))
ports = sorted({s.getsockname()[1] for s in held})
pathlib.Path(ports_file).write_text("".join("%d\n" % p for p in ports))
print(
    "host connections open: %d, distinct local ports: %d, lowest: %d, below 40000: %d"
    % (len(held), len(ports), ports[0], sum(1 for p in ports if p < 40000)),
    flush=True,
)
pathlib.Path(ready).write_text("ready\n")
time.sleep(1800)
```

```bash
# tiny:1 is any image whose process keeps running. DOCKER_HOST points at the daemon under test.
python3 holdmany.py 12000 held.txt ready &
until [ -f ready ]; do sleep 0.1; done
for i in $(seq 1 30); do
  if out="$(docker run -d --name "t${i}" -p 80 tiny:1 2>&1)"; then
    echo "started $(docker port "t${i}" 80/tcp | head -n 1 | sed 's/.*://')"
  else
    echo "refused $(grep -o -E '0\.0\.0\.0:[0-9]+' <<< "${out}")"
  fi
done
```

Between two trials the old connections were closed and given 60 seconds to leave the kernel's tables. The host's range was changed with the PR's own command, `sysctl -w net.ipv4.ip_local_port_range="40000 60999"`.

</details>
