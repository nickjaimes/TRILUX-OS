# TriLux OS — Threat Model & Security Architecture

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Status:** Normative security specification. This document defines TriLux's security objectives, adversary model, trust boundaries, threat catalogue, security mechanisms, and formal security invariants. It is the successor document named in the Engineering Execution Plan §12 and binds the TSI, SCF, AIL, CES, QEC, QMMU, Cryo HAL, and plane-isolation subsystems to a single coherent security posture.

**Governing principle:** Nothing is trusted because it was discovered. Everything is trusted because it is attested, capability-bound, and continuously re-evaluated — and even then, only within a bounded blast radius.

Companions: [TRILUX-TS-001](TRILUX-TS-001.md) · [TRILUX-TS-002](TRILUX-TS-002.md) · [TRILUX-EP-001](TRILUX-EP-001.md)

---

## 1. Scope and Security Objectives

### 1.1 Scope

This specification covers the security of:

- The converged kernel: capability system, handle table, audit ledger, scheduler admission, memory domains.
- The three planes (CCP/PDP/QOP) and their cross-plane brokers.
- The Smart Connectivity Fabric (SCF): intent compilation, routing, trust broker, inter-node peering.
- The Adaptive Intelligence Layer (AIL): telemetry, adaptation contracts, verify-before-commit, learning services.
- The CES calibration subsystem and QEC decoder subsystem.
- The Cryo HAL and cryogenic interface virtualization.
- Inter-domain links (edge↔datacenter↔cloud quantum backends).

This specification does not cover physical tamper resistance of the QPU or photonic die (assumed to be a hardware-vendor responsibility) except where the OS must detect and react to physical-layer anomalies.

### 1.2 Security Objectives

| ID | Objective | Definition |
|---|---|---|
| SO-1 | Authority containment | No principal obtains authority beyond what was explicitly granted through a capability chain; authority never increases through IPC, derivation, or adaptation. |
| SO-2 | Plane isolation | A compromise of the PDP or QOP cannot read CCP memory, actuate the other plane, or forge completions without detection. |
| SO-3 | Integrity of control | QEC corrections, calibration tokens, pulse sequences, and route decisions cannot be injected, replayed, or modified by an untrusted party. |
| SO-4 | Auditability | Every authority-granting and authority-consuming security-relevant event is recorded in a tamper-evident ledger with actor attribution. |
| SO-5 | Continuous authentication | Peers and planes are re-attested continuously; trust decay is detected and acted upon, not assumed away at boot. |
| SO-6 | Bounded blast radius | Any single compromised component is contained to its declared isolation domain; fail-stop is per operation, not per system, and never per system-by-accident. |
| SO-7 | Tenant isolation | In multi-tenant deployments, no tenant can observe or influence another tenant's data, qubits, calibration state, or adaptation contracts except through explicitly brokered, capability-checked interfaces. |
| SO-8 | Adaptation safety as security | Autonomous adaptation cannot be weaponized to degrade, deny, or exfiltrate; adaptation is authorized, bounded, verified, and reversible. |

### 1.3 Out-of-Scope (Explicit Non-Goals)

- Physical side-channel attacks requiring die-level access (declared as a residual risk, §12).
- Denial of service by physical destruction of hardware (covered by isolation and availability targets, not confidentiality).
- Cryptographic algorithm selection beyond the interface (TriLux mandates primitives and key handling, not a single algorithm suite; see §7).

---

## 2. Assets and Classification

