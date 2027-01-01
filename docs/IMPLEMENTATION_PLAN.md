# Implementation plan

Phases are ordered. Each phase lists its goal, steps, module paths, dependencies, and acceptance criteria that an agent can check by running commands or tests. Dates are planning targets. Module paths are proposals that extend the existing `src/master_thesis/` layout; `mrt`, `pep`, `telemetry` and `tests` already exist.

## Proposed module layout

```
src/master_thesis/
  __init__.py            existing entry point
  mrt/                   existing; red-team harness and adaptive attackers
  pep/                   existing; deprioritised privacy probe, left as is
  telemetry/             existing; reused evidence bus (OTel GenAI + Tetragon events)
  tests/
    support/             existing; mock MCP servers, RAG stores, fixtures
    ...                  unit and integration tests per module
  arena/                 new; evaluation arena (BES) and benchmark adapters
  capflow/               new; P1 proxy, labels, capabilities, manifest pinning, delegation
  modelchain/            new; provenance and incident receipts, sync protocol
  rim/                   new; reused L1/L3 guardrail hooks and L4 quarantine state machine
  verifyfirst/           new; P2 workflow runner, contracts, replay, reviewer
    aegisbench/          new; dataset builders and schema
  aegisswarm/            new; P3 orchestrator, policy DSL compiler, TLA+ gate, skill ledger
  robotics/              new; ROS 2 adapter, actuator gate, plan replay gate
  demo/                  new; one-command AegisVerify demo
specs/tla/               new; TLA+ specifications and TLC/Apalache configs
docs/                    this specification
```

## Phase 0: Setup and checks

**Goal.** A reproducible development environment and confirmed compute access.

**Steps.**
1. `uv sync` and confirm the package imports.
2. Add a test runner (`pytest` as a dev dependency) and a lint/format check.
3. Cluster access check: confirm which GPUs, scheduler, quotas and container runtime the university cluster provides, and whether eBPF or profiling need elevated rights.
4. Set up a Linux VM for eBPF experiments if kernel tracing is needed.

**Touches.** `pyproject.toml`, `src/master_thesis/tests/`.

**Depends on.** Nothing.

**Acceptance criteria.**
- `uv sync && uv run python -c "import master_thesis"` succeeds.
- `uv run pytest` runs and reports the existing tests (it must fail if zero tests are collected once tests exist).

**Gate.** Gate 0, Jan 15, 2027: cluster access check complete.

## Phase 1: Test support and evaluation arena

**Goal.** Deterministic mocks and benchmark adapters that later phases test against.

**Steps.**
1. Add at least two mock MCP servers to `tests/support/`, with configurable tool manifests and the ability to change a manifest at runtime.
2. Add a mock agent that calls tools across both servers.
3. Create `arena/` with adapters for AgentDojo, MCPSecBench and MCPHunt, and a fixed-seed runner.

**Touches.** `src/master_thesis/tests/support/`, `src/master_thesis/arena/`.

**Depends on.** Phase 0.

**Acceptance criteria.**
- Tests start the mock servers and agent in process and complete a cross-server tool call.
- A manifest change in a mock server is observable by a client.

## Phase 2: CapFlow-MCP prototype (P1)

**Goal.** A drop-in proxy that enforces labels, capabilities, cross-server taint, manifest pinning and delegation attenuation.

**Steps.**
1. Define label, taint, capability and manifest types (`capflow/types.py`).
2. Implement the taint lattice and tracker, the capability store with attenuated delegation, and manifest pinning.
3. Implement the policy loader and decision logic, including narrow declassification rules.
4. Implement the proxy that intercepts `tools/list` and `tools/call`.
5. Write signed decision receipts (can be unsigned hashes until Phase 3).
6. Measure proxy overhead.

**Touches.** `src/master_thesis/capflow/`, `src/master_thesis/tests/`.

**Depends on.** Phase 1.

**Acceptance criteria.**
- Tests show that untrusted data from server A cannot reach a restricted sink on server B.
- Tests show that a sub-agent cannot hold a capability its parent did not delegate.
- Tests show that a changed manifest is blocked or flagged.
- Each enforcement test fails when the corresponding check is disabled.
- p95 overhead is reported against the < 15 ms target.

**Gate.** Gate 1, Feb 15, 2027: prototype enforces cross-server taint and sub-agent attenuation on MCPSecBench/MCPHunt. Fallback: limit scope to single-host multi-server MCP plus AgentDojo.

## Phase 3: ModelChain and evidence bus

