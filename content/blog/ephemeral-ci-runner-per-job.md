---
title: 'Every CI job gets its own brand new runner'
date: '2026-12-19'
video: 'Ky0XBQew-wU'
summary: 'ScaleRunnerGH starts a fresh GitHub Actions runner for every job on your own hosts, with a single-use config, hard resource limits and a guard that refuses public repositories and fork pull requests, then deletes it.'
---

A self-hosted CI runner that lives for weeks collects things: files from the last job, warm caches that hide a broken build, and sometimes a secret that was never meant to outlast its job. I wanted every job to start from a clean slate, on my own hardware, so I built ScaleRunnerGH.

## One runner per job

ScaleRunnerGH runs once per host and serves one or more GitHub runner scale sets, at organization or repository level. For each job GitHub assigns, it takes a slot from the host pool and starts a new runner with a single-use just-in-time config. No registration token is involved. When the job ends, the runner exits and everything it created is removed: the container and its volumes, or the job directory in native mode.

1. **Register.** Each scale set is registered in a runner group at GitHub, and jobs are matched by label.
2. **Listen.** A long poll reports how many jobs are waiting. It is outbound only, so it works behind NAT, and ScaleRunnerGH tells GitHub its current capacity so a small box is never over-assigned.
3. **Guard.** Jobs from public repositories and fork pull requests are never acquired.
4. **Start.** A slot is taken and a fresh runner starts, as a container or as a process on the host.
5. **Clean up.** The runner is deleted and the slot goes back to the pool.

Using it from a workflow is one line:

```yaml
jobs:
  build:
    runs-on: srg-docker
```

## Safe by default

Running other people's code on your own machines is the dangerous part of self-hosted CI, so the defaults are strict and every check fails closed. ScaleRunnerGH is for private repositories only: it refuses to start if the runner group allows public repositories, and it re-checks every job. Fork pull requests are refused too.

Each runner also gets hard limits: CPUs, memory, process count, CPU shares and I/O weight, with optional disk size and GPUs. All scale sets on a host share one slot pool, and a load and memory gate plus a kill-switch file protect a busy machine. Docker inside a job uses an optional private daemon that is destroyed with the job, so the host socket is never mounted.

## What I learned

- Ephemeral is easier to reason about than clean. Deleting the runner is simpler and more reliable than trying to scrub it.
- Capacity belongs to the host. Reporting it back to GitHub avoids the situation where jobs are assigned to a box that cannot take them.
- The guard has to be code, not a convention. A checklist in a README does not stop a fork pull request.

ScaleRunnerGH is open source under the MIT licence: [github.com/emon5122/scalerunnergh](https://github.com/emon5122/scalerunnergh). The 43-second Short: [youtube.com/shorts/7myJlEbR68I](https://youtube.com/shorts/7myJlEbR68I).
