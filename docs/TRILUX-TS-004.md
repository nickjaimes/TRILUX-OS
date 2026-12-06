# TriLux OS — TSI Reference Manual

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Status:** Normative ABI and interface specification. This document is the binding reference for the TriLux System Interface (TSI) introduced in the Comprehensive Architecture Specification §2, extended in the Smart Connectivity & Adaptability Design §5, and constrained by the Threat Model & Security Architecture. It defines every call, struct, error code, concurrency rule, and versioning policy required to implement or consume the TSI.

**Binding rule:** Where this manual and any prior TriLux document conflict, this manual governs the wire and ABI surface; the prior documents govern intent and semantics that this manual does not restate.

Companions: [TRILUX-TS-001](TRILUX-TS-001.md) · [TRILUX-TS-002](TRILUX-TS-002.md) · [TRILUX-EP-001](TRILUX-EP-001.md) · [TRILUX-TS-003](TRILUX-TS-003.md)

---

## 1. ABI Versioning and Compatibility Policy

### 1.1 Version Tuple

Every TSI surface carries a version triple:

```
TSI_VERSION = { major: u16, minor: u16, patch: u16 }
```

- **major** — incremented only on breaking ABI changes. A major bump invalidates all previously compiled consumers.
- **minor** — incremented on additive changes (new calls, new struct fields appended at the end, new error codes in reserved ranges). Backward-compatible: older consumers run unmodified.
- **patch** — incremented on normative clarifications and bug fixes with no ABI effect.

Current version: 1.0.0.

### 1.2 Compatibility Contract

| Change | Allowed in minor? | Rule |
|---|---|---|
| New TSI call | Yes | Assigned a new call number; never reuses a retired number |
| New struct field | Yes | Appended only; existing offsets unchanged; struct_size field mandatory |
| New error code | Yes | Added only within the subsystem's reserved error range (§4) |
| Changed field semantics | No | Requires major bump |
| Changed struct layout | No | Requires major bump |
| Removed call | No | Requires major bump; deprecation precedes removal by ≥ 1 major cycle |

### 1.3 Struct Size Field

Every struct passed across the TSI boundary begins with:

```c
typedef struct {
    uint32_t struct_size;   // sizeof(this struct) as known to the caller
    uint32_t abi_version;   // TSI_VERSION packed as major<<16 | minor
} tsi_header_t;
```

The kernel validates struct_size ≥ minimum_required and abi_version compatibility before reading any field. Unknown trailing bytes (caller's struct larger than kernel's) are ignored. A kernel receiving a struct smaller than its minimum required size returns TRILUX_EABI.

### 1.4 Version Negotiation

```c
tsi_status_t tsi_version_negotiate(
    const tsi_version_t *requested,
    tsi_version_t       *granted,
    uint32_t            *capability_vector);
```

- Called once per process before any other TSI call.
- requested may be any version the caller was compiled against; granted is the highest mutually supported version.
- If no mutually supported version exists, returns TRILUX_EABI and the process cannot use the TSI.
- capability_vector reports which planes and optional subsystems are present (see §3.4).

### 1.5 Deprecation

A deprecated call MUST:

1. Be marked @deprecated in the header with the version of deprecation and the recommended replacement.
2. Continue to function identically for at least one major cycle.
3. Emit an audit-ledger advisory entry (non-authority event, rate-limited) on first use per process.
4. Be removed only at a major bump.

---

## 2. Handle Model and Capability Rights

### 2.1 Handle Representation

```c
typedef struct {
    uint64_t value;        // opaque; never interpreted by user space
    uint32_t epoch;        // revocation epoch; kernel-validated on every use
    uint32_t type_tag;     // TSI_HANDLE_TASK, TSI_HANDLE_CONN, ...
} tsi_handle_t;
```

- value == 0 is the null handle and is always invalid (TRILUX_EBADHANDLE).
- epoch is compared against the kernel's current epoch for that handle; a mismatch returns TRILUX_EREVOKED.
- Handles are unforgeable: the kernel never derives value from user-supplied input, and guessing a valid (value, epoch) pair is computationally infeasible (handle space is 48 bits random + 16 bits generation counter internally).
- Handle types are disjoint; passing a handle of the wrong type_tag returns TRILUX_EWRONGTYPE.

### 2.2 Right Bits

Rights are a 64-bit mask. Rights are attenuated only: a derived handle's rights MUST be a subset of the parent's.

```c
#define TSI_RIGHT_READ           (1ULL << 0)
#define TSI_RIGHT_WRITE          (1ULL << 1)
#define TSI_RIGHT_EXECUTE        (1ULL << 2)
#define TSI_RIGHT_SUBMIT         (1ULL << 3)   // submit work to this target
#define TSI_RIGHT_GRANT          (1ULL << 4)   // derive/attenuate to another principal
#define TSI_RIGHT_REVOKE         (1ULL << 5)
#define TSI_RIGHT_ATTEST         (1ULL << 6)
#define TSI_RIGHT_CALIBRATE      (1ULL << 7)   // sealed by default
#define TSI_RIGHT_QEC_BIND       (1ULL << 8)   // sealed by default
#define TSI_RIGHT_QMMU_MAP       (1ULL << 9)   // sealed by default
#define TSI_RIGHT_ADAPT_AUTHOR   (1ULL << 10)  // sealed by default
#define TSI_RIGHT_ADMIN          (1ULL << 11)  // platform authority
#define TSI_RIGHT_TENANT_ISOLATE (1ULL << 12)  // cross-tenant brokering
```

