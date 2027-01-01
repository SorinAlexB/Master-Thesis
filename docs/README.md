# AegisVerify: thesis specification

This folder specifies the Master's thesis: what the system does, how it is built, and in which order to build it. It is written for two readers: a person who wants to understand the thesis, and a coding agent that has to evaluate the design or generate code from it.

All numbers in these documents are **planned targets**, not measured results. Nothing described here has been implemented yet beyond the repository scaffold. Claims carried over from the research notes keep their labels: `[verified]` means checked against a primary source, `[inferred]` means a reasoned estimate, `[measured]` means observed in a test run, and `[est.]` marks an extrapolated date.

## The thesis in plain language

LLM agents now call tools, read documents, talk to several Model Context Protocol (MCP) servers, delegate to sub-agents, and write code. They fail in two coupled ways:

1. **Action abuse.** Untrusted text (a user prompt, a retrieved document, a poisoned MCP tool description or tool result) steers the agent into calling tools it should not call, or into moving data from one server to another that should not receive it.
2. **Work-product failure.** The agent produces something that looks right but is not: a code diff with a subtle vulnerability, a change that games the test suite, a policy that quietly weakens a safety check. Monitors that ask another LLM to judge the output often miss these.

The thesis builds **AegisVerify**, an open-source control plane that checks both sides:

- **What the agent calls.** A drop-in proxy enforces capability-attenuated information-flow control (IFC) on multi-server MCP traffic, so data that came from an untrusted source cannot authorise a sensitive tool call.
- **What the agent produces.** Each work product (code diff, tool output, document, policy) is checked against the request's intent and security policy with sandbox replay, deterministic checks, and an independent adversarial reviewer before it is accepted.

Policies that the defensive side writes for itself are compiled from a small policy language into TLA+ and model-checked before they are activated.

## Contributions

| # | Contribution | Where specified |
|---|---|---|
| 1 | CapFlow-MCP: drop-in capability-attenuated IFC proxy for multi-server MCP agents, with dynamic tool-manifest pinning and attenuated sub-agent delegation | [specs/p1-capflow-mcp.md](specs/p1-capflow-mcp.md) |
| 2 | ModelChain: thin provenance and incident-log wrapper over Sigstore model-signing and CycloneDX ML-BOM, with a TLA+-checked offline/online sync protocol | [ARCHITECTURE.md](ARCHITECTURE.md) |
| 3 | VerifyFirst: controlled ablation of verification-native agent practices, plus request-to-output work-product verification and the AegisBench benchmark | [specs/p2-verifyfirst.md](specs/p2-verifyfirst.md) |
| 4 | AegisSwarm: bounded LangGraph red/blue swarms and a policy-synthesis loop whose output must pass TLC/Apalache before activation | [specs/p3-aegisswarm.md](specs/p3-aegisswarm.md) |
| 5 | Robotics continuation: the same controls extended to ROS 2, LLM robot planners and VLA models | [specs/robotics-track.md](specs/robotics-track.md) |
| 6 | AegisVerify: the integrated system and its reproducible artifact | [specs/flagship-aegisverify.md](specs/flagship-aegisverify.md) |

Off-the-shelf syscall and call tracing (Cilium Tetragon, AgentSight, OpenTelemetry) is **reused infrastructure** for evidence logging and sandboxing. It is not a contribution. The same holds for the RIM L2 cross-layer evidence bus built on Tetragon and OpenTelemetry, and for optional GPU telemetry.

## The three papers

