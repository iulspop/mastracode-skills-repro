# mastracode `/skills` bug reproduction

## Bug

Running `/skills` in mastracode shows **"No skills configured"** even when valid skills exist in `.claude/skills/`.

## Steps to reproduce

1. `cd` into this directory
2. Run `npx mastracode`
3. Type `/skills` and press Enter
4. Observe: "No skills configured" message appears

## Expected behavior

The `/skills` command should list the `example` skill from `.claude/skills/example/SKILL.md`.

## Root cause

The workspace is created lazily via `getDynamicWorkspace` (a function) and only invoked during `buildRequestContext()` — which happens on `sendMessage()`. The `/skills` command calls `harness.getWorkspace()` which returns `undefined` because no message has been sent yet.

## Workaround

Send any message first, then run `/skills` — it will work because the workspace has been initialized by the message flow.
