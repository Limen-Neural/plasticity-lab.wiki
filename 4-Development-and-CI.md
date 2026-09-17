<!-- Refreshed 2026-09-16 by KAI · Limen-Neural/plasticity-lab@5c189c2 (was Devin DeepWiki 2026-07-29 @f5c164a4) -->

# Development and CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [.gitignore](.gitignore)
- [AGENTS.md](AGENTS.md)

</details>



This page outlines the development workflow, repository maintenance practices, and the automation infrastructure for the `plasticity-lab` codebase. The project emphasizes a "fail-fast" approach through automated testing, code coverage requirements, and strict version control hygiene to ensure the stability of the spiking neural network training logic.

### Development Workflow

The development process follows standard Rust conventions, utilizing `cargo` for building and testing. The repository is configured to maintain a clean environment by excluding build artifacts, editor-specific files, and coverage reports. A VS Code Dev Container is provided to ensure a consistent environment based on `rust:1.98.1-slim-bookworm` [[AGENTS.md:38]]().

#### Repository Hygiene
To ensure consistent builds and prevent environment leakage, the repository utilizes a `.gitignore` file that excludes:
*   The `target/` directory containing compiled binaries and build artifacts [[.gitignore:1]]().
*   Backup files (`*.rs.bk`) and editor swap/temporary files (e.g., `.swp`, `.swo`, `*~`) [[.gitignore:2-6]]().
*   System-specific metadata like `.DS_Store` [[.gitignore:3]]().
*   Code coverage output directories [[.gitignore:17]]().
*   AI and IDE tool directories such as `.cursor/`, `.kilo/`, and `.mimocode/` [[.gitignore:9-12]]().
*   Explicitly **includes** critical environment setup files like `.devin/blueprint.yaml` [[.gitignore:20]]().

