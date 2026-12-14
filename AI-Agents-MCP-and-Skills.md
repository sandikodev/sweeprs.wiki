# AI Agents, MCP & Built-In Skills

`sweeprs` is designed from the ground up to be **safe for autonomous AI coding agents** (Claude Code, OpenCode, Antigravity, Codex, Cursor, etc.).

---

## 1. Synchronous Stdio MCP Server (`sweeprs-mcp`)

`sweeprs-mcp` is transport-only: it builds its engine exclusively through the shared composition root `sweeprs_platform::runtime::HostOptions` (ADR-0006), never through frontend-local builder wrappers.

Run `sweeprs` as a zero-async stdio JSON-RPC 2.0 MCP server:

```bash
cargo run -p sweeprs-mcp
```

### Exposed MCP Capabilities
- **8 Tools:**
  - `system_profile` — Detect active `TargetProfile` (supports `target` switching)
  - `list_targets` — Discover `host`, `wsl:<distro>`, `docker:<name>`, `podman:<name>`
  - `list_rules` — Inspect loaded rule packs & compatibility
  - `disk_analyze` — Read-only disk usage ranking
  - `scan_cleanup` — Dry-run scan returning `ExecutionPlan` + `plan_digest`
  - `apply_cleanup` — Requires `expected_digest` + explicit `mode` (`quarantine` recommended)
  - `quarantine_list` / `quarantine_manage` — Inspect, `restore`, `purge`, or `prune`
- **3 Resources:** `sweeprs://profile`, `sweeprs://policy/effective`, `sweeprs://quarantine`
- **3 Prompts:** Safe cleanup audit, WSL boundary audit, and rule authoring guidance

---

## 2. Built-In Agent Skills (`skills/`)

`sweeprs` ships portable `SKILL.md` playbooks in [`skills/`](https://github.com/sandikodev/sweeprs/tree/main/skills) (packaged in releases as `sweeprs-skills-*.tar.gz` and symlinked under `.agents/skills/`):

| Skill | Audience | Purpose |
| :--- | :--- | :--- |
| `sweeprs-safe-cleanup` | AI Operators | Enforces `TargetProfile -> Scan -> User Confirmation -> Quarantine Apply (plan_digest)` |
| `sweeprs-wsl-audit` | AI Operators | Enforces `IsolatedGuest` boundaries (`/mnt/<drive>`) and `ext4.vhdx` `maintenance_advisory` rules |
| `sweeprs-rule-authoring` | Contributors | Guides TOML rule creation against `schemas/rule.schema.json` |
| `sweeprs-multi-agent-collab` | Contributors | Prevents `git add -A` collisions, formatting races, and Windows/Linux `target/` lock contention in shared workdirs |
| `sweeprs-cross-os-ci` | Contributors | Enforces vendor-free `sweeprs-core`, `cargo-deny`, cross-OS path determinism, and Node 24 CI discipline |
