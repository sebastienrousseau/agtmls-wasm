<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/logos/agtmls.svg" alt="AgtMLS logo" width="128" />
</p>

<h1 align="center">agtmls-wasm</h1>

<p align="center">
  Audit agent skills in a browser or Node.js via WebAssembly, with nothing leaving the page.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/agtmls-wasm/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/agtmls-wasm/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://www.npmjs.com/package/@sebastienrousseau/agtmls-wasm"><img src="https://img.shields.io/npm/v/@sebastienrousseau/agtmls-wasm.svg?style=for-the-badge&color=fc8d62&logo=npm" alt="npm" height="28" /></a>
  <a href="https://sebastienrousseau.com/agtmls/"><img src="https://img.shields.io/badge/docs-reference-blue.svg?style=for-the-badge&labelColor=555555&logo=markdown" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/agtmls-wasm"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/agtmls-wasm?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
  <a href="docs/POLICIES.md"><img src="https://img.shields.io/badge/rust-1.89.0%2B-93450a.svg?style=for-the-badge&logo=rust" alt="Rust 1.89.0+" height="28" /></a>
</p>

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/images/ecosystem-architecture-v1.svg" alt="AgtMLS Eight-Repository Lockstep Ecosystem Architecture" width="100%" />
</p>

---

## Contents

**Getting started**

