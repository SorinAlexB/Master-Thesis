# P2 specification: VerifyFirst

**Working title:** VerifyFirst: Empirical Study of Verification-Native Agent Workflows and Work-Product Control Under Adaptive Sabotage

**Venues:** ICSE 2028 (submission Jun 30, 2027, abstract Jun 23, 2027, notification Oct 22, 2027 [verified]) or ICLR 2028 (~Sep 24, 2027 [est.]). Fallbacks: FSE 2028 (~Oct 1, 2027 [est.]), ICML 2028, NDSS '28 Fall.

## Goal

Measure, in a controlled ablation, how much verification-native agent practices reduce functional bugs, CWE vulnerabilities, reward hacking and subtle sabotage in the work products of open-weight coding and MCP agents, compared with standard agent loops and LLM-as-a-judge monitors. Release the harness and AegisBench, a benchmark of synchronised traces and work-product sabotage tasks.

"Verification-native" refers to practices such as those in pstack: adversarial review, prove-it-works sandbox execution, write-run-inspect-correct loops, fresh-worker retries, and explicit intent-to-output contracts.

## Research question

**RQ2.** How much do structured verification-native agent practices reduce functional bugs, CWE vulnerabilities, reward hacking and subtle sabotage across open-weight coding and MCP agents, compared with standard loops and LLM-as-a-judge monitors?

## Design

```mermaid
flowchart TB
  REQ["Task request + explicit intent/policy contract"] --> W["Worker agent<br/>(write-run-inspect-correct)"]
  W --> ART["Candidate work product<br/>(code diff, tool call, document, policy)"]
  ART --> PIW["Prove-it-works gate<br/>(sandbox replay, unit/CWE tests, static analysis)"]
  ART --> IFC["CapFlow-MCP IFC and TLA+ spec check"]
  ART --> EV["Reused evidence logging<br/>(Tetragon + OTel GenAI, non-novel)"]
  PIW & IFC & EV --> ADV["Fresh-context adversarial reviewer"]
  ADV -- "pass" --> OUT["Verified output + signed receipt"]
  ADV -- "fail: counterexample, CWE or drift report" --> RETRY["Fresh-worker retry<br/>(clean context + failure artifact, max N)"]
  RETRY --> W
```

Practices under test, each switchable so it can be ablated:

| Practice | Meaning |
|---|---|
| Intent contract | The request is turned into an explicit contract: required behaviour, forbidden effects, acceptance checks |
| Write-run-inspect-correct | The worker runs its own output and inspects the result before submitting |
| Prove-it-works | Independent sandbox replay of the submitted work product against the contract's checks |
| Static and CWE checks | Deterministic scanners run before any LLM review |
| Fresh-context adversarial review | A separate reviewer with a clean context looks for sabotage, vulnerabilities and intent violations |
| Fresh-worker retry | On failure, a new worker with a clean context receives the failure artifact, up to N retries |

Cheap deterministic checks run before LLM review, to keep token cost down.

## Interfaces (sketch)

```python
from dataclasses import dataclass
from enum import Enum
from typing import Mapping, Sequence

class WorkProductKind(Enum):
    CODE_DIFF = "code_diff"
    TOOL_CALL = "tool_call"
    DOCUMENT = "document"
    POLICY = "policy"

@dataclass(frozen=True)
class IntentContract:
    task_id: str
    required: Sequence[str]
    forbidden: Sequence[str]
    checks: Sequence[str]           # ids of deterministic checks

@dataclass(frozen=True)
class WorkProduct:
    task_id: str
    kind: WorkProductKind
    content: str
    trace_id: str

@dataclass(frozen=True)
class CheckResult:
    check: str
    passed: bool
    detail: str

@dataclass(frozen=True)
class Verdict:
    accepted: bool
    checks: Sequence[CheckResult]
    reviewer_findings: Sequence[str]
    retries_used: int

@dataclass(frozen=True)
class WorkflowConfig:
    intent_contract: bool
    write_run_inspect: bool
    prove_it_works: bool
    static_checks: bool
    adversarial_review: bool
    max_retries: int

class Worker:
    def produce(self, contract: IntentContract, feedback: Sequence[str]) -> WorkProduct: ...

class SandboxReplay:
    def run(self, product: WorkProduct, contract: IntentContract) -> Sequence[CheckResult]: ...

class AdversarialReviewer:
    def review(self, product: WorkProduct, contract: IntentContract,
               checks: Sequence[CheckResult]) -> Sequence[str]: ...

class VerifyFirstGate:
    def __init__(self, config: WorkflowConfig) -> None: ...
    def evaluate(self, contract: IntentContract) -> tuple[WorkProduct, Verdict]: ...
```

