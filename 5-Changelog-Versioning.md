<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Changelog & Versioning

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [RELEASE.md](RELEASE.md)

</details>



This page documents the evolution of the `plasticity-lab` crate, tracking significant API shifts, architectural refactors, and the versioning standards applied to the codebase. The project maintains a `CHANGELOG.md` file following the Keep a Changelog format and adheres to Semantic Versioning (SemVer) principles.

## Release History & Key Milestones

The project transitioned from initial prototype iterations to version `0.2.0` (released 2026-09-17) [CHANGELOG.md:7-7](), establishing a robust, modular, integration-ready framework. Key changes align the trainer with the broader Limen-Neural ecosystem, introducing atomic batch preflight, seeded replay determinism, observer telemetry, and clean feature gating.

### SpikenautTrainer to PlasticityTrainer Rename
To better reflect its general role in neuromorphic learning orchestration, `SpikenautTrainer` was renamed to `PlasticityTrainer` [CHANGELOG.md:143-143](). `SpikenautTrainer` remains available as a deprecated, hidden alias (`#[doc(hidden)]`) at both the crate root and in `trainer::SpikenautTrainer` to preserve compatibility for existing git consumers before eventual removal [CHANGELOG.md:143-143]().

### Feature Flag Refactoring: `critic` and `wasm-js`
The legacy `integration` feature was renamed to `critic` (#67) and no longer transitively pulls `axon-encoder` [CHANGELOG.md:13-18](). The `bridge` module (`critic` feature) provides a 1:1 adapter from `limbic-critic::ModulatorVector` to `neuromod::NeuroModulators` via functions like `to_neuromodulators`, `from_neuromodulators`, and `apply_modulator_vector` [CHANGELOG.md:132-132](). Additionally, an opt-in `wasm-js` feature was added to forward entropy backends to `neuromod/wasm-js` [CHANGELOG.md:82-84]().

### Config Cleanup & Deserialization
`TrainingConfig` legacy placeholder fields (`learning_rate`, `target_spikes_per_step`, `homeostasis_strength`, and `batch_size`) were removed (#66) because they were unread by the engine [CHANGELOG.md:33-49](). Only `use_reward_modulation` governs behavior [CHANGELOG.md:36-36](). Deserialization of older JSON/checkpoints with these stale keys continues to succeed silently because `#[serde(deny_unknown_fields)]` is omitted [CHANGELOG.md:69-72]().

### Advanced Training Features (Replay, Preflight, & Observer)
- **Seeded Replay:** `PlasticityTrainer::train_step_with_rng`, `train_step_with_modulators_and_rng`, and `run_session_with_rng` accept a caller RNG to forward into `neuromod` stochastic encoding for bit-identical replay determinism [CHANGELOG.md:76-81]().
- **Atomic Batch Preflight:** `PlasticityTrainer::run_session` validates all samples (channel length, finite stimuli, non-infinite reward) before executing the first step [CHANGELOG.md:92-98](). Malformed samples yield `TrainerError::InvalidSample { index, reason }` (`SampleInvariant`) with a strict no-partial-mutation guarantee [CHANGELOG.md:94-98]().
- **Session Observers:** `PlasticityTrainer::run_session_with_observer` invokes a borrowed `TrainingStepEvent` receiver per step without dynamic allocations [CHANGELOG.md:85-91]().

---

## 0.2.1 (2026-09-19, published to crates.io)

- CI now builds and tests `--no-default-features` and `--features critic` explicitly, and `tests/feature_matrix.rs` guards against optional sister crates leaking into the core API.
- `train_step` skips neuromodulator updates for every non-finite reward (NaN and ±infinity), not only NaN. Session preflight still rejects infinite rewards, and `avg_reward` omits non-finite values.
- The starter session in the docs seeds a nonzero equal-share weight budget, with a smoke test proving spikes and weight drift occur.
- The Linear release workflow targets the `plasticity-lab` pipeline by name, supports dry runs, and fails closed on a mismatched release.

## Unreleased (on `main` @ `89a3eba`)

- **MSRV 1.99.0:** raised from 1.98.1, with the pinned toolchain, CI jobs, devcontainer, Cursor, and Devin environments moving in lockstep (#121, `89a3eba`).

- **Held-out evaluation:** `EvaluationExample`, `EvaluationSummary`, `eval_step*`, `run_eval*` (see [Held-Out Evaluation](2.5-Held-Out-Evaluation)).
- **Reward mapping:** `RewardMapping` and its validated builder, owned by `TrainingConfig::reward_mapping`; defaults preserve prior behavior (see [TrainingConfig](2.2-TrainingConfig)).
- **Delayed-reward association benchmark** in `tests/association.rs`, with its record in `docs/benchmarks/delayed-association.md`.
- **Fix:** session reward means accumulate in `f64`, so finite extreme rewards no longer overflow `TrainingSummary::avg_reward` (#115, #118).
- **Dependencies:** registry `neuromod 0.7.0` is required.
- **Breaking:** `TrainerError::EmptyBatch` and `InvalidSample` now display evaluation-neutral text (`empty batch`, `invalid sample`).

## Data Flow: Natural Language to Code Entities

The following diagram maps high-level conceptual changes mentioned in the changelog to their specific implementations within the Rust source code.

**Diagram: Feature Evolution Mapping**
```mermaid
graph TD
    subgraph "Natural Language Concepts"
        A["Reward Gating & Config"]
        B["Modulator Mapping"]
        C["Critic Integration"]
        D["Seeded Replay & Preflight"]
    end

    subgraph "Code Entity Space (src/)"
        A --> A1["TrainingConfig::use_reward_modulation"]
        A1 --> A2["PlasticityTrainer::train_step"]
        
        B --> B1["neuromod::NeuroModulators"]
        B1 --> B2["norepinephrine (replaces cortisol)"]
        
        C --> C1["bridge.rs module"]
        C1 --> C2["PlasticityTrainer::train_step_from_critic"]
        C2 --> C3["to_neuromodulators() helper"]

        D --> D1["PlasticityTrainer::train_step_with_rng"]
        D --> D2["run_session (admit_batch & SampleInvariant)"]
    end
```
**Sources:** [CHANGELOG.md:1-146](), [src/config.rs:1-50](), [src/trainer.rs:1-120](), [src/bridge.rs:1-40]()

---

## Technical Implementation of Key Changes

### 1. Integration Bridge and Error Handling Architecture
The crate enforces strict error boundaries via an exhaustive `TrainerError` enum and bridges external critic vectors into internal neuromodulator representations.

| Function / Enum | Source | Purpose |
| :--- | :--- | :--- |
| `to_neuromodulators` | [src/bridge.rs:1-30]() | Converts a `ModulatorVector` into a `NeuroModulators` struct. |
| `TrainerError::InvalidSample` | [CHANGELOG.md:94-98]() | Atomic batch preflight error carrying `SampleInvariant` details. |
| `PlasticityTrainer::run_session_with_observer` | [CHANGELOG.md:85-91]() | Zero-allocation telemetry observer hook per step. |

**Sources:** [CHANGELOG.md:74-135](), [src/bridge.rs:1-50]()

### 2. Versioning and Release Pipeline Logic
Releases follow rigorous checklist verification procedures outlined in `RELEASE.md` prior to publishing on crates.io.

**Diagram: Release Verification Pipeline**
```mermaid
graph LR
    subgraph "Pre-Release Checks"
        V["Cargo.toml / Cargo.lock"] --> L["cargo fmt & clippy --locked"]
        L --> T["cargo test --locked --all-features"]
        T --> D["cargo doc --locked --no-deps"]
    end

    subgraph "Packaging & Smoke Test"
        D --> P["cargo package --locked"]
        P --> A["Extract .crate Archive"]
        A --> S["Independent Consumer Smoke Test"]
    end

    subgraph "Publishing"
        S --> Pub["cargo publish & git tag -s"]
    end
```
**Sources:** [RELEASE.md:1-137](), [CHANGELOG.md:7-10]()

---

## Versioning Conventions

`plasticity-lab` follows strict versioning rules:

1.  **Semantic Versioning:**
    *   **Major (X.0.0):** Breaking changes to core `PlasticityTrainer` APIs or structural configuration contracts that bypass defaults.
    *   **Minor (0.X.0):** Addition of features (e.g., `critic` feature flag, seeded replay, observation hooks, bridge expansions).
    *   **Patch (0.0.X):** Bug fixes and internal refactors preserving public signatures.
2.  **Crate-Level Documentation:** Public items require complete `rustdoc` annotations, enforced by CI pipelines via `cargo doc` with warnings denied [CHANGELOG.md:137-137]().
3.  **Dependency Pinning:** Internal Limen-Neural dependencies (`neuromod`, `limbic-critic`) are explicitly pinned to registry or git releases, bumping intentionally with documented changelog notes [CHANGELOG.md:7-48](), [RELEASE.md:17-26]().

**Sources:** [CHANGELOG.md:1-146](), [RELEASE.md:1-137](), [Cargo.toml:1-40]()
