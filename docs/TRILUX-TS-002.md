# TriLux OS — Smart Connectivity & Smart Adaptability

## Design Specification

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Design intent:** Elevate TriLux from a converged three-plane OS (binary/photonic/quantum) into an OS that is intrinsically connective (every resource discovers, negotiates, and maintains its own high-quality links) and intrinsically adaptive (every subsystem continuously senses, decides, and reconfigures within verified safety bounds). Connectivity and adaptability are not features bolted onto the kernel — they are the organizing principles of the resource fabric.

Companion to [TRILUX-TS-001](TRILUX-TS-001.md) (Comprehensive Architecture Specification).

---

## 1. Design Pillars

### Pillar A — Smart Connectivity (SC)

The system treats a connection as a first-class, policy-governed, observable object rather than an implicit side effect of a driver. Connections span:

- Intra-plane (CCP↔CCP IPC, PDP mesh-internal WDM routes, QOP syndrome paths)
- Cross-plane (CCP↔PDP command/completion, CCP↔QOP circuit/syndrome doorbells, CES↔PDP actuation feedback)
- Inter-node (optical chip-to-chip, quantum repeater links, classical control networks)
- Inter-domain (edge ↔ datacenter ↔ cloud quantum backends)

Smartness means: intent-based setup, self-discovery, adaptive routing, QoS contracts with admission control, zero-trust peering, and live re-optimization.

### Pillar B — Smart Adaptability (SA)

The system continuously senses its physical and workload context, decides reconfigurations against declared objectives, acts within verified guardrails, and learns from outcomes. Adaptability spans:

- Photonic adaptation (calibration, mesh re-tiling, wavelength re-planning)
- Quantum adaptation (QEC decoder selection, code-family switching, qubit remapping, mitigation strategy)
- Classical adaptation (RT capacity repartitioning, placement migration)
- Connectivity adaptation (route failover, bandwidth reshaping, trust re-evaluation)

### Non-negotiable invariants

1. **No adaptation without a contract.** Every autonomous change is executed under an Adaptation Contract (objective, bounds, verification predicate, rollback plan).
2. **No connection without a capability.** Every link is capability-bound and attested; a discovered peer is not a trusted peer.
3. **Fast path never waits on the slow path.** Sensing and adaptation analytics run off the RT path; RT decisions consume only pre-computed, bounded artifacts.
4. **Fail-stop per operation, not per system.** (Inherited from the base TriLux spec.)

---

## 2. High-Level Architecture

Two new cross-cutting subsystems wrap the existing three planes:

```
┌───────────────────────────────────────────────────────────────────────┐
│                         TriLux User Space                             │
│   (task graphs · photonic DSL · QIR · connectivity intents)           │
└───────────────────────────────────────────────────────────────────────┘
                 │ TSI (incl. tsi_conn_* and tsi_adapt_*)
┌───────────────────────────────────────────────────────────────────────┐
│                       TriLux Converged Kernel                         │
│  ┌──────────────────────┐        ┌───────────────────────────────┐    │
│  │ Smart Connectivity   │◄──────►│ Adaptive Intelligence Layer   │    │
│  │ Fabric (SCF)         │  tele  │ (AIL)                         │    │
│  │  • Intent Manager    │  metry │  • Context Sensing            │    │
│  │  • Route/Topology    │        │  • Policy & Objective Engine  │    │
│  │  • QoS Admission     │        │  • Adaptation Supervisor      │    │
│  │  • Trust Broker      │        │  • Learning Services          │    │
│  └──────────┬───────────┘        └──────────────┬────────────────┘    │
│             │                                   │                     │
│  ┌──────────┴───────────────────────────────────┴──────────────────┐  │
│  │        Telemetry Bus (dual-path: RT counters + analytics)      │  │
│  └──────────┬───────────────────┬───────────────────┬────────────┘  │
└─────────────┼───────────────────┼───────────────────┼───────────────┘
        ┌─────▼─────┐       ┌─────▼─────┐       ┌─────▼─────┐
        │    CCP    │       │    PDP    │       │    QOP    │
        │ (binary)  │       │(photonic) │       │ (quantum) │
        └───────────┘       └───────────┘       └───────────┘
              │                   │                   │
        ┌─────▼───────────────────▼───────────────────▼─────┐
        │        Physical Links: optical NoC, cryo links,   │
        │        inter-node optical, classical control nets │
        └───────────────────────────────────────────────────┘
```

