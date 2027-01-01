# Flagship specification: AegisVerify

## Summary

AegisVerify is the integrated system that the thesis delivers. It is an open-source, verification-native control plane that enforces capability-attenuated MCP information-flow control on what an autonomous agent **calls** (multi-server MCP tools and sub-agents) and verifies what it **produces** (code diffs, tool outputs, claims and policies) through sandbox replay, fresh-context adversarial review, and TLA+-gated policy synthesis. Off-the-shelf Tetragon and OpenTelemetry are used only as reused infrastructure.

It combines:

| Part | Source | Role in AegisVerify |
|---|---|---|
| CapFlow-MCP proxy | [P1](p1-capflow-mcp.md) | Enforces IFC on tool calls and delegation |
| VerifyFirst gate | [P2](p2-verifyfirst.md) | Verifies work products against intent contracts |
| AegisSwarm | [P3](p3-aegisswarm.md) | Finds attacks and synthesises model-checked policies |
| ModelChain | [ARCHITECTURE.md](../ARCHITECTURE.md) | Signed provenance and incident receipts |
| Robotics adapters | [Robotics track](robotics-track.md) | Optional cyber-physical evaluation domain |

## Goal

Integrate P1, P2 and P3 into one control plane and one reproducible artifact, so that the same run shows both action-side enforcement and work-product verification, and so that policies synthesised by the defensive side are model-checked before activation.

## Research questions

- **RQ-`.** Does the integrated system block cross-server MCP and delegation exploits and catch work-product sabotage in the same agent run, within the component targets?
- **RQ-F2.** Can a policy synthesised by AegisSwarm be checked with TLC/Apalache, activated in CapFlow-MCP, and shown to block a replayed attack, with a signed receipt?

## Design

The components keep the interfaces defined in their own specs. AegisVerify wires them together: the agent talks to MCP servers only through the CapFlow-MCP proxy; every work product passes the VerifyFirst gate; AegisSwarm runs offline or on the cluster and hands checked policies to the proxy; ModelChain signs receipts for blocked calls, gate decisions and policy activations.

## Interfaces (sketch)

```python
from dataclasses import dataclass
from typing import Sequence

@dataclass(frozen=True)
class RunReceipt:
    run_id: str
    blocked_calls: int
    gate_decisions: Sequence[str]
    activated_policies: Sequence[str]
    signature: bytes

class AegisVerifyRuntime:
    def start(self, config_path: str) -> None: ...
    def run_demo(self, scenario: str) -> RunReceipt: ...
    def activate_policy(self, policy_id: str, tla_check_passed: bool) -> bool: ...
```

Proposed module: `src/master_thesis/demo/`.

## Baselines

The component baselines in the P1, P2 and P3 specs, plus an unprotected agent and an agent guarded only by an LLM-as-a-judge monitor.

## Benchmarks and datasets

MCPSecBench, MCPHunt, AgentDojo, SWE-bench Verified, BaxBench, CWEval and SHADE-Arena, as used by the component evaluations.

## Metrics and targets

See "Headline targets and fallback" below. All figures are targets.

## Evaluation protocol

Replay the demo scenarios and the component benchmark suites end to end through the integrated runtime. Report the component metrics together, and record whether each activated policy passed its TLA+ check.

## Closest prior work

MASIF (arXiv:2612.37946), CaMeL (arXiv:2503.18813), FIDES (arXiv:2505.23643) and Progent (arXiv:2504.11703) for action-side control. Component-level prior work is listed in each paper spec.

## Architecture

```mermaid
flowchart TB
  subgraph Local["Apple-silicon laptop (local demo)"]
    CLI["aegisverify demo"]
    AG["Coding / MCP agent<br/>(local model, 8B-14B 4-bit)"]
    VM["Linux VM: reused Tetragon eBPF + MCP proxy + sandbox"]
    CF["CapFlow-MCP proxy (P1)"]
    VF["VerifyFirst gate (P2)"]
    UI["Reused OTel / Tetragon evidence view + signed receipt"]
    CLI --> AG --> VM --> CF --> VF --> UI
  end
  subgraph Cluster["University GPU cluster (batch evaluation)"]
    SW["AegisSwarm (P3): red/blue co-evolution"]
    BIG["15-25 open-weight models (7B-70B)"]
  end
  SW -. "model-checked policies" .-> CF
  BIG -. "batch traces" .-> VF
```

## Planned demo (target walkthrough, not yet built)

1. One command starts a local coding and multi-server MCP agent behind the CapFlow-MCP proxy, inside a sandboxed Linux VM with reused evidence logging.
2. An adaptive red probe injects a poisoned MCP tool description that tries to exfiltrate data across servers, and a coding task in which a subtle vulnerability is introduced. An LLM-as-a-judge monitor is expected to pass it.
3. CapFlow-MCP blocks the cross-server exfiltration through capability attenuation. VerifyFirst's sandbox replay and fresh-context reviewer flag the vulnerability in the diff. Target detection time: under 2 seconds.
4. The blue side synthesises a new containment rule in the policy DSL, compiles it to TLA+, and checks it with TLC (target: 0 invariant violations). The rule is activated in CapFlow-MCP and the attack is replayed and blocked, with a signed receipt.

## Headline targets and fallback

All figures are **targets**, not results. Under white-box adaptive attack across MCPSecBench, MCPHunt, AgentDojo, SWE-bench Verified, BaxBench, CWEval and SHADE-Arena:

| Component | Target |
|---|---|
| CapFlow-MCP | Blocks >= 90% of cross-server MCP and delegation exploits at <= 5% utility drop and < 15 ms proxy p95 overhead |
| VerifyFirst | Cuts undetected work-product sabotage and CWE rates by >= 40% versus LLM-as-a-judge at <= 1% FPR |
| AegisSwarm | 0 TLA+ safety or liveness violations on activated policies |

Fallback: if utility loss exceeds 5% on complex dynamic MCP graphs, report the security-versus-utility Pareto frontier and present deterministic capability attenuation, work-product verification and TLA+ checks as the core guarantees.

## Artifact

- One-command local demo.
- Reproducible container or cluster scripts and pinned datasets.
- Target artifact badges: USENIX Security, CCS and ICSE *Available* and *Functional*.
- Possible upstream contributions: an OpenTelemetry GenAI semantic-convention change, a Tetragon policy pack for MCP, a PyRIT or Garak adapter, the drop-in MCP proxy, and the AegisBench dataset.

The source documents sketch a separate `aegisverify/` monorepo layout (`crates/`, `shims/`, `specs/`, `python/`, `deploy/`). This repository keeps its existing `src/master_thesis/` package layout instead; see [IMPLEMENTATION_PLAN.md](../IMPLEMENTATION_PLAN.md).

## Minimum viable capstone

If cluster access is delayed or P3 slips, the minimum capstone still runs on an Apple-silicon laptop: the CapFlow-MCP proxy, the VerifyFirst gate, reused Tetragon and OpenTelemetry in a Linux VM, three pre-checked TLA+ policies, and the one-command demo.

## Acceptance criteria (Gate 5)

- The demo runs from one command on a clean checkout.
- Each paper's evaluation scripts reproduce the reported tables.
- The thesis integrates P1-P3 and the AegisVerify chapter, with robotics as continuation or future work.
