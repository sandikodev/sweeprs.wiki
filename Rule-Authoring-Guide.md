# Rule Authoring Guide

> Taxonomy note (ADR-0007): `target_kind` is the single canonical classification in core. Presentation groupings (Health Check cards, Custom Clean categories) are frontend compositions over `TargetKind` — never key new grouping off `rule_id` string prefixes.

All cleanup targets in `sweeprs` are declared in **pure TOML** under [`rules/`](https://github.com/sandikodev/sweeprs/tree/main/rules) and validated in CI against [`schemas/rule.schema.json`](https://github.com/sandikodev/sweeprs/blob/main/schemas/rule.schema.json).

---

## 1. Rule Pack Layout

- `rules/common/*.toml` — Cross-platform browsers, editors, and dev caches
- `rules/linux/*.toml` — Debian/Ubuntu, Arch, Fedora/RHEL, Alpine/musl, Flatpak/Snap, Server containers
- `rules/macos/*.toml` — macOS system & Homebrew/Xcode developer caches
- `rules/windows/*.toml` — Windows native caches and WSL guest rules
- `rules/android/*.toml` — Termux sandbox rules

---

## 2. Minimal Rule Pack Example

```toml
[pack]
id = "common-example"
name = "Example Cache Pack"
description = "Safe cache targets for example tooling."
maintainers = ["sandikodev"]

[[rules]]
id = "common.example.cache"
title = "Example Tool Cache"
description = "Cached downloads safe to regenerate."
target_ids = ["linux", "mac_os", "windows_native", "windows_wsl"]
requires_privilege = "user"
sandbox_compatible = true
risk_tier = "safe"
target_kind = "cache"
paths = ["${HOME}/.cache/example", "{LOCALAPPDATA}/example/Cache"]
exclude_globs = ["*.lock"]
reversible = true
advisory_only = false
maintainers = ["sandikodev"]
verification_notes = "Verified on Linux; pending live macOS/Windows run."
```

---

## 3. Rules & Validation Checklist

1. **No embedded shell scripts:** External maintenance commands (`docker system prune`, `Optimize-VHD`) must be modeled as `target_kind = "maintenance_advisory"` with `advisory_only = true`.
2. **Honest `verification_notes`:** Never claim a rule was live-tested on an OS where it was not actually executed.
3. **Sync `CATALOG.md`:** Run:
   ```bash
   cargo test --workspace --offline
   cargo run -q --locked -p sweeprs-cli -- rules catalog --format markdown > CATALOG.md
   ```

Have a rule idea? Join **[Discussion #10 — Community Rule Pack Wishlist](https://github.com/sandikodev/sweeprs/discussions/10)**!
