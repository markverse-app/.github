<div align="center">

<img src="https://raw.githubusercontent.com/markverse-app/markverse/main/resources/icon.png" width="80" height="80" alt="MarkVerse" />

# MarkVerse

**Write like poetry. Save as plain text.**

Building native, local-first writing tools in Rust.

<p>
  <a href="https://markverse.cc"><strong>Website</strong></a> ·
  <a href="https://markverse.cc/docs"><strong>Docs</strong></a> ·
  <a href="https://markverse.cc/changelog"><strong>Changelog</strong></a> ·
  <a href="https://github.com/markverse-app/markverse/releases/latest"><strong>Releases</strong></a> ·
  <a href="https://atomgit.com/markverse-app/markverse"><strong>AtomGit</strong></a> ·
  <a href="https://cnb.cool/xddcode/markverse"><strong>CNB</strong></a>
</p>

</div>

---

## About

**MarkVerse** is an independent open-source organization behind [markverse](https://github.com/markverse-app/markverse) — a native, local-first Markdown editor written in **Rust & GPUI** for macOS, Windows, and Linux. No Electron, no WebView, and no proprietary lock-in.

## Engineering Principles

- **Local-First & Zero Telemetry** — No analytics, no crash reporting, and no background network traffic. All network features are strictly opt-in ([Privacy Policy](https://github.com/markverse-app/markverse/blob/main/PRIVACY.md)).
- **Block-Level Source Fidelity** — Visual editing backed by canonical UTF-8 Markdown. Untouched blocks remain byte-identical, preserving list markers, fence suffixes, and `CRLF`/`LF` line endings.
- **Restrained, Reviewable AI** — BYOK assistance is disabled by default, stores credentials in the OS keyring, and presents every edit in a per-change Diff drawer with one-step undo.
- **Transparent & Verifiable Builds** — MIT-licensed, pinned with `Cargo.lock`, built from public source via GitHub Actions, and published with `SHA256SUMS.txt` checksums ([Security Policy](https://github.com/markverse-app/markverse/blob/main/SECURITY.md)).

## Repositories

| Repository | Description | License | Platforms |
| :--- | :--- | :---: | :---: |
| **[markverse](https://github.com/markverse-app/markverse)** | Native Rust + GPUI Markdown editor (with macOS Quick Look extension) | MIT | macOS / Windows / Linux |

## Community & Security

- **Feedback & Bugs**: [GitHub Issues](https://github.com/markverse-app/markverse/issues)
- **Roadmap & Contributing**: [ROADMAP.md](https://github.com/markverse-app/markverse/blob/main/ROADMAP.md) · [CONTRIBUTING.md](https://github.com/markverse-app/markverse/blob/main/CONTRIBUTING.md)
- **Security Reports**: Use [GitHub Private Vulnerability Reporting](https://github.com/markverse-app/markverse/security/advisories/new)
