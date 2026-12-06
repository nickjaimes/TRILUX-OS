# TriLux OS

**One fabric. Three intelligences. Light speed.**

TriLux OS is a converged operating system designed to natively orchestrate binary (classical), photonic (analog/optical), and quantum computational resources as a single heterogeneous fabric. Unlike traditional OSes that treat accelerators as peripherals, TriLux treats light and quantum states as first-class computational citizens — managed through a unified kernel, scheduler, and hardware abstraction layer.

**Status:** Architectural specification / early-stage reference implementation. TriLux is a research OS targeting hybrid binary–photonic–quantum systems.

**Founder & author:** Nicolas E. Santiago — QUENNE Initiative

**Specifications:**
- [TRILUX-WHITEPAPER](docs/TRILUX-WHITEPAPER.md) — Whitepaper v1.0: the case — the heterogeneity gap, the failure of the accelerator model, the TriLux thesis, and positioning against Q-IRIS, QAL, MQSS, Qonductor, and the photonic-compiler ecosystem
- [TRILUX-TS-001](docs/TRILUX-TS-001.md) — Comprehensive Architecture Specification v1.0 (normative — TSI, scheduling semantics, QMMU, CES/QEC, security model, real-time guarantees)
- [TRILUX-TS-002](docs/TRILUX-TS-002.md) — Smart Connectivity & Smart Adaptability, Design Specification v1.0 (SCF, AIL, Adaptation Contracts, degradation ladder)
- [TRILUX-EP-001](docs/TRILUX-EP-001.md) — Engineering Execution Plan v1.0 (sim-first program: milestones M0–M8, conformance profiles, formal verification, T3 hardware campaigns, risk register)
- [TRILUX-TS-003](docs/TRILUX-TS-003.md) — Threat Model & Security Architecture v1.0 (normative — adversary classes A1–A6, threat catalogue, invariants SI-1–SI-10, PQC posture, SECURITY-CORE profile)
- [TRILUX-TS-004](docs/TRILUX-TS-004.md) — TSI Reference Manual v1.0 (normative ABI — every call, struct, error code, concurrency rule, and the versioning policy; this manual governs the wire surface)
- [TRILUX-FINALE](docs/TRILUX-FINALE.md) — Finale: the capstone — the thesis, the five commitments, the consolidated invariant set (A1–A4 · S1–S10 · I1–I4), what TriLux refuses, and the closing statement of the program
- [TRILUX-LLM](docs/TRILUX-LLM.md) — TRILUX-LLM Complete Package v1.0: the cognitive layer — manifest, model card, three-plane runtime, training pipeline S0–S6, invariant enforcement, TSI bridge API, evaluation, deployment profiles, roadmap
- [TRILUXSHIELD-LLM](docs/TRILUXSHIELD-LLM.md) — TRILUXSHIELD-LLM Complete Package Design v1.0: the cybersecurity-specialized sibling package — a host-OS portable defensive reasoning layer (Linux · Windows · macOS · BSD · hypervisor · edge), graded autonomy A0–A5 behind a WASM safety core and action gate, prompt-injection containment, per-OS fine-tune shards, PORTABLE-CORE contract, deployment profiles, roadmap

---

## Table of Contents

- Overview
- Key Concepts
- Architecture
- The Three Planes
- Kernel & Scheduler
- Error Management & Calibration
- Software Stack & Programming Model
- Hardware Abstraction Layer (HAL)
- Interconnects & Cryogenic Interfaces
- Getting Started
- Usage Examples
- Directory Structure
- Roadmap
- Contributing
- License

---

## Overview

Modern workloads increasingly span three very different computational regimes:

1. **Binary/classical** — deterministic control flow, security, I/O, and real-time orchestration.
2. **Photonic/analog** — high-throughput linear algebra, matrix multiplication, and data routing at light speed via WDM and MZI meshes.
3. **Quantum** — exponential problem spaces requiring fragile coherence, real-time error correction, and cryogenic control.

TriLux OS unifies these into a three-plane architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                    TriLux User Space                        │
│   (Python / Rust / QIR / Photonic DSLs / Hybrid Runtimes)   │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                 TriLux Converged Kernel                     │
│  ┌───────────────┐  ┌───────────────┐  ┌─────────────────┐  │
│  │ Unified       │  │ Quantum-Aware │  │ Calibration &   │  │
│  │ Scheduler     │  │ Memory Mgmt   │  │ Error Subsystem │  │
│  └───────────────┘  └───────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
        │                     │                     │
