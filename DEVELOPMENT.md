<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development Guide

Single entry point for working on `agtmls-wasm`: toolchain setup, local CI gate
reproduction, repository layout, and lockstep release flow.

## Toolchain

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Rust | 1.89.0+ | `wasm32-unknown-unknown` target |
| wasm-pack | 0.15+ | Builds web and Node.js WASM bundles |
| Node.js | 20+ | Runs `tests/smoke.test.mjs` |

## Everyday Commands

```console
AGTMLS_SPEC=../agtmls-spec cargo test --all-features
AGTMLS_SPEC=../agtmls-spec wasm-pack build --target web --release --out-dir pkg
node tests/smoke.test.mjs
```

## Layout

- `src/lib.rs`: `wasm-bindgen` exports (`audit`, `audit_skill`, `skill_digest`, `normalise`, `rule_count`).
- `build.rs`: Converts `agtmls-spec/rules/*.toml` into embedded JSON at compile time.
- `tests/smoke.test.mjs`: End-to-end Node smoke test.

## Lockstep Release Model

`agtmls-wasm` releases in lockstep with all eight AgtMLS family repositories on the
`0.0.x` patch line (`v0.0.1` -> `v0.0.999` -> `v0.1.0`). Commits and release
tags are signed with keys in `KEYS.asc`. See
[`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md)
for the shared family roadmap and audit scorecard.
