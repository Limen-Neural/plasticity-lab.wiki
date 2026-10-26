# plasticity-lab

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/plasticity-lab?branch=main)

**The plasticity-lab crate provides a generic, domain-agnostic training infrastructure for reward-modulated spiking neural networks (SNNs).**



| | |
|--|--|
| **Version** | **0.2.1** on crates.io (`Cargo.toml`); `main` carries unreleased evaluation and reward-mapping work |
| **Tip (main)** | `89a3eba` |
| **MSRV** | 1.99.0 · **Edition** 2024 |
| **Depends on** | `neuromod 0.7.0`, optional `limbic-critic 0.3.0` (`critic` feature) |
| **License** | MIT OR Apache-2.0 |

> [!NOTE]
> **Updated 2026-10-26 to main @ `89a3eba`.** MSRV raised from 1.98.1 to **1.99.0** ([#121](https://github.com/Limen-Neural/plasticity-lab/pull/121)): `rust-toolchain.toml`, `package.rust-version`, every CI job (including `msrv` and `browser-wasm`), both `rust:1.99.0-slim-bookworm` images, and `.devin/blueprint.yaml` moved together. The `Cargo.toml` comment now says the pin is at or above neuromod 0.7.0's MSRV rather than equal to it. Dependabot also bumped `serde_json` to 1.0.154 and `linear-release-action` to 0.18.1. No library code changed.

> [!IMPORTANT]
> **Refreshed by Wiki Keeper (Grok Bot) to main @ `c80fac2`.** New: [Held-Out Evaluation](2.5-Held-Out-Evaluation), `RewardMapping` in [TrainingConfig](2.2-TrainingConfig), and 0.2.1 plus unreleased notes in [Changelog](5-Changelog-Versioning). Code always wins over DeepWiki/Notion.

> Originally mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `b7b97028`, branch `main`) by **Devin (Cognition)** against `main` @ `b7b9702`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/plasticity-lab?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The plasticity-lab crate provides a generic, domain-agnostic training infrastructure for reward-modulated spik… |
| [2. Core Library](2-Core-Library) | The plasticity-lab crate provides a high-level training orchestration layer for spiking neural networks within… |
| [3. Quality & CI/CD](3-Quality-CICD) | The plasticity-lab repository maintains a rigorous quality assurance ecosystem to protect the main branch and… |
| [4. Development Environment](4-Development-Environment) | The plasticity-lab codebase provides a standardized development environment designed to ensure parity between… |
| [5. Changelog & Versioning](5-Changelog-Versioning) | This page documents the evolution of the plasticity-lab crate, tracking significant API shifts, architectural… |
| [6. Glossary](6-Glossary) | Sources: README.md:1-38, src/lib.rs:3-15 |

<details>
<summary><b>Full index</b> — 21 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Ecosystem & Architecture](1.1-Ecosystem-Architecture)
- [1.2. Getting Started](1.2-Getting-Started)
- [2. Core Library](2-Core-Library)
- [2.1. PlasticityTrainer](2.1-PlasticityTrainer)
- [2.1.1. Batch Preflight & Error Handling](2.1.1-Batch-Preflight-Error-Handling)
- [2.1.2. Seeded Replay & Determinism](2.1.2-Seeded-Replay-Determinism)
- [2.2. TrainingConfig](2.2-TrainingConfig)
- [2.3. Observer & Telemetry](2.3-Observer-Telemetry)
- [2.4. Limbic Bridge (critic feature)](2.4-Limbic-Bridge-critic-feature)
- [2.5. Held-Out Evaluation](2.5-Held-Out-Evaluation)
- [3. Quality & CI/CD](3-Quality-CICD)
- [3.1. CI Pipeline](3.1-CI-Pipeline)
- [3.2. Static Analysis & Code Review Standards](3.2-Static-Analysis-Code-Review-Standards)
- [3.3. Dependency Management & Licensing](3.3-Dependency-Management-Licensing)
- [3.4. Release Process](3.4-Release-Process)
- [4. Development Environment](4-Development-Environment)
- [4.1. Dev Container](4.1-Dev-Container)
- [4.2. AI Agent & Toolchain Configuration](4.2-AI-Agent-Toolchain-Configuration)
- [5. Changelog & Versioning](5-Changelog-Versioning)
- [6. Glossary](6-Glossary)

</details>

---

*Last updated: 2026-10-14*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c80fac2` (main)*