Sealed rights (CALIBRATE, QEC_BIND, QMMU_MAP, ADAPT_AUTHOR) cannot be copied to another principal without an explicit tsi_cap_unseal call authorized by TSI_RIGHT_ADMIN. This enforces Security Invariant SI-1.

### 2.3 Capability Calls

```c
tsi_status_t tsi_cap_derive(tsi_handle_t parent, uint64_t rights_subset, tsi_handle_t *child);
tsi_status_t tsi_cap_check (tsi_handle_t handle, uint64_t required_rights);
tsi_status_t tsi_cap_revoke(tsi_handle_t handle, uint32_t *new_epoch);
tsi_status_t tsi_cap_unseal(tsi_handle_t handle, tsi_handle_t admin_handle);
```

- tsi_cap_derive with rights_subset ⊄ parent.rights returns TRILUX_ERIGHTS.
- tsi_cap_revoke bumps the handle's epoch atomically; all outstanding copies of the handle fail thereafter with TRILUX_EREVOKED (SI-3, SI-4 in the security spec).
- Revocation is recorded in the audit ledger before the epoch bump is visible.

---

## 3. Core TSI Surface

### 3.1 Call Numbering

| Range | Subsystem |
|---|---|
| 0x0000–0x00FF | Core / handle / capability |
| 0x0100–0x01FF | Task and scheduling |
| 0x0200–0x02FF | Memory and QMMU |
| 0x0300–0x03FF | Photonic plane |
| 0x0400–0x04FF | Quantum plane |
| 0x0500–0x05FF | Real-time contracts |
| 0x0600–0x06FF | Connectivity (SCF) |
| 0x0700–0x07FF | Adaptation (AIL) |
| 0x0800–0x08FF | Telemetry and trust |
| 0x0900–0x09FF | Audit and attestation |
| 0x0A00–0x0FFF | Reserved |

### 3.2 Return Type and Conventions

```c
typedef int32_t tsi_status_t;   // 0 = success; negative = error (§4)
```

- All calls return tsi_status_t unless documented otherwise.
- Output parameters are written only on success unless a call explicitly documents partial-output semantics.
- No TSI call blocks indefinitely; every blocking call has either a timeout parameter or a documented bounded wait.

### 3.3 Core Calls (0x00xx)

```c
tsi_status_t tsi_version_negotiate(const tsi_version_t *req, tsi_version_t *granted, uint32_t *caps);
tsi_status_t tsi_capability_query  (tsi_handle_t h, uint64_t rights[], uint32_t n, uint8_t *results);
tsi_status_t tsi_cap_derive        (tsi_handle_t parent, uint64_t subset, tsi_handle_t *child);
tsi_status_t tsi_cap_check         (tsi_handle_t h, uint64_t rights);
tsi_status_t tsi_cap_revoke        (tsi_handle_t h, uint32_t *new_epoch);
tsi_status_t tsi_cap_unseal        (tsi_handle_t h, tsi_handle_t admin);
tsi_status_t tsi_handle_close      (tsi_handle_t h);
```

### 3.4 Capability Vector

tsi_version_negotiate's capability_vector reports presence:

```c
#define TSI_CAP_CCP          (1u << 0)
#define TSI_CAP_PDP          (1u << 1)
#define TSI_CAP_QOP          (1u << 2)
#define TSI_CAP_CRYO_HAL     (1u << 3)
#define TSI_CAP_SCF          (1u << 4)
#define TSI_CAP_AIL          (1u << 5)
#define TSI_CAP_TELEMETRY_RT (1u << 6)
#define TSI_CAP_TWIN         (1u << 7)
#define TSI_CAP_DEGRADATION  (1u << 8)
#define TSI_CAP_MULTI_TENANT (1u << 9)
```

Calls targeting an absent plane return TRILUX_ENOPLANE.

---

## 4. Error Codes

### 4.1 Encoding

Errors are int32_t negative values. The high byte encodes severity; the low 24 bits encode the specific code.

| Severity | Encoding | Meaning |
|---|---|---|
| Transient | 0x01xx_xxxx | Retryable; no state change required |
| Contract violation | 0x02xx_xxxx | Caller violated a declared contract; not retryable without change |
| Integrity | 0x03xx_xxxx | Security or trust violation; triggers audit entry and possibly isolation |
| Internal | 0x04xx_xxxx | Kernel fault; call may be retried once after a delay |

### 4.2 Error Table

