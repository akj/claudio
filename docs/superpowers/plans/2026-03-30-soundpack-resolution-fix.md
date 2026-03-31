# Soundpack Resolution Fix Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix the hook execution path so bare soundpack names ("wsl", "windows", "darwin") and installed soundpack names resolve without producing ERROR output on stderr.

**Architecture:** Add an embedded name check early in `initializeAudioSystem`, extract filesystem resolution into a helper, and only call `CreateSoundpackMapperWithBasePaths` with verified paths. Export `hasEmbeddedPlatformFile` for use from the cli package.

**Tech Stack:** Go, slog, embed.FS

**Spec:** `docs/superpowers/specs/2026-03-30-soundpack-resolution-fix-design.md`

---

### Task 1: Export `HasEmbeddedPlatformFile` from config package

**Files:**
- Modify: `internal/config/config.go:487-489`
- Test: `internal/config/config_test.go`

- [ ] **Step 1: Write the failing test**

Add to `internal/config/config_test.go`:

```go
func TestHasEmbeddedPlatformFile(t *testing.T) {
	tests := []struct {
		name     string
		filename string
		want     bool
	}{
		{"wsl.json exists", "wsl.json", true},
		{"windows.json exists", "windows.json", true},
		{"darwin.json exists", "darwin.json", true},
		{"nonexistent returns false", "nonexistent.json", false},
		{"empty string returns false", "", false},
		{"bare name without extension returns false", "wsl", false},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := HasEmbeddedPlatformFile(tt.filename)
			if got != tt.want {
				t.Errorf("HasEmbeddedPlatformFile(%q) = %v, want %v", tt.filename, got, tt.want)
			}
		})
	}
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `go test ./internal/config -run TestHasEmbeddedPlatformFile -v`
Expected: FAIL — `HasEmbeddedPlatformFile` is undefined (only unexported `hasEmbeddedPlatformFile` exists)

- [ ] **Step 3: Rename function to exported**

In `internal/config/config.go`, replace the unexported function (lines 486-490):

```go
// HasEmbeddedPlatformFile checks if an embedded platform soundpack file exists
func HasEmbeddedPlatformFile(filename string) bool {
	_, err := platformSoundpacks.Open(filename)
	return err == nil
}
```

Also update the one internal caller at line 536 — change `hasEmbeddedPlatformFile(embeddedPlatformFile)` to `HasEmbeddedPlatformFile(embeddedPlatformFile)`.

- [ ] **Step 4: Run test to verify it passes**

Run: `go test ./internal/config -run TestHasEmbeddedPlatformFile -v`
Expected: PASS — all 6 subtests green

- [ ] **Step 5: Run full config tests for regression**

Run: `go test ./internal/config -v`
Expected: All existing tests still pass

- [ ] **Step 6: Commit**

```bash
git add internal/config/config.go internal/config/config_test.go
git commit -m "TDD: Export HasEmbeddedPlatformFile for use by cli package

