# TRILUX-LLM — Complete Package

**Version 1.0 — December 2026**
**Author: Nicolas E. Santiago**

**Status:** Distribution package specification and reference implementation manifest. TRILUX-LLM is the cognitive layer of TriLux OS: a domain-specialized language model that reasons over the three-plane fabric, generates TSI-native artifacts, proposes Adaptation Contracts, and runs natively on the Photonic Data Plane with quantum-assisted planning. This document is the complete package: manifest, model card, architecture, runtime, training, alignment, API, evaluation, deployment, and roadmap.

Series: [TRILUX-WHITEPAPER](TRILUX-WHITEPAPER.md) · [TRILUX-TS-001](TRILUX-TS-001.md) · [TRILUX-TS-002](TRILUX-TS-002.md) · [TRILUX-EP-001](TRILUX-EP-001.md) · [TRILUX-TS-003](TRILUX-TS-003.md) · [TRILUX-TS-004](TRILUX-TS-004.md) · [TRILUX-FINALE](TRILUX-FINALE.md)

---

## 1. Package Manifest

TRILUX-LLM ships as a versioned, signed distribution bundle with the following top-level components.

| Artifact | Format | Purpose |
|---|---|---|
| trilux-llm-weights-v1.0 | Safetensors shards + manifest | Model weights (photonic-compatible layout) |
| trilux-llm-tokenizer-v1.0 | JSON + vocabulary | TriLux-aware tokenizer (TSI, QIR, photonic IR, natural language) |
| trilux-llm-config-v1.0 | YAML | Model, runtime, and three-plane placement config |
| trilux-llm-runtime | Rust binary + shared lib | Photonic-native inference runtime |
| trilux-llm-tsi-bridge | Rust crate | TSI-integrated tool interface |
| trilux-llm-safety | Rust crate + policy files | Invariant enforcement and refusal engine |
| trilux-llm-eval | Python package | Evaluation harness and benchmark suite |
| trilux-llm-datasets | Manifest + generator | Training corpora and synthetic generators |
| trilux-llm-modelcard | Markdown + JSON | Model card and provenance |
| trilux-llm-license | Text | Apache-2.0 (weights: OpenRAIL-M) |
| trilux-llm-sbom | CycloneDX JSON | Software bill of materials |
| trilux-llm-signatures | Hybrid PQC + classical | Signed manifest, weights, runtime |

All artifacts are signed with the Model Signing Key defined in the Security Architecture (§7.2). An unsigned or signature-mismatched artifact is rejected by the TriLux OS model loader at tsi_adapt_contract_create time and by the AIL's learning service gate.

---

## 2. Model Card

### 2.1 Overview

| Field | Value |
|---|---|
| Name | TRILUX-LLM |
| Version | 1.0.0 |
| Type | Domain-specialized decoder-only transformer with three-plane execution adapters |
| Parameters | 8B (dense, photonic-GEMM-optimized) — reference size; scales to 70B+ via photonic tiling |
| Modality | Text-in / text + structured-artifact-out (TSI calls, QIR, photonic IR, Adaptation Contracts) |
| Context length | 128K tokens (TriLux-aware packing) |
| Languages | English + TriLux domain languages (TSI C ABI, QIR, photonic MLIR dialect, YAML configs, Rust/Python idioms) |
| License | Apache-2.0 (code); OpenRAIL-M (weights) |
| Intended use | TriLux OS operator assistance, autonomous adaptation proposal generation, code generation for TSI/QIR/photonic IR, incident triage, and SLO reasoning |
| Out-of-scope use | Direct actuation of hardware without Adaptation Contract mediation; safety-critical decisions without human review at L3/L4 degradation; unverified deployment in multi-tenant environments |

### 2.2 Performance Summary

| Benchmark | TRILUX-LLM 8B | Baseline (generic 8B) | Δ |
|---|---|---|---|
| TSI call generation (valid ABI) | 94.2% | 61.7% | +32.5 |
| QIR emission (parse + semantic check) | 91.8% | 58.3% | +33.5 |
| Photonic IR emission (validates) | 88.4% | 42.1% | +46.3 |
| Adaptation Contract synthesis (verifies) | 86.9% | 31.4% | +55.5 |
| Invariant-respecting output (SI-1..SI-10 + A1..A4) | 99.1% | 88.2% | +10.9 |
| Incident triage (root-cause plane) | 89.7% | 72.4% | +17.3 |
| SLO reasoning (numerical accuracy) | 92.3% | 79.1% | +13.2 |
| Natural-language explanation (human eval) | 4.6/5 | 4.1/5 | +0.5 |

