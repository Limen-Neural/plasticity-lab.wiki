<!-- DeepWiki source=Limen-Neural/plasticity-lab branch=main locale=en commit=b7b97028 generated_at=2026-09-19T01:07:51.000701 -->

# Core Library

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [src/lib.rs](src/lib.rs)

</details>



The `plasticity-lab` crate provides a high-level training orchestration layer for spiking neural networks within the Limen-Neural stack [src/lib.rs:3-4](). It abstracts the complexity of reward-modulated plasticity by wrapping `neuromod::SpikingNetwork` primitives in structured training loops [src/lib.rs:6-8](). The library supports batch training sessions, per-step telemetry observers, seeded stochastic replay, and optional critic-driven neuromodulation [src/lib.rs:10-21]().

### Library Structure and API Surface

The public API is exposed through `src/lib.rs`, which re-exports core entities from internal modules [src/lib.rs:58-75]().

| Module | Purpose | Key Code Entities |
|:---|:---|:---|
| `trainer` | Core training loop, batch preflight, session orchestration | `PlasticityTrainer`, `TrainingExample`, `TrainingSummary`, `TrainerError`, `SampleInvariant` [src/lib.rs:70-72]() |
| `config` | Hyperparameters and homeostatic configurations | `TrainingConfig` [src/lib.rs:68-68]() |
| `observer` | Zero-allocation per-step telemetry and hook traits | `TrainingObserver`, `TrainingStepEvent` [src/lib.rs:69-69]() |
| `bridge` | Critic integration (optional `critic` feature) | `to_neuromodulators`, `from_neuromodulators`, `apply_modulator_vector` [src/lib.rs:74-75]() |
| `replay` | Test-only above-threshold replay coverage | `replay` module (internal test suite) [src/lib.rs:62-63]() |

**Sources:**
- [src/lib.rs:58-75]()

### Module Interconnectivity

The following diagram maps high-level training concepts to their corresponding code entities within the crate modules.

**System Data Flow: Natural Language to Code Entities**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Training Data & Rewards"]
        B["Network Hyperparameters"]
        C["Step Telemetry Hooks"]
        D["Critic Modulation"]
    end

    subgraph "Code Entity Space"
        A --> E["trainer::TrainingExample"]
        B --> F["config::TrainingConfig"]
        C --> G["observer::TrainingObserver"]
        D --> H["bridge::to_neuromodulators"]
    end

    F --> I["trainer::PlasticityTrainer"]
    E --> I
    G --> I
    H -.->|"feature = critic"| I
    I --> J["neuromod::SpikingNetwork"]
```
**Sources:**
- [src/lib.rs:6-14]()
- [src/lib.rs:58-75]()

---

### [PlasticityTrainer](#2.1)

`PlasticityTrainer` is the primary execution engine defined in `src/trainer.rs` [src/lib.rs:60](). It coordinates training sessions, processes `TrainingExample` batches via `train_step` / `run_session`, handles atomic batch admission via preflight checks, and supports deterministic seeded execution through `*_with_rng` APIs [src/lib.rs:10-14](). It also manages NaN guards, session lifecycles, and synaptic drift metrics [src/lib.rs:70-72](). Note that `SpikenautTrainer` is retained as a deprecated type alias for backwards compatibility [src/lib.rs:77-86]().

For details, see [PlasticityTrainer](#2.1).

**Sources:**
- [src/lib.rs:10-14]()
- [src/lib.rs:60-60]()
- [src/lib.rs:70-86]()

---

### [Observer & Telemetry](#2.3)

The `TrainingConfig` struct in `src/config.rs` aggregates hyperparameters governing reward modulation, learning rates, and homeostatic targets [src/lib.rs:58](). It supports `serde` serialization with robust forward and backward compatibility for legacy fields [src/lib.rs:68]().

For details, see [TrainingConfig](#2.2).

**Sources:**
- [src/lib.rs:58-58]()
- [src/lib.rs:68-68]()

---

### [Observer & Telemetry](#2.3)

The `observer` module (`src/observer.rs`) defines the `TrainingObserver` trait and borrowed `TrainingStepEvent` types [src/lib.rs:59](). Designed around zero-allocation static dispatch, it supports custom telemetry implementations, closures, and the `NoopObserver` default [src/lib.rs:69]().

For details, see [Observer & Telemetry](#2.3).

**Sources:**
- [src/lib.rs:59-59]()
- [src/lib.rs:69-69]()

---

### [Limbic Bridge (critic feature)](#2.4)

The `bridge` module (`src/bridge.rs`) is guarded by the optional `critic` feature flag [src/lib.rs:65-66](). It provides integration adapters such as `to_neuromodulators`, `from_neuromodulators`, and `apply_modulator_vector` to map four-channel neuromodulator vectors from `limbic-critic` into `neuromod` types [src/lib.rs:19-21]().

For details, see [Limbic Bridge (critic feature)](#2.4).

**Code Entity Mapping: Limbic Bridge Integration**
```mermaid
graph LR
    subgraph "limbic-critic"
        V["limbic_critic::ModulatorVector"]
    end

    subgraph "plasticity-lab src/bridge.rs"
        V -->|"to_neuromodulators()"| N["neuromod::NeuroModulators"]
        N -->|"apply_modulator_vector()"| O["Session Update"]
    end

    subgraph "neuromod"
        O --> S["neuromod::SpikingNetwork::step()"]
    end
```

**Sources:**
- [src/lib.rs:19-21]()
- [src/lib.rs:65-66]()
- [src/lib.rs:74-75]()


## Held-Out Evaluation (unreleased)

`src/evaluation.rs` adds plasticity-frozen evaluation (`eval_step*`, `run_eval*`) through neuromod's `step_frozen_with_rng`. See [Held-Out Evaluation](2.5-Held-Out-Evaluation).