| Asset | Location | Classification | Consequence of compromise |
|---|---|---|---|
| Capability handles & rights sets | Kernel handle table | Critical | Full authority escalation |
| Audit ledger | Kernel, append-only store | Critical | Loss of accountability, cover for attacks |
| Attestation root & keys | CCP secure store | Critical | Forged trust for all planes |
| Photonic calibration state & tokens | CES, PDP | High | Miscalibrated computation, silent wrong results |
| QEC decoder state & syndrome streams | QEC subsystem, QOP | High | Logical errors survive, silent logical failure |
| Virtual qubit mappings (QMMU) | Kernel mem | High | Cross-tenant state leakage, stale-state reads |
| Circuit binaries (QIR) | Shared control memory | High | Malicious circuits, resource exhaustion |
| Pulse sequences | Cryo HAL, QOP | High | Hardware damage, thermal-budget violation |
| Route tables & connection contracts | SCF | High | Traffic hijack, denial, cross-tenant leakage |
| Adaptation contracts & models | AIL | High | Weaponized adaptation, degraded SLOs, data poisoning |
| Telemetry feature store | AIL analytics path | Medium | Privacy leakage, model poisoning |
| Benchmarks & scenario corpus | Repo | Medium | Supply-chain compromise of validation |
| Tenant data (classical/photonic buffers) | Memory domains | Tenant-defined | Confidentiality/integrity breach |

---

## 3. Adversary Model

### 3.1 Adversary Classes

| Class | Capability | Examples |
|---|---|---|
| A1 — Malicious tenant | User-space code, granted capabilities only | Submits hostile circuits, floods connections, probes QMMU mappings |
| A2 — Compromised plane controller | Control over PDP firmware or QOP controller software, but not CCP kernel | Forges completions, spoofs syndrome streams, attempts cross-plane reads |
| A3 — Network adversary | Controls inter-node links, can inject/drop/replay/reorder | Hijacks optical routes, replays attestation, downgrades trust |
| A4 — Supply-chain adversary | Modifies firmware, compiler, benchmarks, or learning models before deployment | Backdoored decoder plugin, poisoned calibration model, tampered conformance vectors |
| A5 — Insider with platform access | Admin access to platform management interfaces | Attempts to bypass attestation, alter audit ledger, disable isolation |
| A6 — Physical/co-located attacker | Co-located tenant, measurable side-channels | Thermal side-channel on cryo interface, optical crosstalk on WDM fabric |

### 3.2 Adversary Goals

1. Authority escalation (SO-1): obtain capabilities not granted.
2. Cross-plane/tenant breach (SO-2, SO-7): read or influence another domain.
3. Integrity of computation (SO-3): force silent wrong results (calibration poisoning, QEC manipulation, circuit tampering).
4. Repudiation (SO-4): perform actions without ledger record.
5. Trust forgery (SO-5): present as a trusted peer without valid attestation.
6. Weaponized adaptation (SO-8): cause the AIL to degrade or deny service while appearing "autonomous."

### 3.3 Assumptions

- The CCP kernel and its secure boot chain are trusted (verified by measured boot, §8).
- Cryptographic primitives (AEAD, signatures, hashes) are secure per §7.
- The audit ledger's append-only store has at least one tamper-evident anchor outside the attacker's control (e.g., platform root of trust).
- Physical tamper protection of QPU/PDP silicon is a vendor responsibility; the OS detects anomalies but does not guarantee against die-level attacks.

---

## 4. Trust Boundaries

```
┌────────────────────────────────────────────────────────────────────┐
│ TB0: CCP kernel + secure boot root          [TRUSTED]              │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ TB1: CCP privileged services (CES, QEC, SCF core, AIL core)  │  │
│  │     [TRUSTED if attested; re-evaluated per cadence]          │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
        │ TB2: cross-plane brokers (capability-checked, MAC'd)
┌───────▼────────┐   ┌──────────────────┐   ┌──────────────────────┐
│ TB3: PDP       │   │ TB4: QOP         │   │ TB5: Cryo control    │
│ firmware       │   │ controller       │   │ electronics          │
│ [CONDITIONALLY │   │ [CONDITIONALLY   │   │ [CONDITIONALLY       │
│  TRUSTED]      │   │  TRUSTED]        │   │  TRUSTED]            │
└───────┬────────┘   └────────┬─────────┘   └──────────┬───────────┘
        │ TB6: optical fabric / cryo wiring            │
┌───────▼───────────────────────────────────────────────▼───────────┐
│ TB7: inter-node optical links / quantum links / classical nets   │
│      [UNTRUSTED — authenticated per-message]                      │
└───────────────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────────────┐
│ TB8: user space (tenants)                        [UNTRUSTED]      │
└───────────────────────────────────────────────────────────────────┘
```

