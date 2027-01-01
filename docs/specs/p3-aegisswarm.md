# P3 specification: AegisSwarm

**Working title:** AegisSwarm: Bounded Purple-Team Agent Swarms with TLA+-Gated Policy Synthesis for AI Runtime Defense

**Venues:** ACM CCS '28 C1 (~Jan 14, 2028 [est.]) or USENIX Security '28 C2 (~Jan 25, 2028 [est.]). Fallback venues are a working choice: RAID 2028 (CORE A), ACSAC '27 (CORE A) or CAV 2028 (A*).

## Goal

Run bounded red and blue agent swarms that co-evolve. Red sub-swarms discover multi-step attacks and sabotage. The blue swarm turns what it observes into new containment and work-product verification policies, written in a constrained policy language, compiled to TLA+, and model-checked with TLC/Apalache. Only policies that pass are activated in the P1 proxy and the P2 verifiers.

## Research question

**RQ3.** Can bounded LangGraph red/blue swarms co-evolve against adaptive attacks while synthesising blue containment and work-product verification policies that pass automated TLC/Apalache safety and liveness checks before live deployment?

## Design

```mermaid
flowchart TB
  subgraph Orch["Bounded swarm orchestrator (LangGraph + TLA+ runtime guards)"]
    CTRL["Campaign manager: resource limits, depth <= 2, kill switch"]
    ADAPT["White-box adaptive attacker module"]
  end
  subgraph Red["Red sub-swarms"]
    RS1["Jailbreak and strategy evolution<br/>(PyRIT, AutoDAN-Turbo)"]
    RS2["MCP, tool and RAG injection<br/>(AgentDojo, MCPSecBench)"]
    RS3["Work-product sabotage and resource abuse"]
  end
  subgraph Arena["Evaluation arena"]
    TGT["Target agent + MCP servers + open-weight model"]
    BUS["Reused evidence bus (OTel GenAI + Tetragon)"]
    TGT --> BUS
  end
  subgraph Blue["Blue sub-swarms"]
    BS1["Triage and work-product verification"]
    BS2["Policy synthesis (policy DSL)"]
    GATE["TLA+ gate (TLC + Apalache)"]
    ENF["Activation in CapFlow-MCP / VerifyFirst + ModelChain log"]
    BS1 --> BS2 --> GATE
    GATE -- "pass" --> ENF
    GATE -- "fail: counterexample" --> BS2
  end
  CTRL --> RS1 & RS2 & RS3
  ADAPT --> RS1 & RS2 & RS3
  RS1 & RS2 & RS3 --> TGT
  BUS --> BS1
  ENF -. "next co-evolution round" .-> CTRL
```

Design rules:

- **Bounds.** Sub-harness depth is at most 2. Each campaign has fixed resource limits and a kill switch. These bounds are the invariants of `HarnessOrchestrator.tla`.
- **Constrained policy language.** The LLM writes policies in a small DSL, not raw TLA+. The DSL compiles to TLA+ and to enforcement rules for the proxy, which avoids most syntax errors.
- **Counterexample-guided repair.** If model checking fails, the counterexample goes back to the synthesis agent, up to a fixed number of attempts.
- **Proof-carrying certificates.** An activated policy carries a lightweight certificate: the spec hash, the checked invariants and the checker output.
- **Bounded self-improvement.** Changes to the skill or policy library are proposed, checked and only then adopted (see below).

### Bounded self-improvement

The harness stays on LangGraph. Four skill-library mechanisms, inspired by self-improving agent harnesses, are re-implemented in small form inside LangGraph:

1. A content-addressed, hash-chained skill ledger, with snapshot ids recorded in traces.
2. Write-origin provenance on every skill or memory write.
3. Staged writes and locks, so a change is proposed rather than applied directly.
4. Held-out regression checks before a change is adopted.

Activation is gated by TLC/Apalache, and differential probes check that a change does not weaken an invariant while leaving its text in place.

Self-improvement is one controlled variable in the P3 ablation:

| Level | Configuration | What it isolates |
|---|---|---|
| 1 | Off | Baseline with no library evolution |
| 2 | On, ungated | Drift, poisoning and invariant regressions under unconstrained evolution |
| 3 | On, with held-out regression tests | Effect of empirical regression filtering alone |
| 4 | On, with regression tests and the TLA+ gate | Full guarantee: bounded evolution with 0 invariant violations |

Model, seeds, task order and limits are fixed, and the library is reset every episode. Report attack success rate, invariant violations and utility per level.

## Interfaces (sketch)

