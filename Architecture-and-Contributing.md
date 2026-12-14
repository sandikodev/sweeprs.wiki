# Architecture & Contributing

`sweeprs` follows a strict **Hexagonal (Ports-and-Adapters)** architecture with **sync-first** execution (`tokio` is banned in `deny.toml`).

---

## 1. Dependency Direction (Strictly Inward)

```text
Frontends (CLI / TUI / MCP / GUI-Core / apps/sweeprs-gui)
        │
        ▼
Platform & Rules Adapters (sweeprs-platform, sweeprs-rules)
        │
        ▼
Vendor-Free Domain Core (sweeprs-core: #![forbid(unsafe_code)])
```

- **`sweeprs-core`:** Pure domain models, `DefaultCleanerEngine<P, R>`, `SafetyPolicy`, `QuarantineManager`, `SweeprsConfig`, and `EngineEvent`. Zero OS/vendor identifiers allowed (enforced by CI `vendor-free-core-check`).
- **`sweeprs-platform`:** OS detection, boundary enforcement (`boundary.rs`), disk analysis (`disk_analyze.rs`), policy discovery (`policy_discovery.rs`), `O_NOFOLLOW`/reparse guards, virtual targets (`targets/{host,scoped_path,wsl,container}.rs` with read-only guest probes), config/runtime wiring (`HostOptions`), duplicate finder, and browser/startup inspection.
- **`sweeprs-rules`:** Declarative TOML loader, validator, and `RuleCatalog`.

---

## 2. How to Contribute

1. **Read the Governance Docs:**
   - [`AGENTS.md`](https://github.com/sandikodev/sweeprs/blob/main/AGENTS.md) — Core architectural invariants
   - [`CONTRIBUTING.md`](https://github.com/sandikodev/sweeprs/blob/main/CONTRIBUTING.md) — PR workflow & style bar
   - [`docs/ENGINEERING_PLAYBOOK.md`](https://github.com/sandikodev/sweeprs/blob/main/docs/ENGINEERING_PLAYBOOK.md) — Detailed engineering standards
2. **Pick an Open Task or RFC:**
   - Browse [`help wanted` Issues](https://github.com/sandikodev/sweeprs/issues?q=is%3Aopen+label%3A%22help+wanted%22) (`#3`–`#6`)
   - Weigh in on open RFCs in [GitHub Discussions](https://github.com/sandikodev/sweeprs/discussions) (`#8`–`#12`)
3. **Run Local Verification Before Opening a PR:**
   ```bash
   cargo fmt --all -- --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace --locked
   cargo check --manifest-path apps/sweeprs-gui/Cargo.toml
   ```