┌───────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ Classical     │   │ Photonic        │   │ Quantum         │
│ Control Plane │   │ Data Plane      │   │ Orchestration   │
│ (Binary)      │   │ (Analog/Optical)│   │ Plane (QPU)     │
└───────────────┘   └─────────────────┘   └─────────────────┘
```

---

## Key Concepts

- **Three-plane execution model** — workloads are routed by computational nature, not by device driver.
- **Heterogeneous task routing** — the scheduler decides whether a task belongs on CPU, photonic tensor core, or QPU.
- **Nanosecond-to-millisecond scheduling** — handles optical latencies (~ps) and quantum coherence times (µs–ms) in one scheduler.
- **Unified address space** — spans classical RAM, photonic delay lines, and virtualized qubit memory (QMMU).
- **Real-time QEC control loop** — syndrome decoding and Pauli correction within coherence time.
- **Photonic calibration as a service** — continuous thermal/fabrication drift compensation for MZI meshes.
- **Hardware-agnostic quantum backend** — OpenQASM/QIR ingestion with backend-specific lowering.

---

## Architecture

TriLux is organized as a microkernel-inspired converged kernel with three federated real-time subsystems:

- **Classical Control Plane (CCP):** root of trust; runs the supervisor, security, I/O, and real-time calibration loops.
- **Photonic Data Plane (PDP):** programmable analog accelerator; exposes GEMM, convolution, and routing primitives over WDM/MZI fabrics.
- **Quantum Orchestration Plane (QOP):** QPU abstraction with QEC, pulse generation, and cryogenic interface management.

The kernel exposes a single TriLux System Interface (TSI) to user space. TSI calls are lowered by the Multi-Target Compiler into plane-specific instructions.

---

## The Three Planes

### Classical Control Plane (Binary)

- Deterministic real-time scheduling for QEC and photonic calibration.
- Security root of trust, secure boot, attestation.
- Handles all I/O, interrupts, and host-side data movement.
- Runs the supervisor scheduler that federates the other planes.

### Photonic Data Plane (Analog)

- Reconfigurable MZI mesh and WDM routing.
- Native primitives: matrix multiply, FFT, convolution, all-to-all routing.
- Continuous calibration via thermo-optic or non-volatile phase shifters.
- Exposed as a programmable analog tensor core.

### Quantum Orchestration Plane (Quantum)

- QPU abstraction with virtual qubit addressing.
- Real-time syndrome ingestion and decoder dispatch (MWPM, neural decoders).
- Pulse-level control (microwave/laser) via cryo-CMOS or SFQ interfaces.
- Supports NISQ error mitigation (ZNE, probabilistic error cancellation).

---

## Kernel & Scheduler

The TriLux kernel provides:

- **Unified Scheduler** — a two-timescale scheduler:
  - Fast path: nanosecond optical and control-loop scheduling.
  - Slow path: microsecond/millisecond quantum circuit and QEC scheduling.
- **Quantum-Aware Memory Management** — QMMU for virtual qubit paging and state preservation across context switches.
- **Photonic Buffer Management** — delay-line allocation and WDM channel reservation.
- **Fault Isolation** — plane failures are contained; the CCP can quiesce PDP/QOP independently.

Scheduling policy is pluggable: latency-optimal, energy-optimal, fidelity-optimal, or Pareto-hybrid.

---

## Error Management & Calibration

TriLux manages three error regimes concurrently:

| Regime | Mechanism |
|---|---|
| Photonic drift | Continuous calibration loops; phase-shifter feedback; thermal compensation |
| Quantum decoherence | Real-time QEC; syndrome decoding; dynamic qubit rerouting |
| NISQ noise | Zero-Noise Extrapolation (ZNE); probabilistic error cancellation; readout mitigation |

The Calibration & Error Subsystem (CES) runs as a privileged real-time service on the CCP, with hard deadlines tied to coherence and calibration windows.

---

## Software Stack & Programming Model

- **Languages:** Python, Rust, OpenQASM 3, QIR, photonic DSLs.
- **Compiler:** Multi-target lowering to CPU, photonic mesh instructions, and quantum circuits.
- **Runtime:** Task-based runtime with automatic offload:
  - Dense linear algebra → Photonic Data Plane.
  - Control flow / orchestration → Classical Control Plane.
  - Quantum kernels → Quantum Orchestration Plane.
- **APIs:**
  - `trilux.sched` — task placement and affinity.
  - `trilux.photonic` — mesh programming and calibration.
  - `trilux.quantum` — circuit submission, QEC control, backend selection.
  - `trilux.mem` — unified memory and QMMU allocation.

---

## Hardware Abstraction Layer (HAL)

The HAL translates logical operations into physical actuations:

- **Photonic HAL:** matrix multiply → MZI phase shifts / WDM wavelengths.
- **Quantum HAL:** quantum gate → calibrated pulse sequence.
- **Classical HAL:** standard POSIX-like device and interrupt abstraction.
- **Cryo HAL:** manages cryo-CMOS/SFQ links, heat-load budgets, and wiring virtualization.

---

## Interconnects & Cryogenic Interfaces

- **Optical fabric:** WDM ring/torus interconnects for non-blocking, low-latency data movement.
- **Cryogenic control:** cryo-CMOS and SFQ interfaces; hybrid photonic/CMOS controllers to reduce thermal conduction.
- **Host↔QPU:** shared-memory queues plus optical control links for syndrome and pulse data.

---

## Getting Started

### Prerequisites (simulation mode)

- Linux host (x86_64 or aarch64)
- Rust 1.75+ and Python 3.11+
- CMake 3.25+
- Optional: Docker/Podman for the TriLux simulation container

### Build (reference implementation)

```bash
git clone https://github.com/nickjaimes/TRILUX-OS.git
cd TRILUX-OS
./scripts/bootstrap.sh
cargo build --release --features sim
```

### Run the simulator

```bash
./target/release/trilux-sim --config configs/three_plane_sim.toml
```

### Run tests

```bash
cargo test --workspace
pytest tests/integration
```

Hardware backends (photonic mesh, QPU) require vendor HAL plugins. See docs/backends/.

---

## Usage Examples

**1. Route a matrix multiply to the photonic plane**

```python
import trilux

