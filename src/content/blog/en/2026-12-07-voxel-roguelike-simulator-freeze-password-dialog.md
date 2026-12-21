---
title: "Simulators stuck at the Apple logo, because of one password dialog nobody saw"
date: 2026-12-07T10:16:00+09:00
app: "voxel-roguelike"
tags: ["devlog", "mac", "xcuitest"]
summary: "After running a local 3D generation model, every iOS simulator on the Mac stopped at the Apple logo and tests waited for hours. It was not memory and not the GPU: a developer-tools password dialog the model had raised stood unanswered for fifteen hours, and the system daemon that grants process access was stuck behind it."
---

On days we ran the local model that generates character meshes, every iOS simulator on the same Mac stopped working. Boot was reported complete, the screen stayed on the Apple logo, and a test run waited seven hours for an app launch. The cause was one password dialog sitting on a screen nobody was looking at.

## Memory and the GPU were plausible, and wrong

The model peaks at 29–34 GB on a 32 GB machine, and the day before, the GPU had been force-restarted twice during model runs. "The model restarted the GPU and the simulators hold a dead connection" fitted nicely. But while the simulators were stuck, 86% of memory was free and GPU work was fine. Restarting the simulator service did nothing; a brand-new simulator stuck the same way. Something outside the simulator was blocked.

## The clue: `sample` hung on any process

`sample` did not return, not even on a fresh `sleep`. With no stacks, we followed logs. SpringBoard in the simulator was alive; its main thread's last line was the launch of the accessibility UI server, a step that needs rights over another process, and it never logged completion.

`sample`, the simulator and the test runner all need the right to inspect another process, and on macOS `taskgated` grants it. That daemon had started at 18:44:43 the previous evening and used 0.02 seconds of CPU since. One more process had started in the same second: `SecurityAgent`, which draws password dialogs.

## An environment variable raised the dialog

The model had started two minutes earlier, with `MTL_CAPTURE_ENABLED=1` in its launcher (there to stop the GPU watchdog restarting the GPU during a long step). The variable loads Metal's debugging tools, which request `system.privilege.taskport.debug`. With Developer mode off, that request is a password dialog, and an answer lasts ten hours, which is why some days were fine. This time nobody saw it. While it stands, `taskgated` waits, and every request for that right queues behind it. A new simulator just joins the queue.

## Closing the dialog freed everything

Ending `SecurityAgent` (a user-owned process) made `sample` work at once, and the stuck simulator went on to the home screen without a reboot.

To recognise it:

```bash
ps -axo pid,lstart,command | grep -E "taskgated|SecurityAgent"
```

Both started in the same second, long ago. The lasting fix is `sudo DevToolsSecurity -enable`, so the dialog never appears; our model launcher now refuses to start while Developer mode is off. Dropping the variable is not a fix: it is there to keep the GPU from being restarted in a long step.

## What would have caught it sooner

We started from "the simulator is broken" and looked only at the simulator. That `sample` hung on an ordinary process was known early and filed as a separate oddity. When two unrelated things hang together, the question is what they share.
