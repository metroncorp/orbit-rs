# orbit-rs — Orbit

Spaced repetition for the mnemonic medium, rewritten in Rust with GPUI.

## Architecture

**Multilingual monorepo** — Rust + Node.js + Python, managed by mise.

```
repo/
├── orbit-rs/        # Main GUI binary (Rust, gpui + gpui-component)
├── Cargo.toml       # Rust workspace root
├── package.json     # Node.js workspace root (pnpm + turbo)
└── pyproject.toml   # Python workspace root (uv)
```

All workspace members are **flat top-level directories** — no nesting.

## Conventions

- **Wrapper pattern**: `repos/orbit-rs/.mise.toml` wraps `repos/orbit-rs/repo/`
- **Build**: `mise run build` from the wrapper directory
- **Run**: `mise run run` or `cargo run --bin orbit` from repo/
- **Lint**: `cargo clippy --all-targets`
- **Test**: `cargo test`

## Dependencies

- **gpui**: GUI framework from Zed Industries (git dep from zed repo)
- **gpui-component**: UI component library (git dep from metroncorp/gpui-component)

## Design references

- **Original**: [andymatuschak/orbit](https://github.com/andymatuschak/orbit) — TypeScript/React
- **GUI toolkit**: gpui-component for native desktop widgets
- **Spaced repetition**: SM-2 algorithm variant, mnemonic medium concept