| Name | Value | Severity | Meaning |
|---|---|---|---|
| TRILUX_OK | 0 | — | Success |
| TRILUX_EAGAIN | -0x01000001 | Transient | Resource momentarily unavailable |
| TRILUX_EBUSY | -0x01000002 | Transient | Reservation conflict (photonic buffer, WDM slot, thermal window) |
| TRILUX_ETIMEDOUT | -0x01000003 | Transient | Bounded wait elapsed |
| TRILUX_EINTERRUPTED | -0x01000004 | Transient | Operation interrupted by higher-priority event |
| TRILUX_EABI | -0x02000001 | Contract | ABI version or struct size mismatch |
| TRILUX_EBADHANDLE | -0x02000002 | Contract | Null or invalid handle |
| TRILUX_EWRONGTYPE | -0x02000003 | Contract | Handle type mismatch |
| TRILUX_ERIGHTS | -0x02000004 | Contract | Insufficient rights |
| TRILUX_EREVOKED | -0x02000005 | Contract | Handle revoked (epoch mismatch) |
| TRILUX_EDEADLINE | -0x02000006 | Contract | Deadline not met or schedulability test failed |
| TRILUX_ECALIBRATION_STALE | -0x02000007 | Contract | Calibration token invalid, expired, or epoch-stale |
| TRILUX_EQEC_BUDGET | -0x02000008 | Contract | Decoder cannot meet declared latency budget |
| TRILUX_ENOPLANE | -0x02000009 | Contract | Target plane absent |
| TRILUX_EUNSATISFIABLE | -0x0200000A | Contract | Connection intent cannot be satisfied; reason vector populated |
| TRILUX_ENOSPACE | -0x0200000B | Contract | Memory domain exhausted |
| TRILUX_EQUOTA | -0x0200000C | Contract | Tenant quota exceeded |
| TRILUX_ESTATE | -0x0200000D | Contract | Operation invalid in current connection/contract state |
| TRILUX_EATTEST | -0x03000001 | Integrity | Attestation missing, stale, or invalid |
| TRILUX_ETRUST | -0x03000002 | Integrity | Trust score below required threshold |
| TRILUX_EISOLATED | -0x03000003 | Integrity | Target plane is quiesced/isolated |
| TRILUX_EPLANE_FAULT | -0x03000004 | Integrity | Plane fault detected; operation failed |
| TRILUX_EREPLAY | -0x03000005 | Integrity | Nonce/sequence replay detected |
| TRILUX_EINTEGRITY | -0x03000006 | Integrity | MAC/hash verification failed |
| TRILUX_ELEDGER | -0x03000007 | Integrity | Audit ledger unavailable or anchor mismatch |
| TRILUX_EINTERNAL | -0x04000001 | Internal | Kernel fault |
| TRILUX_ENOTIMPL | -0x04000002 | Internal | Call not implemented in this build |

Fail-closed rule: authority-granting calls that cannot write to the audit ledger return TRILUX_ELEDGER and do not proceed.

---

## 5. Task and Scheduling (0x01xx)

### 5.1 Task Creation

```c
typedef enum {
    TSI_PLANE_AUTO = 0,
    TSI_PLANE_CCP  = 1,
    TSI_PLANE_PDP  = 2,
    TSI_PLANE_QOP  = 3
} tsi_plane_hint_t;

typedef struct {
    tsi_header_t     hdr;
    tsi_plane_hint_t plane_hint;
    uint32_t         policy;        // TSI_POLICY_LATENCY | FIDELITY | ENERGY | PARETO
    uint64_t         flags;
    uint32_t         dep_count;
    tsi_handle_t    *deps;          // array of dep_count handles
    int64_t          deadline_ns;   // 0 = none; absolute monotonic time
} tsi_task_desc_t;

tsi_status_t tsi_task_create(const tsi_task_desc_t *desc, tsi_handle_t *task_out);
tsi_status_t tsi_task_submit(tsi_handle_t task, uint64_t *submission_id);
tsi_status_t tsi_task_cancel(tsi_handle_t task);
tsi_status_t tsi_task_wait  (tsi_handle_t task, int64_t timeout_ns);
```

### 5.2 Placement Policies

```c
#define TSI_POLICY_LATENCY   (1u << 0)
#define TSI_POLICY_FIDELITY  (1u << 1)
#define TSI_POLICY_ENERGY    (1u << 2)
#define TSI_POLICY_PARETO    (1u << 3)
```

Exactly one policy bit must be set; zero or multiple bits returns TRILUX_EABI.

### 5.3 Task Flags

```c
#define TSI_TASK_PINNED       (1ULL << 0)  // no migration
#define TSI_TASK_RT_CANDIDATE (1ULL << 1)  // may be upgraded to an RT contract
#define TSI_TASK_NISQ_RAW     (1ULL << 2)  // quantum circuits may omit QEC binding
#define TSI_TASK_NO_AUDIT     (1ULL << 3)  // suppress non-authority audit entries
```

TSI_TASK_NO_AUDIT never suppresses authority events.

### 5.4 Completion Model

Completion is observed via one of three mechanisms, selected at task creation by flags:

1. tsi_task_wait — blocking wait with timeout.
2. Completion queue — a handle-based queue (tsi_cq_open, tsi_cq_wait) for scalable event delivery.
3. Signal/doorbell — for RT tasks with pre-declared completion records in shared memory.

Completion records carry: submission_id, status, plane_used, start_ns, end_ns, and (for QOP) qec_binding_used.

---

## 6. Memory and QMMU (0x02xx)

### 6.1 Domains

