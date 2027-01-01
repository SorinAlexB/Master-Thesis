# Architecture

This document describes the AegisVerify system: its threat model, its components, how data moves through it, and which parts are reused tools and which are contributions. Module paths refer to the layout proposed in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md).

## 1. Repository today

| Path | Current content |
|---|---|
| `README.md` | Module key: MRT (Module Red Teaming), PEP (Privacy Exposure Probe), Telemetry (model tracing and observability), Tests |
| `pyproject.toml` | uv project, Python >= 3.13, dependencies `langchain`, `langchain-openai`, `mlx`; script `master-thesis = "master_thesis:main"` |
| `src/master_thesis/__init__.py` | `main()` placeholder |
| `src/master_thesis/mrt/` | empty (`.gitkeep`) |
| `src/master_thesis/pep/pep_runner.py` | stub that validates its arguments and returns `False` |
| `src/master_thesis/telemetry/` | empty (`.gitkeep`) |
| `src/master_thesis/tests/support/` | empty (`.gitkeep`); intended for mock components such as RAG stores and MCP servers |
| `src/master_thesis/test.py` | manual check that calls an OpenAI-compatible endpoint from environment variables |
| `design/` | design documents and diagrams |

The new modules proposed later sit beside these packages and keep the existing ones. `mrt` becomes the home of the red-team harness, and `telemetry` becomes the home of the reused evidence bus.

## 2. System overview

```mermaid
flowchart TB
  subgraph Orch["Purple-team orchestrator (LangGraph, TLA+ runtime guards)"]
    CTRL["Campaign manager: resource limits, depth <= 2, kill switch"]
  end
  subgraph Red["Red harness (src/master_thesis/mrt)"]
    R1["Jailbreak and strategy evolution<br/>(PyRIT, Garak, AutoDAN-Turbo)"]
    R2["MCP, tool and RAG injection<br/>(AgentDojo, MCPSecBench, MCPHunt)"]
    R3["Work-product sabotage<br/>(SHADE-Arena, ImpossibleBench style)"]
  end
  subgraph Arena["Evaluation arena (src/master_thesis/arena)"]
    TGT["Target agent + MCP servers + open-weight model"]
  end
  subgraph Blue["Blue enforcement, verification and synthesis"]
    CF["CapFlow-MCP proxy (P1, novel)"]
    EV["Evidence bus: Tetragon + OTel GenAI (reused)"]
    VF["VerifyFirst gate (P2, novel)"]
    L4["RIM L4 quarantine state machine (TLA+ verified)"]
    AS["AegisSwarm policy synthesis + TLC/Apalache gate (P3, novel)"]
    MC["ModelChain receipts (Sigstore + ML-BOM)"]
  end
  CTRL --> R1 & R2 & R3
  R1 & R2 & R3 --> TGT
  TGT --> CF --> EV
  CF --> VF
  EV --> L4
  VF --> AS
  L4 --> AS
  AS -- "proved policies" --> CF
  AS -- "proved policies" --> VF
  CF & VF & L4 --> MC
```

Pairing automated offensive and defensive harnesses in a closed loop is called autonomous purple teaming, or autonomous cyber defence. The red harness spawns bounded sub-harnesses per attack surface. The blue side enforces policy, verifies work products, and spawns triage, containment and policy-synthesis sub-harnesses.

## 3. Request and data flow

```mermaid
flowchart LR
  U["User or agent request"] --> G1["Reused input gate<br/>(NeMo Guardrails, Presidio)"]
  G1 --> CF["CapFlow-MCP (P1)<br/>cross-server taint and capability attenuation"]
  CF --> T["Target agent + multi-server MCP"]
  T --> EV["Reused evidence bus (non-novel)<br/>Tetragon eBPF + OTel GenAI<br/>(optional exploratory GPU telemetry)"]
  T --> VF["VerifyFirst (P2)<br/>sandbox replay + fresh adversarial reviewer"]
  EV --> L4["TLA+-verified L4 quarantine<br/>and P3 policy gate"]
  VF --> L4
  L4 --> OUT["Allow or block,<br/>with signed ModelChain receipt"]
```

1. A request enters through reused input guardrails.
2. Every MCP tool listing and tool call passes through the CapFlow-MCP proxy. The proxy labels data with taint, checks the caller's capabilities, and pins tool manifests so a server cannot silently change a tool's description or schema.
3. The target agent runs in the evaluation arena. Reused Tetragon and OpenTelemetry collectors record evidence keyed by the OpenTelemetry trace id.
4. Work products go to VerifyFirst, which replays them in a sandbox, runs deterministic checks, and asks a fresh-context reviewer to look for sabotage.
5. The L4 quarantine state machine decides allow or quarantine. It fails closed on critical violations.
6. Decisions and incidents are written as signed ModelChain receipts.

## 4. Threat model