The SCF owns how things talk. The AIL owns how things change. The Telemetry Bus is the shared sensing substrate with a hard split between RT-safe counters and best-effort analytics.

---

## 3. Smart Connectivity Fabric (SCF)

### 3.1 Connectivity Intent Record (CIR)

Users and system services express what a connection must achieve, not how to build it.

```
ConnectivityIntent {
  endpoints:   [cap_handle_a, cap_handle_b]        # capability-bound, never raw IDs
  class:       CONTROL | BULK | SYNDROME | CALIBRATION_FB | INTER_NODE | QUANTUM_LINK
  objectives:  { max_latency, min_bandwidth, max_jitter, min_fidelity, max_energy_per_bit }
  resilience:  { required_disjoint_paths, max_failover_ms }
  trust:       { min_attestation_level, tenant_isolation_domain }
  lifetime:    ONESHOT | TASK_SCOPED | PERSISTENT
}
```

The Intent Manager compiles a CIR into a Connection Contract: a concrete route + QoS reservation + trust binding + monitoring hooks. Contracts are the unit of admission, observability, and billing (in multi-tenant deployments).

### 3.2 Topology Discovery and the Fabric Model

- Active discovery at boot and on link events; passive inference thereafter from telemetry.
- Maintains a live fabric graph (nodes = ports/planes/backends, edges = links with measured latency, bandwidth, jitter, loss, and optical attributes such as wavelength availability and polarization mode).
- Maintains a digital twin of the fabric used by the AIL to evaluate adaptation plans before committing them (§4.4). The twin is a coarse analytical model, not a simulator of record — its role is bounded prediction, not fidelity.

### 3.3 Adaptive Routing

Routing is class-aware and objective-driven:

| Class | Primary objective | Mechanism |
|---|---|---|
| CONTROL | Deterministic latency | Precomputed static routes + RT-safe failover table |
| BULK | Throughput / energy | WDM-aware load-balanced routing; wavelength re-planning |
| SYNDROME | Bounded latency, lossless | Dedicated queues, priority ECN, drop-free backpressure |
| CALIBRATION_FB | Low jitter | Reserved micro-slices; jitter-aware scheduling |
| QUANTUM_LINK | Fidelity + entanglement rate | Fidelity-aware path selection, purification scheduling |

Routing tables for RT classes are precomputed and versioned; the fast path performs a table lookup, never a computation. Slow-path re-optimization produces a new table version that is swapped atomically under an Adaptation Contract.

### 3.4 QoS Admission and Connection Lifecycle

States: DISCOVERED → NEGOTIATED → RESERVED → ACTIVE → DEGRADED → TEARING_DOWN → CLOSED.

- Negotiation matches CIR objectives against measured capacity and existing reservations. Failure returns an explicit TRILUX_CONN_UNSATISFIABLE with a reason vector (which objective failed and by how much) — never a silent downgrade.
- Reservation is enforced by the relevant plane (PDP WDM slot reservation, QOP syndrome queue reservation, classical buffer reservation).
- DEGRADED is a first-class state: a contract may continue with a recorded objective violation under a tenant-declared degradation tolerance, or be failed fast. The choice is policy, not implementation accident.

### 3.5 Zero-Trust Peering and the Trust Broker

