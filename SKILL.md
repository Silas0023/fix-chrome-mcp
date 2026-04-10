---
name: fix-chrome-mcp
disable-model-invocation: true
description: |
  Fix Chrome DevTools MCP connection issues — patches plugin config to use --autoConnect
  so MCP reuses the user's normal Chrome instead of launching a separate debug instance.
---

# Fix Chrome DevTools MCP

This skill diagnoses and fixes the common issue where Chrome DevTools MCP launches a **separate
debug Chrome instance** instead of connecting to the user's regular Chrome browser. The symptom
is two Chrome icons appearing in the macOS Dock.

## Root Cause

The chrome-devtools-mcp plugin ships with a `plugin.json` that defaults to either:
- No connection flags (MCP launches its own Chrome with a dedicated profile), or
- `--browserUrl http://localhost:9222` (expects a Chrome instance started with `--remote-debugging-port`)

Both approaches create a second Chrome process with a separate user-data-dir, resulting in
two Chrome icons in the Dock and no access to the user's logged-in sessions, bookmarks, or extensions.

## The Fix: `--autoConnect`

Chrome 144+ supports a built-in remote debugging server enabled via `chrome://inspect/#remote-debugging`.
The `--autoConnect` flag tells chrome-devtools-mcp to discover and connect to this server automatically,
reusing the user's normal Chrome — no extra instance needed.

## Step-by-Step Procedure

### 1. Verify Chrome Version

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version
```

`--autoConnect` requires Chrome 144 or newer. If the user's Chrome is older, inform them they
need to update Chrome first and skip to the manual `--browserUrl` fallback at the bottom.

### 2. Diagnose Current State

Check how many Chrome main processes are running:

```bash
ps aux | grep -i "Google Chrome" | grep -v "Helper" | grep -v grep | grep -v "chrome-devtools"
```

If there are two main processes — one plain and one with `--remote-debugging-port` or
`--user-data-dir=...debug...` — that confirms the duplicate-instance problem.

Check what args the MCP is actually using:

```bash
ps aux | grep "chrome-devtools-mcp" | grep -v grep | head -5
```

Look for `--browserUrl` in the process args — that's the flag causing the separate instance.

### 3. Find and Patch the Plugin Config

The real config lives in `plugin.json`, not `.mcp.json`. Find it:

```bash
find ~/.claude -path "*/chrome-devtools-mcp/*/plugin.json" -not -path "*/node_modules/*" 2>/dev/null
```

There are typically two copies:
- `~/.claude/plugins/cache/claude-plugins-official/chrome-devtools-mcp/latest/.claude-plugin/plugin.json`
- `~/.claude/plugins/cache/claude-plugins-official/chrome-devtools-mcp/<commit-hash>/.claude-plugin/plugin.json`

For each file found, read it and replace the `args` array. The goal is to change:

```json
"args": ["chrome-devtools-mcp@latest", "--browserUrl", "http://localhost:9222"]
```

or:

```json
"args": ["chrome-devtools-mcp@latest"]
```

to:

```json
"args": ["chrome-devtools-mcp@latest", "--autoConnect"]
```

Only patch the `latest/` version — that's the one Claude Code actually loads. Patch the
commit-hash version too if its args also have `--browserUrl`, for consistency.

### 4. Guide User to Enable Remote Debugging in Chrome

Tell the user:

> Please open your normal Chrome and navigate to `chrome://inspect/#remote-debugging`,
> then check the box **"Allow remote debugging for this browser instance"**.
> You should see "Server running at: 127.0.0.1:9222" after enabling it.

Wait for the user to confirm before proceeding.

### 5. Kill the Old Debug Chrome (if running)

Find and kill the debug Chrome process:

```bash
ps aux | grep "Google Chrome" | grep "remote-debugging-port\|debug-profile" | grep -v grep | awk '{print $2}'
```

Confirm with the user before killing. Use `kill <PID>`, not `kill -9`.

### 6. Restart Claude Code

Tell the user to restart Claude Code so the MCP picks up the new `--autoConnect` config.

### 7. Verify the Fix

After restart, run:

```bash
ps aux | grep -i "Google Chrome" | grep -v "Helper" | grep -v grep | grep -v "chrome-devtools"
```

Confirm only one Chrome main process exists. Then test the MCP connection:

- Call `list_pages` via chrome-devtools — it should show the user's actual open tabs
- If it fails with a connection error, check that remote debugging is still enabled
  and that port 9222 is listening: `lsof -i :9222`

## Caveats

- **Plugin updates may overwrite the fix.** The `plugin.json` lives in the plugin cache.
  When the chrome-devtools-mcp plugin updates, the args may revert. The user will need
  to re-run this skill if two Chrome icons reappear.
- **Chrome must be running first.** With `--autoConnect`, the MCP does not launch Chrome.
  The user must have Chrome open before Claude Code can connect.
- **Remote debugging must stay enabled.** If Chrome updates or the setting resets,
  the user needs to re-enable it at `chrome://inspect/#remote-debugging`.

## Fallback: `--browserUrl` (Chrome < 144)

If the user's Chrome is older than 144, `--autoConnect` is not available. The alternative
is to start Chrome manually with the remote debugging port:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-profile-stable
```

This still requires a non-default user-data-dir (Chrome security requirement), so the user
won't have their normal profile. Recommend upgrading Chrome instead.
