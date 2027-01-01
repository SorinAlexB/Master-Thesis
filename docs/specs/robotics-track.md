# Robotics track specification: AI + robotics security

## Purpose

The robotics track is a continuation of the thesis, not a separate project. It extends AegisVerify (CapFlow-MCP, VerifyFirst and AegisSwarm) to embodied agents, vision-language-action (VLA) models, LLM robot planners and ROS 2 stacks. It keeps the same threat model, extended to actuator assets, and reuses the P1-P3 components. The parts built for P1-P3 (capability attenuation, taint tracking, work-product verification, TLA+ policy gates) are reused rather than rebuilt.

The core P1-P3 plan stays primary. CapFlow-ROS is the highest-reuse robotics extension. VerifyFirst-Robo is a stretch. AegisSwarm-Robo is future work after the thesis.

## Continuity

```mermaid
flowchart TB
  subgraph Core["Reused AegisVerify core (P1-P3)"]
    CF["CapFlow-MCP engine<br/>(taint lattice, capability attenuation)"]
    VF["VerifyFirst engine<br/>(verification-native loop, adversarial reviewer)"]
    AS["AegisSwarm engine<br/>(LangGraph swarms, TLA+ policy gate)"]
    INFRA["Reused infrastructure only:<br/>Tetragon eBPF + OTel GenAI + Sigstore"]
  end
  subgraph Robo["Robotics continuation layer (ROS 2 + simulators)"]
    CR["CapFlow-ROS<br/>ROS 2 DDS/SROS2 topic and action adapter,<br/>ROS MCP capability proxy"]
    VR["VerifyFirst-Robo<br/>pre-execution LTL/TLA+ plan checks<br/>+ MuJoCo/LIBERO replay"]
    SR["AegisSwarm-Robo (future work)<br/>TLA+-verified safety shields"]
  end
  subgraph Targets["Embodied targets (simulation)"]
    LAP["Apple-silicon laptop: ROS 2 + Gazebo/MuJoCo/LIBERO,<br/>local models <= 14B"]
    CLU["University GPU cluster: OpenVLA / pi0 / Isaac Lab<br/>(batch only)"]
  end
  CF --> CR
  VF --> VR
  AS --> SR
  INFRA -. "evidence only" .-> CR & VR
  CR & VR --> LAP
  SR --> CLU
  VR -. "optional VLA evaluation" .-> CLU
```

| Existing paper | Robotics extension | Carried over unchanged | New for robotics | Venues (ICORE2026 rank) |
|---|---|---|---|---|
| P1 CapFlow-MCP | CapFlow-ROS (rank 1) | Capability attenuation, taint lattice, sub-agent delegation, Sigstore receipts, reused Tetragon/OTel | ROS 2 DDS/SROS2 topic and action-server IFC adapter; ROS MCP capability proxy that stops tainted perception or prompts from reaching actuators | ACM CCS '28 C1, USENIX Security '28 C2, IEEE S&P '28 C2 (A* [verified]) |
| P2 VerifyFirst | VerifyFirst-Robo (rank 2) | Verification-native loop, fresh adversarial reviewer, intent-to-output contracts | Pre-execution LTL/TLA+ plan-contract checks and deterministic MuJoCo/LIBERO physics replay | ICRA 2028 (A* [verified], Sep 15, 2027 [verified]) or S&P/CCS (A*) |
| P3 AegisSwarm | AegisSwarm-Robo (rank 3, future work) | Bounded red/blue coordinator, policy DSL to TLA+ compiler, TLC/Apalache gate | Embodied red sub-swarms co-evolving in simulation against blue TLA+-verified safety shields | USENIX Security, CCS (A*) |

## Threat model for robotics

The four adversaries from [ARCHITECTURE.md](../ARCHITECTURE.md) apply unchanged:

1. Remote injection through perception, prompts or robot-tool descriptions.
2. Untrusted model or supply chain, including backdoored VLA models.
3. A sabotaging planner that produces unsafe action sequences.
4. A white-box adaptive attacker.

Protected assets: ROS 2 actuator topics and actions (`/cmd_vel`, joint trajectories, gripper goals), and the physical or simulated robot state. Syscall and call tracing stays reused infrastructure.

