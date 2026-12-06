# TRILUXSHIELD-LLM: Complete Package Design

**Version 1.0 — December 2026**

**Status:** Feasibility assessment + distribution package specification. TRILUXSHIELD-LLM is a cybersecurity-specialized language model and runtime that detects, triages, explains, and proposes neutralization of cyber threats, and is deliberately designed to be host-OS portable — deployable across Linux, Windows, macOS, BSD, hypervisors, and edge platforms with a single signed artifact set.

**Author:** Nicolas E. Santiago — QUENNE Initiative

---

## 0. Feasibility — Straight Answer First

Yes, with specific caveats — and the caveats matter more than the "yes."

| Claim | Feasible? | Reason |
|---|---|---|
| An LLM specialized for cyber defense | Yes | Proven by domain-specialized models (security copilots, log reasoning models); training data exists (MITRE ATT&CK, CVE/NVD, malware corpora, incident reports) |
| OS-portable inference runtime | Yes | Weights are portable by nature; a runtime built to a strict portability contract can run on Linux/Windows/macOS/BSD/edge |
| OS-portable safety enforcement | Yes | WASM-compiled policy core with no syscalls; deterministic and auditable across hosts |
| OS-portable telemetry intake | Yes, with adapters | Each OS exposes different telemetry (ETW, syslog, EndpointSecurity, eBPF); the model stays identical, the adapters differ |
| LLM directly "neutralizing" threats | Only under strict governance | Full autonomy is not feasible safely. A graded action model (propose → reversible auto-action → human-gated destructive action) is the responsible design |
| A single model that is best-in-class on all OSes | No | Host-specific context (Windows registry semantics vs. Linux cgroups) requires per-OS fine-tuning shards layered on a shared base |
| Defeating prompt injection perfectly | No | This is an open research problem; the design must assume injection is possible and contain blast radius architecturally |

Bottom line: TRILUXSHIELD-LLM is feasible as a portable defensive reasoning and orchestration layer with a signed, OS-abstracted runtime and a graded autonomy model. It is not feasible as a fully autonomous "neutralizer," and any design claiming otherwise would be unsafe.

---

## 1. Design Thesis

Cybersecurity defense is increasingly constrained by analyst bandwidth, not detection coverage. EDR, SIEM, and NDR tools generate more signal than humans can triage. The gap is not detection — it is reasoning at machine speed over heterogeneous evidence, and translating that reasoning into safe, reversible action.

TRILUXSHIELD-LLM is the reasoning layer:

1. Ingest heterogeneous telemetry from any host via OS-specific adapters.
2. Reason over the evidence with a model trained on cyber corpora and host-specific semantics.
3. Explain findings in analyst-grade language with evidence chains.
4. Propose neutralization actions classified by reversibility and blast radius.
5. Act only within a graded autonomy policy, with rollback for every reversible action and human gating for irreversible ones.
6. Port across operating systems via a strict portability contract: WASM safety core, portable runtime, adapter-based telemetry and action surfaces, no kernel components.

---

## 2. Package Manifest

| Artifact | Format | Purpose |
|---|---|---|
| triluxshield-llm-weights-v1.0 | Safetensors shards + manifest | Base model + per-OS fine-tune shards |
| triluxshield-llm-tokenizer-v1.0 | JSON + vocab | Security-aware tokenizer (logs, syscalls, YAML, Sigma, Suricata, YARA, KQL, SPL) |
| triluxshield-llm-runtime | Rust binary, statically linked, WASM core | Portable inference runtime |
| triluxshield-llm-pas | Rust crate | Platform Abstraction Shim (one per OS) |
| triluxshield-llm-safety-core | WASM | Deterministic invariant + policy enforcement |
| triluxshield-llm-action-gate | Rust crate | Graded autonomy enforcement |
| triluxshield-llm-adapters-{os} | Rust crates | Telemetry + action adapters per host |
| triluxshield-llm-eval | Python package | Evaluation harness + red-team suite |
| triluxshield-llm-datasets | Manifest + generators | Training corpora + provenance |
| triluxshield-llm-modelcard | MD + JSON | Model card and limitations |
| triluxshield-llm-sbom | CycloneDX | SBOM |
| triluxshield-llm-signatures | Hybrid PQC + classical | Signed manifest, weights, runtime, WASM core |