- [Install](#install): `npm install @sebastienrousseau/agtmls-wasm`
- [Requirements](#requirements): toolchain floor, platforms
- [Quick Start](#quick-start): initialize WASM, assert rules loaded, audit skills and compute digests

**The agtmls-wasm ecosystem**

- [The agtmls-wasm ecosystem](#the-agtmls-wasm-ecosystem): all eight lockstep AgtMLS repositories

**Library reference**

- [Capabilities at a glance](#capabilities-at-a-glance): the current surface by theme
- [Ecosystem comparison](#ecosystem-comparison): short matrix; full table at [`docs/COMPARISON.md`](docs/COMPARISON.md)
- [Benchmarks](#benchmarks): performance budgets and measurement policy
- [Features](#features): core design, contracts and guarantees
- [Configuration](#configuration): options, inputs and environment variables
- [Examples](#examples): runnable examples and fixtures

**Operational**

- [When not to use agtmls-wasm](#when-not-to-use-agtmls-wasm): explicit boundaries and non-goals
- [Development](#development): local commands, tests and CI gates
- [Security](#security): vulnerability reporting, boundaries and supply-chain controls
- [Documentation](#documentation): reference docs and shared implementation plan
- [Stability guarantees](#stability-guarantees): SemVer axis, output stability and toolchain floor
- [License](#license)

---

## Install

```bash
npm install @sebastienrousseau/agtmls-wasm
```

---

## Requirements

- **Runtime:** Any modern browser with WebAssembly or Node.js 20+.
- **Building from source:** Rust 1.89.0+ (`wasm32-unknown-unknown`) and `wasm-pack` 0.15+.

---

## Quick Start

```js
import init, { audit, audit_skill, skill_digest, rule_count } from "@sebastienrousseau/agtmls-wasm";

await init();
if (rule_count() === 0) throw new Error("analyzer has no rules");

audit("SKILL.md", "Nothing here\uFE01\uFE02 at all.\n");
audit_skill({
  "SKILL.md": "---\nname: x\ndescription: y\nallowed-tools: Bash\n---\n",
  "metadata.json": '{"safety_policy":{"executes_commands":false}}',
});
skill_digest({ "SKILL.md": "# S\n", "reference.md": "ref\n" });
```

---

## The agtmls-wasm ecosystem

`agtmls-wasm` compiles `agtmls-core` (pinned at `=0.0.36`) with embedded JSON rules from `agtmls-spec`, powering browser audits and `agtmls-action` without requiring a Rust toolchain at runtime.

| Component | Purpose | Use case |
| :--- | :--- | :--- |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | The registry, CLI and reference implementation (Python) | Install, verify and audit skills |
| [`agtmls-spec`](https://github.com/sebastienrousseau/agtmls-spec) | Normative documents, rules as data, schemas, conformance corpus | Implement a conforming tool |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust engine: digest, rules, analyzers, lockfile | Embed verification in a Rust tool |
| [`agtmls-wasm`](https://github.com/sebastienrousseau/agtmls-wasm) | `@sebastienrousseau/agtmls-wasm`, the engine compiled to WebAssembly | Run the analyzer in Node or a browser |
| [`agtmls-action`](https://github.com/sebastienrousseau/agtmls-action) | GitHub Action emitting SARIF to code scanning | Audit skills in pull requests |
| [`agtmls-mcp`](https://github.com/sebastienrousseau/agtmls-mcp) | Model Context Protocol server over stdio | Give an agent registry tools and resources |
| [`agtmls-lsp`](https://github.com/sebastienrousseau/agtmls-lsp) | Language server: diagnostics, frontmatter completion, code actions | Author skills in an editor |
| [`agtmls-scorecard`](https://github.com/sebastienrousseau/agtmls-scorecard) | Automated rubric scorer against `agtmls/docs/SCORECARD.md` | Gate repository quality in CI |

---

## Capabilities at a glance

| Area | Capability | Status |
| :--- | :--- | :--- |
| Single-file audit | `audit(name, content)` with whitespace normalization and binary skip | Shipped |
| Whole-skill audit | `audit_skill(files)` including capability and policy honesty rules | Shipped |
| Content digest | `skill_digest(files)` matching `agtmls-spec` 3.1 byte-for-byte | Shipped |
| Introspection | `rule_count()`, `rule_ids()`, `spec_version()`, `normalise(content)` | Shipped |

---

## Ecosystem comparison

Unlike hosted scanners that require uploading proprietary team skills to a remote API, `agtmls-wasm` executes locally in WebAssembly with zero outbound network access.

| Property | `agtmls-wasm` | Hosted Web Scanners |
| :--- | :---: | :---: |
| Data leaves browser | Never | Always |
| Offline execution | Yes | No |
| Exact parity with CLI rules | Yes (57 embedded rules) | No |

See [`docs/COMPARISON.md`](docs/COMPARISON.md) for the complete family matrix.

---

## Benchmarks

Bundle size is strictly capped at **500 KB gzipped** in CI (currently ~438 KB gzipped with NFKC Unicode tables and all 57 JSON-embedded rules).

---

## Features

### Exported API

| Export | Returns |
| :--- | :--- |
| `audit(name, content)` | Findings for one document |
| `audit_skill(files)` | Findings for a whole skill, including structural rules |
| `skill_digest(files)` | Content address per `agtmls-spec` 3.1 |
| `normalise(content)` | Whitespace-collapsed text showing why a split payload matched |
| `rule_count()` / `rule_ids()` / `spec_version()` | Armed rule inventory |

### Guarantees

- Fail-closed build: `build.rs` panics if `agtmls-spec` rules are missing.
- No network, no telemetry, no filesystem access inside the module.
- `#![forbid(unsafe_code)]`.

---

## Configuration

| Variable | Effect |
| :--- | :--- |
| `AGTMLS_SPEC` | Path to `agtmls-spec` required at compile time by `build.rs` |

---

## Examples

- [`tests/smoke.test.mjs`](tests/smoke.test.mjs): end-to-end Node verification of `audit`, `audit_skill`, and `skill_digest`.

---

## When not to use agtmls-wasm

- **Filesystem installation or lockfile writes.** Use the `agtmls` CLI for workspace installs and lockfiles.
- **Runtime detonation.** Static triage does not replace a sandboxed agent runtime.

---

## Development

```bash
AGTMLS_SPEC=../agtmls-spec cargo test --all-features
AGTMLS_SPEC=../agtmls-spec cargo clippy --all-targets --all-features -- -D warnings
AGTMLS_SPEC=../agtmls-spec wasm-pack build --target web --release --out-dir pkg
node tests/smoke.test.mjs
```

---

## Security

No network or filesystem capabilities exist in the WASM binary. Releases publish to npm via OIDC Trusted Publishing with `--provenance` and Sigstore attestations, gated by `harden-runner` `egress-policy: block`.

Report vulnerabilities according to [`SECURITY.md`](SECURITY.md).

---

## Documentation

| Document | Purpose |
| :--- | :--- |
| [`src/lib.rs`](src/lib.rs) | WebAssembly bindings and docstrings |
| [`tests/smoke.test.mjs`](tests/smoke.test.mjs) | Runtime smoke test |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Toolchain setup and local CI reproduction |
| [`docs/POLICIES.md`](docs/POLICIES.md) | Toolchain floor, dependency and support policies |
| [`docs/COMPARISON.md`](docs/COMPARISON.md) | Ecosystem comparison context |
| [`AGENTS.md`](AGENTS.md) | Invariants for AI-assisted contributors |
| [`SECURITY.md`](SECURITY.md) | Private disclosure policy and trust boundaries |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Pull request and commit signing guidelines |
| [`CHANGELOG.md`](CHANGELOG.md) | Per-release history |
| [`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md) | Shared family roadmap and scored audit |

---

## Stability guarantees

- **SemVer axis:** strict `0.0.x` patch line in lockstep with `agtmls-core` (`=0.0.36`) and all eight family repos.
- **Bundle budget:** 500 KB gzipped ceiling enforced in CI.

---

## License

Dual-licensed under the **Apache License, Version 2.0** and the **MIT License**,
at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

<p align="right"><a href="#contents">Back to Top</a></p>