A = trilux.tensor.randn(1024, 1024, plane="photonic")
B = trilux.tensor.randn(1024, 1024, plane="photonic")
C = trilux.photonic.matmul(A, B)   # scheduled on PDP
```

**2. Submit a quantum circuit with QEC**

```python
from trilux.quantum import Circuit, Backend

qc = Circuit(3)
qc.h(0)
qc.cx(0, 1)
qc.cx(1, 2)

backend = Backend.select("qpu:surface_code", qec="realtime")
result = backend.run(qc, shots=4096, mitigation="zne")
print(result.counts)
```

**3. Hybrid task graph**

```python
@trilux.task(plane="auto")
def hybrid_kernel(x):
    # Compiler offloads GEMM to photonic, sampling to QPU
    y = trilux.photonic.matmul(x, x.T)
    z = trilux.quantum.sample(circuit, params=y)
    return z
```

**4. Pin a real-time control loop**

```bash
trilux-sched --pin qec-decoder --plane classical --rt --priority 99
```

---

## Directory Structure

```
trilux/
├── kernel/               # Converged kernel, scheduler, TSI
│   ├── sched/            # Unified two-timescale scheduler
│   ├── mem/              # QMMU, photonic buffers
│   └── ces/              # Calibration & Error Subsystem
├── planes/
│   ├── classical/        # CCP drivers and RT services
│   ├── photonic/         # PDP HAL, mesh programming
│   └── quantum/          # QOP HAL, QEC, pulse control
├── compiler/             # Multi-target compiler (QIR, photonic IR)
├── runtime/              # Task-based hybrid runtime
├── hal/                  # Hardware abstraction layers
├── backends/             # Vendor HAL plugins (sim, photonic, QPU)
├── sim/                  # Three-plane simulator
├── tools/                # trilux-sched, trilux-cal, trilux-qec
├── docs/                 # Architecture, backends, RFCs
└── tests/                # Unit and integration tests
```

---

## Roadmap

| Phase | Milestone |
|---|---|
| v0.1 | Simulator with three-plane task routing; photonic GEMM model; QIR ingestion |
| v0.3 | Real-time QEC control loop in simulation; photonic calibration service |
| v0.5 | First hardware HAL plugins (photonic mesh, superconducting QPU) |
| v0.8 | Unified address space across classical + photonic + virtual qubits |
| v1.0 | Converged kernel with fidelity/latency/energy-aware scheduling |

---

## Contributing

We welcome contributions in kernel scheduling, photonic calibration, QEC decoders, compiler lowering, and simulation.

1. Read CONTRIBUTING.md and docs/rfcs/.
2. Open an RFC for architectural changes.
3. Sign the Contributor License Agreement (CLA).
4. Submit PRs with tests and benchmarks.

---

## License

TriLux OS is released under the MIT License. See LICENSE.

---

## Acknowledgments

TriLux builds on ideas from heterogeneous computing, real-time systems, photonic computing, and quantum error correction research. It is an independent research project and is not affiliated with any vendor.

*TriLux OS — One fabric. Three intelligences. Light speed.*

*Created by Nicolas E. Santiago · QUENNE Initiative*
