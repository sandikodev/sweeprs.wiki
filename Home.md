# Welcome to the `sweeprs` Wiki

**`sweeprs`** is a fast, zero-bloat, cross-platform system cleaner and disk-hygiene toolkit written in **Rust** — built as a native **GUI (`cpui`)**, **CLI**, **TUI**, and **AI-Agent-friendly MCP server** alternative to CCleaner.

> **Philosophy:** *Safe by construction, reversible by default, native on every OS, and ready for autonomous AI agents.*

---

## Why `sweeprs`?

| Surface | Binary / Crate | Best For |
| :--- | :--- | :--- |
| **Desktop GUI** | `sweeprs-gui` (`apps/sweeprs-gui`) | Familiar CCleaner-inspired layout (*Health Check*, *Custom Clean*, *Disk Analyzer*, *Duplicate Finder*, *Startup & Apps*, *Quarantine*, *Virtual Targets*, *Settings*) rendered natively on CPU (`cpui`) with OS system tray support. |
| **CLI** | `sweeprs` (`crates/sweeprs-cli`) | Deterministic scripts, `--output json\|jsonl`, `--target host\|path:<dir>\|wsl:<distro>\|docker:<name>\|podman:<name>`, and CI/server automation. |
| **TUI** | `sweeprs-tui` (`crates/sweeprs-tui`) | Headless/SSH terminal triage with pure-Rust VT100 `AnsiRenderer` and `--plain` output. |
| **MCP Server** | `sweeprs-mcp` (`crates/sweeprs-mcp`) | Synchronous stdio JSON-RPC 2.0 server (`8` tools, `3` resources, `3` prompts) + built-in `skills/sweeprs-*` playbooks for Claude Code, OpenCode, Antigravity, and Codex. |

---

## Core Guarantees at a Glance

1. **Two-Phase SHA-256 Digest Handshake:** `scan` produces an `ExecutionPlan` with a `plan_digest` (`sha256:<hex>`). `apply` refuses to mutate disk unless `expected_digest` and the active `TargetProfile` match.
2. **Quarantine-by-Default:** Deletions stage into an atomic-manifest quarantine directory supporting `restore` (with directory-tree merge), `purge`, and `prune`.
3. **Read-Only Guest Inspection:** `wsl:<distro>`, `docker:<name>`, and `podman:<name>` targets support live read-only `analyze`/`scan` inside the guest (`TargetCapability::ReadOnlyGuestInspect`); mutations there are blocked by policy.
3. **Symmetric Filtering:** `exclude_globs`, `min_age_hours`, `include_hidden`, and `SafetyPolicy` boundaries are enforced identically during `scan` and `apply`.
4. **Symlink & Reparse-Point Safe:** Uses `O_NOFOLLOW` / `openat` / `unlinkat` on Unix and `FILE_ATTRIBUTE_REPARSE_POINT` checks on Windows — never following symlinks or NTFS junctions.
5. **Vendor-Free Core (`sweeprs-core`):** `#![forbid(unsafe_code)]`, zero async runtime (`tokio` banned in `deny.toml`), and zero OS/vendor identifiers inside core domain contracts.

---

## Quick Navigation

- **[Installation & Quickstart](Installation-and-Quickstart)** — Linux, macOS, Windows, WSL2, and modular installers
- **[Safety Model & Cross-OS Boundaries](Safety-Model-and-Cross-OS)** — `SafetyPolicy`, Quarantine, WSL2 `IsolatedGuest`, Termux `ScopedSandbox`
- **[AI Agents, MCP & Skills](AI-Agents-MCP-and-Skills)** — Connecting `sweeprs-mcp` & built-in `skills/`
- **[Rule Authoring Guide](Rule-Authoring-Guide)** — Writing declarative TOML rules under `rules/`
- **[Architecture & Contributing](Architecture-and-Contributing)** — Hexagonal architecture, RFC Discussions, and `help wanted` Issues

---

## Community & Links

- **GitHub Discussions:** [Ask questions, vote on RFCs, or Show & Tell](https://github.com/sandikodev/sweeprs/discussions)
- **Open Issues (`help wanted`):** [Track Phase 5 tasks & RFCs](https://github.com/sandikodev/sweeprs/issues)
- **License:** Dual-licensed under **MIT OR Apache-2.0**
