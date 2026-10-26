<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [src/config.rs](src/config.rs)
- [src/lib.rs](src/lib.rs)
- [src/trainer.rs](src/trainer.rs)

</details>



## Purpose and Scope
This page defines codebase-specific terms, neuroscience jargon (STDP, R-STDP, SNN, neuromodulators), Rust tooling abbreviations, and Limen-Neural ecosystem names used across `plasticity-lab`. It maps high-level concepts and natural language terms to their concrete Rust code entities (`PlasticityTrainer`, `TrainingConfig`, `SpikingNetwork`, etc.) to assist engineers in code navigation and architectural understanding.

Sources: [README.md:1-38](), [src/lib.rs:3-15]()

---

## Ecosystem Terms

The `plasticity-lab` crate operates within a multi-crate ecosystem designed for spiking neural network research and deployment [README.md:11-36]().

| Term | Definition | Code Pointer |
|:---|:---|:---|
| **Limen-Neural** | The parent ecosystem containing `neuromod`, `limbic-critic`, and `axon-encoder` [README.md:11-36](). | [README.md:1-10]() |
| **axon-encoder** | Crate responsible for converting raw feature vectors into spike stimuli [README.md:33-33](). | `axon-encoder` (External dependency) |
| **limbic-critic** | Crate handling reward shaping and multi-signal modulator vector generation [README.md:34-34](). | [src/bridge.rs:1-80]() |
| **neuromod** | The core SNN engine providing `SpikingNetwork` and physical dynamics [README.md:28-28](). | [src/trainer.rs:5-6]() |
| **SynapticDistill.jl** | A Julia-based crate for knowledge transfer and distillation (non-STDP) [README.md:47-47](). | N/A (Julia ecosystem) |

### Ecosystem Entity Mapping
The following diagram bridges high-level ecosystem roles to the specific Rust modules and functions implementing the data flow.

**Diagram: Natural Language to Code Entity Space (Ecosystem)**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        Input["RawInputData"]
        Reward["EnvironmentalReward"]
        SNN["NeuralNetwork"]
    end

    subgraph "CodeEntitySpace"
        AE["axon-encoder"]
        LC["limbic-critic"]
        PL["plasticity-lab"]
        NM["neuromod"]

        AE_F["axon-encoder-logic"]
        LC_MV["ModulatorVector"]
        ST_TS["PlasticityTrainer::train_step"]
        SN_S["SpikingNetwork::step"]
    end

    Input --> AE_F
    AE_F --> ST_TS
    Reward --> LC_MV
    LC_MV --> ST_TS
    ST_TS --> SN_S

    AE_F -.-> AE
    LC_MV -.-> LC
    ST_TS -.-> PL
    SN_S -.-> NM
```
Sources: [README.md:39-60](), [src/trainer.rs:134-142](), [src/bridge.rs:1-80]()

---

## Technical & Neuroscience Glossary

### A-N
*   **Acetylcholine (ACh)**: A neuromodulator field within `NeuroModulators`. Mapped via the bridge from `ModulatorVector::acetylcholine` [src/bridge.rs:1-80]().
*   **Bridge**: The `src/bridge.rs` module facilitating interoperability between `limbic-critic` and `neuromod` types under the `critic` feature flag [src/lib.rs:65-67]().
*   **Dopamine (DA)**: A primary neuromodulator used for reward signaling. Positive rewards in `PlasticityTrainer::train_step` increase dopamine [src/trainer.rs:126-142]().
*   **Drift**: The delta in network parameters (weights or firing thresholds) calculated over the course of a session and returned in `TrainingSummary` [src/trainer.rs:9-26]().
*   **Homeostasis**: A regulatory mechanism in the network to maintain target firing rates, managed natively within `neuromod::SpikingNetwork` [src/config.rs:10-14]().

### N-Z
*   **Norepinephrine (NE)**: A neuromodulator field associated with stress and arousal. Negative rewards in `PlasticityTrainer::train_step` increase norepinephrine [src/trainer.rs:36-39]().
*   **Plasticity**: The ability of synapses to change strength. Driven in this crate by reward-modulated orchestration loops [README.md:11-36]().
*   **PlasticityTrainer**: The central struct in `plasticity-lab` (`src/trainer.rs`) that orchestrates training sessions and step updates [src/trainer.rs:108-118]().
*   **R-STDP**: Reward-modulated Spike-Timing-Dependent Plasticity. Classical STDP traces are modulated by global signals (like dopamine) managed via `neuromod` and orchestrated by `PlasticityTrainer` [README.md:11-28]().
*   **Serotonin (5-HT)**: A neuromodulator field within `NeuroModulators` mapped through the bridge module [src/bridge.rs:1-80]().
*   **SNN**: Spiking Neural Network. The foundational neural model executed by `neuromod::SpikingNetwork` [README.md:28-28]().
*   **SpikenautTrainer**: A deprecated alias for `PlasticityTrainer`, retained temporarily as a migration aid [src/lib.rs:77-87]().
*   **STDP**: Spike-Timing-Dependent Plasticity. The local Hebbian learning rule executed by the underlying network engine [README.md:28-32]().
*   **TrainingSummary**: A data structure returned after a session containing metrics like `avg_reward`, `steps_processed`, and `threshold_drifts` [src/trainer.rs:9-26]().

Sources: [README.md:11-36](), [src/trainer.rs:9-39](), [src/lib.rs:65-87](), [src/config.rs:10-14]()

### Training Architecture Data Flow
The following diagram links natural training concepts to the concrete validation and orchestration structures in `plasticity-lab`.

**Diagram: Training Loop and Data Flow**
```mermaid
graph LR
    subgraph "NaturalLanguageSpace"
        Batch["TrainingBatch"]
        Config["TrainingSettings"]
    end

    subgraph "CodeEntitySpace"
        Preflight["PlasticityTrainer::run_session"]
        Invariant["SampleInvariant"]
        Step["PlasticityTrainer::train_step"]
        Net["neuromod::SpikingNetwork"]
        Summary["TrainingSummary"]
    end

    Batch --> Preflight
    Config --> Preflight
    Preflight --> Invariant
    Invariant -->|Valid| Step
    Step --> Net
    Net --> Summary
    Preflight --> Summary
```
Sources: [src/trainer.rs:41-142](), [src/config.rs:22-28]()

---

## Rust Tooling & CI Abbreviations

*   **Cargo-deny**: A linter tool used to check dependency licenses, advisories, and source repositories against policies defined in `deny.toml` [README.md:69-70]().
*   **Clippy**: The standard Rust linter, enforced in CI pipeline checks with `-D warnings` [README.md:69-70]().
*   **MSRV**: Minimum Supported Rust Version. Pinned to `1.99.0` in `rust-toolchain.toml` [README.md:65-65]().
*   **REUSE**: A standard for communicating licensing and copyright information, enforcing dual MIT OR Apache-2.0 headers across files [README.md:24-24]().
*   **Tarpaulin**: A code coverage reporting tool for Rust used in the CI pipeline to generate metrics for Codecov [README.md:69-70]().

Sources: [README.md:24-70]()
