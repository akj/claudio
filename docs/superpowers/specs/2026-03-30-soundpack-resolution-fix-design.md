# Soundpack Resolution Fix

**Date:** 2026-03-30  
**Status:** Approved  
**Scope:** Bug fix in hook execution path for soundpack name resolution

## Problem

When Claudio runs as a Claude Code hook, `initializeAudioSystem` (`internal/cli/cli.go:206-301`) fails to resolve bare soundpack names like `"wsl"`, `"windows"`, or `"darwin"` to their embedded soundpacks. It attempts `os.Stat("wsl")` which fails, then calls `CreateSoundpackMapperWithBasePaths("wsl", "wsl", ...)` which logs an ERROR to stderr at `soundpack.go:286`. Claude Code interprets this stderr output as a hook error, showing `PreToolUse:Bash hook error` to the user.

The same bug affects custom installed soundpacks: even when `soundpack_paths` contains the full path, the mapper is still called with the raw name first, producing the ERROR log.

The process exits 0 and eventually falls back to the correct soundpack, but the stderr ERROR output causes Claude Code to report a hook error.

## Solution

Restructure `initializeAudioSystem` to resolve soundpack names fully before creating mappers. Never call `CreateSoundpackMapperWithBasePaths` with a name that hasn't been verified to exist as a path.

### Resolution Order

1. **`embedded:` prefix** — Load embedded soundpack directly (existing, unchanged)
2. **Bare embedded name** — Check `HasEmbeddedPlatformFile(name + ".json")`, load via `"embedded:" + name + ".json"`
3. **Direct filesystem path** — `os.Stat(name)` succeeds, create mapper with that path
4. **Name in soundpack_paths** — Search `soundpack_paths` entries by basename match, create mapper with resolved path
5. **Platform auto-detect fallback** — Unchanged fallback to `GetPlatformSoundpack`

### File Changes

#### `internal/config/config.go`
- Export `hasEmbeddedPlatformFile` as `HasEmbeddedPlatformFile`

#### `internal/cli/cli.go` — `initializeAudioSystem`
- Replace lines 219-257 with new resolution logic:
  - Add embedded name check before filesystem resolution
  - Extract filesystem name-to-path resolution into helper function `resolveSoundpackToPath`
  - Only call `CreateSoundpackMapperWithBasePaths` with verified paths
- Platform fallback block (lines 259-301) remains unchanged

### Helper Function

```go
// resolveSoundpackToPath resolves a soundpack name to a filesystem path.
// Checks if the name is already a valid path, then searches soundpack_paths by basename.
// Returns empty string if not found.
func resolveSoundpackToPath(name string, searchPaths []string) string
```

## What This Fixes

- `soundpack use wsl` — recognized as embedded, no filesystem error
- `soundpack use startrek-bridge` — resolved via soundpack_paths, mapper created with valid path
- No ERROR output on stderr during normal hook operation
- Platform fallback still works as last resort for truly missing soundpacks

## Testing

- Test embedded name resolution ("wsl", "windows", "darwin")
- Test direct path resolution (absolute path to JSON file)
- Test name-in-soundpack_paths resolution
- Test unknown name falls through to platform fallback
- Test that no ERROR-level output appears on stderr for valid configs
- Verify `claudio soundpack use <name>` + hook execution works end-to-end
