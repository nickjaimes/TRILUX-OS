# TriLux OS — Engineering Execution Plan

## Implementation, Verification & Conformance

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Purpose:** Translate the TriLux architecture and the Smart Connectivity / Smart Adaptability design into an executable engineering program: repository structure, simulator and digital-twin strategy, milestone gates with acceptance criteria, formal verification targets, conformance certification, hardware access plan, risk register, and team model.

**Governing principle:** Sim-first, twin-driven, conformance-gated. No feature is "done" until it passes conformance in the simulator and its timing behavior is validated against the digital twin. Hardware bring-up is a validation activity, not a development activity — the OS must be correct before silicon.

Companions: [TRILUX-TS-001](TRILUX-TS-001.md) (Architecture Specification) · [TRILUX-TS-002](TRILUX-TS-002.md) (Smart Connectivity & Smart Adaptability).

---

## 1. Engineering Principles

| # | Principle | Consequence |
|---|---|---|
| P1 | Contract-first development | Every subsystem publishes its contract (TSI surface, IPC schema, timing budget) before implementation begins |
| P2 | Deterministic simulation as source of truth | The simulator is the reference platform; hardware backends are ports of a proven model |
| P3 | Formal methods on the hard invariants | Scheduler admission, QMMU remap, adaptation commit/rollback, capability propagation are model-checked |
| P4 | Fault injection from day one | No plane is considered integrated until it survives scripted fault campaigns |
| P5 | Benchmarks are versioned artifacts | SLO methodology is code, not prose; regressions gate merges |
| P6 | No silent degradation | Every degradation path is explicit, logged, and testable |

---

## 2. Repository Structure

```
trilux/
├── kernel/
│   ├── core/                 # Object/handle table, capability system, audit ledger
│   ├── sched/
│   │   ├── fastpath/         # RT-1/RT-2 dispatch, table lookup only
│   │   ├── slowpath/         # Task-graph placement, admission control
│   │   └── policies/         # LATENCY | FIDELITY | ENERGY | PARETO plugins
│   ├── mem/
│   │   ├── classical/
│   │   ├── photonic_buffer/
│   │   └── qmmu/             # Virtual qubit mapping, coherence epochs
│   ├── ces/                  # Calibration & Error Subsystem (RT service)
│   ├── qec/                  # Syndrome-in/correction-out, decoder plugin ABI
│   ├── scf/                  # Smart Connectivity Fabric
│   │   ├── intent/           # CIR compiler, negotiation
│   │   ├── topology/         # Fabric graph, discovery
│   │   ├── routing/          # Class-aware adaptive routing
│   │   ├── trust/            # Trust broker, attestation
│   │   └── brokers/          # CCP↔PDP, CCP↔QOP, CES↔PDP
│   ├── ail/                  # Adaptive Intelligence Layer
│   │   ├── sensing/          # Telemetry bus (RT + analytics paths)
│   │   ├── policy/           # Adaptation Contracts, objective engine
│   │   ├── supervisor/       # Verify-before-commit pipeline
│   │   └── learning/         # Advisory models (never direct actuators)
│   └── isolation/            # Plane quiescence, degradation ladder
├── planes/
│   ├── ccp/                  # Supervisor services, security root
│   ├── pdp/                  # Mesh programming, WDM management
│   └── qop/                  # Circuit execution, syndrome ingest, pulse ctrl
├── hal/
│   ├── classical/
│   ├── photonic/
│   ├── quantum/
│   └── cryo/                 # Heat-load budgets, wiring virtualization
├── compiler/
│   ├── taskgraph/            # Top-level IR
│   ├── photonic/             # MLIR photonic dialect (calibration-aware)
│   ├── quantum/              # QIR extensions (QEC binding, coherence budget)
│   └── lowering/             # Contract enforcement passes
├── runtime/                  # Task-based hybrid runtime, QIR execution engine
├── sim/
│   ├── functional/           # Correctness simulator (no timing)
│   ├── timing/               # Cycle/timing-accurate three-plane model
│   ├── noise/                # Photonic drift, QPU noise, decoherence models
│   └── twin/                 # Digital twin: bounded-time prediction model
├── conformance/
│   ├── suite/                # Test vectors, golden outputs
│   ├── profiles/             # Conformance class definitions (§6)
│   └── harness/              # Runner, reporting, certification export
├── formal/
│   ├── scheduler/            # TLA+ admission & dispatch specs
│   ├── qmmu/                 # Remap & coherence-epoch invariants
│   ├── supervisor/           # Commit/rollback safety
│   └── capabilities/         # Authority propagation
├── bench/                    # Versioned SLO benchmark suite
├── tools/                    # trilux-sched, trilux-cal, trilux-qec, trilux-conn
├── backends/                 # Vendor HAL plugins (sim, photonic, QPU)
├── docs/                     # Specs, RFCs, ICDs, ADRs
└── tests/                    # Unit, integration, fault-injection, soak
```