| Paper | Working title | Core question | Primary venues |
|---|---|---|---|
| P1 | CapFlow-MCP: Capability-Attenuated Information-Flow Control and Dynamic Tool Sandboxing for Multi-Server MCP Agents | Can a drop-in IFC proxy block cross-server exfiltration and tool poisoning under white-box adaptive attacks at practical utility and latency cost? | IEEE S&P '28 C1 (~Jun 10, 2027 [est.]) or USENIX Security '28 C1 (~Aug 24, 2027 [est.]) |
| P2 | VerifyFirst: Empirical Study of Verification-Native Agent Workflows and Work-Product Control Under Adaptive Sabotage | How much do verification-native practices reduce bugs, CWE vulnerabilities, reward hacking and subtle sabotage compared with standard agent loops and LLM-as-a-judge monitors? | ICSE 2028 (Jun 30, 2027 [verified]) or ICLR 2028 (~Sep 24, 2027 [est.]) |
| P3 | AegisSwarm: Bounded Purple-Team Agent Swarms with TLA+-Gated Policy Synthesis for AI Runtime Defense | Can bounded red/blue swarms co-evolve against adaptive attacks while synthesising containment policies that pass model checking before deployment? | ACM CCS '28 C1 (~Jan 14, 2028 [est.]) or USENIX Security '28 C2 (~Jan 25, 2028 [est.]) |

The boundary between P1 and P3: P1 builds the runtime enforcement proxy for static, operator-written policies. P3 builds the adversarial co-evolution and automatic policy synthesis that produces new policies for P1's proxy and P2's verifiers.

## Robotics continuation

The robotics track extends the same threat model, components and storyline to embodied agents. Untrusted inputs become tainted camera or sensor readings, adversarial visual patches and poisoned robot-tool descriptions. The protected assets become ROS 2 actuator topics and actions (`/cmd_vel`, joint trajectories, gripper goals).

| Rank | Idea | Extends | Status |
|---|---|---|---|
| 1 | CapFlow-ROS: capability-attenuated IFC across ROS 2 DDS topics, actions and MCP robot tools | P1 | High-reuse extension of P1, or a stretch paper only if Gate 2 passes on May 1, 2027 |
| 2 | VerifyFirst-Robo: LTL/TLA+ plan-contract checks and deterministic MuJoCo/LIBERO replay before actuator dispatch | P2 | Stretch, targeting ICRA 2028 (Sep 15, 2027 [verified]) or S&P/CCS |
| 3 | AegisSwarm-Robo: embodied red/blue swarms with TLA+-verified safety shields | P3 | Future work after the thesis |

Details are in [specs/robotics-track.md](specs/robotics-track.md).

## Program map

```mermaid
flowchart LR
  P1["P1 CapFlow-MCP<br/>MCP IFC proxy"] --> P2["P2 VerifyFirst<br/>work-product verification"]
  P2 --> P3["P3 AegisSwarm<br/>bounded swarms + TLA+ policy gate"]
  P1 --> AV["AegisVerify<br/>integrated control plane"]
  P2 --> AV
  P3 --> AV
  P1 -. "~70% reuse" .-> R1["CapFlow-ROS"]
  P2 -.-> R2["VerifyFirst-Robo"]
  P3 -.-> R3["AegisSwarm-Robo<br/>(future work)"]
  R1 --> AV
```

## Reading guide

| Order | File | What it gives you |
|---|---|---|
| 1 | [docs/README.md](README.md) | This overview |
| 2 | [docs/ARCHITECTURE.md](ARCHITECTURE.md) | Components, data flow, threat model, reused versus novel parts |
| 3 | [docs/specs/](specs/) | One specification per work package, with interfaces, baselines, metrics and prior work |
| 4 | [docs/IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) | Ordered phases, module paths, acceptance criteria and gates |
| 5 | [docs/DECISIONS.md](DECISIONS.md) | Why certain designs were chosen, dropped or deferred |
| - | [AGENTS.md](../AGENTS.md) | Instructions for coding agents working in this repository |
| - | [design/Project_Overview_v6.docx](../design/Project_Overview_v6.docx), [design/Master_Thesis_v6.docx](../design/Master_Thesis_v6.docx) | The full narrative documents the specification is based on |

The earlier design documents stay in `design/` for history: `Master_Thesis_Updated.docx`, `project_overview.docx` and the `.drawio` diagrams. They describe the original nine-pillar design, which the v6 documents revise.
