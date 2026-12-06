# TriLux OS — Comprehensive Architecture Specification

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Status:** Normative architecture specification. This document defines the externally visible interfaces, internal subsystem contracts, and quantitative guarantees of the TriLux converged operating system.

---

## 1. Scope and Conformance

This specification defines the architecture of TriLux OS, a converged operating system for systems comprising a Classical Control Plane (CCP), a Photonic Data Plane (PDP), and a Quantum Orchestration Plane (QOP). It covers the system call interface, inter-plane communication, scheduling semantics, memory management, hardware abstraction, compilation and runtime contracts, security model, fault isolation, and real-time guarantees.

Conformance classes: A conforming TriLux implementation MUST provide the TriLux System Interface (TSI) as specified in §2, MUST honor the scheduling semantics of §4, and MUST meet the real-time bounds of §10 for the resource classes it claims to support. An implementation MAY omit an entire plane (e.g., a CCP-only or CCP+PDP system) provided it returns TRILUX_ENOPLANE for operations targeting absent planes and accurately reports its capability vector via tsi_capability_query.

## 2. System Call Interface (TSI)

The TSI is the sole kernel entry point for user space. It follows a capability-based, object-handle model. All TSI calls operate on handles previously obtained via tsi_open or tsi_create; raw numeric identifiers confer no authority.

### 2.1 Core TSI Surface

| Call | Signature (conceptual) | Semantics |
|---|---|---|
| tsi_task_create | (plane_hint, entry, args, flags) → task_handle | Creates a schedulable task with an optional plane affinity hint (CCP, PDP, QOP, AUTO) |
| tsi_task_submit | (task_handle, deps[], deadline) → submission_id | Submits a task with explicit data dependencies and an optional absolute deadline |
| tsi_mem_alloc | (domain, size, alignment, flags) → mem_handle | Allocates memory in a specified domain (CLASSICAL, PHOTONIC_BUFFER, QUBIT_VIRTUAL) |
| tsi_photonic_program | (mesh_handle, ir_buffer) → completion | Loads and actuates a photonic mesh configuration from a validated IR |
| tsi_quantum_submit | (circuit_handle, qec_policy, shots) → result_queue | Submits a quantum circuit with a QEC policy binding |
| tsi_rt_attach | (task_handle, period, wcet_bound) → rt_contract | Admits a task into a real-time class with a period and worst-case execution-time bound |
| tsi_capability_query | (handle, rights[]) → bool | Checks whether a handle possesses a set of rights |
| tsi_attest | (component_handle, nonce) → evidence | Requests attestation evidence for a component (CCP service, PDP firmware, QOP controller) |

Rationale: The TSI deliberately does not expose device-register semantics. Photonic actuation occurs through tsi_photonic_program after IR validation, and quantum execution through tsi_quantum_submit after circuit validation and QEC-policy binding. This preserves the kernel's ability to enforce calibration freshness, real-time admission, and fault isolation.

### 2.2 Plane-Specific Extension Calls

- **tsi_photonic_calibrate**(mesh_handle, regions[], policy) → calibration_token requests a calibration sweep over specified MZI regions. The returned token is required for subsequent tsi_photonic_program calls targeting those regions until the token expires or is invalidated by the Calibration & Error Subsystem (CES).
- **tsi_quantum_qec_bind**(circuit_handle, code_family, decoder_id, latency_budget) → qec_binding binds a decoder implementation and a hard latency budget to a circuit. The QOP MUST reject submissions whose decoder cannot meet the declared budget.
- **tsi_qmmu_map**(virtual_qubit_range, physical_pool, flags) → mapping_handle and **tsi_qmmu_swap**(mapping_handle, direction) expose virtual-to-physical qubit remapping for context switches and live migration.

### 2.3 Error Semantics

TSI calls return a trilux_status_t. Errors are classified into three severities: transient (TRILUX_EAGAIN, TRILUX_EBUSY), contract violation (TRILUX_EDEADLINE, TRILUX_ECALIBRATION_STALE, TRILUX_EQEC_BUDGET), and integrity (TRILUX_EATTEST, TRILUX_EISOLATED, TRILUX_EPLANE_FAULT). Integrity errors MUST trigger an audit-ledger entry and, depending on the fault-isolation policy of §9, MAY trigger quiescence of the affected plane.

### 2.4 Inter-Process Communication (IPC)

TriLux IPC is capability-checked and supports three transport classes:

1. **Classical IPC (CCP↔CCP):** synchronous endpoint pairs and asynchronous shared-memory rings, with copy avoidance for large classical buffers.
2. **Photonic-adjacent IPC (CCP↔PDP):** command/completion rings mapped into photonic buffer regions; completion signals are delivered via the CCP interrupt path to respect the PDP's lack of general-purpose interrupt handling.
3. **Quantum-adjacent IPC (CCP↔QOP):** shared-memory queues for circuit binaries and syndrome streams, paired with a low-latency doorbell path for time-critical QEC feedback.

Cross-plane IPC endpoints require explicit capability grants. A capability MAY be granted with rights attenuated to a specific operation set (e.g., IPC_SEND without IPC_RECV), and grants are recorded in the authority ledger. This design mirrors capability-based microkernel practice, where capless or right-deficient callers are denied with an explicit error rather than silently degraded.

## 3. Three-Plane Execution Model

### 3.1 Plane Roles and Contracts

| Plane | Resource class | Contract |
|---|---|---|
| CCP | Binary cores, RT cores, cryo-control interfaces | Provides supervisor services, attestation root, and all hard real-time control loops (QEC decoding, photonic calibration) |
| PDP | MZI meshes, WDM fabrics, photonic buffers | Provides programmable analog tensor operations and optical routing; accepts configurations only with a valid calibration token |
| QOP | QPU(s), cryogenic control electronics, syndrome ingest | Provides quantum circuit execution with a bound QEC policy; returns results and, optionally, per-shot syndrome metadata |

The CCP is the supervisor plane. It is the only plane permitted to run privileged kernel services and to admit real-time contracts. The PDP and QOP are managed planes: they execute work admitted by the CCP and report completions and faults through the IPC mechanisms of §2.4.

### 3.2 Data-Flow Model

Hybrid workloads are expressed as task graphs with explicit edges representing data dependencies and synchronization constraints. The runtime maps graph nodes to planes according to annotation, affinity hints, and the scheduler's current fidelity/latency/energy policy. This model is consistent with task-based hybrid runtimes that expose quantum kernels as schedulable tasks alongside classical and GPU work, enabling concurrent execution of classical computations and quantum sub-programs on the same node.

Critically, TriLux extends the task graph abstraction to photonic tensor operations: a GEMM node MAY be placed on the PDP, and the scheduler MUST account for the photonic configuration cost (programming and calibration validation) in placement decisions, not merely the optical compute time.

## 4. Scheduler Architecture

### 4.1 Two-Timescale Scheduling

The scheduler operates in two coupled tiers:

- **Fast path (nanosecond–microsecond):** schedules control-loop tasks on dedicated RT cores, photonic mesh actuation, and QEC decoder invocations. The fast path is non-preemptive except at explicitly declared preemption points; it has a bounded dispatch latency and MUST NOT allocate memory or block on classical I/O.
- **Slow path (microsecond–millisecond):** schedules user task-graph nodes, circuit batches, and photonic workload groups. The slow path MAY preempt, migrate, and admit new tasks, but any admission decision that could violate an existing RT contract must be rejected rather than allowed to degrade the contract.

The two-tier design is motivated by the physical timescales involved: photonic switching and control events operate in the nanosecond-to-sub-microsecond range, while quantum coherence and syndrome cycles demand feedback decisions at microsecond-scale deadlines. A single monolithic scheduler cannot simultaneously satisfy both without either overscheduling the quantum control path or underutilizing the photonic data path.

### 4.2 Placement Policy Interface

The scheduler exposes a pluggable placement policy selected per workload class:

| Policy | Objective | Typical use |
|---|---|---|
| LATENCY | Minimize end-to-end completion time | Interactive hybrid circuits, QEC-in-the-loop |
| FIDELITY | Maximize output fidelity subject to deadline | NISQ experiments, error-mitigated workloads |
| ENERGY | Minimize joules per completed task | Throughput-oriented photonic inference |
| PARETO | Expose a Pareto frontier of latency/fidelity/energy | Multi-tenant environments |

Policies are selected via tsi_task_create flags and MAY be overridden by a tenant-level default. The scheduler MUST log the policy in effect for every placement decision to the audit ledger.

### 4.3 Real-Time Admission Control

Admission of an RT task (tsi_rt_attach) requires a wcet_bound and a period. The scheduler performs a schedulability test against the target RT core set. If the test fails, the call returns TRILUX_EDEADLINE. Admitted RT tasks cannot be preempted by non-RT work; any slow-path action that would perturb an RT task's timing budget is deferred until the current RT period completes.

## 5. Memory Management