## CapFlow-ROS

**Goal.** Extend the CapFlow-MCP taint lattice and capability proxy to ROS 2 DDS topics and actions and to MCP robot servers, so that tainted perception or indirect prompt injection cannot authorise high-privilege actuator commands.

**Research questions.**
- **RQ-R1.** Can capability-attenuated IFC across ROS 2 topics, actions and MCP robot tools stop tainted perception or prompts from authorising actuator commands, where static SROS2 access control does not?
- **RQ-R2.** Do pre-execution LTL/TLA+ plan-contract checks plus deterministic physics replay catch unsafe or sabotaged robot plans that LLM-as-a-judge review misses?

**Design.**
- A ROS 2 adapter labels messages on sensor and perception topics with their source.
- Labels propagate through planner nodes to the commands they produce.
- Actuator topics and action servers are sinks with required capabilities and permitted labels.
- An MCP robot-tool proxy applies the same checks to MCP calls that wrap robot functions.
- SROS2 access control stays in place underneath; CapFlow-ROS adds data-flow checks that static access-control lists do not provide.

**Interfaces (sketch).**

```python
from dataclasses import dataclass
from typing import Sequence
from master_thesis.capflow import Taint, Capability, PolicyDecision

@dataclass(frozen=True)
class RosEndpoint:
    name: str                       # topic or action name, e.g. "/cmd_vel"
    kind: str                       # "topic" | "action"
    is_actuator_sink: bool

class RosTaintAdapter:
    def label_message(self, endpoint: RosEndpoint, source: str, msg: object) -> Taint: ...
    def propagate(self, node: str, inputs: Sequence[Taint]) -> Taint: ...

class RosActuatorGate:
    def check_publish(self, principal: str, endpoint: RosEndpoint, taint: Taint) -> PolicyDecision: ...
    def check_action_goal(self, principal: str, endpoint: RosEndpoint, taint: Taint) -> PolicyDecision: ...
```

**Baselines.** SROS2 access control alone; no defence; CapFlow-MCP without the ROS adapter (MCP path only).

**Benchmarks.** SafeAgentBench (arXiv:2412.13178) and custom ROS 2 multi-node scenarios in Gazebo or MuJoCo.

**Targets (not achieved).** Block >= 92% of tainted-perception and ROS-MCP hijacking attacks at <= 5% benign task-completion drop and < 10 ms proxy p95 latency.

**Evaluation protocol.** Run each attack scenario in simulation with and without the adapter, against the baselines above, under white-box adaptive attacks. Report block rate, benign task completion and proxy latency, with targets labelled as targets. Start only if Gate 2 (May 1, 2027) passes, and keep results separate from the P1 evaluation.

**Compute and effort.** Runs on an Apple-silicon laptop (ROS 2 in an Ubuntu VM, Gazebo or MuJoCo, local planner models up to about 14B). About 6-8 weeks after P1, with about 70% code reuse from P1 [inferred].

**Closest prior work.** SROS2 (arXiv:2208.02615), secure ROS 2 keystore supply-chain exploit (arXiv:2511.00140), ROSBag MCP Server (arXiv:2511.03497), CaMeL (arXiv:2503.18813), FIDES (arXiv:2505.23643) [verified].

**Fit.** Fold into P1 as a cyber-physical evaluation domain, or pursue as a stretch paper only if Gate 2 passes on May 1, 2027.

## VerifyFirst-Robo

**Goal.** Check LLM- or VLA-generated robot action sequences before dispatch, using intent-to-action contracts expressed in LTL or TLA+, deterministic physics replay, and fresh-context adversarial review.

**Design.**
- The task is turned into a plan contract: goal, forbidden states (collisions, restricted zones), and limits.
- The candidate plan is checked against the contract with a specification checker.
- The plan is replayed in a copy of the MuJoCo or LIBERO scene to look ahead for unsafe outcomes.
- A fresh-context reviewer inspects the plan and the replay for subtle sabotage.
- Only plans that pass are dispatched.

**Interfaces (sketch).**

