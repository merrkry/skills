---
name: scheduled-wait
description: Wait for long-running tasks such as builds or CI runs by polling briefly or handing off to a T3 Code scheduled watcher thread. Use when waiting on work that has no event-driven completion tool.
---

# Scheduled Wait

Wait without wasting tokens. Prefer an event-driven tool that wakes you on completion when one exists, such as `watch_pull_request` for a PR or native notifications for a subagent or background task.

Without an event-driven tool, choose by how long the task is expected to take:

- **30 minutes or less**: poll in the current thread; every 250 seconds is recommended.
- **Over 30 minutes**: you must not poll in the current thread; hand off to a T3 Code scheduled watcher for passive wakeup and end your turn.

## Before handing off

Finish all remaining independent work in the current thread before handing off.

Once the scheduled watcher is active, end your turn with a status report to the user covering:

- what has been completed so far;
- what is being waited on (e.g. a build or CI run);
- the remaining work once the wait completes.

## Watcher setup

1. Get your current `threadId`, provider, and available models from `orchestrator_capabilities`, and pick the smallest model on the current provider per `/agent-delegation`.
2. Launch a dedicated watcher thread with `t3_thread_launch`, omitting `options` to keep default effort. When this thread is in a worktree (check `t3_worktree_status`), reuse it via `workspaceStrategy`:

```json
{
  "title": "Watch: <task>",
  "modelSelection": {
    "instanceId": "<providerInstanceId>",
    "model": "<smallest model>"
  },
  "workspaceStrategy": {
    "type": "existing_worktree",
    "worktreePath": "<current worktreePath>"
  },
  "message": "<setup instruction>"
}
```

3. In `message`, ask the setup turn to call `schedule_task` (by default every 15 minutes) without running the check immediately, then settle itself via `t3_thread_organize`:

```json
{
  "title": "Watch: <task>",
  "bindToCurrentThread": true,
  "freshSession": true,
  "schedule": { "type": "interval", "everyMs": 900000 },
  "prompt": "<watcher prompt>"
}
```

4. Wait for the setup turn with `t3_thread_wait`, then confirm the task exists and record its `scheduledTaskId` via `list_scheduled_tasks` before ending your turn.

## Watcher prompt

Keep the check simple and mechanical, since the watcher runs on the smallest model. Because each run starts a fresh session, the `prompt` must be self-contained and include:

- **What is being waited on**: the target task and what counts as completed.
- **Exact check command**: the command to run, with explicit paths, IDs, or URLs.
- **Main thread ID**: the `threadId` to notify.
- **On completion or unexpected state**: the watcher must not verify, investigate, fix, or perform any other non-trivial work; hand it back to the main thread, which has full context and a stronger model, by sending a brief report with the relevant output via `t3_thread_send`.
- **Still running with no actionable update**: the watcher must not message the main thread.

At the end of every run, the watcher must settle its own thread via `t3_thread_organize` (`action: "settle"`).

## On wakeup

When the watcher notifies the main thread, confirm the actual state yourself:

- Once you confirm the waited-on work is complete or no longer needs watching, delete the scheduled task with `delete_scheduled_task` using the recorded `scheduledTaskId` (or look it up via `list_scheduled_tasks`), settle the watcher thread via `t3_thread_organize`, then continue with the follow-up work.
- If the work is still running and needs more waiting, leave the scheduled task enabled and end your turn.