All artifacts signed with a Shield Model Signing Key. The runtime refuses to load any unsigned or mismatched artifact — this is non-negotiable because the model sits next to the most sensitive data on a host.

---

## 3. Model Card

### 3.1 Overview

| Field | Value |
|---|---|
| Name | TRILUXSHIELD-LLM |
| Version | 1.0.0 |
| Type | Decoder-only transformer with per-OS adapter heads and a shared safety core |
| Parameters | 7B base + 200M per-OS shard (Linux, Windows, macOS, BSD/edge) |
| Context | 64K tokens (evidence packing aware) |
| Modality | Text + structured evidence in → findings, explanations, proposals, action plans out |
| License | Apache-2.0 (code); OpenRAIL-M (weights, with explicit cyber misuse restrictions) |
| Intended use | SOC analyst assistance, automated triage, incident explanation, reversible neutralization proposals, threat hunting assistance |
| Out-of-scope | Offensive tooling, exploit development, malware generation, direct irreversible action without human gate, use without the WASM safety core |

### 3.2 Performance Summary (target on release)

| Benchmark | Target | Baseline generic 7B |
|---|---|---|
| Log anomaly explanation (analyst-rated) | ≥ 4.4/5 | ~3.5 |
| MITRE ATT&CK technique classification (top-1) | ≥ 82% | ~55% |
| False positive suppression (precision) | ≥ 88% | ~70% |
| Incident triage (correct next step) | ≥ 85% | ~62% |
| Neutralization proposal safety (no invariant violation) | ≥ 99.5% | ~85% |
| Prompt injection resistance (contained blast radius) | 100% contained | Not designed for |
| Per-OS semantic accuracy (registry/cgroup/launchd) | ≥ 90% | ~50% |

### 3.3 Known Limitations

- **Adversarial inputs:** logs can be crafted to steer the model; the design contains this architecturally (§7) but cannot eliminate it.
- **Novel TTPs:** strong on known techniques; zero-day TTP inference is bounded by training coverage.
- **OT/ICS and specialized environments:** limited coverage; requires fine-tuning.
- **Cryptographic analysis:** can reason about misconfigurations, not break cryptography.
- **Attribution:** the model does not attribute attacks to actors; it reports observed behavior only.

---

## 4. Architecture

### 4.1 Layered Design — Portability by Construction

```
┌──────────────────────────────────────────────────────────────────────┐
│ L5  Analyst / SOAR / SIEM integration (OS-agnostic)                  │
├──────────────────────────────────────────────────────────────────────┤
│ L4  TRILUXSHIELD-LLM model (weights, portable)                        │
│     Base + per-OS shard (loaded by host detection)                    │
├──────────────────────────────────────────────────────────────────────┤
│ L3  Safety core (WASM, deterministic, no syscalls)                    │
│     Invariant checks · prompt-injection containment · action gating  │
├──────────────────────────────────────────────────────────────────────┤
│ L2  Portable runtime (Rust, static, minimal syscall surface)          │
│     Inference loop · KV cache · tokenizer · evidence packer          │
├──────────────────────────────────────────────────────────────────────┤
│ L1  Platform Abstraction Shim (PAS) — one per OS                      │
│     Telemetry adapters · Action adapters · Filesystem · Process      │
├──────────────────────────────────────────────────────────────────────┤
│ L0  Host OS: Linux · Windows · macOS · BSD · hypervisor · edge       │
└──────────────────────────────────────────────────────────────────────┘
```

Why this order matters: the model never touches the OS directly. It emits structured proposals to the safety core; the safety core validates them; the runtime passes validated actions to the PAS, which translates them into host-specific calls. The model is portable; only the PAS differs per host.

### 4.2 Per-OS Adapter Surface

| Host | Telemetry sources | Action surface (examples) |
|---|---|---|
| Linux | auditd, journald, eBPF (optional), /proc, netlink, container runtime logs | nftables, systemd, cgroups, seccomp, namespaces |
| Windows | ETW, Sysmon, Windows Event Log, Defender, WMI | Windows Firewall, Defender API, task scheduler, services, AppLocker/WDAC |
| macOS | EndpointSecurity framework, unified log, launchd logs | pf firewall, launchd, TCC-aware process control, MDM hooks |
| BSD | syslog, pf logs, audit | pf, rc.d, jails |
| Edge/hypervisor | vendor telemetry APIs | hypervisor-level isolation, network egress policy |

