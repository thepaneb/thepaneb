<h1 align="center">Gil Cleber Barboza</h1>

<p align="center">
  <b>Software architect</b> · Oracle &amp; PL/SQL tooling · payment systems
</p>

<p align="center">
  Sorocaba, Brazil ·
  <a href="https://thepaneb.github.io/">Projects</a> ·
  <a href="https://www.linkedin.com/in/gilcleber/">LinkedIn</a> ·
  <a href="https://twitter.com/the_paneb">X</a>
</p>

---

I build developer tools for teams that run **Oracle in production** — and a few
practical Python and Rust projects.

Most of my work sits close to the data: making PL/SQL testable, observable and
debuggable without leaving VS Code, and turning tabular data into documents
without running a server.

## Featured projects

### [utPLSQL Test Runner](https://marketplace.visualstudio.com/items?itemName=paneb.vscode-utplsql) for VS Code

<p>
  <a href="https://marketplace.visualstudio.com/items?itemName=paneb.vscode-utplsql"><img alt="Marketplace version" src="https://vsmarketplacebadges.dev/version-short/paneb.vscode-utplsql.svg"></a>
  <a href="https://github.com/thepaneb/vscode-utplsql/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/thepaneb/vscode-utplsql/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/thepaneb/vscode-utplsql/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/thepaneb/vscode-utplsql?color=green"></a>
</p>

A native **Test Explorer** for utPLSQL suites, written in TypeScript on top of
`node-oracledb`. Run, debug and measure coverage of PL/SQL tests without Java
or Instant Client in thin mode.

- **Native Test Explorer** — suites organized by file, schema or `%tags`, with smart re-run and jump-to-failure
- **Coverage that points to your source** — Cobertura mapped back to `.pks` / `.pkb`, with inline decorations
- **PL/SQL debugger** — breakpoints, stepping, variables and call stack through `DBMS_DEBUG`
- **Oracle-direct execution** — `ut_runner.run` via node-oracledb, with real-time output
- **26 UI languages** — the interface follows your VS Code language

`TypeScript` · `node-oracledb` · `Oracle 12.1+` · `MIT` · independent community project

<p align="center">
  <a href="https://raw.githubusercontent.com/thepaneb/vscode-utplsql/main/images/marketplace-run.gif">
    <img src="https://raw.githubusercontent.com/thepaneb/vscode-utplsql/main/images/marketplace-test-explorer.png" alt="VS Code Test Explorer showing utPLSQL suites and tests, with Run and Run with Coverage CodeLens" width="100%">
  </a>
</p>

<p align="center"><sub>Native Test Explorer — click the image for the demo</sub></p>

