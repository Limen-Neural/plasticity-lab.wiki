<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Quality & CI/CD

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [REVIEW.md](REVIEW.md)
- [docs/superpowers/plans/2026-09-17-crates-readiness.md](docs/superpowers/plans/2026-09-17-crates-readiness.md)

</details>



The `plasticity-lab` repository maintains a rigorous quality assurance ecosystem to protect the `main` branch and ensure the stability of reward-modulated neural plasticity training. This page provides a high-level overview of the automated quality gates, static analysis workflows, dependency management policies, and release automation.

## Quality Gate Architecture

The project employs a multi-layered validation strategy bridging local development environments and remote continuous integration. Every Pull Request must satisfy the criteria defined in `REVIEW.md` and pass all checks in `.github/workflows/ci.yml` before merging.

### CI/CD Workflow Integration

The primary validation engine executes a linear sequence of checks across multiple operating systems and toolchain configurations.

**Diagram: Pipeline Flow & Code Entities**
```mermaid
graph TD
    Trigger["push/pull_request (.github/workflows/ci.yml)"] --> Checkout["actions/checkout"]
    Checkout --> Toolchain["dtolnay/rust-toolchain (1.99.0)"]
    Toolchain --> ValidateJob["Job: validate (.github/workflows/ci.yml:10-136)"]
    
    subgraph "Quality Checks"
        ValidateJob --> Fmt["cargo fmt --check (.github/workflows/ci.yml:40-42)"]
        Fmt --> Clippy["cargo clippy --locked --all-targets --all-features (.github/workflows/ci.yml:44-45)"]
        Clippy --> Deny["cargo deny check (.github/workflows/ci.yml:70-73)"]
        Deny --> Build["cargo build --locked --all-features (.github/workflows/ci.yml:75-76)"]
        Build --> Test["cargo test --locked --all-features (.github/workflows/ci.yml:81-85)"]
        Test --> Tarpaulin["cargo tarpaulin (.github/workflows/ci.yml:125-127)"]
    end
    
    Tarpaulin --> Codecov["codecov/codecov-action (.github/workflows/ci.yml:129-136)"]
```
**Sources:**
- [.github/workflows/ci.yml:1-136]()
- [REVIEW.md:7-20]()

---

## 3.1 CI Pipeline

The CI pipeline is defined in `.github/workflows/ci.yml` and serves as the primary gatekeeper. It enforces formatting, clippy linting, license/advisory checks via `cargo-deny`, comprehensive testing across multiple operating systems, and packaging dry-runs. Key configurations include the MSRV job pinned to Rust `1.99.0` [.github/workflows/ci.yml:137-170](), a dedicated browser WASM job for target verification [.github/workflows/ci.yml:171-187](), and tarpaulin-based coverage reporting.

For details, see [CI Pipeline](#3.1).

**Sources:**
- [.github/workflows/ci.yml:1-214]()
- [REVIEW.md:7-17]()

---

## 3.2 Static Analysis & Code Review Standards

Static analysis tools and human/bot reviewer protocols ensure code health, adherence to style guidelines, and strict safety invariants. The project enforces a strict no-unsafe-code policy (`REVIEW.md`), monitored alongside code complexity metrics and maintainability standards. PR gates mandate clean clippy runs and passing test suites.

For details, see [Static Analysis & Code Review Standards](#3.2).

**Sources:**
- [REVIEW.md:1-64]()

---

## 3.3 Dependency Management & Licensing

Dependency integrity is maintained via `deny.toml` policies covering security advisories, source restrictions, and dual-license compliance (MIT OR Apache-2.0). Cargo locking pins core crates such as `neuromod`, `limbic-critic`, `rand`, and `serde`, while Dependabot automates maintenance updates.

For details, see [Dependency Management & Licensing](#3.3).

**Sources:**
- [.github/workflows/ci.yml:47-74]()
- [REVIEW.md:19-27]()

---

## 3.4 Release Process

Publishing automation and packaging checks ensure that every release candidate meets crates.io readiness criteria. The workflow builds release artifacts, executes dry-run publishes, verifies extracted archive integrity, and manages release tags.

For details, see [Release Process](#3.4).

**Sources:**
- [.github/workflows/ci.yml:93-110]()
- [docs/superpowers/plans/2026-09-17-crates-readiness.md:1-45]()