### 5.1 Memory Domains

TriLux defines four allocation domains:

1. **Classical memory:** conventional physical/virtual memory for CCP tasks.
2. **Photonic buffer memory:** delay-line segments and WDM channel reservations managed by the Photonic Buffer Manager. Allocations are expressed in capacity units and wavelength slots, not bytes alone.
3. **Virtual qubit memory:** a virtualized address space over physical qubit pools, managed by the Quantum Memory Management Unit (QMMU).
4. **Shared control memory:** low-latency shared regions for syndrome streams, circuit binaries, and completion records between CCP and QOP.

### 5.2 Quantum Memory Management Unit (QMMU)

The QMMU provides virtual-to-physical qubit mapping with in-situ remapping. Mapping entries associate a virtual qubit range with a physical qubit pool and a coherence-validity epoch. The QMMU supports:

- **Context-switch remapping:** on a task switch, the QMMU updates virtual-to-physical mappings without requiring the full state to be swapped out, provided the new mapping preserves the virtual qubit identities required by the suspended program.
- **Coherence-epoch invalidation:** if a physical qubit's coherence budget expires, the QMMU marks the affected mappings invalid and signals the scheduler; dependent tasks are either migrated or failed with TRILUX_EDEADLINE.
- **Live migration:** mappings MAY be moved between physical pools while the virtual address space remains stable, enabling defragmentation and fault-driven relocation.

The QMMU is architecturally analogous to a cache-coherent memory management unit, holding a global view of physical qubit resources and allowing mapping changes in situ. However, unlike classical paging, QMMU mapping changes MUST respect coherence epochs and MUST be coordinated with the QEC subsystem: a remapping that crosses a syndrome-cycle boundary requires an explicit QEC policy transition.

### 5.3 Photonic Buffer Management

Photonic buffer allocation is reservation-based: a task reserves delay-line capacity and WDM slots for the duration of a photonic program. The manager MUST detect and reject overlapping reservations that would exceed mesh capacity, returning TRILUX_EBUSY. Reservations are released on program completion or on fault-isolation quiescence of the PDP.

## 6. Hardware Abstraction Layer (HAL)

### 6.1 HAL Structure

The HAL is split into three plane-specific sub-layers plus a cross-plane Cryo HAL:

- **Classical HAL:** device enumeration, interrupt abstraction, timers, and DMA for CCP tasks.
- **Photonic HAL:** translates validated photonic IR into mesh actuation primitives (phase-shifter settings, WDM wavelength assignments, detector readout windows). It enforces calibration-token validity and reports actuation acknowledgments to the CES.
- **Quantum HAL:** translates QIR-level operations into pulse sequences for the target QPU, manages syndrome ingest, and exposes a backend capability descriptor (qubit topology, native gate set, coherence budget, decoder support).
- **Cryo HAL:** virtualizes cryogenic control links (cryo-CMOS or SFQ), exposes heat-load budgets and wiring constraints, and performs admission control on pulse sequences that would exceed the declared thermal envelope. Cryogenic interface design is a recognized scaling bottleneck: managing thermal load between temperature stages and reducing inter-temperature bandwidth are critical constraints for large-scale quantum systems.

### 6.2 Backend Registration and Capability Descriptors

Every backend MUST register a capability descriptor before it can receive work. The descriptor includes at minimum: supported plane, instruction/IR version, timing model parameters, error-model parameters, and attestation endpoint. The scheduler MUST NOT place work on a backend whose descriptor is absent, expired, or un-attested.

## 7. Compilation and Runtime Contracts

### 7.1 Multi-Target IR

TriLux uses a layered IR strategy:

- **Top-level:** task graph IR with explicit dependencies and plane-affinity annotations.
- **Photonic IR:** an MLIR-based dialect capturing tensor operations, mesh topology constraints, calibration-aware tiling, and analog-noise annotations. This aligns with emerging photonic compilation practice that treats calibration state, signed bit slicing, and error-contract validation as first-class compiler concerns.
- **Quantum IR:** QIR, extended with TriLux-specific metadata for QEC binding, coherence budgeting, and decoder selection. QIR's LLVM-based foundation enables reuse of classical optimization infrastructure while preserving the distinction between quantum and classical instructions at execution time.

### 7.2 Lowering Contracts

The compiler MUST satisfy the following contracts:

1. **Photonic lowering:** a photonic program is valid only if every actuated MZI region carries a calibration token whose epoch is later than the last CES invalidation. The compiler emits a calibration_epoch_required attribute; the HAL rejects execution if the runtime token epoch does not satisfy it.
2. **Quantum lowering:** a QIR function lowered for QOP execution MUST carry a qec_binding that names a decoder implementation and a latency budget. The QOP rejects circuits without a binding unless the circuit is explicitly marked NISQ_RAW and the tenant has the corresponding capability.
3. **Cross-plane ordering:** the compiler emits dependency edges for every cross-plane data transfer; it MUST NOT reorder a quantum measurement ahead of a dependent classical branch or a photonic completion ahead of a dependent tensor read.

### 7.3 Runtime Execution Engine

The TriLux runtime executes task graphs and dispatches plane-specific work. For QIR payloads, the runtime provides an execution path compatible with QIR-EE-style interpretation and extension-point-based hardware dispatch, allowing the same QIR kernel to target simulators or physical QPUs without source modification. The runtime is responsible for enforcing the QEC binding, marshalling syndrome streams to the decoder, and returning results with provenance metadata sufficient for audit.

## 8. Calibration and Quantum Error Correction Subsystems

### 8.1 Calibration & Error Subsystem (CES)

The CES is a privileged RT service on the CCP. It maintains per-MZI calibration state, schedules calibration sweeps, and issues or invalidates calibration tokens. The CES MUST support both full-sweep calibration and incremental drift correction. Published photonic calibration results provide feasibility anchors: automated MZI setting has demonstrated 7–8 bits of output-power/phase resolution without prior calibration, while self-adaptive calibration of an 8×8 switch comprising 256 MZIs has reported a potential full-switch calibration speed under 20 seconds. TriLux does not mandate a specific calibration algorithm; it mandates that the CES declare its achievable resolution and sweep latency in its capability descriptor and that tsi_photonic_calibrate honor those declarations.

Calibration tokens carry an epoch and a scope. A token is valid only if (a) the epoch matches the current CES epoch for that scope and (b) the mesh has not reported a health event invalidating the scope. Health events include thermal excursions beyond a configured band, detected phase-shifter drift beyond a configured threshold, and PDE-reported actuation faults.

### 8.2 QEC Decoder Subsystem

The QEC subsystem provides a stable syndrome-in / correction-out interface. Decoder implementations are plugins selected per qec_binding. The subsystem MUST enforce the declared latency_budget: if a decoder cannot return a correction within the budget for a given syndrome window, the QEC subsystem MUST signal TRILUX_EQEC_BUDGET rather than returning a late correction.

Quantitative latency context is essential to the design: FPGA-based neural decoders have demonstrated deterministic closed-loop latency of 550 ns (including 124 ns for NN decoding) within a 1.25 µs QEC cycle, while single-FPGA MWPM-style decoding has been reported at under 1 µs per syndrome round. TriLux's QEC interface is deliberately decoder-agnostic, but the admission controller MUST reject bindings whose declared worst-case decoder latency exceeds the QPU's syndrome period minus the required feedback-and-actuation margin.

### 8.3 Interaction Between CES and QEC

Photonic calibration and QEC share the CCP's RT capacity. The scheduler MUST allocate disjoint RT core sets or enforce strict priority partitioning: QEC decoding takes precedence over photonic calibration when both are admitted, because a missed syndrome deadline compromises logical state, whereas a delayed calibration sweep degrades precision but does not corrupt coherence immediately.

## 9. Security Model and Fault Isolation

### 9.1 Threat Model and Trust Boundaries

TriLux assumes the following trust boundaries:

- The CCP kernel and its attestation root are trusted.
- PDP firmware and QOP controllers are conditionally trusted: they must present attestation evidence before receiving work, and their authority is limited to the operations granted by capability.
- User-space tenants are untrusted and receive only explicitly granted capabilities.
- Cross-plane IPC endpoints are crossing points between trust domains and MUST be capability-checked on every send and receive.

The security model does not assume that a compromised QOP controller can read CCP memory or actuate the PDP; fault isolation (§9.3) is designed to contain such a compromise to the affected plane.

### 9.2 Capability Model and Audit

Capabilities are unforgeable handles with rights sets. Every authority-granting operation (capability creation, rights attenuation, endpoint binding, RT admission) records an entry in the authority ledger with actor attribution, timestamp, and the relevant object identifiers. The ledger is append-only and attestable. This design follows the capability-based microkernel lineage in which ring-3 services are reachable only through capability-checked IPC and capless attempts are denied with an explicit error.

### 9.3 Fault Isolation Policy

Fault isolation is plane-scoped:

- A CCP RT-service failure triggers a supervisor restart of the failed service; admitted RT contracts are suspended and re-evaluated before resumption.
- A PDP fault (mesh health failure, calibration-token invalidation storm, or actuation timeout) causes the CCP to quiesce the PDP: in-flight photonic tasks are failed with TRILUX_EPLANE_FAULT, and the PDP is barred from receiving new work until it presents fresh attestation and completes a CES calibration sweep.
- A QOP fault (syndrome-ingest stall, decoder budget violation, or controller attestation failure) causes the CCP to isolate the QOP and, if a virtual-qubit mapping exists, mark those mappings invalid so that dependent tasks fail fast rather than reading stale state.

The isolation mechanism is consistent with heterogeneous-OS practice where independent OS instances can be monitored and recovered without taking down the entire system, and where inter-partition communication is mediated by an explicit IPC mechanism. TriLux strengthens this by making plane isolation a scheduler-enforced state rather than an OS-instance convention.

## 10. Real-Time Guarantees

TriLux defines three real-time classes with measurable bounds. An implementation MUST report its achieved bounds for each class it supports; the values below are normative targets for a conforming production implementation and architectural upper bounds for a simulator-class implementation.

| Class | Scope | Bound |
|---|---|---|
| RT-1 (control) | QEC decoder dispatch + correction application | End-to-end ≤ decoder budget declared in qec_binding; for FPGA-class decoders, closed-loop ≤ 1 µs is the reference target |
| RT-2 (photonic actuation) | tsi_photonic_program from validated IR to actuation acknowledgment | ≤ 10 µs dispatch overhead beyond device-native actuation time |
| RT-3 (calibration) | tsi_photonic_calibrate sweep completion | ≤ declared CES sweep latency; incremental drift correction ≤ 1 ms per affected region |

RT-1 and RT-2 share the fast-path scheduler. The scheduler MUST reserve at least one dedicated RT core for RT-1 and MUST NOT place RT-3 work on a core that has an active RT-1 contract unless the CES can demonstrate that the calibration workload's interference on that core is bounded and the bound is admitted by the RT-1 contract owner.

## 11. Cross-Plane Failure Semantics

| Failure | Origin | Propagation rule | Recovery |
|---|---|---|---|
| Calibration-token expiry during photonic program | CES / PDP | Program fails with TRILUX_ECALIBRATION_STALE; completed sub-operations are discarded | CES re-sweep; task retried by runtime |
| QEC budget miss | QEC subsystem | Circuit fails with TRILUX_EQEC_BUDGET; no partial result is returned | Decoder rebind or circuit resubmission with relaxed budget |
| QMMU coherence-epoch invalidation | QOP / QMMU | Dependent tasks fail with TRILUX_EDEADLINE; mappings invalidated | Relocate to fresh physical qubits if available |
| PDP attestation failure | PDP / Cryo HAL | PDP quiesced; all PDP handles revoked | Re-attestation and CES calibration sweep |
| Cryo thermal-budget violation | Cryo HAL | Pulse sequence rejected before actuation with TRILUX_EBUSY | Resubmission with lower duty cycle or later window |

These semantics are fail-stop per operation, not fail-stop per system: a single stale calibration or missed QEC budget does not compromise unrelated work on the other planes.

## 12. Implementation Guidance and Open Questions

The specification deliberately leaves several areas open for implementation diversity and future revision:

1. **Decoder plugin ABI:** The specification fixes the syndrome/correction interface semantics but not the binary ABI. A future revision should standardize a versioned ABI to permit decoder portability across QPU vendors.
2. **Photonic IR dialect standardization:** The calibration-aware tiling and analog-noise attributes are currently implementation-defined. Alignment with a community photonic compiler dialect would improve portability.
3. **QMMU coherence-epoch granularity:** Whether epochs should be per-qubit, per-patch, or per-pool is a trade-off between mapping flexibility and invalidation precision; this should be settled by measurement on real surface-code hardware.
4. **RT capacity partitioning between QEC and calibration:** The specification mandates priority ordering but does not mandate a partitioning algorithm. Implementations should publish their partitioning policy and its worst-case interference bound.

The architecture is intentionally plane-modular: a CCP+PDP system is a conforming TriLux system, as is a CCP+QOP system, and the full three-plane system adds cross-plane scheduling and shared RT capacity management but does not alter the fundamental contracts of the individual planes. This modularity is essential for a technology that will be deployed incrementally over the coming decade.

---

*TriLux OS — One fabric. Three intelligences. Light speed.*
