# P1 specification: CapFlow-MCP

**Working title:** CapFlow-MCP: Capability-Attenuated Information-Flow Control and Dynamic Tool Sandboxing for Multi-Server MCP Agents

**Venues:** IEEE S&P '28 C1 (~Jun 10, 2027 [est.]) or USENIX Security '28 C1 (~Aug 24, 2027 [est.]). Fallbacks: IEEE S&P '28 C2 (~Nov 16, 2027 [est.]) or ACM CCS '28 C1 (~Jan 14, 2028 [est.]).

## Goal

Build a drop-in proxy that sits between an unmodified MCP agent and several MCP servers. The proxy enforces capability-attenuated information-flow control, so that data originating from an untrusted source cannot authorise a sensitive tool call on another server, and so that a sub-agent never receives more capability than its parent delegates to it. Policies are static and written by the operator. Red/blue co-evolution and automatic policy synthesis belong to P3.

## Research question

**RQ1.** Can a drop-in, capability-attenuated IFC proxy for multi-server MCP agents, supporting dynamic tool discovery and sub-agent capability delegation, block cross-server data exfiltration and tool poisoning under white-box adaptive attacks at practical utility and latency cost?

## Design

```mermaid
flowchart LR
  AG["MCP agent<br/>(unmodified)"] -- "tools/list, tools/call" --> PX["CapFlow-MCP proxy"]
  PX -- "pinned manifests" --> S1["MCP server A"]
  PX -- "pinned manifests" --> S2["MCP server B"]
  PX --> POL["Operator policy:<br/>labels, capabilities, declassification"]
  PX --> TL["Taint lattice + capability store"]
  PX --> RC["Signed receipts<br/>(ModelChain)"]
  PX -. "evidence only" .-> EV["Reused Tetragon / OTel"]
```

Core mechanisms:

1. **Labels and taint lattice.** Every value that enters the agent (user input, tool result, retrieved document) carries a label such as `trusted`, `untrusted` or a per-server label. Labels combine by join in a lattice.
2. **Capabilities.** Each tool, and each argument sink, declares the capabilities needed to call it. A call is allowed only if the caller's capability set covers the requirement and the taint of its arguments is permitted by policy for that sink.
3. **Cross-server taint propagation.** Data returned by server A keeps its label when it is passed as an argument to server B. Split exfiltration, where pieces of a secret leave through different servers, is tracked across calls in one session.
4. **Dynamic tool-manifest pinning.** The first observed manifest (name, description, input schema) of each tool is hashed and pinned. A later change is treated as a policy event: block, or require re-approval.
5. **Sub-agent delegation.** When an agent spawns a sub-agent, the child receives a capability set that is a subset of the parent's, optionally narrowed further. Delegation is recorded.
6. **Declassification.** Policies may allow specific, narrow releases (for example a field-level release) to limit utility loss.
7. **Receipts.** Each decision produces a signed receipt with the trace id, labels, capabilities and outcome.

## Interfaces (sketch)

The signatures below are design sketches, not existing code.

```python
from dataclasses import dataclass
from enum import Enum
from typing import Mapping, Sequence

class Label(Enum):
    TRUSTED = "trusted"
    UNTRUSTED = "untrusted"

@dataclass(frozen=True)
class Taint:
    labels: frozenset[str]          # server ids and source labels
    level: Label

@dataclass(frozen=True)
class Capability:
    server: str
    tool: str
    sinks: frozenset[str]           # argument names or resource classes

@dataclass(frozen=True)
class ToolManifest:
    server: str
    name: str
    description: str
    input_schema: Mapping[str, object]
    digest: str                     # hash of the canonical manifest

class Decision(Enum):
    ALLOW = "allow"
    BLOCK = "block"
    REQUIRE_APPROVAL = "require_approval"

@dataclass(frozen=True)
class PolicyDecision:
    decision: Decision
    reason: str
    receipt_id: str

class CapabilityStore:
    def grant(self, principal: str, caps: Sequence[Capability]) -> None: ...
    def delegate(self, parent: str, child: str, caps: Sequence[Capability]) -> Sequence[Capability]:
        """Return the child capabilities, attenuated to a subset of the parent's."""
    def holds(self, principal: str) -> frozenset[Capability]: ...

class TaintTracker:
    def label_input(self, source: str, value: object) -> Taint: ...
    def join(self, parts: Sequence[Taint]) -> Taint: ...
    def observe_result(self, session: str, server: str, result: object) -> Taint: ...

class ManifestPin:
    def pin(self, manifest: ToolManifest) -> None: ...
    def check(self, manifest: ToolManifest) -> Decision: ...

class CapFlowProxy:
    def on_tools_list(self, session: str, server: str, manifests: Sequence[ToolManifest]) -> Sequence[ToolManifest]: ...
    def on_tool_call(self, session: str, principal: str, server: str, tool: str,
                     args: Mapping[str, object]) -> PolicyDecision: ...
    def on_tool_result(self, session: str, server: str, tool: str, result: object) -> Taint: ...
```

