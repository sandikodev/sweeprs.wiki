# Safety Model & Cross-OS Boundaries

`sweeprs` treats filesystem cleanup as a **high-trust systems operation**. Every target surface — CLI, TUI, GUI, and MCP — shares the exact same safety engine (`sweeprs-core` + `sweeprs-platform`).

---

## 1. Two-Phase Digest & Quarantine-by-Default

1. **Scan (`AnalyzeOnly`):** Evaluates rules against the active `TargetProfile`, applies `CleanupFilter` (`exclude_globs`, `min_age_hours`, `include_hidden`), and computes a deterministic SHA-256 `plan_digest`.
2. **Apply:** Verifies `expected_digest == plan.plan_digest` (`CoreError::DigestMismatch`) and confirms the active `TargetProfile` still matches (`CoreError::ProfileMismatch`).
3. **Quarantine First:** `ExecutionMode::Quarantine` stages files via `QuarantineManager` using atomic manifest writes (`sync_all` + `rename`), enforcing `max_bytes_per_run` (10 GiB default) and `min_free_headroom_bytes` (64 MiB default).

---

## 2. Kernel-Level Symlink & Reparse-Point Protection

- **Unix (Linux / macOS / Android):** Uses `O_NOFOLLOW`, `openat`, `unlinkat`, `statvfs`, and `flock` advisory locking, plus ancestor checks so symlinks cannot redirect deletion into protected directories.
- **Windows Native:** Inspects `FILE_ATTRIBUTE_REPARSE_POINT` via `symlink_metadata` without following junctions or symlinks, and blocks protected OS roots (`C:\`, `C:\Windows`, `C:\Program Files`, `\\wsl.localhost\`, `\\wsl$\`).
- **macOS:** Respects SIP roots (`/System`, `/usr`, `/bin`, `/sbin`) and TCC-protected user folders unless explicitly granted.

---

## 3. Virtual Target & Isolation Boundaries (`BoundaryPosture`)

| Target / Environment | `BoundaryPosture` | Key Boundary Guard |
| :--- | :--- | :--- |
| Native Host (`host`) | `DirectHost` | Enforces OS protected prefixes & user `SafetyPolicy`. |
| Scoped Sandbox (`path:<dir>`) | `ScopedSandbox` | Confines all scans/mutations strictly within `confined_roots`. |
| WSL2 Guest (`windows_wsl`) | `IsolatedGuest` | Blocks `/mnt/<drive>`, `/mnt/wsl`, `/mnt/wslg` unless `allow_host_bridge = true`. |
| Android Termux | `ScopedSandbox` | Confines operations to `$PREFIX` and `$HOME`. |
| Containers (`docker:<name>`, `podman:<name>`) | `Container` | Builds isolated container `TargetProfile` + `advisory_guidance` (RFC-003 tracks live guest inspection). |
| Virtual Guests (`wsl:<distro>`, `docker:<name>`, `podman:<name>`) | `IsolatedGuest` / `Container` | **Read-only guest scan/analyze** via discrete `du`/`find`/`ls` probes inside the guest (`TargetCapability::ReadOnlyGuestInspect`); guest `$HOME` is probed once at adapter construction; mutations are blocked by `SafetyPolicy` (`execution_capability=read_only_guest_inspect`) and refused host-side. Wildcard rule templates expand via guest `ls`; `exclude_globs`/`min_age_hours` are not evaluated inside the guest in this read-only mode (sizes come from guest `du -k -d 1`, which reports `total_bytes` plus per-child sizes; guest `total_files` is reported as 0 because only `du` runs inside the guest). |

---

## 4. `policy.toml` & `config.toml`

Operators and enterprise admins can override defaults cleanly via `config.toml` (with legacy `policy.toml` fallback):
- Linux / WSL: `~/.config/sweeprs/config.toml` or `/etc/sweeprs/policy.toml`
- macOS: `~/Library/Application Support/sweeprs/config.toml`
- Windows: `%APPDATA%\sweeprs\config.toml` or `C:\ProgramData\sweeprs\policy.toml`