The project uses the Rust 2024 edition and strictly pins the toolchain to version `1.98.1` via `rust-toolchain.toml` [[AGENTS.md:32]](). It avoids `unsafe` code, enforced via static analysis [[AGENTS.md:46-48]](). Production dependencies are limited to `neuromod`, `limbic-critic` (`critic` feature only), `serde`, `thiserror`, and `rand` (caller-injected RNG for seeded replay) — `axon-encoder` and `tracing` were removed as unused (#67) [[AGENTS.md:99-106]]().

For details on file exclusion policies, static analysis via Codacy, and the dual MIT/Apache-2.0 licensing terms, see [Repository Configuration and Licensing](#4.2).

### Continuous Integration

The project employs GitHub Actions to automate the validation of every change submitted to the repository. The pipeline ensures that the code remains formatted, lint-free, compilable, and sufficiently tested.

#### Pipeline Structure
The primary CI workflow is defined in `.github/workflows/ci.yml` and is triggered by pushes or pull requests targeting the `main` branch [[.github/workflows/ci.yml:4-7]](). 

The pipeline executes on a matrix of `ubuntu` / `macos` / `windows` runners [[.github/workflows/ci.yml:12]]() and performs a sequential validation sequence:
1.  **Format Check**: Validates code style using `cargo fmt --check` [[.github/workflows/ci.yml:34-35]]().
2.  **Linting**: Runs `clippy` to catch common mistakes, treating warnings as errors [[.github/workflows/ci.yml:37-38]]().
3.  **Security/License Check**: Uses `cargo-deny` (v0.20.2) to check for security advisories and license compliance [[.github/workflows/ci.yml:51-61]]().
4.  **Build**: Compiles the crate with all features enabled [[.github/workflows/ci.yml:63-64]]().
5.  **Test**: Executes the internal test suite [[.github/workflows/ci.yml:66-67]]().
6.  **Docs**: Verifies documentation builds without warnings using `RUSTDOCFLAGS=-D warnings` [[.github/workflows/ci.yml:69-72]]().
7.  **Coverage**: Generates a Cobertura XML report using `cargo-tarpaulin` (v0.31.3) and uploads it to Codecov [[.github/workflows/ci.yml:81-93]]().

The workflow utilizes the `dtolnay/rust-toolchain` action pinned to Rust 1.98.1 and specific SHAs for security [[.github/workflows/ci.yml:22-25]](). It also implements a caching strategy for the Cargo registry, `cargo-deny`, and `cargo-tarpaulin` to optimize execution time [[.github/workflows/ci.yml:24-32]]() [[.github/workflows/ci.yml:40-45]]() [[.github/workflows/ci.yml:74-79]](). A dedicated MSRV job tests the declared `rust-version` against an explicitly pinned 1.98.1 toolchain (#57).

For details on the CI configuration, coverage thresholds, and security pinning, see [CI Pipeline](#4.1).

### System Integration Map

The following diagrams illustrate how the development tools and CI entities interact with the codebase structure.

**CI Workflow to Code Execution**
This diagram bridges the GitHub Actions runner environment to the actual Cargo commands and the standards defined for agents and contributors.

```mermaid
graph TD
    subgraph "GitHub_Actions_Runner" ["GitHub Actions (ubuntu-latest)"]
        "Workflow_CI"["workflow: CI"] -- "triggers_on" --> "Triggers"["push/PR to main"]
        "Triggers" --> "Job_Validate"["job: Build & Test"]
        "Job_Validate" --> "Step_Fmt"["step: Check formatting"]
        "Job_Validate" --> "Step_Clippy"["step: Clippy (lint)"]
        "Job_Validate" --> "Step_Deny"["step: Check licenses and advisories"]
        "Job_Validate" --> "Step_Build"["step: Build"]
        "Job_Validate" --> "Step_Test"["step: Test"]
        "Job_Validate" --> "Step_Tarpaulin"["step: Generate coverage"]
    end

    subgraph "Standards_Space" ["Standards & Policy"]
        "AGENTS_MD"["AGENTS.md"] -- "specifies_toolchain" --> "Rust_1_98_1"["Rust 1.98.1"]
        "AGENTS_MD" -- "prohibits" --> "Unsafe_Code"["unsafe code"]
        "AGENTS_MD" -- "requires" --> "Step_Fmt"
        "AGENTS_MD" -- "requires" --> "Step_Clippy"
    end

    subgraph "Code_Entity_Space" ["Code Entity Space"]
        "Step_Fmt" -- "executes" --> "Cmd_Fmt"["cargo fmt --check"]
        "Step_Clippy" -- "executes" --> "Cmd_Clippy"["cargo clippy --all-targets --all-features"]
        "Step_Deny" -- "executes" --> "Cmd_Deny"["cargo deny --locked check"]
        "Step_Build" -- "executes" --> "Cmd_Build"["cargo build --all-features"]
        "Step_Test" -- "executes" --> "Cmd_Test"["cargo test --all-features"]
        "Step_Tarpaulin" -- "executes" --> "Cmd_Tarpaulin"["cargo tarpaulin --out xml"]
        
        "Cmd_Tarpaulin" -- "reads" --> "Src_Files"["src/**/*.rs"]
    end
```
Sources: [[.github/workflows/ci.yml:1-94]](), [[AGENTS.md:22-34]](), [[AGENTS.md:42-49]]()

**Repository State and Hygiene**
This diagram maps the natural language concept of "Repository Hygiene" to specific configuration files and their impact on the codebase.

```mermaid
graph LR
    subgraph "Natural_Language_Space" ["Natural Language Space"]
        "Hygiene_Policy"["Hygiene Policy"]
        "Dependency_Management"["Dependency Management"]
        "Dev_Environment"["Development Environment"]
    end

    subgraph "Code_Entity_Space" ["Code Entity Space"]
        "Hygiene_Policy" --> "Gitignore_File"[".gitignore"]
        "Dependency_Management" --> "Cargo_Cache"["actions/cache"]
        "Dependency_Management" --> "Cargo_Deny"["cargo-deny"]
        "Dev_Environment" --> "DevContainer"["Dockerfile & devcontainer.json"]
        
        "Gitignore_File" -- "ignores" --> "Target_Dir"["/target/"]
        "Gitignore_File" -- "ignores" --> "Coverage_Dir"["/coverage/"]
        "Cargo_Cache" -- "keys_on" --> "Lock_File"["Cargo.lock"]
        "Cargo_Deny" -- "checks" --> "Advisories"["Security Advisories"]
        "DevContainer" -- "uses_base" --> "Rust_Slim"["rust:1.98.1-slim-bookworm"]
    end
```
Sources: [[.gitignore:1-17]](), [[.github/workflows/ci.yml:24-32]](), [[.github/workflows/ci.yml:59-61]](), [[AGENTS.md:35-40]]()

---

**Child Pages:**
*   [CI Pipeline](#4.1) — Detailed documentation of the `.github/workflows/ci.yml` configuration, caching strategy for `cargo-deny` and `cargo-tarpaulin`, Codecov integration, DeepSource static analysis, and the Linear release-sync workflow.
*   [Repository Configuration and Licensing](#4.2) — Deep dive into `.gitignore` rules, `.codacy.yml` static analysis exclusions, `REVIEW.md` standards for PRs, devcontainer setup, and the dual MIT/Apache-2.0 license terms.