- Renamed hasEmbeddedPlatformFile to HasEmbeddedPlatformFile
- Updated internal caller in GetPlatformSoundpack
- Added tests for all embedded files and edge cases"
```

---

### Task 2: Add `resolveSoundpackToPath` helper and rewrite resolution logic

**Files:**
- Modify: `internal/cli/cli.go:206-301`
- Test: `internal/cli/cli_test.go`

- [ ] **Step 1: Write the failing test for embedded name resolution**

Add to `internal/cli/cli_test.go`:

```go
func TestResolveSoundpackToPath(t *testing.T) {
	tests := []struct {
		name        string
		soundpack   string
		searchPaths []string
		wantPath    string
	}{
		{
			name:      "direct filesystem path",
			soundpack: "", // will be set to tempfile path in test body
			wantPath:  "", // will be set to tempfile path in test body
		},
		{
			name:        "name found in searchPaths",
			soundpack:   "my-pack",
			searchPaths: []string{}, // will include tempfile
			wantPath:    "",         // will be set to tempfile path
		},
		{
			name:        "name not found anywhere",
			soundpack:   "nonexistent",
			searchPaths: []string{},
			wantPath:    "",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			switch tt.name {
			case "direct filesystem path":
				tmpFile := filepath.Join(t.TempDir(), "direct.json")
				os.WriteFile(tmpFile, []byte(`{"name":"direct","mappings":{}}`), 0644)
				got := resolveSoundpackToPath(tmpFile, nil)
				if got != tmpFile {
					t.Errorf("resolveSoundpackToPath(%q) = %q, want %q", tmpFile, got, tmpFile)
				}
			case "name found in searchPaths":
				tmpFile := filepath.Join(t.TempDir(), "my-pack.json")
				os.WriteFile(tmpFile, []byte(`{"name":"my-pack","mappings":{}}`), 0644)
				got := resolveSoundpackToPath("my-pack", []string{tmpFile})
				if got != tmpFile {
					t.Errorf("resolveSoundpackToPath(%q) = %q, want %q", "my-pack", got, tmpFile)
				}
			case "name not found anywhere":
				got := resolveSoundpackToPath("nonexistent", []string{})
				if got != "" {
					t.Errorf("resolveSoundpackToPath(%q) = %q, want empty", "nonexistent", got)
				}
			}
		})
	}
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `go test ./internal/cli -run TestResolveSoundpackToPath -v`
Expected: FAIL — `resolveSoundpackToPath` is undefined

- [ ] **Step 3: Implement `resolveSoundpackToPath`**

Add this function to `internal/cli/cli.go` (before `initializeAudioSystem`):

```go
// resolveSoundpackToPath resolves a soundpack name to a filesystem path.
// Checks if the name is already a valid path, then searches searchPaths by basename.
// Returns empty string if not found on the filesystem.
func resolveSoundpackToPath(name string, searchPaths []string) string {
	// Check if it's already a valid filesystem path
	if _, err := os.Stat(name); err == nil {
		slog.Debug("soundpack is a direct filesystem path", "path", name)
		return name
	}

	// Search soundpack_paths by basename match
	for _, sp := range searchPaths {
		if _, err := os.Stat(sp); err == nil {
			base := filepath.Base(sp)
			baseName := strings.TrimSuffix(base, filepath.Ext(base))
			if baseName == name {
				slog.Info("resolved soundpack name to path", "name", name, "path", sp)
				return sp
			}
		}
	}

	slog.Debug("soundpack not found on filesystem", "name", name)
	return ""
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `go test ./internal/cli -run TestResolveSoundpackToPath -v`
Expected: PASS — all 3 subtests green

- [ ] **Step 5: Commit helper function**

```bash
git add internal/cli/cli.go internal/cli/cli_test.go
git commit -m "TDD: Add resolveSoundpackToPath helper function

