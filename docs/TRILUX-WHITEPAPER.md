# TriLux OS — Whitepaper

## One Fabric. Three Intelligences. Light Speed.

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago — Founder, QUENNE Initiative**

---

## Abstract

Computing is fragmenting into three incompatible worlds. Classical processors execute instructions. Photonic processors move light through meshes to perform linear algebra at the speed of the medium itself. Quantum processors manipulate states that no classical machine can represent. Each world has grown its own programming model, its own runtime, and its own definition of what a computer is — and because no operating system treats all three as first-class citizens, every attempt to combine them is rebuilt, weaker, at the application layer.

TriLux OS is a converged operating system that unifies a Classical Control Plane (CCP), a Photonic Data Plane (PDP), and a Quantum Orchestration Plane (QOP) under a single kernel, a single capability-based system interface (the TSI), and a single governance model for connectivity and adaptation. This whitepaper states the problem — the heterogeneity gap — explains why the prevailing accelerator-centric model cannot close it, presents the TriLux design, and positions TriLux against the existing orchestration and compiler ecosystems.

---

## 1. The Heterogeneity Gap

The three computing paradigms differ not in degree but in kind:

| | Classical | Photonic | Quantum |
|---|---|---|---|
| State | Bits | Optical modes / amplitudes | Qubits, coherence-limited |
| Native operation | Instruction streams | Matrix–vector products, interference | Unitary circuits, measurement |
| Dominant timescale | ns–ms scheduling | ps–ns propagation; µs reconfiguration | ns syndrome cycles; µs–ms coherence |
| Failure character | Exceptions, crashes | Drift, loss, calibration decay | Decoherence, gate error, logical failure |
| Programming model | Threads, processes, IPC | Mesh configurations, WDM plans | Circuits, error-correction bindings |

No two rows of this table align. A classical scheduler knows nothing of coherence epochs. A photonic compiler knows nothing of deadlines. A quantum runtime knows nothing of capabilities or tenants. The result is the **heterogeneity gap**: three mature technologies that cannot become one system, because the layer whose historical job is exactly this unification — the operating system — has not claimed them.

Every integration attempted above the OS inherits the gap. Middleware can queue jobs for three kinds of hardware, but it cannot give a photonic mesh a deadline, a qubit a capability, or a calibration a contract — because those are kernel powers, and middleware does not have them.

---

## 2. Why the Accelerator Model Fails

The industry's default answer is the accelerator model: a classical host owns the system, and photonic or quantum hardware hangs off it as a peripheral, driven through a queue.

This model fails in four structural ways:

1. **No first-class scheduling.** A queued device has no deadlines, no admission control, and no interference model. Quantum error correction is a hard real-time loop; a queue cannot promise it anything.
2. **No unified memory semantics.** Each accelerator invents its own buffers and copies. There is no shared notion of a memory domain, no virtualization of scarce physical resources (qubits, wavelength slots), and no protection between tenants.
3. **No unified security.** The host's capability and audit model stops at the device boundary. Who authorized that pulse sequence? Which calibration was in force for that result? The accelerator model cannot answer, because it never asks.
4. **Reinvention at every layer.** Denied kernel services, each framework rebuilds fragments of an operating system — schedulers, resource managers, access control — each weaker, each incompatible with the next. The gap is not closed; it is photocopied.

The accelerator model made sense when accelerators were optional. For systems whose purpose *is* the combination — hybrid solvers, photonic interconnect fabrics, fault-tolerant quantum machines — the peripheral is the point, and the model inverts.

---

## 3. The TriLux Thesis

**Convergence is an operating-system problem, and it must be solved at the kernel.**

TriLux treats the photonic mesh and the quantum processor the way a classical OS treats a CPU: as computational citizens with contracts, capabilities, deadlines, and accountability.

- **Three planes, one kernel.** The CCP runs the trusted core. The PDP and QOP are planes — first-class participants in scheduling, memory, and error semantics — not devices behind a driver queue.
- **One interface.** The TriLux System Interface (TSI) is capability-based and handle-oriented across all three planes. User space expresses intent; the kernel owns the fabric.
- **Two timescales, never confused.** Nanosecond and microsecond loops run on precomputed artifacts along a fast path that never allocates and never blocks. All deliberation — placement, calibration planning, adaptation — happens on the slow path, at millisecond scale or slower.
- **Governance for autonomy.** A Smart Connectivity Fabric (SCF) makes every connection an intent-driven, attested, QoS-contracted object. An Adaptive Intelligence Layer (AIL) lets the system reconfigure itself — but only under Adaptation Contracts with objectives, bounds, verification, and rollback. Autonomy is a governed privilege, not an emergent behavior.

---

## 4. Architecture in Brief