[Marketplace](https://marketplace.visualstudio.com/items?itemName=paneb.vscode-utplsql) ·
[Website & docs](https://thepaneb.github.io/vscode-utplsql/) ·
[Releases](https://github.com/thepaneb/vscode-utplsql/releases)

### [isis-report-lib](https://thepaneb.github.io/isis-report-lib/) — tabular reports from Python and Rust

<p>
  <a href="https://pypi.org/project/isis-report-lib/"><img alt="PyPI version (Python)" src="https://img.shields.io/pypi/v/isis-report-lib.svg"></a>
  <a href="https://thepaneb.github.io/rust-isis-report-lib/"><img alt="crates.io version (Rust)" src="https://img.shields.io/crates/v/isis-report-lib.svg"></a>
  <a href="https://docs.rs/isis-report-lib"><img alt="docs.rs (Rust)" src="https://docs.rs/isis-report-lib/badge.svg"></a>
  <a href="https://github.com/thepaneb/isis-report-lib/actions/workflows/ci.yml"><img alt="CI (Python)" src="https://github.com/thepaneb/isis-report-lib/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/thepaneb/rust-isis-report-lib/actions/workflows/ci.yml"><img alt="CI (Rust)" src="https://github.com/thepaneb/rust-isis-report-lib/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://codecov.io/gh/thepaneb/isis-report-lib"><img alt="Coverage (Python)" src="https://codecov.io/gh/thepaneb/isis-report-lib/graph/badge.svg"></a>
</p>

One payload, four outputs: **PDF**, **HTML**, **XLSX** and **CSV** — declarative
hierarchical layouts, shipped as a library, a CLI and a composite GitHub Action.

- **Composed reports** — tables, KPIs, charts, crosstabs, TOC, images and watermarks
- **Tamper-evident signing** — HMAC or Ed25519 seals with key rotation (`isis-report sign` / `verify`)
- **Built to ship** — ASVS-mapped security, pip-audit/Semgrep/CodeQL gates, SBOM and Sigstore attestations on every release
- **Python and Rust** — the same payload contract in both; the Rust port is validated with golden parity fixtures

`pip install isis-report-lib` · `cargo install isis-report-lib --features cli`
`Python 3.11+` · `Rust 1.89+` · `MIT`

[Docs (en · pt-BR)](https://thepaneb.github.io/isis-report-lib/) ·
[Gallery](https://thepaneb.github.io/isis-report-lib/gallery/) ·
[API](https://thepaneb.github.io/isis-report-lib/api/) ·
[Rust port](https://thepaneb.github.io/rust-isis-report-lib/) ·
[Contributing](https://github.com/thepaneb/isis-report-lib/blob/main/CONTRIBUTING.md)

## Selected work

| Project | What it is | Stack |
| --- | --- | --- |
| **[isis_report](https://thepaneb.github.io/isis-report/)** | Async microservice that turns JSON or `.toon` payloads into print-ready PDFs, with MCP tools and OpenAPI docs | Python · Robyn |
| **[Samsung Remote](https://thepaneb.github.io/samsung-remote/)** | Desktop and Android app to control Samsung (Tizen) TVs over the local network, with SmartThings as a fallback | Rust · Tauri 2 · TypeScript |
| **[My Tuya Home](https://thepaneb.github.io/my-tuya-home/)** | Self-hosted dashboard for Tuya/SmartLife smart plugs with live energy, cascade totals and a native Flet app | Python · Flask · Flet |
| **[paneb-videogen](https://thepaneb.github.io/paneb-videogen/)** | Android app + API to generate short videos from prompts and images, with swappable providers (free mock, Kling cloud, local ComfyUI + LTX) | TypeScript · Kotlin · SQLite |
| **[base_flask](https://thepaneb.github.io/base-flask/)** | Flask workspace template — Python 3.15, blueprints and uv in a Dev Container, no local setup | Python · Docker |
| **[base_robyn](https://thepaneb.github.io/base-robyn/)** | Robyn workspace template — Python 3.14, modular discovery, OpenAPI/ReDoc and Docker Compose | Python · Docker |
| **[utPLSQL](https://github.com/thepaneb/utPLSQL)** | Personal fork of the utPLSQL testing framework | PL/SQL |

The full project hub, with a landing page for each public project, is at
**[thepaneb.github.io](https://thepaneb.github.io/)**.

## Writing

Notes on building developer tooling, published on LinkedIn:

- [A native Test Explorer for utPLSQL](https://www.linkedin.com/feed/update/urn:li:share:7522375845034999808/)
- [Run tests from CodeLens, without leaving the editor](https://www.linkedin.com/feed/update/urn:li:share:7523750972209348608/)
- [PL/SQL coverage inside VS Code](https://www.linkedin.com/feed/update/urn:li:share:7524923525288357889/)
- [Inline pass/fail results on the test line](https://www.linkedin.com/feed/update/urn:li:share:7525314380956135424/)

utPLSQL release notes and the full history live in the [changelog](https://github.com/thepaneb/vscode-utplsql/blob/main/CHANGELOG.md).

## Toolbox

`TypeScript` · `Python` · `Rust` · `Tauri 2` · `PL/SQL` · `Oracle Database` ·
`node-oracledb` · `Robyn` · `Flask` · `Flet` · `Kotlin` · `Android` · `SQLite` · `Docker` · `GitHub Actions` · `VS Code API` · `Cargo`

## What I care about

- Tests that run where the code runs — close to the database, not in a separate harness.
- Tooling that fails loudly and explains itself.
- Documentation that stays true to the code.

---

<p align="center">
  <sub>
    Open to conversations about developer tooling, PL/SQL testing and
    Python/Rust libraries.
    The fastest way to reach me is <a href="https://www.linkedin.com/in/gilcleber/">LinkedIn</a>.
  </sub>
</p>

<p align="center">
  <sub><a href="https://buymeacoffee.com/gilclebera">☕ Buy me a coffee</a></sub>
</p>
