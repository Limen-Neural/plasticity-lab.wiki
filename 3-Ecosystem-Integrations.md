<!-- Source: Devin DeepWiki page 3 · Limen-Neural/plasticity-lab@f5c164a4 -->

# Ecosystem Integrations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [Cargo.lock](Cargo.lock)
- [Cargo.toml](Cargo.toml)

</details>



`plasticity-lab` is designed as the orchestration layer within the Limen-Neural ecosystem. While the core crate focuses on the mechanics of the training loop and metric collection, it relies on external crates to handle the biological simulation and domain-specific logic [src/lib.rs:5-7]().

The ecosystem is connected through two primary avenues:
1.  **Mandatory Dependency**: The `neuromod` crate, which provides the underlying Spiking Neural Network (SNN) implementation [Cargo.toml:18-18]().
2.  **Optional Integrations**: The `axon-encoder` and `limbic-critic` crates, which are enabled via the `integration` feature flag to provide a full end-to-end pipeline [Cargo.toml:22-24]().

### High-Level Ecosystem Architecture

The following diagram illustrates how `plasticity-lab` (specifically the `SpikenautTrainer`) acts as a bridge between raw environmental data and the neural simulation.

**Diagram: Ecosystem Data Flow**
```mermaid
graph LR
    subgraph "External Dependencies"
        A["axon-encoder"]
        B["limbic-critic"]
        C["neuromod::SpikingNetwork"]
    end

    subgraph "plasticity-lab"
        T["SpikenautTrainer::train_step"]
        S["TrainingSummary"]
        BR["bridge::to_neuromodulators"]
    end

    RawData["Raw Stimuli (f32)"] --> A
    A -- "Spike Trains" --> T
    T -- "SpikingNetwork::step()" --> C
    C -- "Spike State" --> B
    B -- "ModulatorVector" --> BR
    BR -- "NeuroModulators" --> T
    T -- "TrainingSummary metrics" --> S
```
Sources: [Cargo.toml:15-24](), [src/lib.rs:5-14](), [src/trainer.rs:1-10]()

---

## neuromod Dependency

The `neuromod` crate is a required dependency that defines the `SpikingNetwork` and the `NeuroModulators` used by the trainer [Cargo.toml:18-18](). `plasticity-lab` does not implement its own neural physics; instead, it wraps the `neuromod::SpikingNetwork` and drives its state forward using the `step` method [src/lib.rs:5-7]().

The trainer interacts with several key components of the `neuromod` API:
*   **`SpikingNetwork`**: The primary state container for neurons and synapses. The trainer accesses its `neurons` and `modulators` fields and uses `get_thresholds()` for drift metrics [src/trainer.rs:134-145]().
*   **`NeuroModulators`**: A struct containing `dopamine`, `serotonin`, `acetylcholine`, and `norepinephrine` fields [CHANGELOG.md:20-20](). Note that `norepinephrine` replaced the previous `cortisol` field in recent API updates [CHANGELOG.md:20-21]().
*   **`StepError`**: The error type returned by the simulation, which is wrapped in `TrainerError::Step` [src/trainer.rs:21-25]().

For details on the simulation interface, see [neuromod Dependency](#3.1).

Sources: [Cargo.toml:18-18](), [src/lib.rs:5-7](), [src/trainer.rs:134-145](), [CHANGELOG.md:20-21]()

---

## Optional Integration Feature

By default, `plasticity-lab` is domain-agnostic and requires pre-processed stimuli and rewards. By enabling the `integration` feature in `Cargo.toml`, the crate activates the `bridge` module and brings in specialized tools for signal processing and reinforcement learning [Cargo.toml:22-24]().

### axon-encoder
The `axon-encoder` crate is responsible for converting raw floating-point stimuli into the temporal spike trains required by the `SpikingNetwork` [Cargo.toml:20-20](). This decouples the training loop from specific encoding strategies.

### limbic-critic
The `limbic-critic` crate provides the reward-shaping logic via `SimpleCritic` or `TDCritic`. It emits a `ModulatorVector` which is converted into `neuromod::NeuroModulators` via the `bridge` module [src/lib.rs:11-14]().

### The Bridge Module
The `bridge` module serves as a translation layer because `limbic-critic` no longer depends directly on `neuromod` [Cargo.toml:16-17](). It provides functions like `to_neuromodulators`, `from_neuromodulators`, and `apply_modulator_vector` to map fields 1:1 between the critic's output and the network's modulators [CHANGELOG.md:9-11]().

**Diagram: Integration Feature Mapping**
```mermaid
graph TD
    subgraph "Code Entity Space"
        CFG["Cargo.toml [feature: integration]"]
        TRN["SpikenautTrainer::train_step_from_critic"]
        BRG["bridge::apply_modulator_vector"]
        EX["TrainingExample [src/trainer.rs]"]
    end

    subgraph "System Roles"
        AE["axon-encoder"]
        LC["limbic-critic::ModulatorVector"]
    end

    CFG -- "activates" --> AE
    CFG -- "activates" --> LC
    CFG -- "exposes" --> BRG
    AE -- "Populates TrainingExample.stimuli" --> EX
    LC -- "Passed to" --> TRN
    TRN -- "delegates to" --> BRG
```

For details on configuring and using these optional components, see [Optional Integration Feature (axon-encoder, limbic-critic & bridge)](#3.2).

Sources: [Cargo.toml:16-24](), [src/lib.rs:11-14](), [CHANGELOG.md:9-11]()