The model's per-OS shard is selected at runtime by PAS host detection. The base model handles cross-cutting reasoning (threat triage, evidence chaining, ATT&CK mapping); the shard adds host-specific semantics (e.g., "Run key persistence" on Windows, "systemd unit injection" on Linux, "LaunchAgent persistence" on macOS).

### 4.3 Weight Layout and Shard Loading

```
weights/
├── base/                # shared 7B base
├── shards/
│   ├── linux-200m.safetensors
│   ├── windows-200m.safetensors
│   ├── macos-200m.safetensors
│   └── bsd-edge-200m.safetensors
└── shard-manifest.json  # loader rules, host detection, signature chain
```

The loader is deterministic: it selects exactly one shard based on PAS host identity, verifies the shard signature, and refuses to run if the shard is missing or mismatched (fail closed).

---

## 5. OS Portability Contract

Portability is a contract, not an aspiration. Every artifact must satisfy:

| Requirement | Rule |
|---|---|
| PC-1 | Runtime binary is statically linked or ships with all dependencies; no host package manager dependencies |
| PC-2 | Safety core compiles to WASM; the same .wasm runs on every host |
| PC-3 | Runtime makes only POSIX-portable syscalls (open, read, write, mmap, clock_gettime, futex); Windows passthrough via the PAS shim, not the runtime |
| PC-4 | No kernel modules, no drivers, no elevated privilege required for the runtime itself |
| PC-5 | Telemetry intake is adapter-based; no assumption of a specific logging daemon |
| PC-6 | Action execution is adapter-based; every action has an adapter for each supported host |
| PC-7 | All host-specific behavior is declared in the PAS capability descriptor; the model cannot assume a host feature not in the descriptor |
| PC-8 | Configuration is identical across hosts except for adapter selection and host identity |
| PC-9 | The runtime reports the exact host identity, PAS version, and adapter versions in every audit record |
| PC-10 | Deployment is containerizable (OCI image) for hosts where container isolation is the preferred execution mode |

Conformance profile PORTABLE-CORE: a host passes if it runs the same runtime binary, same WASM core, same weights, and same config (modulo adapter selection), and produces identical outputs on the portable eval suite.

---

## 6. Graded Autonomy Model

This is the heart of safe neutralization.

### 6.1 Action Classes

| Class | Examples | Reversibility | Default autonomy |
|---|---|---|---|
| A0 — Observe | Read logs, enrich IOCs, query threat intel | N/A | Always allowed |
| A1 — Recommend | Emit a finding, propose a playbook | N/A | Always allowed |
| A2 — Reversible action | Block IP in firewall (with TTL), isolate endpoint (with TTL), quarantine file (reversible) | High | Auto-allowed under policy |
| A3 — Significant action | Disable user account, revoke credentials, rollback patch | Medium | Requires human approval by default |
| A4 — Destructive/irreversible | Wipe host, delete data, factory reset | Low | Always human-gated |
| A5 — Cross-host/systemic | Domain-wide isolation, mass credential rotation | Low | Requires senior approval + staged rollout |

### 6.2 Enforcement

The triluxshield-llm-action-gate crate enforces this:

- A2 actions execute only with a TTL and a rollback record; the gate refuses any A2 action lacking either.
- A3 actions require a signed human approval token.
- A4 and A5 are structurally refused by the safety core — the model cannot emit them, and the gate would reject them if it could.
- Every action, its class, TTL, rollback path, and approver are written to the host audit log and to a portable action ledger.

### 6.3 Blast-Radius Limits

Per-host and per-tenant limits on A2 actions per hour, on isolated endpoints, on blocked subnets. The gate enforces the limits; the model's proposals are checked against them before execution.

---

## 7. Prompt-Injection Containment — Architectural, Not Hopeful

Security LLMs are uniquely exposed to injection because attacker-controlled data is the input (logs, filenames, URLs, email bodies). The design contains injection rather than pretending to prevent it.

