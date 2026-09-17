<!-- Refreshed 2026-09-16 by KAI · Limen-Neural/plasticity-lab@5c189c2 (was Devin DeepWiki 2026-07-29 @f5c164a4) -->

# Core Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [src/lib.rs](src/lib.rs)
- [src/trainer.rs](src/trainer.rs)

</details>



The `plasticity-lab` crate provides a high-level orchestration layer for training Spiking Neural Networks (SNNs) using reward-modulated plasticity. It abstracts the complexities of the simulation loop, allowing researchers to focus on stimulus-reward patterns rather than the underlying spike propagation mechanics. [src/lib.rs:3-8]()

The architecture is built around a three-stage pipeline:
1.  **Encode**: External stimuli are prepared as input vectors (optionally using `axon-encoder`). [src/trainer.rs:26-33]()
2.  **Step**: The simulation engine processes the input and generates spikes via `neuromod::SpikingNetwork`. [src/trainer.rs:100-101]()
3.  **Modulate**: Global neuromodulator levels (Dopamine and Norepinephrine) are adjusted based on reward signals, influencing synaptic plasticity for subsequent steps. [src/trainer.rs:85-98]()

## The Simulation Pipeline

The `PlasticityTrainer` acts as the primary controller. [src/trainer.rs:56-59](). It orchestrates the interaction between the `TrainingConfig`, which defines the hyperparameters, and the `neuromod::SpikingNetwork`, which serves as the core simulation engine. [src/trainer.rs:75-80]()

### Training Loop Logic
The training process is typically executed via `run_session`, which iterates over a batch of `TrainingExample` objects. [src/trainer.rs:141-145](). For each example, the trainer updates the network's internal `NeuroModulators` based on the provided reward before calling the network's `step` function. [src/trainer.rs:159-162]()

Simulation Pipeline Overview:
```mermaid
graph TD
    subgraph "Data Input"
        A["TrainingExample (stimuli, reward)"]
    end

    subgraph "PlasticityTrainer::train_step"
        B["Update NeuroModulators"]
        C["network.step(stimuli, modulators)"]
        B --> C
    end

    subgraph "neuromod::SpikingNetwork"
        D["Spike Generation"]
        E["STDP / Homeostasis / Plasticity"]
        C --> D
        D --> E
    end

    subgraph "Metrics Collection"
        F["TrainingSummary"]
    end

    A --> B
    E --> F
```
Sources: [src/trainer.rs:11-24](), [src/trainer.rs:75-101](), [src/trainer.rs:141-175]()

## Key Components

The system is composed of several interlocking entities that manage configuration, execution, and telemetry.

| Entity | Role | Source |
| :--- | :--- | :--- |
| `TrainingConfig` | Holds the session-behavior flag `use_reward_modulation` (removed placeholder knobs are documented in [TrainingConfig](2.1-TrainingConfig)). | [src/config.rs:29-37]() |
| `PlasticityTrainer` | The engine that consumes `TrainingExample` and drives the `SpikingNetwork`. | [src/trainer.rs:56-59]() |
| `TrainingExample` | A container for a single time-step's `stimuli` (input) and `reward` (feedback). | [src/trainer.rs:30-37]() |
| `TrainingSummary` | A telemetry struct containing `threshold_drifts`, `weight_drifts`, and spike counts. | [src/trainer.rs:10-24]() |

### Code Entity Relationship
This diagram illustrates how the `plasticity-lab` structs interface with the external `neuromod` simulation engine.

```mermaid
classDiagram
    class PlasticityTrainer {
        +TrainingConfig config
        +train_step(network: &mut SpikingNetwork, stimuli: &[f32], reward: f32)
        +run_session(network: &mut SpikingNetwork, batch: &[TrainingExample])
    }
    class TrainingConfig {
        +bool use_reward_modulation
    }
    class SpikingNetwork {
        <<external: neuromod>>
        +NeuroModulators modulators
        +Vec~Neuron~ neurons
        +step(stimuli: &[f32], modulators: &NeuroModulators)
        +get_thresholds()
    }
    class TrainingSummary {
        +u64 total_spikes
        +Vec~f32~ threshold_drifts
        +Vec~Vec~f32~~ weight_drifts
        +Vec~u64~ per_neuron_spikes
    }

    PlasticityTrainer *-- TrainingConfig : "config"
    PlasticityTrainer ..> SpikingNetwork : "orchestrates"
    PlasticityTrainer ..> TrainingSummary : "produces"
    PlasticityTrainer ..> TrainingExample : "consumes"
```
Sources: [src/trainer.rs:11-59](), [src/config.rs:20-43](), [src/lib.rs:5-8]()

## Reward Modulation Mechanism

The core of the learning algorithm lies in how rewards affect the `NeuroModulators` (Dopamine and Norepinephrine). The system uses `norepinephrine` to align with the `neuromod` crate's API updates (replacing the former `cortisol` field). [src/trainer.rs:86-88](), [CHANGELOG.md:20-20]()

When `train_step` is called, if `use_reward_modulation` is enabled, the trainer applies scaling coefficients to these modulators based on the `reward` value: [src/trainer.rs:85-98]()

*   **Positive Reward** (`reward > 0.0`): Increases `dopamine` by `reward * 0.1` and decreases `norepinephrine` by `reward * 0.05`. [src/trainer.rs:90-92]()
*   **Negative Reward** (`reward <= 0.0`): Increases `norepinephrine` by `reward * -0.2` and shifts `dopamine` by `reward * 0.1`. [src/trainer.rs:94-96]()

These values are clamped between `0.0` and `1.0` to prevent numerical instability before being passed to `network.step`. [src/trainer.rs:90-97]()

Sources: [src/trainer.rs:85-101](), [CHANGELOG.md:20-20]()

## Sub-System Details

For deeper technical dives into specific parts of the architecture, refer to the following child pages:

*   **[TrainingConfig](#2.1)**: Detailed reference for hyperparameters, default values, and JSON serialization. Covers how `#[serde(default)]` handles missing fields like `use_reward_modulation`. [src/config.rs:20-43]()
*   **[PlasticityTrainer](#2.2)**: Deep dive into the training loop, including specialized methods like `train_step_with_modulators` and `train_step_from_critic` (available via the `critic` feature). [src/trainer.rs:56-133]()
*   **[TrainingSummary and Metrics](#2.3)**: Explanation of how drift (final state - initial snapshot) is calculated for weights and thresholds, and how per-neuron spike counts are tracked. [src/trainer.rs:10-24](), [src/trainer.rs:151-153]()