- Every peer presents attestation evidence (CCP services, PDP firmware, QOP controllers, inter-node peers) scoped to the trust level the CIR requires.
- The Trust Broker maintains a trust score per peer (attestation freshness, historical fault rate, anomaly signals from AIL). Connections to low-score peers require elevated capability and are logged to the authority ledger.
- Continuous re-evaluation: an ACTIVE contract is re-checked at a configured cadence; trust decay below the CIR threshold triggers DEGRADED or teardown. Connectivity is thus continuously authenticated, not authenticated once at setup.

### 3.6 Cross-Plane Brokers

Dedicated brokers implement the three hard cross-plane links:

- **CCP↔PDP broker:** command/completion rings + calibration-token validation + actuation ACK path (RT-2 bound).
- **CCP↔QOP broker:** circuit binaries, syndrome streams, decoder-feedback doorbell (RT-1 bound).
- **CES↔PDP broker:** calibration sweeps and health events; carries the token epoch that gates all photonic programming.

Brokers are the only authorized crossing points; direct plane-to-plane endpoints are prohibited by the capability model.

---

## 4. Adaptive Intelligence Layer (AIL)

### 4.1 Adaptation Loops (MAPE-K, per plane + global)

Each plane hosts a local loop; a global loop arbitrates when local adaptations contend.

| Loop | Monitor | Analyze | Plan | Execute |
|---|---|---|---|---|
| Photonic | Mesh drift, token epochs, actuation latency, WDM occupancy | Drift model, capacity headroom | Re-sweep regions, re-tile, re-plan wavelengths | CES sweeps, HAL actuation, token issuance |
| Quantum | Syndrome rates, decoder latency, coherence budget burn, mitigation efficacy | Decoder/code trade-off model, budget projection | Switch decoder, rebind QEC, remap qubits, adjust mitigation | QEC rebind, QMMU remap, circuit re-lowering |
| Classical | RT deadline misses, core utilization, queue depth | Schedulability + interference analysis | Repartition RT cores, migrate tasks | Admission changes, migration |
| Connectivity | Latency/jitter/loss per contract, route health | Path-quality model | Failover, re-route, bandwidth reshape | Atomic route-table swap, reservation update |
| Global | Cross-loop contention, SLO burn rates, tenant fairness | Multi-objective optimizer over twin | Composite plan with ordering constraints | Sequenced execution under contracts |

### 4.2 Context Sensing: the Telemetry Bus

Dual-path by design:

- **RT path (bounded, allocation-free):** fixed-size ring buffers of pre-declared counters — deadline jitter, decoder latency, syndrome backlog, calibration drift, link RTT — readable by RT tasks in constant time. No dynamic memory, no locks on the fast path.
- **Analytics path (best-effort):** high-cardinality events, traces, and optical health histograms shipped to the AIL's feature store. Backpressure here can never stall the RT path.

Sensing taxonomy: physical (thermal, drift, coherence, optical power), performance (latency, throughput, utilization), reliability (fault rates, attestation freshness), workload (task-graph shape, arrival burstiness), economic (energy/bit, cost per shot — for multi-tenant scheduling).

### 4.3 Policy and Objective Engine

Objectives are declared as Adaptation Contracts:

```
AdaptationContract {
  scope:        PLANE(photonic|quantum|classical) | CONNECTIVITY | GLOBAL
  objective:    minimize(latency|energy|cost) s.t. (fidelity ≥ F, jitter ≤ J, ...)
  bounds:       { max_change_rate, max_blast_radius, allowed_actions[] }
  verify:       predicate over digital-twin prediction + post-commit SLO probe
  rollback:     snapshot_ref + max_rollback_ms
  authority:    which capability/tenant may authorize this class of change
}
```

Bounded autonomy ladder: ADVISORY (propose only) → SEMI_AUTO (propose, human/tenant approve) → AUTO_LOW_RISK (calibration refresh, decoder rebind within budget) → AUTO_FULL (routing, migration) — per scope, never global by default.

### 4.4 Adaptation Supervisor: Verify-Before-Commit

Every autonomous action follows a fixed pipeline:

