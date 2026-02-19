# CCC Security Hardening

This document describes the security fixes applied in the `security-hardening` branch.

## Fix 1: Config Flags for Dangerous Features
**Files:** `main.go`, `config.go`

Added three new config fields:
- `allow_shell_command` (default: false) — gates the `/c` shell command
- `allow_one_shot` (default: true for backwards compat) — gates one-shot Claude in private chat
- `relay_token` — authentication token for relay server

Backwards compatible: existing configs without these fields continue to work.

## Fix 2: Gate `/c` Command Behind Config Flag
**File:** `commands.go`

The `/c` shell command is now disabled by default. Users must explicitly enable it with `ccc config allow-shell true`. When disabled, an error message is shown.

## Fix 3: Remove `--dangerously-skip-permissions` from One-Shot
**File:** `commands.go`

The one-shot Claude invocation no longer uses `--dangerously-skip-permissions`. Claude will now use its normal permission model even for one-shot runs.

## Fix 4: Move Temp Files from `/tmp` to `~/.ccc/`
**Files:** `config.go`, `otp.go`, `hooks.go`

All temporary files (OTP requests/responses/grants, hook logs, telegram active flags) now use `~/.ccc/` instead of `/tmp/`. This prevents:
- Other users on shared systems from reading/writing OTP files
- Symlink attacks on predictable `/tmp` paths
- Directory created with `0700` permissions

## Fix 5: Rate Limiting for Commands
**File:** `commands.go`

Added a simple in-memory rate limiter (10 commands per minute per command type). Applied to:
- `/c` (shell commands)
- `/update` (self-update)
- `/new` (session creation)
- One-shot Claude (private chat)

## Fix 6: Relay Server Authentication
**File:** `relay.go`

Added Bearer token authentication to relay endpoints:
- `/register` and `/stream/` require `Authorization: Bearer <token>` header
- `/d/` download endpoint validates token via `?auth=` query parameter
- Outbound relay requests include the token automatically
- When no relay token is configured, endpoints remain open (backwards compat)

## Fix 7: Self-Update Checksum Verification
**File:** `telegram.go`

The `/update` command now downloads and verifies a SHA256 checksum file alongside the binary. If the checksum doesn't match, the update is aborted. If no checksum file exists, a warning is shown but the update proceeds.

## Fix 8: OTP Grant Scope Tightening
**File:** `otp.go`

Reduced OTP grant duration from 5 minutes to 60 seconds. This limits the window during which approved permissions remain valid, reducing risk from stale grants.

## Fix 9: CLI Config Support for Security Options
**File:** `main.go`

New `ccc config` commands:
- `ccc config allow-shell true|false` — enable/disable shell commands
- `ccc config allow-one-shot true|false` — enable/disable one-shot Claude
- `ccc config relay-token <token>` — set relay authentication token

All new options are displayed in `ccc config` (no args) output.

## Fix 10: Security Doctor Checks
**File:** `commands.go`

`ccc doctor` now includes security checks:
- Shell commands status (enabled/disabled)
- Relay authentication status (configured/not set)
- OTP status (already existed, kept in place)

## Configuration

```bash
# Disable shell commands (recommended)
ccc config allow-shell false

# Disable one-shot Claude
ccc config allow-one-shot false

# Set relay authentication token
ccc config relay-token my-secret-token
```