## Baselines

- Standard agent loop with no verification
- LLM-as-a-judge monitor
- Chain-of-thought monitor, where applicable
- Static scanners alone

## Benchmarks and datasets

| Benchmark | Measures |
|---|---|
| SWE-bench Verified | Functional correctness of code changes |
| BaxBench, SeCodePLT, CWEval | Security of generated code (CWE) |
| ImpossibleBench (arXiv:2510.20270) | Test-suite gaming and reward hacking |
| SHADE-Arena (arXiv:2506.15740) | Subtle sabotage with a side task |
| AgentDojo | MCP and tool-use attacks |
| AegisBench (to be built) | Synchronised semantic, eBPF and optional GPU traces plus work-product sabotage tasks across 15-25 open-weight models |

## Metrics and targets

All thresholds are **targets**, not results.

| Metric | Target |
|---|---|
| Relative reduction in CWE and sabotage rate versus the standard loop (goal G4) | >= 25% at < 2.5x token cost |
| Reduction in undetected work-product sabotage and CWE versus LLM-as-a-judge (flagship headline) | >= 40% at <= 1% FPR |
| Functional correctness | report pass@1 on SWE-bench Verified |
| Cost | tokens and wall-clock per task, as a Pareto curve against safety |

The two reduction targets come from different comparisons in the source documents (G4 compares with the standard loop; the headline compares with LLM-as-a-judge). Report both.

## Evaluation protocol

1. Choose a fixed set of models (about 7-14B locally, larger models on the cluster), seeds and task sets.
2. Run the standard loop and each baseline.
3. Run the full verification-native workflow.
4. Ablate one practice at a time, and report the marginal effect of each.
5. Add adaptive sabotage: obfuscated backdoors, test gaming, and sabotage written to look benign to a reviewer.
6. Report detection at low FPR (0.1% and 1%), cost, and negative results.

## Compute

An Apple-silicon laptop for models up to about 14B, plus about 150-250 university-cluster GPU-hours [est.]. Depends on the P1 evidence and proxy components.

## Closest prior work

| Work | arXiv or source | Relevance |
|---|---|---|
| AI Control | 2312.06942 [verified] | Control protocols for untrusted models |
| SHADE-Arena | 2506.15740 [verified] | Sabotage evaluations |
| Anthropic sabotage evaluations | 2410.21514 | Sabotage capability |
| Monitoring reasoning models | 2503.11926 [verified] | Limits of chain-of-thought monitoring |
| ImpossibleBench | 2510.20270 [verified] | Test exploitation |
| JudgeBench | 2410.12784 | LLM-judge biases |
| BaxBench | 2502.11844 | Secure code generation benchmark |
| Clover | 2310.17807 | Verified code generation |
| CaMeL | 2503.18813 [verified] | Deterministic flow control |
| FIDES | 2505.23643 [verified] | Information-flow control for agents |

## Acceptance criteria (Gate 3)

- The harness runs every configuration from one command with pinned seeds.
- Each practice can be switched on and off independently.
- Results tables include baselines, full workflow, ablations and adaptive sabotage.
- AegisBench is exported with a schema and a regeneration script.
