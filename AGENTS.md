# AGENTS.md — po_translator

## What this is
Rust CLI tool for automated translation of PO (gettext) localization files using web APIs.

## Stack
- Rust (edition 2024)
- rspolib (PO file parsing)
- reqwest (HTTP client)
- tokio (async runtime)
- serde/serde_json

## Build
```bash
cd po_translator && cargo build --release
```

## Run
```bash
cd po_translator && cargo run --release -- <args>
```

## Structure
- `po_translator/src/main.rs` — entry point
- `po_translator/Cargo.toml` — Rust dependencies
- `po_translator/rustfmt.toml` — formatting config
- `po_translator/*.po` — sample PO files (de, th, file)

## Conventions
- No comments in code unless asked.
- Verify: `cargo check`
