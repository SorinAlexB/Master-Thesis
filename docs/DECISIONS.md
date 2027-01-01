# Decision records

Short records of design decisions. Each gives the decision, the reasons, and the consequences for implementation.

## DR-1: Keep LangGraph; do not build on Hermes Agent

**Decision.** Build the red and blue harnesses on LangGraph. Do not use Nous Research's Hermes Agent as the base. Borrow four of its skill-library ideas and re-implement them in small form inside LangGraph.

**Reasons.**
- **Formal mapping.** LangGraph represents a workflow as typed state, nodes and conditional edges, which map one-to-one to TLA+ actions. Hermes Agent runs its own loop, gateway and background review, with no LangGraph dependency, so its background writes would fall outside that mapping [inferred].
- **Repeatability.** Hermes Agent's self-improvement runs in the background by default and writes memory and skills. No seed or replay control was found, and state carries across runs unless storage is reset. That confounds controlled ablations [inferred].
- **Size and churn.** About 15.4k Python files and about 462k lines of Python [measured], with frequent releases. A pinned version drifts quickly, and artifact evaluation inherits a large dependency.
- **Local models.** It requires a minimum context of 64,000 tokens and carries about 61 KB of fixed prompt and tool schemas [measured], which is heavy for local models up to about 14B.
- **Attack surface.** The default terminal backend runs on the host, skills execute Python at import time, and self-written skills and memory persist across sessions. Its own security documentation says the operating system is the only security boundary. NVD listed 17 CVEs naming Hermes Agent in 2026; these were not re-checked individually.
- **Runtime.** Its core dependencies require Python >= 3.14 [measured], while this repository requires Python >= 3.13.
- **Prior work.** Self-evolving agents are established (Voyager 2305.16291, ADAS 2408.08435, Darwin Gödel Machine 2505.22954, SICA 2504.15228), and SEVerA (2603.25111) already claims verified self-evolving agents. Reviewers could ask whether a defence worked or whether the harness changed between runs.

**Consequences.** Re-implement a content-addressed skill ledger, write-origin provenance, staged writes with locks, and held-out regression checks, all behind a TLA+ gate. Evaluate self-improvement in P3 as a four-level controlled variable ([specs/p3-aegisswarm.md](specs/p3-aegisswarm.md)).

## DR-2: P1 is CapFlow-MCP, and tracing is reused infrastructure

**Decision.** P1 is a capability-attenuated IFC proxy for multi-server MCP agents. Syscall and call tracing (Tetragon, AgentSight, OpenTelemetry), including the RIM L2 cross-layer evidence bus, is reused infrastructure and never a contribution.

**Reasons.** Semantic-to-syscall correlation for LLM agents is already published in AgentSight (arXiv:2508.02736) [verified]. Multi-server MCP IFC has a concrete gap relative to CaMeL, FIDES and Progent, and it does not depend on kernel or GPU profiling permissions.

**Consequences.** Documents and papers describe Tetragon and OpenTelemetry as evidence and sandbox plumbing only.

## DR-3: GPU and resource telemetry is optional

**Decision.** GPU telemetry (CUPTI, MLX shims) and the earlier GPU-divergence idea are optional and exploratory.

**Reasons.** Dense-transformer backdoors rarely diverge at the CUDA kernel level [inferred]; GPU and MoE side-channel monitoring is a crowded area; shared clusters may restrict profiling.

## DR-4: Dropped or deprioritised items

| Item | Decision | Reason |
|---|---|---|
| MIV (mathematical integrity verifier) | Dropped | Weight statistics are weak against stealthy poisoning and add no novelty |
| SOW (semantic output watermark) | Deprioritised, future work | Separate watermarking research line; scanning many keys inflates false positives |
| PEP (privacy exposure probe) | Deprioritised, optional appendix | Membership-inference auditing is mature; the earlier AUC > 0.65 threshold is not valid |
| BES | Kept, upgraded | Becomes the evaluation arena |
| ModelChain | Kept, rebuilt on standards | Wraps Sigstore model-signing and CycloneDX ML-BOM |
| RIM L1/L3 | Kept, reused | NeMo Guardrails, Presidio, LLM Guard |
| RIM L4 | Kept, novel core | TLA+-verified fail-closed quarantine |
| Trace-based reinforcement learning | Dropped for the thesis | Needs sustained RL training |
| Full code self-modification | Dropped | Uncontrolled drift; replaced by bounded policy evolution in P3 |
| Full Lean proof-carrying code | Deferred | Heavy proof burden; P3 uses lightweight TLA+ certificates |
| Mechanistic-interpretability probes | Deprioritised, optional stretch | Crowded and fragile under adaptive attack |
| PPO reinforcement-learning red teaming | Dropped | High compute cost |
| Blood | Excluded from core | Early pre-alpha, ownership-checker gaps, unaudited cryptography [verified] |
| Rattle | Excluded | Unmaintained research preview, Linux x86-64 only, warns against verifying untrusted code [verified] |
| Commercial cloud GPUs | Not used | Compute is an Apple-silicon laptop and a university GPU cluster |

## DR-5: Robotics is a continuation, not a replacement

**Decision.** Keep P1-P3 as the core. Treat CapFlow-ROS as a high-reuse extension of P1 or a stretch only if Gate 2 passes. Treat VerifyFirst-Robo as a stretch. Defer AegisSwarm-Robo to future work.

**Reasons.** CapFlow-ROS reuses about 70% of P1 and runs in simulation on an Apple-silicon laptop. Robotics venues often penalise simulation-only evaluation, and ROS 2 and simulator tooling take time to learn.

## DR-6: Venue ranks

CORE ranks below were checked on the ICORE2026 portal [verified].

| Venue | ICORE2026 rank | Note |
|---|---|---|
| IEEE S&P, USENIX Security, ACM CCS, NDSS | A* | Security venues for P1, P3 and CapFlow-ROS |
| ICSE, FSE | A* | Software-engineering venues for P2 |
| ICLR, ICML | A* | ML venues, P2 fallback |
| CAV | A* | Formal-methods fallback for P3 |
| RAID, ACSAC | A | P3 fallbacks |
| ICRA | A* | Robotics venue for VerifyFirst-Robo (deadline Sep 15, 2027 [verified]) |
| IROS | A | Not A*; dropped |
| CoRL | Unranked | Does not count as A/A* |
| RSS | Excluded/unranked | Does not count as A/A* |

Extrapolated deadlines are marked [est.] in the specifications. Only the ICSE 2028 dates and the ICRA 2028 deadline are marked [verified] in the sources.

## DR-7: Repository layout

**Decision.** Keep the existing `src/master_thesis/` package layout and add new subpackages beside `mrt`, `pep`, `telemetry` and `tests`.

**Reasons.** The repository already uses this layout. A separate monorepo layout sketched in the narrative documents would split the code without benefit at this stage.