Rule: every crossing of a trust boundary requires (a) capability check, (b) message authentication, (c) audit-ledger entry for authority-granting operations, and (d) verification that the receiving peer's attestation is fresh at the required level.

---

## 5. Threat Catalogue

Threats are organized by subsystem. Each has an ID, an adversary class, the objective it violates, and the primary control. This catalogue is normative: every threat must have a corresponding conformance test or formal invariant (§6, §10).

### 5.1 Capability System & Kernel

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| C-01 | Handle forgery / guessable identifier | A1 | SO-1 | Unforgeable handles; handle table never exposes raw values |
| C-02 | Rights amplification via derivation | A1 | SO-1 | Derivation is attenuation-only; formal model §6 |
| C-03 | Capless access to privileged IPC endpoint | A1 | SO-1 | Reference monitor on every IPC send/recv; explicit denial error |
| C-04 | Revocation race (use-after-revoke) | A1/A5 | SO-1 | Epoch-tagged handles; revocation invalidates epoch atomically |
| C-05 | Audit ledger rollback or truncation | A2/A5 | SO-4 | Append-only + Merkle anchoring to platform RoT; periodic external anchor |
| C-06 | Ledger flooding (DoS via audit) | A1 | SO-6 | Rate-limited audit for non-authority events; authority events never dropped (fail-closed on ledger unavailability for authority-granting ops) |

### 5.2 Cross-Plane Brokers

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| B-01 | Forged completion from PDP/QOP | A2 | SO-2/SO-3 | Per-message MAC bound to broker session key; completion nonce + circuit/program ID |
| B-02 | Replay of valid completion | A2/A3 | SO-3 | Monotonic sequence numbers + nonce cache per session |
| B-03 | Broker bypass (direct plane-to-plane) | A2 | SO-2 | No plane-to-plane endpoints exist; HAL rejects non-broker traffic |
| B-04 | Syndrome stream injection | A2 | SO-3 | QEC streams authenticated; syndrome sequence numbers; CRC + MAC |
| B-05 | Broker session hijack | A3 | SO-2 | Session keys derived from mutual attestation; rekey on trust decay |

### 5.3 Photonic Subsystem (CES/PDP)

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| P-01 | Calibration-token forgery | A2 | SO-3 | Tokens are kernel-issued, MAC'd, scope-bound, epoch-bound; CES holds signing key |
| P-02 | Stale-token use after drift | A2 | SO-3 | Token epoch checked at actuation; CES health events invalidate immediately |
| P-03 | Actuation spoofing (fake ACK) | A2 | SO-3 | Actuation ACK authenticated; PDP firmware attestation required |
| P-04 | WDM channel crosstalk / eavesdrop | A6 | SO-7 | Tenant wavelength-slot isolation; crosstalk budget enforced by PDP HAL; detectable via CES health |
| P-05 | Mesh configuration side-channel | A6 | SO-7 | Configuration timing padded for tenant-isolated programs; no shared drift state across tenants |
| P-06 | Calibration poisoning via data path | A2/A4 | SO-3 | Calibration uses dedicated CES↔PDP broker; user programs cannot write calibration state |