### 2.1 Toolchain and Language Decisions

| Component | Language | Rationale |
|---|---|---|
| Kernel core, scheduler fast path | Rust (no_std subset for fast path) | Memory safety + predictable timing; no allocator on RT path |
| HAL, backend plugins | C ABI + Rust wrappers | Vendor SDK compatibility; stable ABI boundary |
| Compiler | C++/MLIR | Ecosystem alignment for photonic and QIR dialects |
| Runtime, tools | Rust + Python | Performance where it matters, ergonomics for tooling |
| Simulator | Rust core + Python orchestration | Deterministic core with scriptable scenarios |
| Formal specs | TLA+ / Apalache | Model checking of concurrency invariants |

Decision record: ADR-0001 fixes the RT fast path as allocation-free and panic-free; all error paths on the fast path return status codes through pre-allocated structures.

---

## 3. Simulator and Digital Twin Program

### 3.1 The Three-Tier Simulation Stack

| Tier | Name | Fidelity | Purpose |
|---|---|---|---|
| T0 | Functional simulator | Correctness only, no timing | Kernel logic, TSI semantics, conformance suite execution |
| T1 | Timing simulator | Cycle/timing-accurate three-plane model | RT bound validation (RT-1/RT-2/RT-3), scheduler interference analysis |
| T2 | Noise simulator | Photonic drift, QPU noise, decoherence, link loss | CES/QEC loop validation, adaptation contract probe realism |

Conformance runs on T0 + T1; adaptation and trust behaviors require T2. Hardware-in-the-loop (§5.3) is the final validation tier, T3.

### 3.2 Digital Twin: Distinct from the Simulator

The twin is not a simulator of record. It is a coarse, bounded-time analytical model used only for pre-commit prediction in the Adaptation Supervisor.

| Property | Simulator | Digital Twin |
|---|---|---|
| Time to evaluate a plan | Seconds to minutes | ≤ 10 ms (hard bound) |
| Fidelity | High (T1/T2) | Coarse, confidence-bounded |
| Role | Validation, conformance | Runtime decision support |
| Failure mode | None (offline) | Abandon action if prediction exceeds time budget |

Twin v1 scope (M4): photonic drift prediction, decoder latency projection, route-quality forecast. Twin v2 (M6): cross-plane interference estimation for RT capacity partitioning.

### 3.3 Simulation Scenarios as Code

Scenarios are versioned artifacts:

```yaml
# scenarios/qec_budget_stress.yaml
name: qec-budget-stress
tier: T2
qpu: { topology: surface_code_d5, coherence_us: 50, syndrome_period_ns: 1250 }
decoder: { id: mwpm_fpga, p99_latency_ns: 950 }
load: { circuits: 500, concurrent: 8, mitigation: zne }
faults:
  - { at: 30s, type: syndrome_ingest_stall, duration_ms: 5 }
assertions:
  - qec_budget_misses == 0
  - rt1_deadline_misses == 0
  - degradation_ladder_never_exceeds: L1
```

The scenario corpus is a release gate: no milestone closes with a failing scenario in its profile.

---

## 4. Milestones and Exit Gates