```c
typedef enum {
    TSI_MEM_CLASSICAL       = 0,
    TSI_MEM_PHOTONIC_BUFFER = 1,
    TSI_MEM_QUBIT_VIRTUAL   = 2,
    TSI_MEM_SHARED_CONTROL  = 3
} tsi_mem_domain_t;

tsi_status_t tsi_mem_alloc(tsi_mem_domain_t domain, uint64_t size, uint64_t align,
                           uint64_t flags, tsi_handle_t *mem_out);
tsi_status_t tsi_mem_free (tsi_handle_t mem);
tsi_status_t tsi_mem_map  (tsi_handle_t mem, uint64_t rights, void **ptr_out);
```

Domain-specific semantics:

| Domain | size unit | Additional rules |
|---|---|---|
| CLASSICAL | bytes | Standard alignment rules |
| PHOTONIC_BUFFER | capacity units | Also requires WDM slot reservation via tsi_photonic_reserve (§7.2) |
| QUBIT_VIRTUAL | qubits | Returns a virtual qubit range handle; mapping via tsi_qmmu_map |
| SHARED_CONTROL | bytes | Mapped into both CCP and target plane; MAC-protected at broker |

### 6.2 QMMU Calls

```c
typedef struct {
    tsi_header_t hdr;
    uint32_t     virtual_start;
    uint32_t     qubit_count;
    uint32_t     physical_pool_id;
    uint32_t     flags;            // TSI_QMMU_PRESERVE_STATE | TSI_QMMU_RESET_ALLOWED
    uint64_t     coherence_epoch;  // kernel-validated
} tsi_qmmu_map_desc_t;

tsi_status_t tsi_qmmu_map    (const tsi_qmmu_map_desc_t *desc, tsi_handle_t *mapping_out);
tsi_status_t tsi_qmmu_unmap  (tsi_handle_t mapping, uint32_t flags);
tsi_status_t tsi_qmmu_swap   (tsi_handle_t mapping, uint32_t direction);
tsi_status_t tsi_qmmu_query  (tsi_handle_t mapping, tsi_qmmu_state_t *state_out);
```

- tsi_qmmu_map requires TSI_RIGHT_QMMU_MAP (sealed). Without TSI_QMMU_RESET_ALLOWED, the kernel verifies state preservation; failure returns TRILUX_ESTATE.
- coherence_epoch is checked against the kernel's epoch; a stale epoch returns TRILUX_EDEADLINE.
- Remapping that would alias two virtual ranges onto the same physical qubit returns TRILUX_ESTATE (invariant SI-7).
- Every successful map/unmap/swap is recorded in the audit ledger with mapping owner and epoch.

### 6.3 Photonic Buffer Reservation

```c
tsi_status_t tsi_photonic_reserve(tsi_handle_t pdp, uint32_t delay_line_units,
                                  uint32_t wdm_slots[], uint32_t slot_count,
                                  tsi_handle_t *reservation_out);
tsi_status_t tsi_photonic_release(tsi_handle_t reservation);
```

Overlapping reservations that exceed mesh capacity return TRILUX_EBUSY.

---

## 7. Photonic Plane (0x03xx)

### 7.1 IR Loading and Actuation

```c
typedef struct {
    tsi_header_t hdr;
    tsi_handle_t mesh;
    uint64_t     ir_buffer;         // shared-control memory handle
    uint64_t     ir_length;
    uint64_t     calibration_token; // from tsi_photonic_calibrate
    uint32_t     flags;
} tsi_photonic_program_desc_t;

tsi_status_t tsi_photonic_program(const tsi_photonic_program_desc_t *desc, tsi_handle_t *completion_out);
```

Preconditions (all enforced):

1. ir_buffer maps to TSI_MEM_SHARED_CONTROL with TSI_RIGHT_READ for the PDP.
2. calibration_token is kernel-signed, scope-matches mesh, and epoch is current (TRILUX_ECALIBRATION_STALE otherwise).
3. IR validates against the mesh capability descriptor's supported instruction set (TRILUX_EINTEGRITY on validation failure).
4. Dispatch overhead bound (RT-2) is declared in the mesh descriptor; violation is a kernel fault, not an error return.

### 7.2 Calibration

```c
typedef struct {
    tsi_header_t hdr;
    tsi_handle_t mesh;
    uint32_t     region_ids[TSI_MAX_CAL_REGIONS];
    uint32_t     region_count;
    uint32_t     policy;           // TSI_CAL_FULL | TSI_CAL_INCREMENTAL
    int64_t      deadline_ns;
} tsi_photonic_calibrate_desc_t;

tsi_status_t tsi_photonic_calibrate(const tsi_photonic_calibrate_desc_t *desc,
                                    uint64_t *calibration_token_out,
                                    uint64_t *epoch_out);
```

- Requires TSI_RIGHT_CALIBRATE (sealed).
- TSI_CAL_FULL performs a full sweep over the specified regions; TSI_CAL_INCREMENTAL performs drift correction and is bounded (RT-3).
- The returned token's epoch_out must be used by the caller as the calibration_token for subsequent tsi_photonic_program calls until invalidated.
- Calibration invalidation events are delivered via the completion queue as TSI_EVENT_CAL_TOKEN_INVALIDATED with the affected region set.

### 7.3 Mesh Capability Descriptor

Every PDP mesh registers:

```c
typedef struct {
    tsi_header_t hdr;
    uint32_t     mesh_id;
    uint32_t     mzi_count;
    uint32_t     wdm_slot_count;
    uint32_t     cal_resolution_bits;   // e.g., 7–8
    uint64_t     cal_full_sweep_us;     // declared upper bound
    uint64_t     cal_incremental_us;    // declared upper bound
    uint64_t     rt2_dispatch_ns;       // declared RT-2 bound
    uint8_t      attestation_endpoint[32];
} tsi_pdp_capability_t;
```

The CES MUST honor cal_full_sweep_us and cal_incremental_us; a sweep exceeding its declared bound is a TRILUX_EPLANE_FAULT.

---

## 8. Quantum Plane (0x04xx)

### 8.1 Circuit Submission

```c
typedef enum {
    TSI_QEC_SURFACE_CODE = 1,
    TSI_QEC_COLOR_CODE   = 2,
    TSI_QEC_LDPC         = 3
} tsi_qec_code_t;

typedef struct {
    tsi_header_t    hdr;
    tsi_handle_t    circuit;         // shared-control memory handle containing QIR
    uint64_t        circuit_hash;    // kernel-verified before execution
    tsi_qec_code_t  code_family;
    uint32_t        decoder_id;
    uint64_t        latency_budget_ns;
    uint32_t        shots;
    uint32_t        flags;           // TSI_Q_FLAG_MITIGATE_ZNE, etc.
} tsi_quantum_submit_desc_t;

tsi_status_t tsi_quantum_submit(const tsi_quantum_submit_desc_t *desc,
                                tsi_handle_t *result_queue_out);
```

- circuit_hash must equal the kernel-computed hash of the circuit buffer, or TRILUX_EINTEGRITY is returned.
- latency_budget_ns is enforced by the QEC subsystem: a decoder that cannot meet it for the observed syndrome window causes the circuit to fail with TRILUX_EQEC_BUDGET (§9.2). The submission itself is rejected with TRILUX_EQEC_BUDGET if the binding's declared worst-case latency already exceeds the budget.
- TSI_TASK_NISQ_RAW tasks may omit a binding; the capability check for NISQ_RAW is enforced at the calling task's handle.

### 8.2 QEC Binding

```c
tsi_status_t tsi_quantum_qec_bind(tsi_handle_t circuit, tsi_qec_code_t code,
                                  uint32_t decoder_id, uint64_t latency_budget_ns,
                                  tsi_handle_t *binding_out);
tsi_status_t tsi_quantum_qec_rebind(tsi_handle_t binding, uint32_t new_decoder_id);
```

Requires TSI_RIGHT_QEC_BIND (sealed). Rebinding is an adaptation action if performed under an Adaptation Contract; otherwise it is a direct caller action.

### 8.3 Result and Syndrome Delivery

Results are delivered to the result queue handle. Each result record:

```c
typedef struct {
    uint64_t submission_id;
    int32_t  status;
    uint32_t shots_completed;
    uint64_t counts_hash;       // hash of the counts payload in the queue's buffer
    uint64_t decoder_id_used;
    uint64_t mean_decode_latency_ns;
    uint64_t qec_budget_misses;
} tsi_quantum_result_t;
```

Syndrome metadata is available only if requested at submission (TSI_Q_FLAG_SYNDROME_META) and only to callers holding TSI_RIGHT_ADMIN or the tenant-scoped syndrome right. This prevents cross-tenant syndrome leakage.

### 8.4 QPU Capability Descriptor

```c
typedef struct {
    tsi_header_t hdr;
    uint32_t     qpu_id;
    uint32_t     qubit_count;
    uint32_t     topology;              // opaque backend-defined enumeration
    uint64_t     coherence_ns;
    uint64_t     syndrome_period_ns;
    uint32_t     supported_codes_mask;
    uint32_t     supported_decoders_mask;
    uint64_t     max_decoder_latency_ns; // per supported decoder
    uint8_t      attestation_endpoint[32];
} tsi_qop_capability_t;
```

---

## 9. Real-Time Contracts (0x05xx)

### 9.1 Contract Attachment

```c
typedef struct {
    tsi_header_t hdr;
    tsi_handle_t task;
    uint64_t     period_ns;
    uint64_t     wcet_ns;          // caller-declared worst-case execution time
    uint32_t     priority;         // 1–99; 99 highest
    uint32_t     class;            // TSI_RT1_CONTROL | TSI_RT2_PHOTONIC | TSI_RT3_CALIBRATION
} tsi_rt_attach_desc_t;

tsi_status_t tsi_rt_attach(const tsi_rt_attach_desc_t *desc, tsi_handle_t *contract_out);
tsi_status_t tsi_rt_detach(tsi_handle_t contract);
```

Schedulability test: the scheduler runs the test against the target RT core set. If the test fails, returns TRILUX_EDEADLINE. Admitted contracts cannot be preempted by non-RT work, and slow-path actions that would perturb an admitted contract are deferred until the current RT period completes.

### 9.2 RT Class Bounds