- Resolves soundpack name to filesystem path
- Checks direct path first, then searches soundpack_paths by basename
- Returns empty string when not found"
```

---

### Task 3: Rewrite `initializeAudioSystem` resolution logic

**Files:**
- Modify: `internal/cli/cli.go:206-301`
- Test: `internal/cli/cli_platform_integration_test.go`

- [ ] **Step 1: Write failing test for embedded name resolution without stderr errors**

Add to `internal/cli/cli_platform_integration_test.go`:

```go
func TestCLIEmbeddedSoundpackByName(t *testing.T) {
	t.Run("wsl name resolves to embedded soundpack without stderr errors", func(t *testing.T) {
		tempDir := t.TempDir()
		configDir := filepath.Join(tempDir, "config")
		os.MkdirAll(configDir, 0755)

		configPath := filepath.Join(configDir, "config.json")
		configContent := `{
			"volume": 0.5,
			"default_soundpack": "wsl",
			"soundpack_paths": [],
			"enabled": true,
			"log_level": "warn"
		}`
		os.WriteFile(configPath, []byte(configContent), 0644)

		testInput := `{"session_id":"test","transcript_path":"/test","cwd":"/test","hook_event_name":"PreToolUse","tool_name":"Bash"}`

		cli := NewCLI()
		stdin := strings.NewReader(testInput)
		var stdout, stderr strings.Builder

		exitCode := cli.Run([]string{"claudio", "--config", configPath, "--silent"}, stdin, &stdout, &stderr)

		t.Logf("Exit code: %d", exitCode)
		t.Logf("Stderr: %s", stderr.String())

		if exitCode != 0 {
			t.Errorf("CLI should succeed with embedded soundpack name 'wsl': exit code %d", exitCode)
		}

		// The key assertion: no ERROR output on stderr
		if strings.Contains(stderr.String(), "ERROR") {
			t.Errorf("stderr should not contain ERROR for valid embedded soundpack name, got: %s", stderr.String())
		}
	})

	t.Run("windows name resolves to embedded soundpack", func(t *testing.T) {
		tempDir := t.TempDir()
		configDir := filepath.Join(tempDir, "config")
		os.MkdirAll(configDir, 0755)

		configPath := filepath.Join(configDir, "config.json")
		configContent := `{
			"volume": 0.5,
			"default_soundpack": "windows",
			"soundpack_paths": [],
			"enabled": true,
			"log_level": "warn"
		}`
		os.WriteFile(configPath, []byte(configContent), 0644)

		testInput := `{"session_id":"test","transcript_path":"/test","cwd":"/test","hook_event_name":"PreToolUse","tool_name":"Bash"}`

		cli := NewCLI()
		stdin := strings.NewReader(testInput)
		var stdout, stderr strings.Builder

		exitCode := cli.Run([]string{"claudio", "--config", configPath, "--silent"}, stdin, &stdout, &stderr)

		if exitCode != 0 {
			t.Errorf("CLI should succeed with embedded soundpack name 'windows': exit code %d", exitCode)
		}
		if strings.Contains(stderr.String(), "ERROR") {
			t.Errorf("stderr should not contain ERROR for 'windows', got: %s", stderr.String())
		}
	})

	t.Run("darwin name resolves to embedded soundpack", func(t *testing.T) {
		tempDir := t.TempDir()
		configDir := filepath.Join(tempDir, "config")
		os.MkdirAll(configDir, 0755)

		configPath := filepath.Join(configDir, "config.json")
		configContent := `{
			"volume": 0.5,
			"default_soundpack": "darwin",
			"soundpack_paths": [],
			"enabled": true,
			"log_level": "warn"
		}`
		os.WriteFile(configPath, []byte(configContent), 0644)

		testInput := `{"session_id":"test","transcript_path":"/test","cwd":"/test","hook_event_name":"PreToolUse","tool_name":"Bash"}`

		cli := NewCLI()
		stdin := strings.NewReader(testInput)
		var stdout, stderr strings.Builder

		exitCode := cli.Run([]string{"claudio", "--config", configPath, "--silent"}, stdin, &stdout, &stderr)

		if exitCode != 0 {
			t.Errorf("CLI should succeed with embedded soundpack name 'darwin': exit code %d", exitCode)
		}
		if strings.Contains(stderr.String(), "ERROR") {
			t.Errorf("stderr should not contain ERROR for 'darwin', got: %s", stderr.String())
		}
	})
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `go test ./internal/cli -run TestCLIEmbeddedSoundpackByName -v`
Expected: FAIL — stderr contains `ERROR msg="soundpack path does not exist" path=wsl`

- [ ] **Step 3: Rewrite the resolution block in `initializeAudioSystem`**

Replace lines 206-257 of `internal/cli/cli.go` (from `// Check if configured soundpack exists` through the closing `}` before `if err != nil`) with:

```go
	// Check if configured soundpack exists before trying to create mapper
	var mapper soundpack.PathMapper
	var err error

	// Resolution order:
	// 1. "embedded:" prefix — load embedded directly
	// 2. Bare embedded name (wsl, windows, darwin) — load embedded
	// 3. Direct filesystem path — create mapper
	// 4. Name in soundpack_paths — resolve to path, create mapper
	// 5. Platform auto-detect fallback (below)

	if strings.HasPrefix(cfg.DefaultSoundpack, "embedded:") {
		// 1. Already an embedded identifier
		mapper, err = loadEmbeddedPlatformSoundpack(cfg.DefaultSoundpack)
		if err != nil {
			slog.Warn("failed to load embedded platform soundpack from config",
				"identifier", cfg.DefaultSoundpack, "error", err)
		}
	} else if config.HasEmbeddedPlatformFile(cfg.DefaultSoundpack + ".json") {
		// 2. Bare embedded name (e.g., "wsl", "windows", "darwin")
		slog.Info("resolved soundpack name to embedded soundpack",
			"name", cfg.DefaultSoundpack)
		mapper, err = loadEmbeddedPlatformSoundpack("embedded:" + cfg.DefaultSoundpack + ".json")
		if err != nil {
			slog.Warn("failed to load embedded platform soundpack by name",
				"name", cfg.DefaultSoundpack, "error", err)
		}
	} else {
		// 3 & 4. Resolve to filesystem path
		resolvedPath := resolveSoundpackToPath(cfg.DefaultSoundpack, cfg.SoundpackPaths)
		if resolvedPath != "" {
			mapper, err = soundpack.CreateSoundpackMapperWithBasePaths(
				cfg.DefaultSoundpack,
				resolvedPath,
				soundpackPaths,
			)
		} else {
			slog.Info("configured soundpack not found, will try platform fallback",
				"soundpack", cfg.DefaultSoundpack)
			err = fmt.Errorf("soundpack %q not found as embedded, path, or in soundpack_paths",
				cfg.DefaultSoundpack)
		}
	}
```

The platform fallback block (lines 259-301) stays exactly as-is.

- [ ] **Step 4: Remove unused variable**

Delete the `var shouldTryPlatformFallback bool` declaration (line 209 in old code) — it's no longer needed.

- [ ] **Step 5: Run the new test to verify it passes**

Run: `go test ./internal/cli -run TestCLIEmbeddedSoundpackByName -v`
Expected: PASS — all 3 subtests green, no ERROR on stderr

- [ ] **Step 6: Run full test suite for regression**

Run: `go test ./... 2>&1 | tail -30`
Expected: All tests pass

- [ ] **Step 7: Commit**

```bash
git add internal/cli/cli.go internal/cli/cli_platform_integration_test.go
git commit -m "TDD: Fix soundpack resolution to recognize embedded names directly

- Check embedded names (wsl, windows, darwin) before filesystem lookup
- Use resolveSoundpackToPath helper for filesystem resolution
- Never call CreateSoundpackMapperWithBasePaths with unverified names
- Eliminates spurious ERROR output on stderr during hook execution
- Fixes 'PreToolUse:Bash hook error' in Claude Code"
```

---

### Task 4: End-to-end smoke test

**Files:** None — manual verification only

- [ ] **Step 1: Rebuild and install**

```bash
go install ./cmd/claudio
```

- [ ] **Step 2: Verify no stderr errors with current config**

```bash
echo '{"session_id":"test","transcript_path":"/test","cwd":"/test","hook_event_name":"PreToolUse","tool_name":"Bash"}' | claudio --silent 2>&1
```

Expected: No output at all (no ERROR lines on stderr)

- [ ] **Step 3: Verify soundpack list still works**

```bash
claudio soundpack list
```

Expected: Shows 3 embedded soundpacks (windows, wsl, darwin)

- [ ] **Step 4: Verify soundpack switching works**

```bash
claudio soundpack use windows
claudio soundpack use wsl
```

Expected: Both succeed without errors