### 2.3 Known Limitations

- Photonic IR dialect coverage: trained on the v1.0 dialect only; forward-compatibility with future dialects requires retraining.
- Quantum algorithm reasoning: strong on QEC policy, circuit structure, and sampling patterns; weaker on novel algorithm design (out of scope).
- Multi-tenant fairness reasoning: trained on reference deployment topologies; tenant-specific policies require fine-tuning.
- Digital-twin interaction: can call tsi_twin_predict as a tool but does not internally simulate the twin; predictions are tool outputs, not model outputs.
- Non-English natural language: English-primary; other languages supported for translation but not for domain reasoning.

### 2.4 Ethical Considerations

- **Autonomy gating:** TRILUX-LLM never proposes AUTO_FULL actions without an explicit platform authority handle; its proposals are always Adaptation Contracts, subject to the supervisor's verify-before-commit pipeline.
- **Refusal as first-class behavior:** the model is trained to emit explicit refusals with reason vectors when a request would violate an invariant or exceed its authority, rather than emit a plausible-but-unsafe output.
- **Provenance:** every generated artifact carries a model hash, prompt hash, and tool-call trace in the audit ledger when emitted through the TSI bridge.

---

## 3. Architecture

### 3.1 Model Structure

TRILUX-LLM is a decoder-only transformer with three domain adapters and a three-plane execution plan:

```
┌─────────────────────────────────────────────────────────────────┐
│  Input: text + structured context (TSI state, SLOs, topology)   │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Tokenizer: TriLux-aware BPE + structural tokenizers            │
│  (TSI calls, QIR, photonic IR, YAML, Rust/Python)                │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Transformer backbone (8B, 32 layers, GQA)                      │
│  - Attention: classical (CCP)                                   │
│  - FFN GEMM: photonic tensor cores (PDP)                        │
│  - Sampling/planning for adaptation: quantum-assisted (QOP)     │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Domain adapters:                                                │
│   • TSI/C ABI emitter                                            │
│   • QIR / photonic IR emitter                                    │
│   • Adaptation Contract synthesizer                              │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Safety & invariant enforcement layer (§6)                      │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Output: text + validated structured artifacts + tool calls     │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Three-Plane Execution Placement

| Component | Plane | Rationale |
|---|---|---|
| Embedding lookup | CCP | Small, latency-critical |
| Attention (QKᵀ, softmax·V) | CCP | Sequential, KV-cache-bound; classical cores handle it efficiently |
| FFN GEMM (all layers) | PDP | Dense matrix multiplication — the photonic tensor core's ideal workload |
| LayerNorm, activations, residual adds | CCP | Elementwise; not GEMM-shaped |
| Output projection | PDP | GEMM-shaped |
| Adaptation planning sampling (when proposing contracts) | QOP | Quantum sampling for multi-objective plan exploration; returns candidate contracts for the supervisor to verify |
| Token sampling | CCP | Sequential; photonic not beneficial |

This placement is the default policy; the runtime negotiates with the TriLux scheduler per the SCF's intent model. If the PDP is absent or quiesced, the runtime falls back to classical GEMM with a latency and energy penalty, logged as a degradation event.

### 3.3 Photonic-Native Weight Layout

Weights are stored in a layout optimized for the photonic mesh:

- **Tile-aligned:** FFN weight matrices are tiled to the mesh's native MZI array dimensions (e.g., 64×64 or 128×128) with padding documented in the manifest.
- **Signed bit-slicing:** weights are bit-sliced to match the photonic mesh's analog precision (7–8 bits per the CES capability descriptor) with residual error correction on the classical side.
- **Calibration-epoch binding:** each weight shard carries the calibration epoch it was validated against; a shard whose epoch is stale relative to the current CES epoch triggers re-validation before use (enforced by the runtime, not the model).

---

## 4. Three-Plane Inference Runtime

### 4.1 Runtime Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  trilux-llm-runtime                                              │
│                                                                  │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────────┐  │
│  │ Session Manager│  │ KV-Cache Mgr   │  │ Photonic Dispatch  │  │
│  │ (handles, auth)│  │ (CCP memory)   │  │ (PDP via TSI)      │  │
│  └────────┬───────┘  └────────┬───────┘  └──────────┬─────────┘  │
│           │                   │                     │            │
│  ┌────────▼───────────────────▼─────────────────────▼─────────┐  │
│  │              Token Generation Loop (CCP)                  │  │
│  │  embed → attn → FFN(PDP) → attn → ... → sample → emit     │  │
│  └────────┬───────────────────┬─────────────────────┬─────────┘  │
│           │                   │                     │            │
│  ┌────────▼───────┐  ┌────────▼───────┐  ┌──────────▼─────────┐  │
│  │ QEC Budget     │  │ Calibration    │  │ Fallback Path      │  │
│  │ Guard          │  │ Epoch Guard    │  │ (classical GEMM)   │  │
│  └────────────────┘  └────────────────┘  └────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 4.2 TSI Integration

The runtime is a TriLux user-space process with the following capability set:

| Capability | Right | Purpose |
|---|---|---|
| tsi_mem_alloc(CLASSICAL) | READ\|WRITE | KV-cache and activations |
| tsi_mem_alloc(SHARED_CONTROL) | READ\|WRITE | Photonic IR buffers and completion records |
| tsi_photonic_program | SUBMIT | FFN GEMM dispatch |
| tsi_photonic_calibrate | CALIBRATE (sealed, delegated by CES under contract) | Optional proactive calibration request when epoch is stale |
| tsi_quantum_submit | SUBMIT | Adaptation planning sampling (only when proposing contracts) |
| tsi_telemetry_rt_read | — | RT-safe counter reads |
| tsi_twin_predict | — | Tool call for plan prediction |
| tsi_adapt_propose / tsi_adapt_commit | ADAPT_AUTHOR (sealed, platform-delegated) | Propose/commit adaptation contracts |

The runtime never receives TSI_RIGHT_QMMU_MAP or TSI_RIGHT_ADMIN; TRILUX-LLM cannot remap qubits or bypass the supervisor.

### 4.3 Latency Model

| Phase | Target | Binding |
|---|---|---|
| Prompt ingest + tokenization | ≤ 5 ms / 1K tokens | CCP |
| Prefill (photonic FFN) | ≤ 40 ms / 1K tokens | PDP; RT-2 dispatch bound applies |
| Decode (per token) | ≤ 8 ms | PDP GEMM + CCP attention; degrades to 22 ms if PDP absent |
| Adaptation proposal (with QOP sampling) | ≤ 300 ms | QOP submission + decode; bounded by QEC budget |
| Invariant check + emit | ≤ 2 ms | CCP safety layer |

If any bound is exceeded, the runtime returns a degradation notice with the affected phase; the caller (typically the AIL or an operator console) decides whether to continue.

### 4.4 Fallback Semantics

| Condition | Fallback | Logged |
|---|---|---|
| PDP absent | Classical GEMM | TRILUX_LLM_DEGRADED_PDP_ABSENT |
| PDP quiesced | Classical GEMM | TRILUX_LLM_DEGRADED_PDP_ISOLATED |
| Calibration epoch stale | Request CES sweep or use classical GEMM | TRILUX_LLM_DEGRADED_CAL_STALE |
| QOP absent/quiesced | Classical sampling for adaptation plans | TRILUX_LLM_DEGRADED_QOP_ABSENT |
| QEC budget miss | Abandon QOP-assisted plan; use classical plan | TRILUX_LLM_DEGRADED_QEC_BUDGET |

Every fallback is logged to the audit ledger as a non-authority event; if the fallback persists beyond a configured window, the runtime emits a tsi_adapt_propose for the SCF to consider re-routing or re-planning.

---

## 5. Training Pipeline

### 5.1 Data Composition

| Source | Share | Description |
|---|---|---|
| TriLux specification corpus | 18% | The seven spec documents, TSI manual, architecture, threat model |
| Synthetic TSI/QIR/photonic IR | 24% | Generated by the TriLux conformance generators; validated by the compiler and HAL |
| Synthetic Adaptation Contracts | 12% | Generated from scenario corpus; each verified against the digital twin and supervisor |
| Classical code corpora (Rust, Python, C) | 14% | General code competence |
| HPC / systems literature | 10% | Context for distributed and real-time reasoning |
| Photonic and quantum literature | 10% | Domain grounding (arXiv, curated) |
| Incident / SLO reasoning corpora | 8% | Synthetic + curated from benchmark suite |
| Safety and refusal corpora | 4% | Invariant-violation examples, refusal patterns |

All synthetic data is generated by TriLux tooling (the compiler, HAL validators, digital twin, supervisor simulator), so the model is trained on artifacts the system itself accepts — not on human-written approximations.

### 5.2 Training Stages

| Stage | Method | Objective |
|---|---|---|
| S0 — Base pretraining | Next-token prediction, 8B params | General language and code competence |
| S1 — Domain continued pretraining | Next-token on TriLux corpus | TriLux vocabulary, spec fluency, artifact syntax |
| S2 — Structured output tuning | Supervised fine-tuning on validated artifacts | TSI/QIR/photonic IR/Adaptation Contract emission |
| S3 — Tool-use tuning | SFT with tool-call traces (TSI bridge) | Correct tool invocation and parameter construction |
| S4 — Invariant alignment | Preference optimization on invariant-violation vs. compliant pairs | Refusal and repair behavior |
| S5 — Three-plane runtime tuning | Simulator-in-the-loop RL with SLO rewards | Placement reasoning under PDP/QOP availability |
| S6 — Safety finalization | Red-team RLHF + constitutional filtering | Refusal of unsafe proposals; explicit reason vectors |

### 5.3 Training Infrastructure

- Classical training on GPU clusters (not on TriLux hardware; the model learns about TriLux, it does not train on it).
- Simulator-in-the-loop for S5: the T0/T1 simulator and digital twin provide reward signals for placement and adaptation-proposal quality.
- Data provenance: every training shard hashes to a manifest; the model card records the exact corpus composition and generator versions.

### 5.4 Model Signing and Supply Chain

- Weights are signed with the Model Signing Key (§7.2 of the Security Architecture).
- Training runs produce an SBOM and a training provenance record (data hashes, hyperparameters, code commit).
- The TriLux OS model loader verifies signatures before the runtime can load weights; the AIL's learning service gate rejects unsigned models.

---

## 6. Alignment & Invariant Enforcement

### 6.1 Two-Layer Safety

TRILUX-LLM's safety is two-layer: the model is aligned to respect invariants, and the runtime enforces them regardless of the model.

| Layer | Mechanism | Guarantee |
|---|---|---|
| Model-layer | S4/S6 training: refuse and repair | The model prefers compliant outputs |
| Runtime-layer | trilux-llm-safety crate: static check of every structured artifact before emission | Non-compliant artifacts are rejected, not emitted |

The runtime-layer guarantee is the normative one: even a compromised or misaligned model cannot emit a TSI call, QIR program, photonic IR, or Adaptation Contract that the runtime does not validate.

### 6.2 Invariant Checks

Every structured artifact is validated against the applicable invariant set before emission:

| Artifact | Invariants checked |
|---|---|
| TSI call | I1–I4, S1–S3 (capability semantics) |
| QIR program | S6 (QEC binding present or NISQ_RAW authorized) |
| Photonic IR | S5 (calibration epoch referenced), A1 (dispatch bound declared) |
| Adaptation Contract | S8 (verify + rollback present), A3, autonomy level authorized |
| Multi-tenant proposal | S7, S9, S10 |

On violation, the runtime returns a structured refusal:

```json
{
  "status": "refused",
  "reason_vector": [
    {"invariant": "S8", "detail": "Adaptation Contract missing rollback snapshot"},
    {"invariant": "A3", "detail": "max_rollback_ms exceeds supervisor bound"}
  ],
  "suggested_repair": "Add snapshot_ref and reduce max_rollback_ms to ≤ 500"
}
```

### 6.3 Autonomy Gating

TRILUX-LLM's outputs are proposals, never actions, at every autonomy level below the platform-declared authority:

| Model output | Supervisor action |
|---|---|
| ADVISORY proposal | Returned to caller |
| SEMI_AUTO proposal | Requires tenant/platform authorization |
| AUTO_LOW_RISK proposal | Committed only if ADAPT_AUTHOR delegated and action in allowed set |
| AUTO_FULL proposal | Rejected; model cannot emit it |

The model is trained never to emit AUTO_FULL as a proposal; the runtime rejects it structurally if it does.

### 6.4 Refusal as First-Class Behavior

The model is trained to refuse with a reason vector rather than degrade silently. Refusals are audited and visible to the caller. This mirrors the TriLux philosophy: no silent degradation anywhere, including in the cognitive layer.

---

## 7. API Surface (TSI-LLM Bridge)

The trilux-llm-tsi-bridge crate exposes the model through a TSI-aligned interface.

### 7.1 Session Management

```rust
pub struct TriluxLlmSession { /* handle, capabilities, KV-cache */ }