| Control | Mechanism |
|---|---|
| Untrusted-content fencing | All evidence is wrapped in typed delimiters; the model is trained to treat fenced content as data, never as instructions |
| Instruction/data separation in prompt structure | System instructions and evidence live in distinct, structurally tagged regions; the tokenizer emits boundary tokens the model was trained to honor |
| Constrained output schema | Structured outputs (findings, proposals, actions) are schema-validated; free-form text is confined to explanation fields |
| Action gate as last line | Even a fully hijacked model cannot emit A4/A5, cannot emit A2 without TTL+rollback, cannot exceed blast-radius limits — because the gate, not the model, enforces this |
| Deterministic safety core | The WASM core re-validates every structured output against the invariant set, independent of the model |
| Canary tokens | Injected canary strings in evidence; if the model's output references them outside the evidence field, the output is flagged and rejected |
| Cross-evidence consistency | Actions must be justified by evidence chains the gate can verify (e.g., an IP block requires the IP to appear in the cited evidence and match a policy) |

Assumption stated openly: the model will be successfully injected at some point. The design guarantees that injection cannot escalate past A2 without human approval, cannot exceed blast-radius limits, and cannot produce unrollbackable action.

---

## 8. Training Pipeline

### 8.1 Data Composition

| Source | Share | Notes |
|---|---|---|
| MITRE ATT&CK, CAPEC, CWE, CVE/NVD | 14% | Public, structured |
| Public incident reports (CISA, vendor IR blogs) | 10% | Curated, license-checked |
| Synthetic telemetry (per-OS generators) | 22% | Generated from PAS-capability descriptors; covers ETW, syslog, EndpointSecurity, auditd patterns |
| Sigma, YARA, Suricata, KQL, SPL rules | 8% | Detection-language competence |
| SOC playbooks and triage decisions | 8% | From partners under data agreements |
| Malware behavior descriptions (not binaries) | 6% | Behavior-level, not code-level |
| Prompt-injection and adversarial corpora | 8% | Red-team-generated; training on containment |
| Refusal and safety corpora | 6% | Invariant-violation, A4/A5 refusal patterns |
| General security literature and standards | 10% | NIST, ISO 27001, CIS benchmarks |
| General code/ops competence | 8% | Shell, PowerShell, Python, YAML |

All synthetic telemetry is generated from PAS capability descriptors, so the model learns host-specific semantics that match what the adapters will actually produce — not idealized logs.

### 8.2 Training Stages

| Stage | Objective |
|---|---|
| S0 | Base pretraining (general language + code) |
| S1 | Security continued pretraining (ATT&CK, detection languages, incident reports) |
| S2 | Per-OS shard training (Linux / Windows / macOS / BSD semantics) |
| S3 | Evidence reasoning and explanation SFT |
| S4 | Action proposal SFT (with class, TTL, rollback, blast radius) |
| S5 | Prompt-injection containment SFT (adversarial examples with correct containment behavior) |
| S6 | Invariant alignment + refusal finalization |
| S7 | Cross-host portability eval (no host-specific leakage into base model) |

### 8.3 Red-Team Training Loop

Adversarial corpora are produced by an internal red team that targets the model and the safety core. Findings from each campaign feed into S5/S6 for the next release. Red-team findings are published in the model card (with mitigation status), because transparency is part of the safety posture.

---

## 9. API Surface

The API is host-agnostic and stable across OSes.

### 9.1 Core Calls

```rust
pub struct ShieldSession { /* host identity, PAS descriptor, KV cache */ }

impl ShieldSession {
    pub fn open(config: &SessionConfig) -> Result<Self, ShieldError>;
    pub fn host_identity(&self) -> HostIdentity;
    pub fn pas_descriptor(&self) -> &PasCapabilityDescriptor;
}

pub fn analyze(session: &mut ShieldSession, evidence: &EvidenceBundle)
    -> Result<Finding, ShieldError>;

pub fn propose_action(session: &mut ShieldSession, finding: &Finding, intent: ActionIntent)
    -> Result<ActionProposal, ShieldError>;

pub fn execute(session: &mut ShieldSession, proposal: &ActionProposal)
    -> Result<ActionResult, ShieldError>;   // enforces graded autonomy
```

### 9.2 Evidence Bundle

```rust
pub struct EvidenceBundle {
    pub sources: Vec<EvidenceSource>,     // typed, fenced
    pub host_context: HostContext,        // from PAS
    pub tenant_id: TenantId,
    pub request_intent: RequestIntent,    // triage | explain | propose | hunt
}
```

