# Windows Chrome process lifecycle

This note documents the Windows-specific Chrome launch and cleanup behavior in agent-browser.

## Symptoms

Some Windows environments report that Chrome exits with code 0 before agent-browser observes `DevToolsActivePort`. Failed launches can also leave renderer, GPU, utility, and crashpad processes running when only the root process is terminated.

Several independent Windows mechanisms can produce the same visible symptom:

- Console association and console control events can affect the normal `Command::spawn` path.
- An elevated daemon can trigger Chromium's automatic de-elevation, causing the original process handle to point at a process that exits while an unelevated replacement continues.
- Root-only termination does not provide reliable ownership of Chrome's multi-process tree.

PR #1430 addresses the elevated-token path. PR #1549 introduces Windows Job Object ownership. The implementation in this branch keeps the console isolation change focused on the normal spawn path and uses a Job Object for process-tree cleanup.

## Console isolation

The normal Windows launcher uses:

```rust
cmd.creation_flags(DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP);
```

`DETACHED_PROCESS` prevents console inheritance for console processes. `CREATE_NEW_PROCESS_GROUP` isolates console control events such as Ctrl+C. These flags do not detach explicitly configured standard I/O handles, so stderr remains governed by the existing `Stdio::piped()` setup.

`CREATE_NO_WINDOW` is intentionally omitted. Windows documents that it is ignored when combined with `DETACHED_PROCESS`, and it is also ignored for non-console applications.

## Process-tree ownership

Immediately after Chrome is spawned, agent-browser creates a Job Object, enables `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, and assigns the Chrome process to it. Child processes join the same job by default.

This placement happens before waiting for `DevToolsActivePort` or parsing stderr. Consequently, every post-spawn error path owns the same cleanup primitive: when the local Job Object is dropped, Windows terminates all processes associated with the job.

Explicit cleanup calls `TerminateJobObject`. Unexpected daemon termination closes the last job handle, and kill-on-close terminates the remaining Chrome process tree. The implementation does not invoke `taskkill` and does not identify the cleanup target using a reusable numeric PID.

## Relationship to upstream work

PR #1549 uses the same Job Object mechanism and also addresses headless desktop artifacts. PR #1430 uses `CreateProcessWithTokenW` when the daemon is unnecessarily elevated.

If #1430 is merged, its `UnelevatedChrome` path should be attached to the same Job Object before waiting for `DevToolsActivePort`. The creation flags in this branch currently apply only to the ordinary `std::process::Command` path.

## Validation requirements

Windows runtime validation should cover standard and elevated terminals, headless and headed Chrome, DevTools startup timeout, explicit close followed by drop, and forced daemon termination. A failed launch must leave no Chrome helpers associated with the temporary profile, while normal Chrome processes outside the Job Object must remain untouched.
