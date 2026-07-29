<!-- Source: Devin DeepWiki page 1 · Limen-Neural/plasticity-lab@f5c164a4 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [Cargo.toml](Cargo.toml)
- [README.md](README.md)

</details>



`plasticity-lab` is a domain-agnostic training orchestration library designed for spiking neural networks (SNNs). It provides reusable, reward-modulated plasticity loops that wrap the `neuromod::SpikingNetwork` simulation engine [README.md:22-23]().

The crate serves as the execution layer within the Limen-Neural ecosystem, coordinating the interaction between input stimuli, network simulation, and reward-based modulation [README.md:25-27]().

### Core Purpose and Problem Space

In complex SNN research, managing the training loop—including batching, reward modulation (via dopamine and norepinephrine analogs), and metric tracking—often results in boilerplate code. `plasticity-lab` abstracts these concerns into a unified `SpikenautTrainer` [README.md:74-75]().

Key features include:
*   **Reward-Modulated Plasticity**: Orchestrates the implementation of reward-modulated plasticity rules by mapping scalar rewards to neuromodulator updates [README.md:33-35](), [README.md:157-160]().
*   **Training Progress Tracking**: Generates `TrainingSummary` reports containing spike counts and parameter drift metrics [README.md:100-102]().
*   **Domain Agnosticism**: Separates the concerns of signal encoding and reward calculation from the core simulation loop [README.md:23-27]().
*   **Dual Licensing**: Distributed under MIT OR Apache-2.0 to align with Limen-Neural standards [Cargo.toml:6]().

### Ecosystem Positioning

`plasticity-lab` acts as the bridge between raw data and network state updates. It relies on the `neuromod` crate for the underlying network physics [Cargo.toml:18]() and optionally integrates with other Limen-Neural components via the `integration` feature [Cargo.toml:22-24]().

| Component | Role | Code Entity |
| :--- | :--- | :--- |
| **Simulation Engine** | Provides the SNN primitives and `step` logic. | `neuromod::SpikingNetwork` [README.md:22]() |
| **Encoder** (Optional) | Converts raw values into spike trains. | `axon-encoder` [README.md:38]() |
| **Critic** (Optional) | Evaluates performance to generate reward signals. | `limbic-critic` [README.md:37]() |
| **Trainer** | Orchestrates the loop and tracks summaries. | `plasticity_lab::SpikenautTrainer` [README.md:75]() |

**Sources:** [README.md:22-40](), [Cargo.toml:15-24]()

### System Orchestration Diagram

The following diagram illustrates how `plasticity-lab` (via the `SpikenautTrainer`) orchestrates the flow of data between the external environment and the internal network state.

**Training Loop Flow**
```mermaid
graph TD
    subgraph "External_Data"
        [TrainingExample]
    end

    subgraph "plasticity_lab_crate"
        [SpikenautTrainer]
        [TrainingConfig]
        [TrainingSummary]
    end

    subgraph "neuromod_crate"
        [SpikingNetwork]
        [NeuroModulators]
    end

    [TrainingExample] -- "stimuli & reward" --> [SpikenautTrainer]
    [TrainingConfig] -- "hyperparameters" --> [SpikenautTrainer]
    [SpikenautTrainer] -- "update modulators" --> [NeuroModulators]
    [SpikenautTrainer] -- "step()" --> [SpikingNetwork]
    [SpikingNetwork] -- "spike data" --> [SpikenautTrainer]
    [SpikenautTrainer] -- "returns" --> [TrainingSummary]
```
**Sources:** [README.md:41-49](), [README.md:73-98]()

### Quick Start

To begin using the library, you define a `TrainingConfig`, instantiate a `SpikenautTrainer`, and pass a batch of `TrainingExample` data to the `run_session` method.

```rust
use neuromod::SpikingNetwork;
use plasticity_lab::{SpikenautTrainer, TrainingConfig, TrainingExample};

fn main() {
    let mut trainer = SpikenautTrainer::new(TrainingConfig::default());
    let mut network = SpikingNetwork::with_dimensions(32, 8, 64);

    let batch = vec![
        TrainingExample {
            stimuli: vec![0.25; 64],
            reward: 0.2,
        },
    ];

    let summary = trainer.run_session(&mut network, &batch).unwrap();
}
```
**Sources:** [README.md:73-98]()

For a detailed step-by-step guide on installation and feature flags, see **[Getting Started](#1.1)**.

### Technical Components

The library is structured into internal modules that manage configuration, execution, and ecosystem bridging:
1.  **Config**: Defines `TrainingConfig` for hyperparameter management (learning rates, targets, etc.) [AGENTS.md:53]().
2.  **Trainer**: Implements the `SpikenautTrainer` logic, including the `train_step` and `run_session` methods [AGENTS.md:52]().
3.  **Bridge**: (Optional) Provides 1:1 adapters between `limbic-critic` vectors and `neuromod` states [Cargo.toml:16-17]().

**Entity Relationship Diagram**
```mermaid
classDiagram
    class "SpikenautTrainer" {
        +new(config: TrainingConfig)
        +run_session(network: &mut SpikingNetwork, batch: &[TrainingExample]) TrainingSummary
        +train_step(network: &mut SpikingNetwork, stimuli: &[f32], reward: f32)
        +train_step_with_modulators(network, stimuli, modulators)
    }
    class "TrainingConfig" {
        +learning_rate: f32
        +target_spikes_per_step: f32
        +use_reward_modulation: bool
    }
    class "TrainingSummary" {
        +steps_processed: usize
        +avg_reward: f32
        +total_spikes: usize
        +threshold_drifts: Vec~f32~
    }
    class "TrainingExample" {
        +stimuli: Vec~f32~
        +reward: f32
    }
    "SpikenautTrainer" ..> "TrainingConfig" : "initialized with"
    "SpikenautTrainer" ..> "TrainingExample" : "consumes"
    "SpikenautTrainer" ..> "TrainingSummary" : "produces"
```
**Sources:** [README.md:73-98](), [README.md:100-102](), [AGENTS.md:52-54]()

For a breakdown of the file layout and public API surface, see **[Project Structure](#1.2)**.