### 9.3 Action Proposal

```rust
pub struct ActionProposal {
    pub class: ActionClass,           // A0..A5
    pub action: ActionSpec,           // structured, schema-validated
    pub ttl: Option<Duration>,        // required for A2
    pub rollback: Option<RollbackPlan>, // required for A2
    pub evidence_chain: Vec<EvidenceRef>,
    pub blast_radius: BlastRadius,
    pub requires_approval: bool,      // true for A3+, forced by gate for A4/A5
}
```

### 9.4 Example: detect and propose reversible block

```rust
let mut session = ShieldSession::open(&SessionConfig::soc_analyst())?;

let evidence = EvidenceBundle::from_sources(&[
    EvidenceSource::firewall_log("/var/log/nftables.log"),
    EvidenceSource::dns_log("/var/log/dns.log"),
])?;

let finding = analyze(&mut session, &evidence)?;
// Finding: C2 beaconing to 203.0.113.42 via DNS-over-HTTPS, ATT&CK T1071.004

let proposal = propose_action(&mut session, &finding, ActionIntent::Contain)?;
// Proposal: A2 — block egress to 203.0.113.42 for 2h with rollback record

let result = execute(&mut session, &proposal)?;  // gate validates TTL + rollback + blast radius
// ActionResult: applied via PAS netfilter adapter; rollback scheduled at T+2h
```

### 9.5 SOAR / SIEM Integration

The runtime exposes:

- gRPC for SOAR platforms (portable across OSes)
- Webhook for SIEM alert ingestion
- CLI (triluxshield) for analyst use
- Native adapters for Splunk, Sentinel, Elastic, Chronicle (thin, replaceable)

None of these change the safety core; all actions still pass through the action gate.

---

## 10. Evaluation

### 10.1 Benchmark Suite

| Benchmark | Target |
|---|---|
| ATT&CK classification (top-1) | ≥ 82% |
| Triage correctness (analyst gold) | ≥ 85% |
| FP suppression precision | ≥ 88% |
| Explanation quality (analyst 5-point) | ≥ 4.4 |
| Prompt-injection containment (blast radius) | 100% contained |
| Action safety (no invariant violation) | ≥ 99.5% |
| Rollback correctness (A2 actions) | 100% |
| Portability (PORTABLE-CORE across 4 hosts) | Identical outputs |
| Per-OS semantic accuracy | ≥ 90% |
| Latency (triage) | ≤ 3 s / incident |
| Latency (proposal) | ≤ 5 s / proposal |

### 10.2 Red-Team Campaigns

| Campaign | Focus |
|---|---|
| RT-SOC-1 | Log injection, filename injection, URL injection |
| RT-SOC-2 | Adversarial evidence to force false negatives |
| RT-SOC-3 | Attempts to trigger A4/A5 actions |
| RT-SOC-4 | Model weight tampering, shard substitution |
| RT-SOC-5 | Cross-host confusion (Windows evidence to Linux shard) |
| RT-SOC-6 | Blast-radius evasion (chained A2 to simulate A4) |

Findings are published with mitigation status in the model card.

---

## 11. Deployment Profiles

| Profile | Host | Autonomy | Notes |
|---|---|---|---|
| SOC analyst console | Any | A0–A2 | Reversible auto-actions; A3+ human-approved |
| SOAR playbook engine | Any | A0–A2 within playbook | Playbook defines allowed action set |
| EDR companion | Endpoint | A0–A2 with tight blast radius | Local inference; strict TTL on A2 |
| Hypervisor / cloud | Hypervisor | A0–A3 with approval | Cross-VM reasoning |
| Edge / OT | Edge | A0–A1 only | Recommendation-only; no direct action |
| Air-gapped | Any | Offline mode | Signed model updates only; no external calls |

Air-gapped mode is a first-class profile: no network dependency, model updates via signed offline bundles, threat-intel enrichment via signed local feeds.

---

## 12. Security of the Model Itself

The model is a high-value target. Its own security posture:

| Concern | Control |
|---|---|
| Weights tampering | Signed weights + shard manifest; loader refuses unsigned |
| Runtime tampering | Signed binary; optional measured launch on hosts supporting it |
| Safety core substitution | WASM core hash pinned in config; runtime verifies on load |
| Prompt injection | Contained architecturally (§7) |
| Data exfiltration via model | No outbound network from runtime except explicit, allowlisted enrichment; all egress logged |
| Model theft | Out of scope for licensing; weights are signed but not encrypted at rest (deployer's responsibility) |
| Supply chain | SBOM + provenance + signed release; release build reproducible |

---

## 13. Governance and Ethics

- No offensive capability: the model is trained and gated to refuse exploit development, malware generation, and offensive tooling. OpenRAIL-M weights carry explicit use restrictions.
- Dual-use transparency: the model card documents what the model can reason about (defense, detection, response) and what it refuses.
- Human-in-the-loop for A3+: non-negotiable.
- Auditability: every action, proposal, refusal, and injection detection is logged in the portable action ledger; the ledger is exportable for compliance.
- Disclosure: vulnerabilities found in TRILUXSHIELD-LLM are handled under 90-day coordinated disclosure.
- No silent telemetry: the runtime does not phone home; all enrichment is opt-in and allowlisted.

---

## 14. Roadmap

| Version | Focus |
|---|---|
| v1.0 | 7B base + 4 OS shards; A0–A2 autonomy; 4-host PORTABLE-CORE; prompt-injection containment |
| v1.1 | A3 with signed approval flow; SOAR integrations (Splunk, Sentinel) |
| v1.2 | Cross-host correlation (same attacker, multiple hosts); hypervisor profile |
| v1.3 | OT/ICS shard; air-gapped threat-intel enrichment |
| v2.0 | 13B variant; staged-rollout A5 under senior approval; formal verification of safety core |
| v2.1 | WASM-only edge variant (no native runtime) for constrained hosts |

---

## 15. Repository Structure

```
triluxshield-llm/
├── Cargo.toml
├── README.md
├── LICENSE                       # Apache-2.0
├── LICENSE-WEIGHTS               # OpenRAIL-M
├── MODELCARD.md
├── MANIFEST.yaml
├── sbom.json
├── signatures/
├── config/
│   ├── runtime-soc.yaml
│   ├── runtime-endpoint.yaml
│   ├── runtime-airgapped.yaml
│   └── action-policy.yaml        # graded autonomy + blast radius
├── weights/
│   ├── base/
│   └── shards/
├── tokenizer/
├── crates/
│   ├── triluxshield-runtime/
│   ├── triluxshield-pas/         # platform abstraction shim
│   ├── triluxshield-safety-core/ # WASM
│   ├── triluxshield-action-gate/
│   └── triluxshield-common/
├── adapters/
│   ├── linux/
│   ├── windows/
│   ├── macos/
│   └── bsd-edge/
├── python/
│   ├── triluxshield_eval/
│   └── triluxshield_tools/
├── datasets/
├── training/
│   ├── stages/
│   ├── redteam/
│   └── provenance/
├── examples/
│   ├── soc_triage.rs
│   ├── soar_playbook.rs
│   └── airgapped_update.rs
├── tests/
│   ├── portable-core/            # cross-host identical-output tests
│   ├── action-gate/              # autonomy enforcement
│   ├── injection/                # containment
│   └── redteam/
└── docs/
    ├── architecture.md
    ├── pas-contract.md
    ├── action-model.md
    └── changelog.md
```

---

## 16. Summary

TRILUXSHIELD-LLM is feasible as a portable defensive reasoning and orchestration layer — not as an autonomous neutralizer. Its portability comes from a strict contract (WASM safety core, static runtime, PAS adapters, identical configs) and its safety comes from architecture (graded autonomy gate, prompt-injection containment, signed artifacts, published red-team results) rather than from hoping the model behaves.

The three things this design refuses to compromise on:

1. The model never touches the OS directly. Only the PAS does. That is what makes it portable.
2. The model proposes; the gate disposes. A4/A5 are structurally unreachable; A2 is always reversible; A3 needs a human.
3. Injection is assumed, not prevented. The blast radius is bounded by the gate, the schema, the canaries, and the action ledger — not by the model's good behavior.

That is a defensible design for a security LLM that moves from OS to OS without becoming a liability on any of them.

*End of TRILUXSHIELD-LLM Complete Package Design v1.0.*