| ID | Milestone | Scope | Exit Criteria (gate) |
|---|---|---|---|
| M0 | Contracts frozen | TSI v0.1 surface, IPC schemas, HAL capability descriptor, ADRs 0001–0010 | All subsystem ICDs reviewed; TSI calls have error semantics tables |
| M1 | T0 functional simulator + CCP-only kernel | Handle/capability system, audit ledger, classical IPC, task-graph runtime | Conformance profile CCP-BASIC passes; capability tests 100% |
| M2 | PDP in T0/T1 | Photonic IR lowering, mesh actuation model, calibration-token gating, RT-2 path | CCP+PDP-CORE passes; RT-2 dispatch ≤ 10 µs on T1; calibration-stale rejection 100% |
| M3 | QOP in T0/T1 | QIR ingestion, QEC binding, decoder plugin ABI, syndrome ingest, QMMU v1 | CCP+QOP-CORE passes; RT-1 ≤ declared budget on T1; QMMU remap invariants model-checked |
| M4 | Full three-plane + CES/QEC integration | Cross-plane brokers, RT capacity partitioning (QEC > calibration priority) | THREE-PLANE-CORE passes; QEC-vs-calibration interference bounded on T1; twin v1 operating |
| M5 | SCF v1 | CIR compiler, lifecycle, QoS admission, trust broker | CONNECTIVITY-CORE passes; contract satisfaction ≥ 99.9% in T2 soak; unsatisfiable reasons correct |
| M6 | AIL v1 | Telemetry dual-path, Adaptation Contracts, verify-before-commit, degradation ladder | ADAPTIVITY-CORE passes; zero RT misses attributable to AIL across fault campaigns; rollback bounds met |
| M7 | Learning services (advisory) | Calibration/placement/QEC-selection models, drift demotion | Model drift demotion works; no model directly actuates; ADAPTIVITY-LEARN passes |
| M8 | Hardware validation | First PDP HAL plugin, first QPU HAL plugin, cryo interface abstraction | T3 campaigns pass per §5.3; conformance export produced |

Gate rule: a milestone closes only when (a) its conformance profile passes, (b) its scenario corpus passes, (c) formal models for its invariants are clean, and (d) the risk register is updated with realized-vs-predicted risk.

---

## 5. Verification Strategy

### 5.1 Test Taxonomy

| Layer | What it verifies | Tooling |
|---|---|---|
| Unit | Function-level correctness, error codes | cargo test, pytest |
| Integration | Cross-subsystem contracts (TSI → HAL → backend) | T0 simulator harness |
| Conformance | Spec compliance per profile (§6) | conformance/harness |
| Timing | RT-1/RT-2/RT-3 bounds, interference | T1 simulator, WCET analysis |
| Fault injection | Plane faults, token expiry, budget miss, trust decay, thermal breach | Scripted fault campaigns on T0/T2 |
| Soak | 72h+ stability, leak detection, contract churn | T2 continuous runs |
| Security | Capability confusion, attestation bypass, IPC spoofing, ledger tampering | Adversarial suite + formal models |
| Hardware-in-the-loop | Real photonic mesh, real QPU, real cryo interface | T3 lab campaigns |

### 5.2 Formal Verification Targets

Four invariants are non-negotiable and model-checked before M-gate closure:

1. **Scheduler admission safety (TLA+):** no admitted RT set can produce a deadline miss under the declared interference model; admission decisions are monotone in capacity.
2. **QMMU remap safety (TLA+):** a virtual qubit never maps to two physical qubits simultaneously; coherence-epoch invalidation never leaves a dependent task reading stale state.
3. **Adaptation Supervisor commit/rollback (TLA+):** every committed action either passes its verify predicate or is rolled back within max_rollback_ms; no action commits without a valid contract and snapshot.
4. **Capability propagation (TLA+):** rights never increase through IPC or derivation; capless operations are always denied.

Tooling: TLA+ with Apalache for bounded model checking; invariants exported as conformance assertions where feasible.

### 5.3 Hardware-in-the-Loop (T3) Campaigns

