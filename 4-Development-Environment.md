<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Development Environment

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.devcontainer/devcontainer.json](.devcontainer/devcontainer.json)

</details>



The `plasticity-lab` codebase provides a standardized development environment designed to ensure parity between local development, Continuous Integration (CI), and automated engineering agents. This environment is anchored by a specific Rust toolchain version and supported by containerized configurations that provide all necessary system dependencies and IDE extensions.

The following diagram illustrates the relationship between the configuration files and the resulting development environments:

**Environment Configuration Mapping**
```mermaid
graph TD
    subgraph "Code Entity Space"
        A[".devcontainer/Dockerfile"]
        B[".devcontainer/devcontainer.json"]
        C[".devin/blueprint.yaml"]
        D["rust-toolchain.toml"]
        E[".gitignore"]
    end

    subgraph "Natural Language Space"
        F["VS Code / Codespaces"]
        G["AI Engineering Agent (Devin)"]
        H["Local Toolchain"]
        I["IDE Cleanliness"]
    end

    A --> F
    B --> F
    C --> G
    D --> H
    D --> F
    D --> G
    E --> I
```
Sources: [.devcontainer/Dockerfile:1-19](), [.devcontainer/devcontainer.json:1-18](), [.devin/blueprint.yaml:1-30](), [.gitignore:1-21]()

## 4.1. Dev Container

The project includes a comprehensive Dev Container configuration that allows contributors to launch a fully-functional development environment using VS Code or GitHub Codespaces. This ensures that every developer works with the exact same system libraries and Rust components.

The environment is configured via `.devcontainer/devcontainer.json`, which defines container properties, non-root user settings, automatic post-creation dependency fetching via `cargo fetch` [.devcontainer/devcontainer.json:6-6](), and essential IDE extensions such as `rust-lang.rust-analyzer` [.devcontainer/devcontainer.json:12-12](), `tamasfe.even-better-toml` [.devcontainer/devcontainer.json:13-13](), and `vadimcn.vscode-lldb` [.devcontainer/devcontainer.json:14-14]().

For detailed setup instructions and customization options, see [Dev Container](#4.1).

Sources: [.devcontainer/Dockerfile:1-19](), [.devcontainer/devcontainer.json:1-18]()

## 4.2. AI Agent & Toolchain Configuration

`plasticity-lab` is designed to be "agent-friendly," providing explicit instructions for AI engineering tools like Devin. This is managed through a blueprint that defines how to initialize, maintain, and verify the codebase.

The configuration ensures that agents follow the same quality gates as human contributors:
*   **Initialization**: Agents are instructed to pin the toolchain [.devin/blueprint.yaml:7-8]().
*   **Knowledge Base**: The environment provides specific commands for `lint`, `test`, `build`, and `docs` generation [.devin/blueprint.yaml:15-30]().
*   **Cleanliness**: The `.gitignore` file explicitly excludes metadata directories from various AI IDEs (e.g., `.cursor`, `.codex`, `.mimocode`) to prevent repository pollution [.gitignore:8-14]().

The following diagram shows how the AI agent commands map to standard Rust development workflows:

**Agent Workflow Integration**
```mermaid
graph LR
    subgraph "Agent Commands (.devin/blueprint.yaml)"
        init["initialize"]
        maint["maintenance"]
        kb_test["knowledge: test"]
        kb_lint["knowledge: lint"]
    end

    subgraph "Rust Toolchain (rust-toolchain.toml)"
        cargo_fetch["cargo fetch"]
        cargo_test["cargo test --all-features"]
        clippy["cargo clippy -- -D warnings"]
        rustup["rustup toolchain install"]
    end

    init --> rustup
    maint --> cargo_fetch
    kb_test --> cargo_test
    kb_lint --> clippy
```
Sources: [.devin/blueprint.yaml:5-30](), [.gitignore:8-14]()

For details on agent conventions and toolchain pinning, see [AI Agent & Toolchain Configuration](#4.2).