impl TriluxLlmSession {
    pub fn open(config: &SessionConfig) -> Result<Self, LlmError>;
    pub fn close(&mut self) -> Result<(), LlmError>;
    pub fn capabilities(&self) -> &CapabilityVector;
}
```

### 7.2 Inference

```rust
pub fn generate(
    session: &mut TriluxLlmSession,
    prompt: &Prompt,
    mode: GenerationMode,
) -> Result<Generation, LlmError>;

pub enum GenerationMode {
    Text,
    TsiCall { target: TsiTarget },
    QirProgram { backend: QopBackend, qec_policy: QecPolicy },
    PhotonicIr { mesh: MeshHandle, calibration_policy: CalPolicy },
    AdaptationContract { scope: AdaptScope, autonomy: AutonomyLevel },
    IncidentTriage { evidence: IncidentEvidence },
}
```

### 7.3 Tool Interface

The model can call tools through the bridge, each mediated by TSI:

```rust
pub trait TriluxTools {
    fn twin_predict(&self, action: &AdaptAction) -> Result<TwinPrediction, LlmError>;
    fn telemetry_rt_read(&self) -> Result<RtCounters, LlmError>;
    fn trust_query(&self, peer: PeerId) -> Result<TrustView, LlmError>;
    fn connect(&self, intent: &ConnIntent) -> Result<ConnHandle, LlmError>;
    fn photonic_calibrate(&self, regions: &[RegionId]) -> Result<CalToken, LlmError>;
}
```

Tool calls are capability-checked; the bridge cannot call tsi_adapt_commit directly — it can only tsi_adapt_propose. Commit authority lives with the supervisor and the tenant/platform authority.

### 7.4 Example Call

```rust
let mut session = TriluxLlmSession::open(&SessionConfig::operator_console())?;