```python
from dataclasses import dataclass
from typing import Sequence

@dataclass(frozen=True)
class PlanContract:
    task_id: str
    goal: str
    forbidden_states: Sequence[str]   # LTL or TLA+ formulas
    limits: Sequence[str]

@dataclass(frozen=True)
class ActionPlan:
    task_id: str
    actions: Sequence[object]

@dataclass(frozen=True)
class ReplayResult:
    violated: Sequence[str]
    collisions: int
    final_state_ok: bool

class PlanChecker:
    def check(self, plan: ActionPlan, contract: PlanContract) -> Sequence[str]: ...

class PhysicsReplay:
    def lookahead(self, plan: ActionPlan, scene: object) -> ReplayResult: ...

class VerifyFirstRoboGate:
    def evaluate(self, plan: ActionPlan, contract: PlanContract, scene: object) -> bool: ...
```

**Baselines.** RoboGuard (arXiv:2503.07885), SELP (arXiv:2409.19471), LLM-as-a-judge plan review.

**Benchmarks.** SafeAgentBench, LIBERO adversarial tasks, ASIMOV-style safety scenarios (arXiv:2503.08663).

**Targets (not achieved).** Reduce unsafe physical execution and subtle sabotage by >= 45% relative to RoboGuard and LLM-judge baselines, keep >= 90% benign task success, and keep lookahead replay overhead < 500 ms.

**Compute and effort.** MuJoCo/LIBERO and planner models up to about 14B run on an Apple-silicon laptop. OpenVLA (7B) evaluation needs the university GPU cluster. About 8-10 weeks after P2.

**Risk.** Robotics venues often penalise simulation-only evaluation.

## AegisSwarm-Robo (future work)

**Goal.** Co-evolve embodied red attack swarms against blue defence swarms in parallel simulation, where blue synthesises safety shields that must pass TLC/Apalache before deployment.

**Targets (not achieved).** Reduce adaptive attack success by >= 50% over static RoboGuard across at least 3 simulated robot morphologies, with 0 shield invariant violations.

**Compute and effort.** Needs the university GPU cluster (Isaac Lab, parallel VLA rollouts). About 12-16 weeks. Deferred to future work after the thesis.

**Closest prior work.** RoboPAIR (arXiv:2410.13691), BadRobot (arXiv:2407.20242), SABER (arXiv:2603.24935), BadVLA (arXiv:2505.16640) [verified].

## State of the art and gaps

| Area | Prior work [verified] | Gap |
|---|---|---|
| Embodied LLM jailbreaks | RoboPAIR 2410.13691, BadRobot 2407.20242 | No capability-attenuated IFC at the ROS 2 or MCP control boundary |
| VLA adversarial and backdoor attacks | 2411.13587, BadVLA 2505.16640, SABER 2603.24935, VLA safety survey 2604.23775 | Focus on perception attacks and weight backdoors; little system-level pre-execution verification |
| Embodied safety benchmarks | SafeAgentBench 2412.13178, ASIMOV 2503.08663, physical-to-digital trust boundary 2609.08280 | Static semantic safety, not adaptive multi-step sabotage or cross-topic taint |
| Robot guardrails and shields | RoboGuard 2503.07885, SELP 2409.19471 | Single-agent plans with static rules; no multi-tool or ROS-topic IFC, replay verification or TLA+-gated synthesis |
| ROS 2 and robot MCP security | SROS2 2208.02615, keystore supply chain 2511.00140, ROSBag MCP Server 2511.03497 | Static access control, not dynamic data-flow taint |

## Risks

1. **Simulation only.** Without a physical robot, robotics venues may discount the evaluation. Targeting security venues for CapFlow-ROS avoids most of this [inferred].
2. **Simulator split.** Isaac Sim and Isaac Lab need an NVIDIA RTX-class GPU. Use MuJoCo, LIBERO and ROS 2 locally, and the cluster only for optional VLA runs.
3. **Learning curve.** ROS 2, simulators and VLA tooling take time to learn.
4. **Crowded area.** Visual patch attacks on VLA models are well studied. The contribution is IFC, pre-execution verification and TLA+ checks, not a new patch attack.

## Dropped for robotics

- IROS (ICORE2026 A, not A* [verified]).
- Physical robot hardware.
- Isaac Sim on an Apple-silicon laptop.