| Class | Bound | Enforcement |
|---|---|---|
| TSI_RT1_CONTROL | End-to-end ≤ declared latency_budget_ns; reference target ≤ 1 µs for FPGA-class decoders | QEC subsystem; violation → TRILUX_EQEC_BUDGET |
| TSI_RT2_PHOTONIC | Dispatch overhead ≤ rt2_dispatch_ns in PDP descriptor; ≤ 10 µs reference | HAL; violation → TRILUX_EPLANE_FAULT |
| TSI_RT3_CALIBRATION | Sweep ≤ declared CES bound; incremental ≤ 1 ms/region reference | CES; violation → TRILUX_EPLANE_FAULT |

Priority rule: RT-1 outranks RT-3 when both contend for the same core (per architecture spec §8.3). The scheduler MUST partition RT capacity accordingly.

---

## 10. Connectivity — SCF (0x06xx)

### 10.1 Connectivity Intent Record

```c
typedef enum {
    TSI_CONN_CONTROL = 1,
    TSI_CONN_BULK = 2,
    TSI_CONN_SYNDROME = 3,
    TSI_CONN_CALIBRATION_FB = 4,
    TSI_CONN_INTER_NODE = 5,
    TSI_CONN_QUANTUM_LINK = 6
} tsi_conn_class_t;

typedef struct {
    tsi_header_t  hdr;
    tsi_handle_t  endpoint_a;
    tsi_handle_t  endpoint_b;
    tsi_conn_class_t class;
    struct {
        uint64_t max_latency_ns;
        uint64_t min_bandwidth_bps;
        uint64_t max_jitter_ns;
        uint32_t min_fidelity_milli;   // 0–1000
        uint64_t max_energy_per_bit_pj;
    } objectives;
    struct {
        uint32_t required_disjoint_paths;
        uint64_t max_failover_ms;
    } resilience;
    struct {
        uint32_t min_attestation_level;
        uint32_t tenant_isolation_domain;
    } trust;
    uint32_t lifetime;   // TSI_CONN_ONESHOT | TASK_SCOPED | PERSISTENT
} tsi_conn_intent_t;

tsi_status_t tsi_conn_open        (const tsi_conn_intent_t *intent, tsi_handle_t *conn_out);
tsi_status_t tsi_conn_renegotiate (tsi_handle_t conn, const tsi_conn_intent_t *delta);
tsi_status_t tsi_conn_status      (tsi_handle_t conn, tsi_conn_status_t *status_out);
tsi_status_t tsi_conn_close       (tsi_handle_t conn);
```

### 10.2 Unsatisfiable Reason Vector

```c
typedef struct {
    uint32_t reason_count;
    struct {
        uint32_t objective_id;   // TSI_OBJ_LATENCY, TSI_OBJ_BANDWIDTH, ...
        int64_t  requested;
        int64_t  achievable;
    } reasons[TSI_MAX_UNSAT_REASONS];
} tsi_unsat_vector_t;
```

Returned on TRILUX_EUNSATISFIABLE via an out-parameter variant tsi_conn_open_ex. Silent downgrade is prohibited: an unsatisfiable intent must fail with a reason vector.

### 10.3 Connection Lifecycle Status

```c
typedef enum {
    TSI_CONN_DISCOVERED = 1,
    TSI_CONN_NEGOTIATED = 2,
    TSI_CONN_RESERVED   = 3,
    TSI_CONN_ACTIVE     = 4,
    TSI_CONN_DEGRADED   = 5,
    TSI_CONN_TEARING_DOWN = 6,
    TSI_CONN_CLOSED     = 7
} tsi_conn_state_t;

typedef struct {
    tsi_conn_state_t state;
    uint32_t         objectives_met_mask;
    uint32_t         degradation_count;
    uint64_t         contract_id;
    uint64_t         last_degradation_ns;
} tsi_conn_status_t;
```

### 10.4 Trust Query

```c
tsi_status_t tsi_trust_query(uint64_t peer_id, tsi_trust_view_t *view_out);
```

tsi_trust_view_t carries: trust score (0–1000), attestation freshness (ns since last valid attestation), attestation level, and a ledger anchor reference.

---

## 11. Adaptation — AIL (0x07xx)

### 11.1 Adaptation Contracts

```c
typedef enum {
    TSI_ADAPT_SCOPE_PHOTONIC = 1,
    TSI_ADAPT_SCOPE_QUANTUM = 2,
    TSI_ADAPT_SCOPE_CLASSICAL = 3,
    TSI_ADAPT_SCOPE_CONNECTIVITY = 4,
    TSI_ADAPT_SCOPE_GLOBAL = 5
} tsi_adapt_scope_t;

typedef struct {
    tsi_header_t      hdr;
    tsi_adapt_scope_t scope;
    uint32_t          objective;       // TSI_OBJ_MINIMIZE_LATENCY | ENERGY | COST
    uint32_t          constraint_mask;
    uint64_t          max_change_rate; // per second
    uint32_t          max_blast_radius; // affected objects
    uint32_t          allowed_actions_mask;
    uint64_t          max_rollback_ms;
    uint32_t          autonomy_level;  // ADVISORY | SEMI_AUTO | AUTO_LOW_RISK | AUTO_FULL
} tsi_adapt_contract_desc_t;

tsi_status_t tsi_adapt_contract_create(const tsi_adapt_contract_desc_t *desc,
                                       tsi_handle_t *contract_out);
tsi_status_t tsi_adapt_propose       (tsi_handle_t contract, uint64_t action_id,
                                      tsi_handle_t *proposal_out);
tsi_status_t tsi_adapt_commit        (tsi_handle_t proposal);
tsi_status_t tsi_adapt_abort         (tsi_handle_t proposal);
tsi_status_t tsi_adapt_observe       (tsi_adapt_scope_t scope, tsi_feature_view_t *out);
```

