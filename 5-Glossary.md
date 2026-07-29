<!-- Source: Devin DeepWiki page 5 · Limen-Neural/plasticity-lab@f5c164a4 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [Cargo.toml](Cargo.toml)
- [README.md](README.md)
- [src/bridge.rs](src/bridge.rs)
- [src/config.rs](src/config.rs)
- [src/trainer.rs](src/trainer.rs)

</details>



This glossary defines the technical, biological, and architectural terms used within the `plasticity-lab` codebase. It serves as a reference for onboarding engineers to understand the relationship between biological metaphors and their concrete implementations in Rust, as well as the repository's licensing and CI infrastructure.

## Core Terminology

| Term | Definition | Code Pointer |
|:---|:---|:---|
| **Acetylcholine** | A neuromodulator typically associated with attention and learning rate. Mapped 1:1 in the bridge. | [src/bridge.rs:23]() |
| **Dopamine** | A neuromodulator representing positive reinforcement. In the trainer, positive rewards increase dopamine levels to encourage synaptic strengthening. | [src/trainer.rs:89-92]() |
| **Homeostasis** | The mechanism by which a neuron regulates its own activity levels to stay within a target firing range, controlled by `target_spikes_per_step`. | [src/config.rs:18-21]() |
| **Norepinephrine** | A neuromodulator representing stress, arousal, or negative reinforcement. Replaced **Cortisol** in the API to align with `neuromod` updates. | [src/trainer.rs:91-95](), [CHANGELOG.md:20]() |
| **Parameter Drift** | The delta between the initial state of network parameters (thresholds/weights) and their state after a training session. | [src/trainer.rs:183-195]() |
| **Plasticity Loop** | The iterative process of applying stimuli, stepping the network, and modulating internal states based on feedback (reward). | [src/trainer.rs:159-175]() |
| **R-STDP** | Reward-modulated Spike-Timing-Dependent Plasticity. The primary learning rule where synaptic changes are gated by neuromodulator concentrations. | [src/trainer.rs:52-55]() |
| **Serotonin** | A neuromodulator often associated with risk and mood. Mapped 1:1 in the bridge. | [src/bridge.rs:22]() |
| **Threshold Drift** | Specifically the change in a neuron's firing threshold over time, calculated as `final - initial`. | [src/trainer.rs:18-19]() |
| **Weight Drift** | The change in synaptic weights per neuron and per channel over a session. | [src/trainer.rs:20-21]() |

**Sources:** [src/trainer.rs:75-101](), [src/config.rs:15-27](), [src/bridge.rs:14-26](), [CHANGELOG.md:16-25]()

---

## Architectural Entities

### Training Loop Orchestration
The system bridges the gap between raw environment data (Natural Language Space) and the simulated neural environment (Code Entity Space).

**Entity Mapping: Training Session Flow**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Input Stimuli"]
        B["Reward Signal"]
        C["Performance Metrics"]
    end

    subgraph "Code Entity Space"
        direction LR
        D["TrainingExample"]
        E["SpikenautTrainer::train_step"]
        F["neuromod::SpikingNetwork::step"]
        G["TrainingSummary"]
    end

    A --> D
    B --> D
    D --> E
    E -- "Applies Reward to NeuroModulators" --> F
    F -- "Collects Drifts/Spikes" --> G
    G --> C
```
**Sources:** [src/trainer.rs:30-37](), [src/trainer.rs:75-80](), [src/trainer.rs:100-101](), [src/trainer.rs:150-198]()

### System Components

#### `SpikenautTrainer`
The primary controller that manages the evolution of `SpikingNetwork` parameters. It handles the logic of converting scalar rewards into `NeuroModulators` adjustments (clamped `[0.0, 1.0]`) before stepping the simulation.
- **Key Method:** `train_step` [src/trainer.rs:75-101]()
- **Key Method:** `run_session` [src/trainer.rs:141-198]()
- **Key Method:** `train_step_from_critic` [src/trainer.rs:122-133]() (Integration only)

#### `TrainingConfig`
A configuration struct used to tune the behavior of the plasticity algorithms. It supports serialization via `serde` and uses `#[serde(default)]` to maintain backward compatibility with older config files missing `use_reward_modulation`.
- **Fields:** `learning_rate`, `homeostasis_strength`, `target_spikes_per_step`, `batch_size`, `use_reward_modulation`. [src/config.rs:15-27]()

#### `TrainingSummary`
A data structure returned after a training session containing diagnostic metrics used to evaluate the stability and progress of the network.
- **Fields:** `threshold_drifts`, `weight_drifts`, `per_neuron_spikes`, `avg_reward`, `total_spikes`. [src/trainer.rs:11-24]()

**Entity Mapping: Integration Bridge**
```mermaid
graph LR
    subgraph "limbic-critic Crate"
        MV["ModulatorVector"]
        SC["SimpleCritic"]
        TC["TDCritic"]
    end

    subgraph "bridge module (src/bridge.rs)"
        TNM["to_neuromodulators"]
        FNM["from_neuromodulators"]
    end

    subgraph "neuromod Crate"
        NM["NeuroModulators"]
        SN["SpikingNetwork"]
    end

    SC -- "emits" --> MV
    TC -- "emits" --> MV
    MV -- "passed to" --> TNM
    TNM -- "returns" --> NM
    NM -- "applied to" --> SN
```
**Sources:** [src/bridge.rs:14-26](), [src/bridge.rs:46-52](), [src/trainer.rs:122-133](), [Cargo.toml:18-20]()

---

## Integration and Ecosystem Terms

- **`axon-encoder`**: An optional integration dependency that converts raw floating-point stimuli into the spike patterns required by the network. [Cargo.toml:20](), [README.md:38]()
- **`bridge` module**: A set of utilities enabled by the `integration` feature that maps `limbic-critic` outputs to `neuromod` inputs. [src/bridge.rs:3-9]()
- **`limbic-critic`**: An optional integration dependency responsible for calculating multi-signal rewards (`ModulatorVector`). Includes `SimpleCritic` and `TDCritic`. [Cargo.toml:19](), [src/bridge.rs:57-58]()
- **`neuromod`**: The core simulation engine providing `SpikingNetwork` and `NeuroModulators`. [Cargo.toml:18](), [src/trainer.rs:4]()
- **`SynapticDistill.jl`**: A Julia-based sister project for knowledge transfer; distinct from the STDP-based learning in this crate. [README.md:39]()
- **`integration` feature**: A Cargo feature flag that enables `limbic-critic` and `axon-encoder` support. [Cargo.toml:24](), [README.md:110-128]()

**Sources:** [Cargo.toml:18-24](), [src/bridge.rs:1-12](), [README.md:31-51]()

---

## Technical Abbreviations and Legal

| Abbreviation | Full Term | Context |
|:---|:---|:---|
| **cargo-deny** | Dependency Linter | Used in CI to check for security advisories and restricted licenses. |
| **cargo-tarpaulin** | Coverage Tool | Generates code coverage reports in CI. |
| **Codecov** | Coverage Hosting | Service for tracking test coverage trends. |
| **MIT / Apache-2.0** | Permissive Licenses | The dual-licensing scheme (switched from GPL-3.0). [Cargo.toml:6](), [CHANGELOG.md:25]() |
| **Qodana** | Static Analysis | JetBrains platform for code quality and license compliance. |
| **REUSE / SPDX** | License Standards | Standards for declaring licenses in source headers. [src/trainer.rs:1](), [CHANGELOG.md:29]() |

**Sources:** [Cargo.toml:6](), [CHANGELOG.md:25-30](), [src/trainer.rs:1]()