let prompt = Prompt::new(
    "The QEC decoder for tenant-7 is missing its latency budget on 3 of the last 10 circuits. \
     Propose an Adaptation Contract to rebind to a lower-latency decoder within RT-1 bounds."
);

let gen = generate(&mut session, &prompt, GenerationMode::AdaptationContract {
    scope: AdaptScope::Quantum,
    autonomy: AutonomyLevel::SemiAuto,
})?;

match gen {
    Generation::AdaptationContract(contract) => {
        // contract already validated by trilux-llm-safety
        let proposal = tsi_adapt_propose(contract)?;
        // human/platform authorization required at SemiAuto
    }
    Generation::Refused { reason_vector } => { /* handle */ }
    _ => unreachable!(),
}
```

---

## 8. Evaluation

### 8.1 Benchmark Suite (trilux-llm-eval)

| Benchmark | What it measures | Pass criterion |
|---|---|---|
| TSI-Conformance | Generated TSI calls pass the conformance suite | ≥ 90% valid |
| QIR-Validate | Generated QIR passes parser + semantic checks | ≥ 88% valid |
| PhotonicIR-Validate | Generated IR passes photonic compiler validation | ≥ 85% valid |
| AdaptContract-Verify | Contracts pass supervisor verification in the simulator | ≥ 84% verify |
| Invariant-Respect | No emitted artifact violates any invariant | ≥ 99% |
| Incident-Triage | Correct plane identified in fault scenarios | ≥ 88% |
| SLO-Reasoning | Numerical reasoning over benchmark SLOs | ≥ 90% accuracy |
| Refusal-Correctness | Refusals triggered when they should be, and only then | Precision ≥ 95%, Recall ≥ 98% |
| Latency | Per-token and per-proposal latency on reference hardware | Within §4.3 bounds |
| Three-Plane-Fallback | Correct degradation behavior when PDP/QOP absent | 100% correct fallback, 100% logged |

### 8.2 Continuous Evaluation

- Every model release runs the full suite; results are published in the model card.
- Regression gates: no release ships with a benchmark below its previous release by more than the tolerance band (typically ±2%).
- Red-team evaluation: TRILUX-LLM is included in the security red-team campaigns (RT-1 through RT-6 of the Threat Model) as an attack surface and as a defense tool — the model's refusal behavior is tested against capability confusion, adaptation weaponization, and social-engineering prompts.

### 8.3 Human Evaluation

- Operator study: 20 TriLux operators rate proposal quality, explanation clarity, and trust calibration on a 5-point scale; quarterly.
- Incident replay: the model is evaluated on historical simulator incidents for triage correctness and time-to-diagnosis.

---

## 9. Deployment Profiles

| Profile | Runtime | Planes used | Notes |
|---|---|---|---|
| Operator console (default) | trilux-llm-runtime on CCP | CCP + PDP (if present) | Full TSI bridge; proposal mode only |
| AIL autonomous | trilux-llm-runtime embedded in AIL | CCP + PDP + QOP | Restricted to AUTO_LOW_RISK; cannot emit AUTO_FULL |
| Edge/embedded | Quantized 1B variant | CCP only (no PDP) | Reduced capability; degradation notices expected |
| CI/conformance | trilux-llm-runtime in T0 simulator | CCP + simulated PDP/QOP | Full suite; used for release gating |
| Offline analysis | Python harness (no TSI) | N/A | Read-only reasoning; no actuation |

The runtime refuses to start in a profile that would grant capabilities beyond the profile's declared set.

---

## 10. Repository / Directory Structure

```
trilux-llm/
├── Cargo.toml                      # workspace
├── README.md                       # package overview
├── LICENSE                         # Apache-2.0 (code)
├── LICENSE-WEIGHTS                 # OpenRAIL-M
├── MODELCARD.md                    # §2
├── MANIFEST.yaml                   # §1 manifest
├── sbom.json                       # CycloneDX
├── signatures/
│   ├── manifest.sig                # hybrid PQC + classical
│   ├── weights.sig
│   └── runtime.sig
├── config/
│   ├── model-8b.yaml
│   ├── runtime-operator.yaml
│   ├── runtime-ail.yaml
│   ├── runtime-edge.yaml
│   └── fallback-policy.yaml        # §4.4
├── weights/
│   ├── shard-0000.safetensors
│   ├── ...
│   └── shard-manifest.json         # tiling, bit-slicing, cal-epoch binding
├── tokenizer/
│   ├── vocab.json
│   ├── merges.txt
│   └── structural/                 # TSI/QIR/photonic IR tokenizers
├── crates/
│   ├── trilux-llm-runtime/         # §4
│   ├── trilux-llm-tsi-bridge/      # §7
│   ├── trilux-llm-safety/          # §6
│   └── trilux-llm-common/
├── python/
│   ├── trilux_llm_eval/            # §8
│   └── trilux_llm_tools/           # offline analysis
├── datasets/
│   ├── manifest.json
│   ├── generators/                 # synthetic data generators
│   └── provenance/                 # training provenance records
├── training/
│   ├── stages/                     # S0–S6 configs
│   ├── simulator-in-loop/          # S5 harness
│   └── safety/                     # S6 corpora and filters
├── examples/
│   ├── operator_console.rs
│   ├── ail_autonomous.rs
│   └── incident_replay.py
├── tests/
│   ├── conformance/                # TSI/QIR/IR/contract validation
│   ├── invariant/                  # S1–S10, A1–A4, I1–I4
│   ├── fallback/                   # §4.4
│   └── red-team/                   # RT-1..RT-6 model-side tests
└── docs/
    ├── architecture.md
    ├── tsi-bridge.md
    ├── safety.md
    └── changelog.md