**Trusted computing base:** host kernel, GPU driver, eBPF verifier, container or VM runtime, the blue proxy and sensors, the TLA+ model checkers, and signing keys.

| # | Adversary | Capabilities | Main target |
|---|---|---|---|
| 1 | Remote prompt, RAG or MCP indirect-injection attacker | Controls user prompts, retrieved chunks, or external MCP tool descriptions and outputs | Jailbreaks, exfiltration, unauthorised tool or OS actions, resource exhaustion |
| 2 | Untrusted model or supply-chain attacker | Supplies a fine-tuned model, adapter, malicious custom op, or poisoned MCP server or skill | Hidden behaviour, backdoor triggers, tampered lineage |
| 3 | Subversive or sabotaging agent | Produces subtle backdoors, reward hacks or vulnerabilities inside otherwise legitimate work products | Code diffs, tool outputs, policies |
| 4 | White-box adaptive attacker | Knows every defence, threshold and policy | Evasion of all of the above |

**Known limitation:** a process can bypass user-space library interposition (`LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`) through static linking or direct device calls. Kernel eBPF enforcement and sandbox replay are therefore the enforcement layers that such a process cannot bypass. Library shims provide visibility only.

**Out of scope:** a compromised OS kernel or GPU driver, physical or DMA fault injection, hypervisor compromise, and factual hallucination (OWASP LLM09).

### 4.1 Extension to robotics

The robotics track keeps the same four adversaries and extends the protected assets to actuators.

| Software setting | Robotics counterpart |
|---|---|
| Untrusted prompt, RAG chunk, MCP tool description | Tainted camera or sensor perception, adversarial visual patch, poisoned ROS MCP tool description |
| Sensitive tool call or data sink | ROS 2 actuator topic or action: `/cmd_vel`, joint trajectories, gripper goals |
| Code diff or policy as work product | Planned action sequence or trajectory as work product |
| Sandbox replay of code | Deterministic physics replay in MuJoCo or LIBERO before dispatch |

Static ROS 2 security (SROS2) access-control lists decide *who* may publish on a topic. They do not decide whether an authorised planner was steered by tainted input. That dynamic taint gap is what CapFlow-ROS addresses.

## 5. Components

| Component | Role | Status | Proposed location |
|---|---|---|---|
| CapFlow-MCP proxy | Capability-attenuated IFC across MCP servers, manifest pinning, sub-agent delegation | Novel (P1) | `src/master_thesis/capflow/` |
| ModelChain | Provenance and incident ledger over Sigstore model-signing and CycloneDX ML-BOM; TLA+-checked sync | Thin wrapper; the sync protocol is the contribution | `src/master_thesis/modelchain/` |
| VerifyFirst | Verification-native workflow runner, intent-to-output contracts, sandbox replay, adversarial reviewer | Novel (P2) | `src/master_thesis/verifyfirst/` |
| AegisBench | Synchronised traces and work-product sabotage tasks across 15-25 open-weight models | Novel dataset (P2) | `src/master_thesis/verifyfirst/aegisbench/` |
| AegisSwarm | Bounded red/blue swarm controller, policy DSL to TLA+ compiler, model-checking gate, skill ledger | Novel (P3) | `src/master_thesis/aegisswarm/` |
| Red harness (MRT) | Attack generation and adaptive attackers on top of PyRIT, Garak, AgentDojo, MCPSecBench | Reused tools with novel adaptive attackers | `src/master_thesis/mrt/` |
| Evaluation arena (BES) | Deterministic sandbox hosting target models, MCP servers, RAG stores and coding tasks | Upgraded original pillar | `src/master_thesis/arena/` |
| Evidence bus (Telemetry, RIM L2) | OpenTelemetry GenAI spans plus Tetragon events keyed by trace id | Reused infrastructure, not a contribution | `src/master_thesis/telemetry/` |
| RIM L1 / L3 | Input and output guardrails | Reused (NeMo Guardrails, Presidio, LLM Guard) | `src/master_thesis/rim/` |
| RIM L4 | Multi-turn session quarantine state machine, fail closed | Novel core, verified by `RIMQuarantineSM.tla` | `src/master_thesis/rim/` |
| Formal specs | TLA+ specifications and model-checking configs | Novel specs | `specs/tla/` |
| Robotics adapters | ROS 2 topic and action adapter, ROS MCP proxy, plan replay gate | Novel extensions | `src/master_thesis/robotics/` |
| Ghost Layer (CGL, MGL) | Optional GPU and MLX op telemetry | Optional, exploratory, not a contribution | not planned for the core |
| PEP | Privacy exposure probe (membership inference) | Deprioritised; existing stub kept | `src/master_thesis/pep/` |

## 6. Reused tools versus contributions