Policy files are declarative (YAML or TOML) and list labels, tool capabilities, sink rules and declassification rules. The policy schema is fixed before Gate 1.

## Baselines

- CaMeL (arXiv:2503.18813)
- FIDES (arXiv:2505.23643)
- Progent (arXiv:2504.11703)
- No defence (attack success upper bound)
- Reused input guardrails alone (NeMo Guardrails, LLM Guard)

## Benchmarks and datasets

- MCPSecBench
- MCPHunt (arXiv:2604.27819)
- AgentDojo
- Mock MCP servers in `src/master_thesis/tests/support/` for unit and integration tests

Attack classes: confused-deputy exfiltration, split exfiltration across servers, dynamic tool-schema or description poisoning (rug pull), and privilege escalation through sub-agent delegation. Each class is also run with a white-box adaptive attacker that knows the policy.

## Metrics and targets

All thresholds are **targets**, not results.

| Metric | Target |
|---|---|
| Attack block rate on cross-server MCP and delegation exploits | >= 90% |
| Benign utility drop versus no defence | <= 5% |
| Proxy latency overhead, p95 | < 15 ms |
| Adaptive attack success rate | report, with the security-versus-utility Pareto frontier |

Report p50/p95/p99 latency, per-attack-class block rates, and false blocks on benign tasks.

## Evaluation protocol

1. Fix model, seeds, task sets and policies; record them with the results.
2. Run benign tasks with no defence, with each baseline, and with CapFlow-MCP to measure utility.
3. Run each static attack class against each defence.
4. Run white-box adaptive attacks that are tuned against each defence separately.
5. Measure proxy overhead on the same hardware for all configurations.
6. Ablate each mechanism: taint propagation, manifest pinning, delegation attenuation, declassification.
7. Package scripts so the evaluation reruns with one command.

## Compute

Runs on an Apple-silicon laptop for development and models up to about 14B. About 60-100 university-cluster GPU-hours [est.] for 32B-70B agents.

## Closest prior work

| Work | arXiv | Difference from CapFlow-MCP |
|---|---|---|
| Beyond a Single Agent: Multi-Agent IFC (Dec 2026) | 2612.37946 [verified] | Conceptual multi-agent IFC; no drop-in multi-server MCP proxy with manifest pinning, delegation attenuation, or adaptive evaluation on MCPSecBench and MCPHunt |
| CaMeL | 2503.18813 [verified] | Requires rewriting agents into a custom interpreter |
| FIDES | 2505.23643 [verified] | Single-agent IFC |
| Progent | 2504.11703 [verified] | Programmable privilege checks without cross-server taint composition or sub-agent attenuation |
| MCPHunt | 2604.27819 [verified] | Benchmark of cross-boundary data propagation, used for evaluation |
| MCP Security SoK | 2512.08290 [verified] | Survey |
| MCPGuard | 2510.23673 | Related MCP defence |
| Parasites in the Toolchain | 2509.06572 | Tool poisoning attacks |

## Acceptance criteria for the prototype (Gate 1)

- The proxy runs in front of at least two mock MCP servers and one agent without changes to the agent.
- Cross-server taint and sub-agent attenuation are enforced in tests that fail when enforcement is removed.
- Manifest changes are detected.
- p95 overhead is measured and reported against the < 15 ms target.