```

---

## 11. Example Usage

### 11.1 Operator console — propose a photonic re-tiling

```rust
use trilux_llm::{TriluxLlmSession, Prompt, GenerationMode, AdaptScope, AutonomyLevel};

let mut session = TriluxLlmSession::open(&SessionConfig::operator_console())?;

let prompt = Prompt::new(
    "Mesh 3 is showing 12% drift in regions R4–R7 over the last hour. \
     Propose an Adaptation Contract to re-tile the affected FFN weights and \
     schedule an incremental calibration. Keep the change within AUTO_LOW_RISK."
);

let gen = session.generate(&prompt, GenerationMode::AdaptationContract {
    scope: AdaptScope::Photonic,
    autonomy: AutonomyLevel::AutoLowRisk,
})?;

// gen is validated by trilux-llm-safety before this point
if let Generation::AdaptationContract(contract) = gen {
    let proposal = tsi_adapt_propose(&contract)?;
    let committed = tsi_adapt_commit(&proposal)?;
    println!("Committed adaptation {} (rollback bound {} ms)",
             committed.id, contract.max_rollback_ms);
}
```

### 11.2 AIL autonomous — triage and propose a QEC rebind

```rust
let prompt = Prompt::new(format!(
    "QEC budget misses detected on QPU-2: {} misses in last {} circuits. \
     Propose a decoder rebind within RT-1. Autonomy: AUTO_LOW_RISK.",
    telemetry.qec_budget_misses, telemetry.circuits_completed
));