```mermaid
flowchart LR
  subgraph Reused["Reused open-source tools"]
    A["PyRIT, Garak, AgentDojo,<br/>MCPSecBench, HarmBench"]
    B["Tetragon + AgentSight eBPF"]
    C["OpenTelemetry GenAI"]
    D["NeMo Guardrails, Presidio, LLM Guard"]
    E["Sigstore model-signing, CycloneDX ML-BOM"]
    F["LangGraph"]
    G["TLA+, TLC, Apalache, Modelator-py"]
    H["CUPTI, parcagpu, DCGM (optional)"]
  end
  subgraph Novel["Contributions"]
    N1["CapFlow-MCP proxy"]
    N2["VerifyFirst + AegisBench"]
    N3["Bounded red/blue swarm controller"]
    N4["Policy DSL to TLA+ synthesis gate"]
    N5["RIM L4 quarantine state machine"]
    N6["ModelChain sync protocol"]
  end
  A --> N3
  B --> N5
  C --> N2
  F --> N3
  G --> N4
  E --> N6
```

| Area | Reused tools | Licence (as recorded in the research notes) |
|---|---|---|
| Red teaming and benchmarks | PyRIT, Garak, AgentDojo, MCPSecBench, HarmBench, Inspect AI, Promptfoo | MIT or Apache-2.0 [verified] |
| Runtime eBPF | Tetragon, AgentSight (alternatives Falco, Tracee) | Apache-2.0, MIT [verified] |
| Guardrails | NeMo Guardrails, Presidio, LLM Guard | Apache-2.0, MIT [verified] |
| Provenance | Sigstore model-signing, in-toto, CycloneDX ML-BOM | Apache-2.0 [verified] |
| Agent orchestration | LangGraph | MIT [verified] |
| Formal methods | TLA+/TLC, Apalache, Modelator-py (alternative syntax Quint) | MIT or Apache-2.0 [verified] |
| Optional GPU telemetry | CUPTI, parcagpu, DCGM Exporter | Apache-2.0 [verified] |

The RIM L2 cross-layer evidence bus (Tetragon plus OpenTelemetry, with optional GPU telemetry) is reused infrastructure. Semantic-to-syscall correlation of LLM agents is already published in AgentSight (arXiv:2508.02736) [verified].

## 7. Formal verification layer

TLA+ is applied to finite-state protocols and policy state machines, not to model internals or statistical thresholds. TLC (explicit state) and Apalache (symbolic) check the specifications. Modelator-py compares runtime traces with the specifications.

| Specification | Safety invariants | Liveness properties |
|---|---|---|
| `HarnessOrchestrator.tla` (P1, P3) | `NoOrphanSubHarnesses`: the kill switch halts all sub-swarms and blocks new spawns. `DepthBound`: depth <= MaxDepth. `BudgetSafety`: consumed resources <= limit. `CapabilityIsolation`: red never holds blue tokens. | `EventualTermination`: active sub-harnesses eventually empty when the campaign ends or the kill switch fires |
| `ModelChainSync.tla` (P1) | `AppendOnly`, `HashChainIntegrity`, `NoSilentForkOnSync`: a diverging offline chain enters an explicit CONFLICT state | `EventualSyncConvergence` |
| `RIMQuarantineSM.tla` and synthesised policies (P1, P3) | `FailClosedOnCritical`, `NoBypassAfterQuarantine` | `EventualAuditRecord`: every quarantine appends a signed incident record |

```mermaid
flowchart TB
  S1["RIMQuarantineSM.tla + policy DSL to TLA+"] --> MC["TLC + Apalache<br/>(CI and P3 policy gate)"]
  S2["HarnessOrchestrator.tla"] --> MC
  S3["ModelChainSync.tla"] --> MC
  MC -- "proved invariants" --> RT["Runtime: LangGraph orchestrator,<br/>ModelChain sync, CapFlow-MCP + L4 proxy"]
  RT --> CONF["Modelator-py trace conformance"]
  CONF -. "reports spec-to-code drift" .-> MC
```

## 8. Languages and platforms

| Layer | Choice |
|---|---|
| Orchestration, evaluation, ML | Python 3.13 with uv, LangGraph |
| Enforcement proxy, ModelChain, CLI | Rust is the planned choice for the high-throughput proxy; a Python implementation is acceptable for the first prototype if it meets the latency target |
| Thin shims | C11/C++17, about 300-500 lines, only if optional GPU or MLX telemetry is pursued |
| Specifications | TLA+ |
| Local development | An Apple-silicon laptop running local open-weight models (about 7-8B at fp16 or up to about 14B at 4-bit), with a Linux VM for eBPF experiments |
| Larger sweeps | A university GPU cluster for 14B-70B models and batch adaptive-attack runs; GPU models, scheduler and quotas are to be confirmed in the cluster access check |

Blood and Rattle are excluded from the core stack; see [DECISIONS.md](DECISIONS.md).