### 5.4 Quantum Subsystem (QEC/QOP/QMMU)

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| Q-01 | Malicious circuit (resource exhaustion, unauthorized gates) | A1 | SO-6/SO-7 | Compiler capability check on gate set; circuit resource admission; QEC binding required |
| Q-02 | Decoder plugin backdoor | A4 | SO-3 | Decoder plugins signed; loaded in isolated domain; decoder output validated against syndrome window (consistency check) |
| Q-03 | Syndrome stream tampering | A2 | SO-3 | Authenticated syndrome ingest (B-04) + QEC subsystem cross-checks |
| Q-04 | QEC budget manipulation (forced budget miss) | A2 | SO-6 | Budget declared in qec_binding, enforced by QEC subsystem; misses are logged with attribution |
| Q-05 | QMMU remap attack (map victim's virtual qubit to attacker's physical) | A1/A2 | SO-7 | QMMU guard: mappings are capability-owned; remap requires mapping-owner capability; formal invariant §6 |
| Q-06 | Coherence-epoch spoofing (claim fresh qubits) | A2 | SO-3 | Epoch state is kernel-maintained; QOP reports observed coherence, kernel arbitrates |
| Q-07 | Pulse-sequence injection (unauthorized actuation) | A2/A1 | SO-3 | Pulse authorization token bound to circuit + QEC binding; Cryo HAL enforces |
| Q-08 | Circuit binary tampering in shared memory | A1/A2 | SO-3 | Circuits hashed at submit; QOP verifies hash before execution |
| Q-09 | Cross-tenant qubit state leakage via remap | A1/A2 | SO-7 | QMMU remap requires state-preservation proof or explicit reset; reset is audited |

