# Validation plan: the rootless Docker job fix

**Subject:** [500B/testcontainers-go#1](https://github.com/500B/testcontainers-go/pull/1), "fix(ci): run the rootless Docker job against rootless Docker". Head `34b1325`, 2 commits, +38/−6 in 2 files. It was opened and tested on `main` at `7c8ce26`. `main` is now at `21ca734`, 98 commits further on.

**Written:** 21 December 2026. Results added on 23 December 2026, after two runs of a temporary workflow on GitHub's runners.

**Status:** Steps 1 to 4 and 6 are done. The PR does not pass on today's `main`, and it needs the changes listed under "The job I recommend". Step 5, making those changes on the PR's branch, waits for your go-ahead. The PR's branch is untouched.

Line numbers refer to `main` at `21ca734`, or to the PR's branch where it says so.

## Summary

1. **The problem is real, and it is now observed.** On today's `main`, the CI job "Test with Rootless Docker" created 440 containers on the runner's ordinary, rootful daemon and none on the rootless daemon it had just started. It has done this since December 2024, and it stayed green.
2. **The PR fixed that in October. It fails on today's `main`.** The PR makes the rootless daemon run containers without cgroups, and such a daemon cannot pause a container. A test added to `main` since October pauses a container too. It fails on every attempt, so the PR cannot merge as it is.
3. **A different setup for the daemon does better.** The runner user has a systemd session. The rootless daemon cannot find it, because the setup action replaces the variable that points to it. Naming the session's bus in `DBUS_SESSION_BUS_ADDRESS` is enough. The daemon then keeps its cgroups, both pause tests pass, and no test code has to change.
4. **The rootful daemon can be stopped.** Nothing in the suite needs it. Stopping it removes the silent fallback that hid the fault for two years.
5. **The recommended job is stable.** Ten runs on `main` as it is, across Go 1.26 and 1.27, were all green. Each ran 955 tests and skipped 9; no test failed and none had to be retried.
6. **One flaky failure belongs to rootless Docker, not to the PR.** A published port sometimes fails with "address already in use". It cost six retries in two of the three cgroup-less jobs. The suite's retries absorbed all six. The eleven jobs with the recommended daemon had none; five of those ran with the remedy and six without. The cause and a tested remedy are under "Related findings"; I do not recommend adding the remedy yet.
7. **The runner changed under the job.** `ubuntu-latest` is now Ubuntu 26.04 with Docker 29.10.2. October's run was on Ubuntu 24.04 with Docker 29.9.2. What passed in October still passes.
8. **Next:** with your go-ahead, I change the PR's branch as set out under "The job I recommend" and let the real pipeline run. That is Step 5.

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

- All 14 test programs resolved `/var/run/docker.sock`.
- The rootful daemon created 440 containers during the tests. The rootless daemon created none.
- 955 tests ran, 7 were skipped, none failed. The job was green.
- The `docker` command, which follows the CLI context, was talking to the rootless daemon all along, and that daemon could not start a container: `docker run` exited with 125. `scripts/check_environment.sh` then passed against it.

## State after the PR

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

The PR's verify step is one check at one moment. The library resolves its daemon again in every test program, 14 times in a core run. If the rootless daemon stops answering part-way through, the library moves on to `/var/run/docker.sock` and the job can still pass. That is unlikely on any one run, but it is the same kind of silent failure the PR exists to remove.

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

- The description says "Validated locally, because this fork had no CI runs yet". The fork has had CI runs since. They are the stronger evidence and should be cited.
- The description and the YAML comment say GitHub's runners have no systemd user session. Today's runner has one. The daemon could not find it, for the reason given under Part 3.
- The description presents the cgroup-less daemon as the fix. It becomes the fallback.

### The job I recommend

These four steps replace the PR's two. They are the steps Step 4 ran. Only the `if:` lines are added, and the `id` and `continue-on-error` that the measurements needed are left out.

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

Compared with the PR's branch:

| In the PR | Recommendation |
|---|---|
| `set-host: true` | Keep. |
| `daemon-config` with `native.cgroupdriver=cgroupfs`, and its comment | Remove. Add the step "Let rootless Docker reach the runner's systemd session" before the setup step. |
| Nothing stops the rootful daemon | Add the step "Stop rootful Docker". |
| Verify step with `docker info \| grep -q` | Replace its body with the version above. |
| Skip in `reuse_test.go` | Remove. |
| Description | Rewrite to match, citing the CI runs. |

## Validation plan

### Step 1: review the code and the existing CI logs (done)

The results are in "What is checked and what is not" below.

### Step 2: one run comparing seven setups (done, 23 December)

[Run 51275615744](https://github.com/500B/testcontainers-go/actions/runs/51275615744) of the temporary workflow, first version. Nine jobs ran in parallel on `ubuntu-latest`. Seven set the job up in different ways and ran the tests; two checked that the PR's verify step rejects a wrong daemon.

| Name | Code under test | How the setup differs from the PR | Question | Result |
|---|---|---|---|---|
| [`before-pr`](https://github.com/500B/testcontainers-go/actions/runs/51275615744/job/158390632925) | `main` (`21ca734`) | No `set-host`, no `daemon-config` | Does the unfixed job really test the rootful daemon? | **Yes, as predicted.** 14 of 14 test programs resolved `/var/run/docker.sock`. 440 containers on the rootful daemon, none on the rootless one. 955 tests, 7 skipped, none failed. The PR's verify step failed, as it should. |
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

- all 14 test programs resolved the rootless socket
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

### Step 5: update the PR (needs your go-ahead)

The PR branch `claude/sharp-ride-h2ay78` belongs to another session, so I have not touched it.

1. Merge `main` into the PR branch, which is 98 commits behind it.
2. In `.github/workflows/ci-test-go.yml`, replace the PR's two steps with the four under "The job I recommend".
3. Take the skip out of `reuse_test.go`, so the file is as on `main`.
4. Rewrite the PR description to match, citing the CI runs.
5. The push starts the real pipeline. Check it against the acceptance checklist.

### Step 6: clean up (done)

The temporary workflow is deleted from `claude/sharp-gauss-cmza6d` by the commit that adds these results. Both versions stay in the branch's history: the first at `f239b37d`, the second at `6e64ff78`. The second is reproduced in the appendix.

## Acceptance checklist

The PR is validated when all of these hold on its final head. The temporary workflow has shown the ones marked "shown in Step 4" ahead of time; the real pipeline has to confirm them.

- [ ] Both "Test with Rootless Docker" jobs (Go 1.26.x and 1.27.x) are green in the real pipeline.
- [ ] Every "Resolved Docker Host" line in those jobs shows the rootless socket. None shows `/var/run/docker.sock`. (Shown in Step 4.)
- [ ] Their skipped tests are the ordinary core job's skipped tests plus `TestContainerCapAdd` and `TestDockerContainerResources`. Nothing else. (Shown in Step 4.)
- [ ] `TestGenericContainer_pause_start_withReuse` and `Test_LookupReaperKeepsPausedContainer` pass in those jobs. (Shown in Step 4.)
- [ ] The rootful daemon is stopped in those jobs. (Shown in Step 4.)
- [ ] The ordinary core, reaper-off, Podman and Testcontainers Cloud jobs have the same totals and skips as on `main`.
- [ ] The verify step fails for each of: no `DOCKER_HOST`, a rootful daemon, an unreachable daemon. (Shown in Step 4.)
- [ ] Five consecutive runs of the final configuration are green. (Shown in Step 4.)
- [ ] The workflow file adds no actionlint findings. (The four steps draw none in the temporary workflow.)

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
| The recommended job is not flaky | Checked, 23 December: 10 of 10 runs green, no test retried | Step 4 |
| Why published ports sometimes collide | Partly checked: the mechanism is, its link to the six failures is inferred | "Published ports collide" below |
| The recommended job passes in the real pipeline, next to the other jobs | Not checked | Step 5 |
| The recommended job works on the `ubuntu-24.04` image | Not checked | `ubuntu-latest` no longer selects that image, and the job uses `ubuntu-latest` |

The October logs linked above are kept for 90 days by default, so they expire around 20 January 2027. The December logs expire around 23 March 2027.

## Related findings outside this PR

- **Published ports collide with the host's own connections under rootless Docker.** Six test failures on 23 December read "error while calling RootlessKit PortManager.AddPort(): listen tcp4 0.0.0.0:<port>: bind: address already in use". Three were in `pr-old-base` and three in `no-rootful`. All six passed when retried.
  - **Mechanism.** Docker publishes host ports in sequence from the bottom of the kernel's range for outgoing connections, 32768 upwards (moby `docker-v29.9.2`, `daemon/libnetwork/portallocator/portallocator.go`; every Step 4 job published 32768 first). The host's own outgoing connections take their local ports from the same range. A port that an outgoing connection holds, or held in the last minute, cannot be listened on; I confirmed that locally on Linux 6.18. A rootful daemon notices and quietly tries the next port (`portallocator/osallocator_linux.go:49-76`). A rootless daemon makes that check inside its own network namespace, where the host's connections are invisible, and then hands the port to RootlessKit, whose failure is final (`portmappers/nat/mapper_linux.go:160-185`).
  - **Seen on the runner.** Step 4 recorded the host's sockets on Docker's port range once a second. In each of the five `final` jobs the range held outgoing connections to between five and ten remote servers, mostly at Cloudflare and AWS addresses. In the five `final-ports` jobs, which raise the host's range with `sudo sysctl -w net.ipv4.ip_local_port_range="40000 60999"` after the daemon has started, the range held no such connection apart from one that was already open before the change, and Docker still published from 32768.
  - **Not established.** No collision happened while the recorder was running, so the link between this mechanism and the six failures is an inference. It fits: all six ports are even, and the kernel gives outgoing connections even ports. I also cannot say why all six fell in cgroup-less jobs and none in the six systemd-session jobs that ran without the remedy. It may be chance.
  - **Recommendation.** Leave the remedy out of the PR for now. The recommended job showed no collision in the six runs without the remedy, the suite retries failed tests anyway, and the remedy depends on the order of two steps. Add it if "address already in use" starts to appear in the job's retries.
- **"Enforce conventions" does not start in this fork.** On both pushes of 23 December the workflow ended with `startup_failure` on pull request 2 (runs [51275618836](https://github.com/500B/testcontainers-go/actions/runs/51275618836) and [51280615247](https://github.com/500B/testcontainers-go/actions/runs/51280615247)). It last ran in October, successfully. Since then `main` has moved it to a newer commit of `amannn/action-semantic-pull-request`. I cannot read the failure reason or the fork's Actions settings from here, so the cause is open. The workflow will run on PR 1 too when that branch is updated.
- **Three host-network tests never run in CI.** `TestContainerWithHostNetworkOptions`, `TestContainerWithHostNetwork` (`docker_test.go:57`, `:120`) and `TestContainerWithNetworkModeAndNetworkTogether` (`network/network_test.go:446`) skip whenever `XDG_RUNTIME_DIR` is set. GitHub's runners set it, so the tests are skipped in every job, rootful ones included. All of the 23 December jobs show these three skips.
- **The nightly "latest Docker" workflow has the same fault.** `.github/workflows/docker-projects-latest.yml:38-40` uses the action without `set-host`. The branch `claude/adoring-bohr-u0c6tp` fixes it. That branch and this PR should end up with the same setup steps.
- **The Testcontainers Cloud job falls back to local Docker.** Its token is not passed to the reusable workflow. The branch `claude/jolly-lovelace-aot08s` fixes it.
- **The documentation names the wrong path.** `docs/features/configuration.md:90` says `${XDG_RUNTIME_DIR}/.docker/run/docker.sock`. The code checks `${XDG_RUNTIME_DIR}/docker.sock` (`internal/core/docker_rootless.go:103`).
- **The upstream project has the same unfixed job.** The fork's `main` (`21ca734`) matched upstream's on 21 December. Upstream has added three commits since (`ff4ca94`, 22 December). None of them touches this job, the core library or the core tests. The fix is worth sending upstream once it is settled here.

## Appendix: the temporary workflow

This is the second version, the one Step 4 ran. It is no longer on the branch (Step 6). The first version, which Step 2 ran, is at commit `f239b37d`.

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