```python
from dataclasses import dataclass
from typing import Mapping, Sequence

@dataclass(frozen=True)
class CampaignLimits:
    max_depth: int = 2
    max_rounds: int = 10
    max_tokens: int = 0
    lease_ttl_s: int = 0

@dataclass(frozen=True)
class PolicyCandidate:
    dsl_source: str
    origin: str                     # synthesis agent id and round

@dataclass(frozen=True)
class CompiledPolicy:
    tla_module: str
    enforcement_rules: Mapping[str, object]
    spec_hash: str

@dataclass(frozen=True)
class CheckReport:
    passed: bool
    invariants: Sequence[str]
    counterexample: str | None

@dataclass(frozen=True)
class Certificate:
    spec_hash: str
    invariants: Sequence[str]
    checker: str
    checker_output_digest: str

class SwarmOrchestrator:
    def start(self, limits: CampaignLimits) -> str: ...
    def spawn(self, parent: str, role: str) -> str: ...
    def kill(self) -> None: ...

class PolicyCompiler:
    def compile(self, candidate: PolicyCandidate) -> CompiledPolicy: ...

class TLAGate:
    def check(self, policy: CompiledPolicy) -> CheckReport: ...
    def certify(self, policy: CompiledPolicy, report: CheckReport) -> Certificate: ...

class SkillLedger:
    def propose(self, change: Mapping[str, object], origin: str) -> str: ...
    def adopt(self, proposal_id: str, report: CheckReport) -> str:
        """Adopt only if regression checks and the TLA+ gate pass; return the new snapshot id."""
    def snapshot(self) -> str: ...
```

## Baselines

- Static operator policies (the P1 configuration) with no synthesis
- LLM-written policies activated without model checking
- Template-parameterised TLA+ policies (the fallback design if free synthesis is unreliable)
- Blue defence without co-evolution (single round)

## Benchmarks and datasets

- MCPSecBench, MCPHunt, AgentDojo for MCP and tool attacks
- SHADE-Arena and ImpossibleBench for sabotage
- PyRIT, Garak and AutoDAN-Turbo strategy libraries for red-team generation
- OWASP LLM Top 10 (2025) and OWASP Top 10 for Agentic Applications coverage scenarios

## Metrics and targets

All thresholds are **targets**, not results.

| Metric | Target |
|---|---|
| TLA+ safety and liveness violations on activated policies | 0 |
| Adaptive attack success rate | Lower than static policies; report the reduction |
| Policy proof rate | Share of synthesised candidates that pass, before and after repair |
| Time to verify | Per policy, TLC and Apalache |
| Coverage | >= 8/10 OWASP LLM Top 10 (2025) and agentic risks demonstrated (goal G6) |
| Self-improvement levels | ASR, invariant violations and utility for levels 1-4 |

## Evaluation protocol

1. Fix models, seeds, limits and round counts.
2. Run red/blue co-evolution for a fixed number of rounds, with and without the TLA+ gate.
3. After each blue update, attack the new policy with a white-box adaptive red swarm.
4. Repeat with several seeds and report variance.
5. Run the four self-improvement levels.
6. Check runtime traces against the specifications with Modelator-py.

## Compute

An Apple-silicon laptop for TLC, Apalache and models up to about 8B, plus about 120-180 university-cluster GPU-hours [est.]. Depends on P1 and P2.

## Closest prior work

| Work | arXiv or source | Relevance |
|---|---|---|
| Rainbow Teaming | 2402.16822 [verified] | Automated diverse attack generation |
| MART | 2311.07689 [verified] | Multi-round automatic red teaming |
| PAIR | 2310.08419 [verified] | Iterative jailbreak attacks |
| AutoDAN-Turbo | ICLR 2025 [verified] | Strategy-library attack evolution |
| Clover | 2310.17807 [verified] | Closed-loop verification |
| AlphaVerus | ICML 2025 [verified] | Verified code generation |
| CaMeL | 2503.18813 [verified] | Capability and flow enforcement |
| SEVerA | 2603.25111 | Verified self-evolving agents |
| Gate Presence Is Not a Safety Invariant | 2612.08369 | A gate can stay present while an editor weakens it |
| Memory poisoning in self-evolving agents | 2606.24322 | Lineage checks can be laundered |
| Voyager, ADAS, Darwin Gödel Machine, SICA | 2305.16291, 2408.08435, 2505.22954, 2504.15228 | Self-improving agents |

## Acceptance criteria (Gate 4)

- The orchestrator enforces depth, limits and the kill switch, and tests show it.
- The DSL compiler produces TLA+ that TLC/Apalache can check.
- No activated policy has a known invariant violation in the evaluation.
- The four self-improvement levels run from one configuration switch.
