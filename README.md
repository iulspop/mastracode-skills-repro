# mastracode `/skills` bug reproduction

## Bug

Running `/skills` in mastracode shows **"No skills configured"** even when valid skills exist in `.claude/skills/`.

## Setup

Skills are installed as symlinks (as `npx skills add` does):

```
.claude/skills/example -> ../../.agents/skills/example  (symlink)
.agents/skills/example/SKILL.md                         (real file)
```

## Steps to reproduce

1. `cd` into this directory
2. Run `npx mastracode`
3. Type `/skills` and press Enter
4. Observe: "No skills configured" message appears
5. Send any message (e.g. "hello")
6. Type `/skills` again
7. Observe: **still** "No skills configured"

## Expected behavior

The `/skills` command should list the `example` skill.

## Root cause

Two issues compound:

1. **Workspace never cached on Harness**: `getDynamicWorkspace` is invoked per-request inside `buildRequestContext()`, which sets `harnessContext.workspace` (a per-request local), but never assigns to `this.workspace` on the Harness. So `harness.getWorkspace()` always returns `undefined` — even after messages have been sent.

2. **TUI fallback `this.state.workspace` is also undefined**: The `state.workspace` field is deprecated and not populated.

The symlink-based skill installation itself works correctly — `collectSkillPaths` properly resolves symlinks and adds the real parent directory (`.agents/skills/`) as a scan path. The actual skill discovery would succeed if the workspace were ever accessible.