1. Predict on the digital twin (bounded-time model evaluation; prediction carries a confidence bound).
2. Verify against the contract's predicate and against global invariants (no RT contract violation, no trust downgrade, no thermal-budget breach).
3. Stage the change (new route table version, new calibration token epoch, new QEC binding).
4. Commit atomically at a declared safe point (period boundary, syndrome-cycle boundary, program completion).
5. Probe post-commit SLOs for a bounded observation window.
6. Rollback automatically if the probe violates the contract; otherwise learn (update models, adjust priors).

If any stage exceeds its time budget, the action is abandoned, not forced — adaptability must never become a source of unbounded latency.

### 4.5 Learning Services

- **Calibration learning:** drift predictors per MZI region; schedule sweeps proactively instead of reactively. (Anchors: automated MZI setting has shown 7–8 bits of resolution without prior calibration; self-adaptive calibration of a 256-MZI 8×8 switch reported sub-20-second full-switch calibration — predictors should aim to beat reactive sweep cost.)
- **QEC learning:** decoder selection and parameter tuning per code family and measured noise profile; the QEC subsystem's stable syndrome-in/correction-out interface is the learning action surface.
- **Placement learning:** task-graph → plane placement policy refinement from observed completion time and fidelity.
- **Connectivity learning:** route-quality prediction to pre-warm failover tables.

Learning safety: models are advisory to the Adaptation Supervisor, never direct actuators. Model updates are themselves Adaptation Contracts with rollback. Drift detection (prediction error exceeding a bound) demotes the model to advisory-only until retrained.

### 4.6 Adaptation Timescales

| Timescale | Adaptation | Owner |
|---|---|---|
| ns–µs | RT failover table lookup, QEC correction application | Fast path (precomputed) |
| µs–ms | Decoder rebind, syndrome-window adjustment, calibration micro-sweep | Quantum/Photonic loops |
| ms–s | Route re-optimization, mesh re-tiling, RT core repartitioning, task migration | Local loops |
| s–min | QEC code-family switch, wavelength plan change, policy retune | Global loop |
| min–hr | Learning model update, trust-score recalibration, capacity re-planning | AIL offline |

The table makes the key design constraint explicit: only precomputed artifacts may act at ns–µs; everything computed lives at ms or slower.

---

## 5. TSI Extensions

| Call | Semantics |
|---|---|
| tsi_conn_open(intent) → conn_handle | Compile CIR, negotiate, reserve; returns contract or explicit unsatisfiable reason |
| tsi_conn_renegotiate(conn, intent_delta) | In-place objective change with admission check |
| tsi_conn_status(conn) → {state, objectives_met, degradation} | Live contract observability |
| tsi_conn_close(conn) | Graceful teardown with drain |
| tsi_adapt_contract_create(scope, objective, bounds, verify, rollback) → contract_handle | Register an adaptation contract |
| tsi_adapt_propose(contract, action) → proposal_id | Submit a candidate adaptation (advisory/semi-auto modes) |
| tsi_adapt_commit(proposal_id) | Execute the verify-before-commit pipeline |
| tsi_adapt_observe(scope) → feature_view | Read the analytics-path feature view (never RT-safe) |
| tsi_telemetry_rt_read(counter_set) → snapshot | Bounded, allocation-free RT counter read |
| tsi_trust_query(peer) → trust_view | Current trust score + attestation freshness |
| tsi_twin_predict(action) → prediction + confidence | Bounded-time digital-twin evaluation for planning |

All extension calls follow the base spec's capability, error-severity, and audit-ledger rules.

---

## 6. Metrics and SLOs