| Subsystem | Role |
|---|---|
| Converged kernel | Capability system, handle table, append-only audit ledger, two-timescale scheduler, memory domains |
| QMMU | Virtual-to-physical qubit mapping with coherence epochs; remapping under capability, with state-preservation or audited reset |
| CES | Calibration & Error Subsystem — owns photonic calibration state, issues epoch-bound calibration tokens |
| QEC subsystem | Syndrome ingest and correction under declared decoder latency budgets; decoder plugins behind a versioned ABI |
| SCF | Smart Connectivity Fabric — intent compilation (CIR), discovery, adaptive routing, trust broker |
| AIL | Adaptive Intelligence Layer — telemetry, Adaptation Contracts, verify-before-commit supervisor, advisory-only learning |
| HAL | Per-plane hardware abstraction, including a Cryo HAL with thermal-budget admission |
| Isolation | Plane quiescence and a five-level degradation ladder (L0–L4); fail-stop per operation, never per system |

The full normative detail lives in the specification series: the Architecture Specification (TRILUX-TS-001), the Smart Connectivity & Adaptability design (TRILUX-TS-002), the Engineering Execution Plan (TRILUX-EP-001), the Threat Model & Security Architecture (TRILUX-TS-003), and the TSI Reference Manual (TRILUX-TS-004).

---

## 5. Positioning

TriLux does not compete with the quantum orchestration and photonic compiler ecosystems. It sits beneath them — and its claim is that their hardest problems are symptoms of the missing layer it provides.

| System / family | Layer | What it does well | What it cannot do (no kernel) |
|---|---|---|---|
| Q-IRIS | Quantum runtime / orchestration | Hybrid quantum–classical workflow execution | Enforce cross-substrate deadlines, capabilities, or tenant isolation |
| QAL | Quantum abstraction layer | Hardware-agnostic quantum programming | Own memory domains, calibration state, or real-time admission |
| MQSS | Quantum software stack | End-to-end quantum compilation and execution stack | Govern photonic resources or classical RT contracts in the same fabric |
| Qonductor | Orchestration | Scheduling of quantum jobs across backends | Guarantee the QEC loop's latency budget against competing load |
| Photonic compiler ecosystem (MLIR dialects, mesh compilers) | Compilation | Lowering programs to mesh configurations | Enforce calibration freshness at actuation time, or revoke a stale configuration |

The pattern is uniform: each system is excellent at its layer, and each must assume — or approximate — the services an OS would provide: scheduling with guarantees, memory with protection, identity with attestation, change with contracts. TriLux's position is that these are not features to be approximated per-framework. They are the definition of the layer below, and building that layer once, correctly, is the contribution.

Where those systems end, TriLux begins: a QIR circuit, a photonic IR program, and a classical task graph enter through one interface, are scheduled against one interference model, execute under one capability and audit regime, and adapt under one contract system.

---

## 6. The Five Commitments

1. **Convergence at the kernel, not above it.** Planes, not peripherals.
2. **Two timescales, never confused.** The fast path never waits on the slow path.
3. **Nothing is trusted that was not first attested.** Discovery is not trust; attestation is continuous.
4. **Every change is a contract.** No adaptation and no connection without objective, bounds, verification, and rollback.
5. **Fail-stop per operation, never per system by accident.** Degradation is explicit, laddered, logged, and reversible.

---

## 7. The Program

TriLux is developed sim-first: a three-tier simulator (functional, timing, noise) and a bounded-time digital twin carry the program, and hardware bring-up validates a proven design rather than discovering one.

| Phase | Deliverable |
|---|---|
| v0.1 | Three-plane simulator; QIR ingestion; basic task routing |
| v0.3 | Real-time QEC loop in simulation; photonic calibration service |
| v0.5 | First hardware HAL plugins; cryo interface abstraction |
| v0.8 | Unified address space; fidelity/latency/energy-aware scheduling |
| v1.0 | Converged production kernel; fault isolation; multi-tenancy |

Conformance is profile-based (CCP-BASIC through ADAPTIVITY-LEARN, with SECURITY-CORE as a prerequisite for every higher claim), and four invariants — scheduler admission, QMMU remap, adaptation commit/rollback, capability propagation — are model-checked, not merely tested.

---

## 8. Honest Limits

A design that hides its edges cannot be trusted at its center. TriLux names its residual risks: die-level physical attacks are a vendor responsibility the OS can only detect; sub-threshold optical crosstalk and thermal side-channel bandwidth are bounded by policy, not eliminated; the post-quantum transition is managed by mandating hybrid signatures from v1.0; and five questions — decoder-plugin isolation, trust-score representation, multi-tenant adaptation authority, syndrome-metadata scope, and twin confidence semantics — are carried openly into the next revision. They are not gaps in the design. They are where its next version will be written.

---

## 9. Conclusion

For seventy years, the operating system has been the layer that turns raw hardware into a trustworthy machine. Photonic and quantum computing are crossing the threshold where they stop being experiments and must become infrastructure — and infrastructure is exactly what an operating system makes.

TriLux is the argument, made concrete, that light and quantum states deserve the same citizenship as instructions: scheduled, protected, attested, adapted, and accountable. The specification series is complete enough to build, specific enough to verify, and honest enough to know its own edges.

What remains is the work.

---

*TriLux OS — One fabric. Three intelligences. Light speed.*
