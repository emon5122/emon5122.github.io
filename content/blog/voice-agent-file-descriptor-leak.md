---
title: 'The 3-file leak that took down my voice agent after 4 days'
date: '2027-01-01'
video: 'Nb9eEKb128U'
summary: 'Every finished job left 3 file descriptors open because its event loop was never closed. A small demo shows the count climbing, the limit hit, and the one-line fix.'
---

After about four days, my voice agent ran out of file descriptors. The next call crashed while it was still setting up.

## What was leaking

A file descriptor stands for anything a process holds open: a file, a socket, a connection. A process only gets so many of them, and on Linux the usual soft limit is 1024.

The voice library I use (LiveKit Agents 1.8.4, thread executor) gave every job a new asyncio event loop and did not close it. On Linux, an open loop holds 3 descriptors: the epoll instance and a pair of sockets it uses to wake itself up. So every finished job, a real call or a health check, left 3 behind.

Python can close a forgotten loop later, during a full garbage collection. In a large process that is rare, so the count crept up.

My first step was to raise the limit and add a health check on descriptor use. That buys time. It does not fix a leak.

## A demo you can run

This is not my agent. It is a small stand-in that shows the same leak on Linux. The limit is set to 40 so it ends quickly, and garbage collection is switched off to act like a big program where a full clean-up is rare.

```python
"""DEMO: a tiny stand-in for a voice agent that takes one call after another."""
import asyncio, gc, os, resource, sys

resource.setrlimit(resource.RLIMIT_NOFILE, (40, 40))  # tiny limit: ends fast
gc.disable()  # like a big program, where a full clean-up is rare
FIXED = "--fixed" in sys.argv


def open_files():
    return len(os.listdir("/proc/self/fd")) - 1  # minus the listing itself


async def talk():
    await asyncio.sleep(0)


def handle_call():
    loop = asyncio.new_event_loop()
    loop.run_until_complete(talk())
    if FIXED:
        loop.close()  # the missing line


print(f"start     open files: {open_files()}")
for n in range(1, 31):
    try:
        handle_call()
        print(f"call {n:2}   open files: {open_files()}")
    except OSError as e:
        print(f"call {n:2}   OSError: {e}")
        break
```

Without the fix, `python demo.py` counts 3, 6, 9 and fails on call 13 with `OSError: [Errno 24] Too many open files`. It may also print an "Exception ignored" note about the half-built loop. With `python demo.py --fixed` the count stays at 3 for all 30 calls.

## The fix

```python
loop.close()
```

In the real agent the library created the loops, so I could not add the line where the loop was made. I wrapped the library's function that runs each job thread and closed that thread's loop when the job ended. Against a local LiveKit server the count went up by 3 per job before the change and stayed flat after it.

## Check your own service

```sh
ls /proc/<PID>/fd | wc -l
```

Run it today and again tomorrow. A number that only goes up is a leak.

*The voice in the video is AI generated. Music: "Newer Wave" by Kevin MacLeod (incompetech.com), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