### 11.2 Autonomy Levels

| Level | Behavior | Required authority |
|---|---|---|
| ADVISORY | Proposal returned; no commit allowed by caller | Any contract owner |
| SEMI_AUTO | Commit requires tenant/platform authorization | TSI_RIGHT_ADAPT_AUTHOR |
| AUTO_LOW_RISK | Commit allowed for low-risk action subset | TSI_RIGHT_ADAPT_AUTHOR (sealed) |
| AUTO_FULL | Commit allowed for all permitted actions | Platform-declared authority only |

The supervisor enforces the autonomy level at tsi_adapt_commit; a caller attempting to commit above its authorization receives TRILUX_ERIGHTS.

### 11.3 Verify-Before-Commit Guarantee

tsi_adapt_commit executes the pipeline: predict → verify → stage → commit → probe → rollback-if-needed. If any stage exceeds its time budget, the action is abandoned and the call returns TRILUX_ETIMEDOUT. A committed action that fails its post-commit probe is rolled back within max_rollback_ms; if rollback itself exceeds the bound, the system escalates per the degradation ladder and returns TRILUX_EPLANE_FAULT.

---

## 12. Telemetry and Twin (0x08xx)

### 12.1 RT Counter Read

```c
typedef struct {
    uint64_t deadline_jitter_ns;
    uint64_t decoder_latency_ns;
    uint64_t syndrome_backlog;
    uint64_t calibration_drift_milli;
    uint64_t link_rtt_ns;
    uint64_t reserved[3];
} tsi_rt_counters_t;

tsi_status_t tsi_telemetry_rt_read(tsi_rt_counters_t *out);
```

- Allocation-free, lock-free, constant-time.
- Returns a snapshot; counters are monotonic within a boot.
- RT-safe: may be called from the fast path.

### 12.2 Twin Prediction

```c
typedef struct {
    tsi_header_t hdr;
    uint32_t     action_id;
    uint64_t     scope;
} tsi_twin_predict_req_t;

typedef struct {
    uint64_t prediction_ns;     // predicted impact metric
    uint32_t confidence_milli;  // 0–1000
    uint8_t  within_confidence;
    uint64_t model_hash;
} tsi_twin_prediction_t;

tsi_status_t tsi_twin_predict(const tsi_twin_predict_req_t *req, tsi_twin_prediction_t *out);
```

- Hard bound: ≤ 10 ms evaluation time; exceeding returns TRILUX_ETIMEDOUT.
- within_confidence == 0 means the prediction must not be used for AUTO commits; the supervisor treats it as advisory.

---

## 13. Audit and Attestation (0x09xx)

### 13.1 Attestation

```c
tsi_status_t tsi_attest(tsi_handle_t component, const uint8_t nonce[32],
                        tsi_attestation_t *evidence_out);
```

tsi_attestation_t carries: component identity, measurement hash, capability descriptor hash, nonce echo, signed timestamp, and hybrid signature. The caller must supply a fresh nonce; reusing a nonce returns TRILUX_EREPLAY.

### 13.2 Ledger

```c
tsi_status_t tsi_ledger_append(tsi_handle_t actor, uint32_t event_type,
                               const void *payload, uint32_t payload_len,
                               uint64_t *entry_id_out);
tsi_status_t tsi_ledger_query (uint64_t start_id, uint64_t end_id,
                               tsi_ledger_entry_t *entries, uint32_t max_entries,
                               uint32_t *count_out);
tsi_status_t tsi_ledger_anchor(tsi_handle_t admin, uint64_t *anchor_id_out);
```

- tsi_ledger_append requires TSI_RIGHT_ADMIN for authority events; ordinary events may be appended by any holder of a tenant-scoped right.
- tsi_ledger_query is tenant-scoped: a tenant can read entries attributed to its principals. Full-ledger access requires TSI_RIGHT_ADMIN.
- tsi_ledger_anchor publishes a Merkle anchor to the platform root of trust and returns the anchor id; anchor verification failure sets the system to L2 and disables adaptation.

### 13.3 Typed Ledger Events

```c
#define TSI_LEDGER_CAP_GRANT      0x01
#define TSI_LEDGER_CAP_REVOKE     0x02
#define TSI_LEDGER_RT_ADMIT       0x03
#define TSI_LEDGER_QMMU_MAP       0x04
#define TSI_LEDGER_QMMU_UNMAP     0x05
#define TSI_LEDGER_CAL_TOKEN      0x06
#define TSI_LEDGER_QEC_BIND       0x07
#define TSI_LEDGER_ADAPT_COMMIT   0x08
#define TSI_LEDGER_ADAPT_ROLLBACK 0x09
#define TSI_LEDGER_ISOLATION      0x0A
#define TSI_LEDGER_TRUST_UPDATE   0x0B
#define TSI_LEDGER_ATTEST         0x0C
#define TSI_LEDGER_PLANE_FAULT    0x0D
```

