# Installation & Quickstart

`sweeprs` runs natively on **Linux (GNU & musl)**, **macOS (`x86_64` & `arm64`)**, **Windows (MSVC)**, **WSL2**, and **Android/Termux**.

---

## 1. Building from Source

### Core Workspace (CLI, TUI, MCP) — Rust 1.78+
```bash
git clone https://github.com/sandikodev/sweeprs.git
cd sweeprs

# Run all workspace tests
cargo test --workspace --locked

# Run CLI
cargo run -p sweeprs-cli -- profile
cargo run -p sweeprs-cli -- rules list

# Run TUI
cargo run -p sweeprs-tui
```

### Desktop GUI (`apps/sweeprs-gui`) — Rust 1.92+ (Edition 2024)
`apps/sweeprs-gui` is excluded from the root workspace so the core stays on an older MSRV for distro packaging:

```bash
# Linux / macOS
cargo run --manifest-path apps/sweeprs-gui/Cargo.toml

# Windows PowerShell (from WSL2 checkout)
$env:CARGO_TARGET_DIR = "$env:LOCALAPPDATA\sweeprs-target-win"
cargo run --manifest-path apps/sweeprs-gui/Cargo.toml
```

---

## 2. Modular Installers

> Mirror/local testing: set `SWEEPRS_DOWNLOAD_BASE` to a full download prefix (e.g. `http://127.0.0.1:8000/latest/download`) and both installers fetch `SHA256SUMS.txt` and bundles from there instead of GitHub Releases — this is how installer E2E is verified without publishing a release.

`sweeprs` ships declarative installer scripts under [`scripts/`](https://github.com/sandikodev/sweeprs/tree/main/scripts) (`install.sh` for Unix/macOS and `install.ps1` for Windows) plus packaging templates under [`packaging/`](https://github.com/sandikodev/sweeprs/tree/main/packaging) (`PKGBUILD`, `APKBUILD`, Homebrew, Winget, Chocolatey, Scoop, systemd timers).

---

## 3. Essential CLI Workflow (Two-Phase Safe Cleanup)

1. **Inspect active environment & policy:**
   ```bash
   sweeprs profile
   sweeprs targets list
   ```
2. **Analyze disk usage (read-only):**
   ```bash
   sweeprs analyze ~ --top 15
   ```
3. **Phase 1 — Dry-run scan (writes `ExecutionPlan` + `plan_digest`):**
   ```bash
   sweeprs scan --out-plan plan.json
   ```
4. **Phase 2 — Apply to Quarantine (requires exact `plan_digest`):**
   ```bash
   DIGEST=$(jq -r .plan_digest plan.json)
   sweeprs apply --plan-file plan.json --digest "$DIGEST" --mode quarantine
   ```
5. **Recover or finalize Quarantine:**
   ```bash
   sweeprs quarantine list
   sweeprs quarantine restore <ENTRY_ID>
   sweeprs quarantine prune
   ```