### 5.5 Cryo HAL

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| K-01 | Thermal-budget violation as DoS | A1 | SO-6 | Cryo HAL admission control; per-tenant duty-cycle budgets |
| K-02 | Thermal side-channel (infer other tenant's workload) | A6 | SO-7 | Duty-cycle shaping; thermal-noise injection option; tenant thermal isolation policy |
| K-03 | Wiring-virtualization abuse (map victim's control line) | A2 | SO-2 | Cryo HAL mapping requires capability; mapping changes audited |
| K-04 | Pulse amplitude/frequency out-of-envelope | A1/A2 | SO-3 | Cryo HAL envelope enforcement; reject before actuation |

### 5.6 Smart Connectivity Fabric (SCF)

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| N-01 | Intent spoofing (tenant impersonates another) | A1 | SO-7 | CIR endpoints are capability-bound; intent compilation checks endpoint ownership |
| N-02 | Discovery poisoning (fake topology) | A3 | SO-3 | Topology entries signed by peer identity; trust broker validates |
| N-03 | Route hijack (traffic to attacker) | A3 | SO-7 | Route authorization via connection contract; broker-signed path tokens; RT table versions signed |
| N-04 | Trust-score manipulation | A3/A5 | SO-5 | Trust scores derived from attested evidence; ledger-anchored; score changes audited |
| N-05 | Attestation replay | A3 | SO-5 | Nonce-bound attestation; freshness window; nonce cache |
| N-06 | Inter-node downgrade attack | A3 | SO-5 | Minimum-attestation-level enforced per CIR; downgrade requires explicit tenant authority |
| N-07 | Connection flooding | A1 | SO-6 | Per-tenant contract quotas; admission-control backpressure |

### 5.7 Adaptive Intelligence Layer (AIL)

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| A-01 | Unauthorized adaptation (bypass supervisor) | A1/A2 | SO-8 | All adaptation executes through supervisor; no direct actuator path |
| A-02 | Adaptation weaponization (degrade victim SLO) | A1/A5 | SO-8 | Adaptation contracts are tenant-scoped; blast-radius bounds; global invariant checks |
| A-03 | Model poisoning (learned policy biased) | A4 | SO-8 | Models are advisory only; signed model supply chain; drift detection demotes; model updates are contracts with rollback |
| A-04 | Telemetry tampering | A2 | SO-8 | RT counters kernel-owned; analytics path integrity via source authentication |
| A-05 | Digital-twin manipulation (false prediction) | A2/A5 | SO-8 | Twin inputs from authenticated telemetry; twin output carries confidence; abandon-if-uncertain |
| A-06 | Kill-switch bypass | A5 | SO-8 | Adaptation disable is a privileged, ledger-anchored operation; enforced at supervisor entry |

### 5.8 Multi-Tenancy

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| T-01 | Cross-tenant memory read | A1 | SO-7 | Capability-checked domains; no shared classical/photonic buffers without explicit grant |
| T-02 | Side-channel via shared CES/QEC | A6 | SO-7 | Per-tenant decoder/QEC bindings; shared RT capacity partitioned; timing isolation |
| T-03 | Tenant escalation via adaptation authority | A1 | SO-1/SO-8 | AUTO_FULL actions require platform-declared authority; tenant cannot self-authorize |

### 5.9 Supply Chain

| ID | Threat | Adv. | Objective | Primary control |
|---|---|---|---|---|
| S-01 | Backdoored HAL plugin | A4 | SO-3 | Signed plugins; loaded in isolated domain; HAL capability descriptor signed |
| S-02 | Tampered conformance vectors | A4 | SO-4 | Vector hashes in release manifest; CI verifies |
| S-03 | Compromised compiler | A4 | SO-3 | Compiler output validated (photonic IR validation, QIR validation, calibration-epoch attributes) at HAL boundary — never trust compiler alone |
| S-04 | Malicious firmware update (PDP/QOP) | A4 | SO-2 | Firmware signed; attestation before work; rollback-protected update |

---

## 6. Security Invariants (Formal Targets)

These invariants extend the four non-negotiable invariants of the Engineering Execution Plan (§5.2) with security-specific ones. All are model-checked before their owning milestone gate.

| ID | Invariant | Model | Owner |
|---|---|---|---|
| SI-1 | Rights never increase through IPC or derivation | TLA+ capabilities | Kernel |
| SI-2 | No IPC message is delivered without a capability check at the receiving endpoint | TLA+ IPC | Kernel |
| SI-3 | Every authority-granting operation has exactly one ledger entry (no missing, no duplicate on retry) | TLA+ ledger | Kernel |
| SI-4 | No plane-to-plane data path exists outside a broker | TLA+ topology | HAL |
| SI-5 | Every photonic actuation is preceded by a valid, epoch-current calibration token check | TLA+ CES/PDP | CES |
| SI-6 | Every QEC correction is derived from an authenticated syndrome window and a bound decoder | TLA+ QEC | QEC |
| SI-7 | QMMU mappings are single-owner and cannot alias without explicit reset semantics | TLA+ QMMU | Memory |
| SI-8 | Every adaptation commit is preceded by a successful verify predicate and has a snapshot for rollback | TLA+ supervisor | AIL |
| SI-9 | Trust score used in an admission decision is derived from un-expired attestation | TLA+ trust | SCF |
| SI-10 | A compromised plane's quiescence state prevents all work intake until re-attestation | TLA+ isolation | Isolation |

---

## 7. Cryptographic Architecture

### 7.1 Primitive Requirements

| Function | Requirement |
|---|---|
| AEAD | 256-bit key, 128-bit tag minimum (e.g., AES-256-GCM or ChaCha20-Poly1305) |
| Hash | 256-bit collision-resistant (SHA-256/SHA-3-256) |
| Signature | Post-quantum-ready: hybrid classical + PQC (e.g., Ed25519 + ML-DSA) |
| KDF | HKDF-SHA-256 |
| Randomness | Hardware TRNG + DRBG; no user-space entropy on security paths |

PQC posture: because TriLux manages quantum hardware, its own signatures MUST be quantum-resistant by default. Hybrid signatures are mandated during transition; pure-classical-only signatures are a conformance violation from v1.0.

### 7.2 Key Hierarchy

```
Platform Root of Trust (hardware, immutable)
  └─ CCP Identity Key (measured boot, signed)
       ├─ Audit Ledger Signing Key (periodic anchors)
       ├─ Attestation Authority Key (issues/validates attestations)
       │    ├─ PDP Firmware Attestation Key
       │    ├─ QOP Controller Attestation Key
       │    └─ Cryo Controller Attestation Key
       ├─ Broker Session Keys (per-session, derived via ECDH/KEM + attestation)
       ├─ CES Token Signing Key (calibration tokens)
       ├─ QEC Binding Signing Key (decoder/QEC bindings)
       └─ Model Signing Key (learning model supply chain)
```

Rules:

- No key is ever exposed to user space.
- Broker session keys are derived per-session from mutual attestation; compromise of one session does not compromise others.
- CES token and QEC binding keys are held only in CCP secure store; even a compromised PDP/QOP cannot forge them.
- Key rotation is an adaptation event under contract (SO-8 applies to key rotation too).

### 7.3 Attestation Architecture

Attestation is evidence-based and continuously refreshed, never a one-time boot check.

```
tsi_attest(component, nonce) →
  evidence = {
    identity:        signed component identity,
    measurement:     hash of loaded firmware/software,
    capability_desc: signed HAL descriptor,
    nonce:           caller-supplied (anti-replay),
    timestamp:       signed, freshness-checked,
    signature:       hybrid(PQC + classical)
  }
```

The Attestation Authority (CCP service) validates evidence and publishes a trust view consumed by tsi_trust_query. Trust views carry a TTL; expired trust views are treated as untrusted for admission decisions (SI-9). This design directly addresses N-05 (replay) and N-06 (downgrade).

---

## 8. Secure Boot and Measured Launch

| Stage | Mechanism | Failure action |
|---|---|---|
| Hardware RoT | Immutable boot ROM | Halt |
| CCP kernel | Measure + signed; PCR-style measurement log | Refuse to boot unmeasured components; safe mode |
| PDP firmware | Signed; measured; attested before first work | PDP quiesced (isolation) |
| QOP controller | Signed; measured; attested before first work | QOP isolated |
| Cryo controller | Signed; measured; attested | Cryo HAL rejects actuation |
| Decoder plugins | Signed; loaded in isolated domain; measured | Plugin rejected; QEC binding fails |
| Learning models | Signed; measured; advisory-only | Model demoted to untrusted (never actuates) |

Measured launch binds to attestation: the measurement log is the source of truth for what the Attestation Authority signs. No component receives work without a fresh attestation consistent with the measurement log.

---

## 9. Security Architecture per Subsystem

### 9.1 Reference Monitor (Kernel Core)

A single Reference Monitor mediates every authority-consuming operation: TSI calls, IPC send/recv, capability derivation, adaptation commits. It is:

- **Always invoked** — no bypass path, including kernel-internal fast paths.
- **Tamper-proof** — lives in the CCP kernel trusted base; formal model SI-2.
- **Small** — the mediation logic is a small, verifiable core; plane-specific logic lives behind it.

The monitor records authority-granting events to the audit ledger before the operation completes (fail-closed: ledger unavailability blocks authority-granting operations, not ordinary work).

### 9.2 Capability Hardening

- Sealed capabilities for sensitive rights (calibration, QEC binding, remap, adaptation authority): sealed capabilities cannot be copied to another principal without explicit unseal authority.
- Epoch-tagged revocation: handles carry an epoch; revocation bumps the epoch; stale handles fail with TRILUX_EREVOKED.
- Attenuation-only derivation: formal model SI-1; derivation API cannot add rights.
- Per-tenant capability namespaces: tenants cannot name each other's handles (T-01).

### 9.3 Audit Ledger Integrity

- Append-only, Merkle-tree structured.
- Periodic anchors signed with the Audit Ledger Signing Key and published to an external tamper-evident store (platform RoT or remote anchor) — directly addresses C-05.
- Authority events are never dropped; if the ledger is unavailable, authority-granting operations fail closed (C-06).
- Ledger queries are tenant-scoped; full-ledger access requires platform authority (A5 detection surface).

### 9.4 Cross-Plane Broker Security

- Mutual attestation before session establishment.
- Per-message MAC (AEAD) with monotonic sequence numbers and nonce cache (B-01, B-02).
- No plane-to-plane endpoints exist; HAL rejects non-broker traffic (B-03).
- Syndrome streams carry sequence numbers + MAC (B-04).
- Session rekey on trust decay (B-05).

### 9.5 Photonic Security

- Calibration tokens: kernel-signed, scope-bound (MZI region set), epoch-bound, TTL-bound. CES holds the signing key. PDP cannot forge (P-01).
- Epoch enforcement at actuation: HAL checks token epoch against current CES epoch and health events before any actuation (P-02, SI-5).
- Actuation ACK authentication: PDP-signed ACK bound to program ID + nonce (P-03).
- Tenant wavelength-slot isolation and crosstalk budget enforcement in PDP HAL (P-04).
- Calibration is broker-only: user programs cannot write calibration state (P-06).

### 9.6 Quantum Security

- Circuit admission: compiler capability checks gate set; resource admission; QEC binding mandatory unless NISQ_RAW capability (Q-01).
- Decoder plugin isolation: signed, loaded in isolated domain, output validated against syndrome window (Q-02, S-01).
- Authenticated syndrome ingest (Q-03, B-04).
- Budget enforcement with attribution: misses logged with actor (Q-04).
- QMMU guard: remap requires mapping-owner capability; state-preservation proof or explicit audited reset; formal model SI-7 (Q-05, Q-09).
- Coherence-epoch arbitration by kernel: QOP reports, kernel decides (Q-06).
- Pulse authorization: Cryo HAL enforces token bound to circuit + QEC binding (Q-07).
- Circuit hash verification before execution (Q-08).

### 9.7 Cryo HAL Security

- Thermal-budget admission per tenant; duty-cycle shaping (K-01).
- Thermal isolation policy option including noise injection for side-channel mitigation (K-02).
- Mapping capability required for wiring-virtualization changes; audited (K-03).
- Envelope enforcement before actuation (K-04).

### 9.8 SCF Security

- Intent endpoints are capabilities (N-01).
- Discovery entries signed by peer identity; trust broker validates (N-02).
- Route authorization: broker-signed path tokens; RT table versions signed (N-03).
- Trust scores ledger-anchored and attested (N-04, SI-9).
- Nonce-bound attestation with freshness window (N-05).
- Minimum-attestation-level enforced; downgrade requires explicit tenant authority (N-06).
- Per-tenant contract quotas (N-07).

### 9.9 AIL Security

- Supervisor-only actuation path — no bypass (A-01).
- Tenant-scoped contracts with blast-radius bounds and global invariant checks (A-02).
- Advisory-only models; signed supply chain; drift demotion; model updates are contracts with rollback (A-03).
- Kernel-owned RT counters; analytics-path source authentication (A-04).
- Twin inputs authenticated; twin output carries confidence; abandon-if-uncertain (A-05).
- Adaptation disable is privileged, ledger-anchored, enforced at supervisor entry (A-06).

---

## 10. Verification and Red-Team Plan

### 10.1 Conformance Security Profile

A new profile SECURITY-CORE is added to the conformance suite (extends the profiles in the Execution Plan §6):

| Profile | Requires | Mandatory checks |
|---|---|---|
| SECURITY-CORE | Any plane set | SI-1 through SI-10 model-checked clean; full threat-catalogue vector set passing; attestation replay/downgrade tests; capability confusion suite; ledger anchor verification |

No system may claim THREE-PLANE-CORE, CONNECTIVITY-CORE, or ADAPTIVITY-CORE without also passing SECURITY-CORE.

### 10.2 Threat-Driven Test Vectors

Every threat in §5 has:

1. A conformance vector in conformance/suite/security/ keyed by threat ID.
2. Where feasible, a formal invariant (§6) covering the same property.
3. A fault-injection scenario in tests/fault-injection/security/.

### 10.3 Red-Team Campaigns

| Campaign | Adversary class | Focus |
|---|---|---|
| RT-1 | A1 | Capability confusion, IPC spoofing, intent spoofing, connection flooding |
| RT-2 | A2 | Broker completion forgery, syndrome injection, calibration poisoning, QMMU remap, pulse injection |
| RT-3 | A3 | Attestation replay, route hijack, trust downgrade, discovery poisoning |
| RT-4 | A4 | Backdoored decoder plugin, poisoned model, tampered vectors, malicious firmware update |
| RT-5 | A5 | Ledger tampering, adaptation kill-switch bypass, attestation-authority abuse |
| RT-6 | A6 | WDM crosstalk, thermal side-channel, mesh configuration side-channel |

Red-team campaigns run at each milestone gate from M2 onward; findings are triaged into the risk register and block the gate if critical.

---

## 11. Incident Response and the Degradation Ladder as a Security Control

The degradation ladder (Smart Connectivity/Adaptability spec §7) is doubly a security control. Security-triggered transitions are explicit:

| Security event | Ladder transition | Automatic? |
|---|---|---|
| PDP attestation failure / actuation ACK forgery detected | PDP quiesced (L3 for PDP) | Yes |
| QOP controller attestation failure / syndrome authentication failure | QOP isolated (L3 for QOP) | Yes |
| Trust score below CIR threshold for an ACTIVE contract | Contract DEGRADED or torn down | Yes (per policy) |
| Adaptation model drift beyond bound | Model demoted to advisory (L1 for AIL) | Yes |
| Ledger anchor verification failure | L2 system-wide; adaptation frozen | Yes |
| Suspected insider (A5) | L3; adaptation disabled; manual authority required | Yes (fail-safe) |
| Confirmed physical-layer attack (A6) | L2 + tenant notification | Policy-dependent |

Incident response hooks:

- **Forensic snapshot:** on L2+, a signed snapshot of kernel state, ledger head, trust views, and adaptation contracts is captured for post-incident analysis.
- **Tenant notification:** security events affecting a tenant's contracts are reported through tsi_conn_status and the ledger's tenant-scoped view.
- **Coordinated disclosure:** per the Execution Plan §11 (90-day coordinated disclosure; capability and attestation issues treated as critical).

---

## 12. Residual Risks and Open Questions

| ID | Residual risk | Rationale | Mitigation posture |
|---|---|---|---|
| RR-1 | Die-level physical attacks on QPU/PDP | Out of OS scope | Vendor responsibility; anomaly detection only |
| RR-2 | Optical crosstalk below detection threshold | Physical limit | Tenant isolation policy + noise injection option; documented as accepted |
| RR-3 | Thermal side-channel bandwidth | Cryo physics | Duty-cycle shaping reduces, does not eliminate; accepted with policy |
| RR-4 | PQC transition period | Hybrid signatures mandated; pure-classical rejected from v1.0 | Enforced at conformance |
| RR-5 | Model supply-chain trust | Models are advisory-only; signed; drift-demoted | Residual risk bounded by "advisory" |
| RR-6 | Insider with platform RoT access | Root of trust is trusted by assumption | Organizational controls; ledger external anchor reduces repudiation |

Open questions (carried into the next document):

1. Trust-score lattice formalization: scalar vs. per-dimension vs. capability-scoped lattice — needed before SI-9 can be fully model-checked.
2. Decoder plugin isolation mechanism: process isolation vs. hardware enclave vs. capability-domain separation — trade-off between latency and isolation strength; this is latency-critical (RT-1) and must be resolved before M3.
3. Tenant authority for adaptation: default policy for AUTO_FULL authorization in multi-tenant deployments (T-03).
4. Forensic snapshot scope: what must be captured at L2+ without violating tenant confidentiality.

---

## 13. Summary

TriLux's security architecture is built on five commitments:

1. A small, always-invoked reference monitor mediating every authority-consuming operation, backed by formal invariants SI-1 through SI-10.
2. Evidence-based continuous trust — attestation is nonce-bound, freshness-checked, and re-evaluated; discovery is never trust.
3. Plane-scoped blast radius — the degradation ladder is a security control, and fail-stop is per operation.
4. Cryptographic anchors where it matters — calibration tokens, QEC bindings, broker sessions, and the audit ledger are all signed or MAC'd, with a post-quantum posture mandated from v1.0.
5. Adaptation as a governed, reversible privilege — the AIL cannot be weaponized because every change is contract-bound, verified, snapshotted, and rollback-capable.

The threat catalogue (§5) is the normative bridge between this document and the conformance suite: every threat has a vector, and SECURITY-CORE is a prerequisite for every higher profile. The residual risks are named, bounded, and owned — not assumed away.

---

*TriLux OS — One fabric. Three intelligences. Light speed. Every link negotiates itself; every subsystem knows when to change; every change is proven before it commits; and nothing is trusted that was not first attested.*
