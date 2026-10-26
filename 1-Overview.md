<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



The `plasticity-lab` crate provides a generic, domain-agnostic training infrastructure for reward-modulated spiking neural networks (SNNs) [README.md:11-11](), [AGENTS.md:9-9](). It serves as the orchestration layer within the Limen-Neural ecosystem, specifically designed to wrap the core network dynamics of `neuromod::SpikingNetwork` [README.md:28-28]() with high-level training loops and plasticity rules [README.md:11-11]().

The primary purpose of this library is to manage the interaction between external rewards and internal synaptic plasticity. It abstracts the complexity of neuromodulator mapping and session lifecycle management, allowing researchers to focus on environment interactions rather than low-level SNN updates.

### Core Concepts: Reward-Modulated Plasticity

Unlike standard backpropagation, `plasticity-lab` utilizes **Reward-Modulated Plasticity**. Scalar rewards (provided by an environment or a critic) are mapped to internal neuromodulator concentrations—such as dopamine and norepinephrine—which gate synaptic changes within the network.

The crate provides primary interfaces via [`PlasticityTrainer`](src/trainer.rs:25-45) for:
1.  **Single-Step Control**: Using `train_step` for real-time, adaptive reward scenarios [src/lib.rs:10-10]().
2.  **Session-Based Training**: Using `run_session` to process fixed batches of [`TrainingExample`](src/trainer.rs:50-60) data [src/lib.rs:10-12]().

### Ecosystem Integration

`plasticity-lab` is a member of a multi-crate ecosystem, maintaining strict ownership boundaries to ensure modularity [README.md:30-36]():
*   **Input Encoding**: Managed by `axon-encoder` [README.md:33-33]().
*   **Network Dynamics**: Managed by `neuromod` [README.md:32-32]().
*   **Reward Shaping**: Managed by `limbic-critic` [README.md:34-34]().
*   **Knowledge Transfer**: Differentiable distillation is reserved for the Julia-based `SynapticDistill.jl` [README.md:47-47]().

#### Data Flow and Code Entity Mapping

The following diagram illustrates how data flows through the system from raw inputs to training outcomes, mapping natural language concepts to concrete code entities.

**Data Flow: Raw Input to Training Summary**
```mermaid
graph LR
    subgraph "ExternalSpace"
        Input["RawInputData"]
        EnvReward["EnvironmentReward"]
    end

    subgraph "AxonEncoderCrate"
        Encoder["axon-encoder"]
    end

    subgraph "PlasticityLabCrate"
        Trainer["PlasticityTrainer"]
        Config["TrainingConfig"]
        Example["TrainingExample"]
        Summary["TrainingSummary"]
    end

    subgraph "NeuromodCrate"
        SNN["SpikingNetwork"]
        Mods["NeuroModulators"]
    end

    Input --> Encoder
    Encoder -- "stimuli: Vec<f32>" --> Example
    EnvReward -- "reward: f32" --> Example
    Example --> Trainer
    Config --> Trainer
    Trainer -- "train_step()" --> SNN
    SNN -- "modulate()" --> Mods
    Trainer -- "Session Result" --> Summary
```
Sources: [README.md:49-57](), [src/lib.rs:28-40](), [AGENTS.md:12-20]()

### System Component Map

The relationship between the library's internal modules and the external ecosystem is defined by crate dependencies and configuration flags [README.md:123-130]().

**Entity Relationship Diagram**
```mermaid
classDiagram
    class PlasticityTrainer {
        +train_step(network, stimuli, reward)
        +run_session(network, batch)
    }
    class TrainingConfig {
        +learning_rate: f32
        +target_spikes_per_step: f32
        +use_reward_modulation: bool
    }
    class TrainingExample {
        +stimuli: Vec<f32>
        +reward: f32
    }
    class NeuroModulators {
        <<external: neuromod>>
        +dopamine: f32
        +norepinephrine: f32
    }
    class SpikingNetwork {
        <<external: neuromod>>
    }

    PlasticityTrainer *-- TrainingConfig : uses
    PlasticityTrainer ..> TrainingExample : processes
    PlasticityTrainer --|> SpikingNetwork : updates
    SpikingNetwork "1" *-- "1" NeuroModulators : contains
```
Sources: [README.md:85-108](), [src/config.rs:10-30](), [src/trainer.rs:25-60]()

### Child Pages

Detailed technical documentation is organized into the following child pages:

*   **[Ecosystem & Architecture](#1.1)** — How `plasticity-lab` fits within the Limen-Neural ecosystem (`neuromod`, `limbic-critic`, `axon-encoder`, `SynapticDistill.jl`), ownership boundaries, and the data-flow pipeline from encoded stimuli through reward shaping to plasticity updates.
*   **[Getting Started](#1.2)** — Cloning, dev container or local Rust toolchain setup (Rust 1.99.0), first build/test commands, and feature flag configurations (`default`, `critic`, `wasm-js`).

Sources: [README.md:31-70](), [AGENTS.md:30-41]()