| Dimension | Metric | Target class |
|---|---|---|
| Connectivity | Contract satisfaction rate | ≥ 99.9% for ACTIVE CONTROL/SYNDROME contracts |
| Connectivity | Failover time | ≤ declared max_failover_ms (RT classes: table-swap only) |
| Connectivity | Trust re-evaluation coverage | 100% of ACTIVE contracts within cadence |
| Adaptability | Adaptation success rate (probe-pass) | ≥ 99% for AUTO_LOW_RISK actions |
| Adaptability | Rollback latency | ≤ contract max_rollback_ms |
| Adaptability | RT interference from adaptation | 0 deadline misses attributable to AIL |
| Adaptability | Prediction error vs. realized outcome | Within declared confidence bound; else model demoted |
| System | Degradation-ladder activations | Monotone, logged, tenant-visible |

---

## 7. Failure Semantics and the Degradation Ladder

Connectivity and adaptability failures are handled by a declared ladder, so behavior is predictable rather than emergent:

| Level | State | Connectivity behavior | Adaptability behavior |
|---|---|---|---|
| L0 | Nominal | All contracts ACTIVE | All loops AUTO as authorized |
| L1 | Stressed | Non-critical contracts may enter DEGRADED | Adaptation rate limited; low-risk only |
| L2 | Degraded | Failover-only; no new PERSISTENT contracts | AIL frozen to ADVISORY; committed state held |
| L3 | Isolated plane | Broker-mediated minimal links only | No autonomous change; manual/tenant authorization |
| L4 | Safe mode | Only control + attestation links | Adaptability disabled; snapshot preserved |

Transitions are authorized, logged, and reversible; escalation requires either a confirmed fault or a verified SLO burn-rate breach, and de-escalation requires a sustained probe-pass window.

---

## 8. Deployment Profiles

| Profile | Connectivity emphasis | Adaptability emphasis |
|---|---|---|
| Edge/embedded | Short-reach optical + classical control; quantum rarely local | Low-power calibration and decoder tuning; strict bounded autonomy |
| Datacenter node | Optical NoC, cross-plane brokers, inter-node optical | Full three-plane loops; multi-tenant Pareto adaptation |
| Hybrid/cloud-linked | Inter-domain quantum links, zero-trust peering, trust decay | Cross-domain placement; cost-aware objectives; twin-aided planning |

The architecture is deliberately profile-parametric: a CCP+PDP system is conforming, as is CCP+QOP, as is the full three-plane system — connectivity and adaptability contracts degrade gracefully with the planes present.

---

## 9. Roadmap

| Phase | Connectivity | Adaptability |
|---|---|---|
| v0.2 | CIR + Intent Manager + static routing; fabric graph | Telemetry bus (RT counters only); ADVISORY loops |
| v0.4 | QoS admission, connection lifecycle, cross-plane brokers | Adaptation Contracts + verify-before-commit (photonic + classical) |
| v0.6 | Adaptive routing, trust broker, inter-node links | QEC decoder rebind, QMMU remap under contracts; digital twin v1 |
| v0.8 | WDM re-planning, quantum-link fidelity routing | Learning services (calibration, placement); bounded autonomy ladder |
| v1.0 | Full zero-trust continuous peering, multi-domain | Global multi-objective loop; degradation ladder; model-drift governance |

---

## 10. Open Questions

1. **Twin fidelity vs. planning latency:** how coarse can the fabric/plane twin be before adaptation predictions become unsafe? Needs measurement against real optical and QPU dynamics.
2. **Trust-score semantics:** should trust be a scalar, a vector per attestation dimension, or a capability-scoped lattice? Scalar is simple but may over-constrain fine-grained policies.
3. **Cross-loop contention arbitration:** the global loop's multi-objective optimizer is the hardest correctness surface; formalizing its interference bounds with RT contracts remains open.
4. **Learning governance:** who owns model rollback authority in multi-tenant deployments — the platform, the tenant, or a quorum? This is as much a policy question as a technical one.
5. **Inter-domain quantum-link contracts:** entanglement fidelity and rate are stochastic in ways classical QoS is not; the contract algebra may need probabilistic objectives with explicit confidence levels.

---

*TriLux OS — One fabric. Three intelligences. Light speed. Now: every link negotiates itself, and every subsystem knows when to change.*