**Goal.** Signed provenance and incident receipts, and reused evidence logging.

**Steps.**
1. Wrap Sigstore model-signing and export CycloneDX ML-BOM in `modelchain/`.
2. Add an append-only SQLite receipt log with hash chaining.
3. Write `specs/tla/ModelChainSync.tla` and check it with TLC.
4. Implement `telemetry/` as the reused evidence bus keyed by trace id. This is infrastructure, not a contribution.
5. Add reused L1/L3 guardrail hooks and the L4 quarantine state machine in `rim/`, with `specs/tla/RIMQuarantineSM.tla`.

**Touches.** `src/master_thesis/modelchain/`, `src/master_thesis/telemetry/`, `src/master_thesis/rim/`, `specs/tla/`.

**Depends on.** Phase 2.

**Acceptance criteria.**
- Receipts verify, and a modified receipt fails verification.
- TLC reports no violation of the ModelChain sync and quarantine invariants.
- Quarantine fails closed in tests.

## Phase 4: P1 evaluation and artifact

**Goal.** Full P1 evaluation against baselines with adaptive attacks.

**Steps.**
1. Integrate baselines: CaMeL, FIDES, Progent, no defence, guardrails only.
2. Implement static and white-box adaptive attacks for each attack class in `mrt/`.
3. Run utility, security, latency and ablation measurements.
4. Package one-command evaluation scripts.

**Touches.** `src/master_thesis/mrt/`, `src/master_thesis/arena/`, `src/master_thesis/capflow/`.

**Depends on.** Phases 2 and 3.

**Acceptance criteria.**
- Results tables contain every baseline and attack class, static and adaptive.
- Ablations cover taint propagation, manifest pinning, delegation and declassification.
- Rerunning the scripts reproduces the tables within reported variance.

**Gate.** Gate 2, May 1, 2027: P1 evaluation and artifact freeze.

## Phase 5: VerifyFirst (P2)

**Goal.** Verification-native workflow runner and work-product gate.

**Steps.**
1. Implement intent contracts and the workflow configuration with independent switches.
2. Implement sandbox replay and static/CWE checks.
3. Implement the fresh-context adversarial reviewer and fresh-worker retries.
4. Add benchmark adapters for SWE-bench Verified, BaxBench, SeCodePLT, CWEval, ImpossibleBench and SHADE-Arena.

**Touches.** `src/master_thesis/verifyfirst/`, `src/master_thesis/arena/`.

**Depends on.** Phase 4 (uses P1 components).

**Acceptance criteria.**
- Each practice can be toggled independently from configuration.
- The gate rejects a seeded vulnerable diff that the test suite alone accepts.
- Token cost per task is recorded.

## Phase 6: P2 ablation and AegisBench

**Goal.** Controlled ablation and the public benchmark.

**Steps.**
1. Run baselines, the full workflow, one-at-a-time ablations and adaptive sabotage.
2. Build AegisBench: synchronised traces and sabotage tasks across 15-25 open-weight models.
3. Freeze the artifact.

**Touches.** `src/master_thesis/verifyfirst/`, `src/master_thesis/verifyfirst/aegisbench/`.

**Depends on.** Phase 5.

**Acceptance criteria.**
- Ablation tables report each practice's marginal effect.
- AegisBench has a documented schema and a regeneration script.

**Gate.** Gate 3, Jun 15, 2027: P2 evaluation freeze.

## Phase 7: Robotics extension, CapFlow-ROS (conditional)

**Goal.** Extend the P1 proxy to ROS 2 topics, actions and MCP robot tools.

**Steps.**
1. Set up ROS 2 in an Ubuntu VM with Gazebo or MuJoCo.
2. Implement the ROS taint adapter and actuator gate in `robotics/`.
3. Build multi-node scenarios and adapt SafeAgentBench tasks.
4. Evaluate against SROS2-only and no-defence baselines, including adaptive attacks.

**Touches.** `src/master_thesis/robotics/`, `src/master_thesis/capflow/`.

**Depends on.** Phase 4. Starts only if Gate 2 passes on time, or as an evaluation domain inside P1.

**Acceptance criteria.**
- A tainted perception message cannot authorise an actuator command in tests, while SROS2 alone allows it.
- Results report block rate, task-completion drop and latency against the targets in [specs/robotics-track.md](specs/robotics-track.md).

## Phase 8: AegisSwarm (P3)

**Goal.** Bounded red/blue swarms and TLA+-gated policy synthesis.