---

## 14. Concurrency and Reentrancy Rules

| Rule | Detail |
|---|---|
| Thread safety | All TSI calls are thread-safe unless marked otherwise. Handles are reference-counted internally. |
| Handle lifetime | A handle may be used concurrently by multiple threads of the owning principal; the kernel serializes internal state mutations. |
| RT call restrictions | From within an admitted RT-1/RT-2 task, only tsi_telemetry_rt_read, RT-safe completion reads, and pre-bound QEC/broker operations are permitted. Allocating calls return TRILUX_ESTATE. |
| Interrupt context | No TSI call is permitted from interrupt context; the fast path uses pre-bound shared-memory structures. |
| Signal safety | No TSI call is async-signal-safe except tsi_cq_signal and tsi_telemetry_rt_read. |
| Fork/exec | Handles are inherited only with explicit TSI_HANDLE_INHERITABLE flag at derivation; default is non-inheritable. |
| Cancellation | tsi_task_cancel is asynchronous; completion (including cancellation acknowledgment) is observed via the task's completion mechanism. |

---

## 15. Wire Format for Inter-Node SCF

For inter-node connectivity (TSI_CONN_INTER_NODE, TSI_CONN_QUANTUM_LINK), messages use:

```
+--------+--------+--------+--------+
| version| type   | length | seq    |   header (16 B)
+--------+--------+--------+--------+
| session_id (8 B)                  |
+-----------------------------------+
| MAC (16 B, AEAD tag)              |
+-----------------------------------+
| payload (length B, AEAD-encrypted)|
+-----------------------------------+
```

- seq is monotonic per session; the receiver maintains a nonce cache and rejects replays with TRILUX_EREPLAY.
- session_id is derived from mutual attestation; rekeying creates a new session id.
- Attestation messages carry a 32-byte nonce and a signed timestamp with a freshness window.

---

## 16. Conformance Vector Mapping

Each section of this manual maps to a conformance vector set in conformance/suite/tsi/:

| Manual § | Vector set | Covers |
|---|---|---|
| §1 Versioning | abi_* | Negotiation, struct-size validation, deprecation advisory |
| §2 Handles/rights | cap_* | Derivation, attenuation, revocation, sealed rights |
| §3 Core | core_* | Capability vector, wrong-type, null-handle |
| §4 Errors | err_* | One vector per error code, severity enforcement |
| §5 Tasks | task_* | Creation, submission, cancellation, completion queues |
| §6 Memory/QMMU | mem_*, qmmu_* | Domain rules, aliasing rejection, epoch staleness |
| §7 Photonic | pdp_* | Token epoch enforcement, IR validation, calibration bounds |
| §8 Quantum | qop_* | Hash verification, budget rejection, syndrome rights |
| §9 RT | rt_* | Admission test, class bounds, priority rule |
| §10 SCF | scf_* | Intent compilation, unsatisfiable reasons, lifecycle |
| §11 AIL | ail_* | Autonomy enforcement, commit/rollback bounds |
| §12 Telemetry/Twin | tel_*, twin_* | RT-safe read, prediction time bound |
| §13 Audit | audit_* | Authority event recording, anchor verification, tenant scoping |
| §14 Concurrency | conc_* | RT restrictions, thread safety |

The SECURITY-CORE profile (Security Architecture §10.1) requires the cap_*, err_*, audit_*, scf_*, and ail_* vector sets to pass in full.

---

## 17. Reference C Header Excerpt

```c
#ifndef TRILUX_TSI_H
#define TRILUX_TSI_H

#include <stdint.h>

#define TSI_MAJOR 1
#define TSI_MINOR 0
#define TSI_PATCH 0

typedef int32_t tsi_status_t;

typedef struct { uint32_t struct_size, abi_version; } tsi_header_t;

typedef struct { uint64_t value; uint32_t epoch, type_tag; } tsi_handle_t;

typedef struct { uint16_t major, minor, patch; } tsi_version_t;

/* ... struct and call declarations per §3–§13 ... */

#endif /* TRILUX_TSI_H */
```

The authoritative header is generated from the normative definitions in this manual and shipped with the conformance harness; hand-edited copies are not authoritative.

---

## 18. Open Questions Carried Forward

1. **Decoder plugin isolation mechanism (blocking for M3):** process isolation vs. hardware enclave vs. capability-domain separation, with the RT-1 latency constraint as the deciding factor. This manual reserves decoder_id as an opaque uint32_t so the choice does not affect the ABI.
2. **Trust-score representation (blocking for full SI-9 model checking):** whether tsi_trust_view_t should carry a scalar score or a per-dimension vector. The struct reserves trailing space for a vector extension in a future minor version.
3. **Syndrome metadata rights (blocking for multi-tenant deployments):** default scope for TSI_Q_FLAG_SYNDROME_META in tenant isolation domains.
4. **Forensic snapshot format (blocking for L2+ incident response):** what tsi_ledger_anchor and the degradation ladder capture, and under what confidentiality constraints.

---

*TriLux OS — One fabric. Three intelligences. Light speed. Every call is versioned, every right is attenuated, every authority event is anchored, and no struct is read without first checking its size.*