| Campaign | Target hardware | Acceptance |
|---|---|---|
| T3-PDP-1 | Reconfigurable silicon photonic processor (MZI mesh, WDM) | Calibration token gating honored; RT-2 actuation ACK within declared bound |
| T3-PDP-2 | Optical interposer / chip-to-chip link | SCF link discovery, failover table swap, WDM re-plan under contract |
| T3-QOP-1 | Superconducting QPU (small-scale) | QIR execution, syndrome ingest, decoder rebind, QMMU remap on live qubits |
| T3-QOP-2 | Cryo-CMOS or SFQ control interface | Cryo HAL thermal-budget admission; pulse-sequence rejection on breach |
| T3-INT-1 | Full three-plane lab rig | End-to-end hybrid task graph; degradation ladder transitions L0→L2→L0 |

Constraint: T3 campaigns require partner hardware access (§7). No M8 gate can close without at least one PDP and one QOP campaign passing.

---

## 6. Conformance Suite and Certification

### 6.1 Conformance Profiles

Profiles compose; a system claims the highest profile it fully passes.

| Profile | Requires | Mandatory checks |
|---|---|---|
| CCP-BASIC | CCP only | TSI core, capabilities, audit ledger, classical IPC, error severities |
| CCP+PDP-CORE | CCP, PDP | Photonic IR lowering, calibration-token enforcement, RT-2 bound, buffer reservation |
| CCP+QOP-CORE | CCP, QOP | QIR ingestion, QEC binding, decoder budget enforcement, QMMU invariants |
| THREE-PLANE-CORE | All planes | Cross-plane brokers, RT capacity partitioning, fail-stop-per-operation semantics |
| CONNECTIVITY-CORE | Any plane set | CIR compilation, lifecycle states, QoS admission, trust broker, unsatisfiable reasons |
| ADAPTIVITY-CORE | Any plane set | Adaptation Contracts, verify-before-commit, degradation ladder, zero AIL-attributable RT misses |
| ADAPTIVITY-LEARN | ADAPTIVITY-CORE | Advisory-only models, drift demotion, model rollback contracts |

### 6.2 Test Vectors and Golden Outputs

- Every TSI call has a vector set covering nominal, boundary, contract-violation, and integrity-error paths.
- Golden outputs are stored per simulator tier; T1 timing vectors include tolerance bands.
- Certification export: a machine-readable report binding spec version, profile, vector results, formal-model hashes, and scenario-corpus results.

### 6.3 Conformance Claims in the Capability Vector

Implementations must report tsi_capability_query results consistent with their certified profile. Claiming a profile without a passing export is a conformance violation.

---

## 7. Hardware Access and Partner Strategy

| Need | Strategy | Risk mitigation |
|---|---|---|
| Photonic mesh | Partner with photonic processor vendor; start with published reconfigurable processor designs for T1 model calibration | T1 model calibrated from public measurements (7–8 bit MZI resolution; sub-20s 256-MZI calibration) |
| QPU | Cloud QPU access for early QIR/QEC validation; lab access for T3 | Cloud access unblocks M3 without lab dependency |
| Cryo interface | Early engagement with cryo-CMOS/SFQ controller vendors | Cryo HAL abstraction allows software-only validation until hardware arrives |
| Inter-node optical | Standard optical transceiver testbed | SCF link-layer tests on commodity optics |

Principle: no milestone blocks on hardware that has not arrived; the simulator carries the program, and hardware validates.

---

## 8. Benchmark and SLO Methodology

- Versioned benchmark suite (bench/) covers: RT-1 decode dispatch, RT-2 photonic actuation, RT-3 calibration sweep, contract satisfaction under churn, adaptation rollback latency, degradation-ladder transition correctness.
- Regression gates: any merge that degrades a benchmark beyond its tolerance band fails CI.
- Reporting: every release publishes a SLO report card (per §6 metrics of the Smart Connectivity/Adaptability spec) alongside the conformance export.
- Reproducibility: benchmark runs are containerized with pinned simulator tier and scenario corpus hash.

---