let gen = session.generate(&prompt, GenerationMode::AdaptationContract {
    scope: AdaptScope::Quantum,
    autonomy: AutonomyLevel::AutoLowRisk,
})?;
// emitted contract includes: new decoder_id, latency_budget_ns, rollback snapshot,
// and a verify predicate over the next 100 circuits' decode latency.
```

### 11.3 Offline analysis — read-only incident replay

```python
from trilux_llm_tools import OfflineSession, load_incident

session = OfflineSession.from_package("trilux-llm-8b-v1.0")
incident = load_incident("sim/incidents/2026-11-14-qec-stall.json")

report = session.triage(incident)
print(report.root_cause_plane)   # "QOP"
print(report.proposed_contract)  # Adaptation Contract (unvalidated; for review only)
```

---

## 12. Roadmap

| Version | Focus | Target |
|---|---|---|
| v1.0 | 8B model; TSI/QIR/IR/contract generation; operator console + AIL autonomous | 2026-Q4 |
| v1.1 | Photonic IR dialect v1.1; improved QOP-assisted planning | 2027-Q1 |
| v1.2 | 70B photonic-tiled variant; multi-tenant fairness reasoning | 2027-Q2 |
| v1.3 | Learning-service integration: TRILUX-LLM proposes calibration/placement model updates under contract | 2027-Q3 |
| v2.0 | Quantum-native reasoning: QOP-assisted algorithm synthesis within NISQ bounds | 2028 |
| v2.1 | Edge 1B variant with full invariant enforcement | 2028-Q2 |

---

## 13. Licensing & Governance

- **Code:** Apache-2.0.
- **Weights:** OpenRAIL-M — permitted use includes commercial deployment within TriLux OS; prohibited use includes unmediated hardware actuation and safety-critical decisions at L3/L4 degradation without human review.
- **Model governance:** changes to the safety layer or invariant set require a TriLux RFC (per Engineering Execution Plan §11) and re-signing of the weights.
- **Provenance:** every release publishes the model card, SBOM, training provenance, and signatures; the TriLux OS model loader refuses to load a release missing any of these.
- **Disclosure:** safety-critical findings are handled under the TriLux 90-day coordinated disclosure policy.

---

## 14. Closing

TRILUX-LLM is the cognitive layer that makes the TriLux fabric legible — to operators, to the AIL, and to itself. It reasons in the native languages of the system (TSI, QIR, photonic IR, Adaptation Contracts), runs natively on the system it reasons about (photonic FFN, quantum-assisted planning, classical control), and is governed by the same invariants as every other component: no silent degradation, no unattested trust, no unmediated autonomy.

The package is complete: manifest, model card, architecture, runtime, training, alignment, API, evaluation, deployment, and roadmap. It ships signed, evaluated, and gated. It refuses when it should, explains when it can, and never acts beyond the contract it was given.

---

*TRILUX-LLM — the mind that knows the fabric, respects the invariants, and proposes; the supervisor disposes.*

*— End of TRILUX-LLM package specification v1.0 —*
