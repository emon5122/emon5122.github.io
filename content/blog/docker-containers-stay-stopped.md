---
title: 'Stop a Docker container and keep it stopped'
date: '2026-12-10'
video: 'JNscRC06pzE'
summary: 'How DockWarden uses Docker inspection data to distinguish a planned stop from a failure eligible for recovery.'
---

I built DockWarden to update Docker containers and help recover from failures. Its health watcher can also see containers that have stopped. That creates a maintenance problem if the watcher treats every transition from running to stopped as a crash.

## What the watcher checks

DockWarden inspects the container after it observes a stop. The inspection result carries the restart policy, exit code, and out-of-memory flag.

- A container whose restart policy is disabled stays down, even after an error.
- With an eligible restart policy, a clean exit or a recognized stop-signal exit leaves the container down when Docker did not record an out-of-memory kill.
- An out-of-memory kill or an unexpected error exit can trigger recovery when Docker is not already restarting the container.

A process killed after a stop timeout can have the same exit code as an out-of-memory kill. Docker's out-of-memory flag lets the watcher distinguish those cases. A workload can also exit with an unusual code during an intentional shutdown. For a planned pause where the container needs to stay down regardless of the exit code, explicitly disable its restart policy before stopping it.

## A maintenance example

On a disposable demo container, make the operator's intent explicit.

```sh
docker update --restart=no demo-web
docker stop demo-web
```

When maintenance is finished, restore the original restart policy before starting the container again.

Read the [DockWarden watcher](https://github.com/emon5122/dockwarden/blob/main/internal/health/watcher.go) and its [recovery tests](https://github.com/emon5122/dockwarden/blob/main/internal/health/revive_test.go). The 52-second Short: [youtube.com/shorts/wPd0ydy0Qg8](https://youtube.com/shorts/wPd0ydy0Qg8).