## 9. Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | Digital twin predictions too coarse → unsafe adaptation | Med | High | Confidence bounds mandatory; abandon-if-uncertain; ADVISORY fallback | AIL lead |
| R2 | RT interference from adaptation analytics | Med | High | Dual-path telemetry; formal interference bound; AIL isolated to non-RT cores | Kernel lead |
| R3 | QEC decoder ABI fragmentation across vendors | High | Med | Versioned ABI spec early; plugin adapters | QEC lead |
| R4 | Photonic IR dialect divergence from community | Med | Med | Engage MLIR photonic community; keep dialect thin | Compiler lead |
| R5 | Hardware access slips past M8 | Med | High | Cloud QPU path; vendor LOIs; simulator carries program | Program mgmt |
| R6 | Trust-score model over-constrains legitimate peers | Med | Med | Vector/per-dimension trust option; tenant-tunable thresholds | SCF lead |
| R7 | QMMU epoch granularity mis-set | Med | High | Measurement-driven decision on real surface-code hardware (M8) | Mem lead |
| R8 | Formal models lag implementation | High | Med | Invariants specified at M0; models updated per milestone gate | Verification lead |
| R9 | Multi-tenant learning governance disputes | Low | Med | Policy deferred to deployment profile; platform-owned default | Governance |

Register discipline: each milestone gate records realized vs predicted risk; unresolved high-impact risks block the next gate.

---

## 10. Team Model and Effort

| Role | Focus | FTE (steady state) |
|---|---|---|
| Kernel lead + 2 engineers | Core, capabilities, scheduler | 3 |
| Memory/QMMU engineer | Domains, epochs, remap | 1 |
| CES/QEC engineers | Calibration service, decoder ABI, RT loop | 2 |
| SCF engineers | Intent, routing, trust, brokers | 2 |
| AIL engineers | Telemetry, supervisor, learning | 2 |
| Compiler engineers | Photonic dialect, QIR lowering | 2 |
| Simulator engineers | T0/T1/T2, twin | 2 |
| Verification/formal | TLA+, conformance suite, fault campaigns | 2 |
| HAL/backends | Photonic, quantum, cryo plugins | 2 |
| Program/security | Risk, governance, threat model | 1 |

Total ≈ 19 FTE steady state. Ramp: M0–M1 at ~8 FTE, M2–M4 at ~14, M5–M8 at ~19.

---

## 11. Governance and Release Cadence

- **RFC process:** architectural changes require an RFC merged before implementation; RFCs are versioned and reference ADRs.
- **Release cadence:** milestone-aligned (M-gates), plus patch releases for conformance fixes.
- **Versioning:** spec version (major.minor) and implementation version track independently; conformance exports bind both.
- **Open-source posture:** MIT for the kernel, runtime, tools and examples (per README); vendor backend plugins may be separately licensed under a defined plugin exception.
- **Security disclosure:** private channel with 90-day coordinated disclosure; attestation and capability issues treated as critical.

---

## 12. Open Questions for the Next Document

1. **Threat model formalization:** the current security model needs a full adversary catalogue (capability confusion, side-channel on syndrome streams, ledger tampering) — a dedicated Threat Model & Security Architecture document is the natural successor.
2. **TSI Reference Manual:** normative struct definitions, error-code tables, and ABI versioning policy.
3. **QEC Decoder Plugin ABI:** versioned ABI spec is a blocking dependency for R3.
4. **Twin confidence semantics:** how confidence bounds translate into abandon-vs-commit thresholds.
5. **Multi-tenant adaptation authority:** default policy for who may authorize AUTO_FULL actions.

---

## 13. Summary

TriLux's architecture and adaptability design are now backed by an execution plan that is sim-first (T0/T1/T2 carry the program), formally anchored (four non-negotiable invariants model-checked), conformance-gated (profiles + vector sets + certification export), and hardware-validated (T3 campaigns at M8). The plan's central bet is deliberate: correctness, timing, and adaptability are proven in simulation against a versioned scenario corpus before silicon, so that hardware bring-up validates a known-good system rather than discovering a new one.

---

*TriLux OS — One fabric. Three intelligences. Light speed. Every link negotiates itself; every subsystem knows when to change; every change is proven before it commits.*