**Steps.**
1. Implement the LangGraph orchestrator with depth, limits, leases and a kill switch; write `specs/tla/HarnessOrchestrator.tla`.
2. Implement red sub-swarms on top of `mrt/`.
3. Define the policy DSL and its compiler to TLA+ and to proxy rules.
4. Implement the TLC/Apalache gate, counterexample-guided repair and certificates.
5. Implement the skill ledger and the four self-improvement levels.
6. Run co-evolution experiments and the self-improvement ablation.

**Touches.** `src/master_thesis/aegisswarm/`, `src/master_thesis/mrt/`, `specs/tla/`.

**Depends on.** Phases 4 and 6.

**Acceptance criteria.**
- Tests show depth, limits and kill-switch enforcement.
- TLC reports no violation of orchestrator invariants.
- No activated synthesised policy violates a checked invariant.
- The four self-improvement levels are selectable by configuration.

**Gate.** Gate 4, Nov 15, 2027: P3 freeze. Fallback: template-parameterised TLA+ policies.

## Phase 9: AegisVerify integration and thesis assembly

**Goal.** One integrated system, the demo, and the thesis.

**Steps.**
1. Implement `demo/` with the one-command demo.
2. Integrate P1-P3 components and receipts.
3. Package artifacts for evaluation badges.
4. Assemble the thesis, including robotics as continuation or future work.

**Touches.** `src/master_thesis/demo/`, all modules.

**Depends on.** Phase 8, and Phase 7 if pursued.

**Acceptance criteria.**
- The demo runs from a clean checkout with one command.
- Each paper's scripts reproduce its tables.

**Gate.** Gate 5, Apr 15, 2028: thesis assembly, ahead of the thesis-submission milestone.

## Later: VerifyFirst-Robo and AegisSwarm-Robo

VerifyFirst-Robo is a stretch after Phase 6. AegisSwarm-Robo is future work after the thesis. Neither blocks the core plan.

## Timeline

```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %b %Y
  title AegisVerify implementation phases (planning targets)
  section Setup
  Phase 0 setup and cluster access check   :p0, 2027-01-04, 2027-01-15
  Phase 1 test support and arena           :p1, 2027-01-15, 2027-01-31
  section P1 CapFlow-MCP
  Phase 2 proxy prototype                  :p2, 2027-01-31, 2027-02-15
  Phase 3 ModelChain and evidence bus      :p3, 2027-02-15, 2027-03-15
  Phase 4 P1 evaluation and artifact       :p4, 2027-03-15, 2027-05-01
  section P2 VerifyFirst
  Phase 5 workflow and gate                :p5, 2027-05-01, 2027-05-31
  Phase 6 ablation and AegisBench          :p6, 2027-05-31, 2027-06-15
  section Robotics
  Phase 7 CapFlow-ROS (conditional)        :p7, 2027-05-01, 2027-07-15
  section P3 AegisSwarm
  Phase 8 swarms and TLA+ policy gate      :p8, 2027-06-15, 2027-11-15
  section Integration
  Phase 9 AegisVerify and thesis assembly  :p9, 2027-11-15, 2028-04-15
```

Phase start and end dates between gates are planning estimates. The gate dates come from the source documents.

## Gates

| Date | Gate | Pass criterion | Fallback |
|---|---|---|---|
| Jan 15, 2027 | Gate 0: cluster access check | Cluster GPUs, scheduler, quotas, container runtime and eBPF/profiling permissions confirmed | Run development and sandbox workloads on the laptop and a local Linux VM |
| Feb 15, 2027 | Gate 1: CapFlow-MCP prototype | Cross-server taint and sub-agent attenuation enforced on MCPSecBench/MCPHunt | Limit scope to single-host multi-server MCP plus AgentDojo |
| May 1, 2027 | Gate 2: P1 freeze | Baselines, ablations, adaptive attacks and artifact scripts complete | Move P1 to USENIX Security '28 C1 (~Aug 24, 2027 [est.]) |
| Jun 15, 2027 | Gate 3: P2 freeze | Ablation on SWE-bench Verified, BaxBench/CWEval and SHADE-Arena/ImpossibleBench complete | Move P2 to ICLR 2028 or FSE 2028 |
| Nov 15, 2027 | Gate 4: P3 freeze | Swarms and DSL-to-TLA+ synthesis pass TLC/Apalache with 0 violations | Template-parameterised TLA+ policies |
| Apr 15, 2028 | Gate 5: thesis assembly | P1-P3 and the AegisVerify chapter integrated | Document any pending revision |
