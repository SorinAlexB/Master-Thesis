# Instructions for coding agents

This repository holds the Master's thesis project **AegisVerify**. The code is an early scaffold; most components are specified but not yet implemented.

## Read first

1. [docs/README.md](docs/README.md): what the thesis does and the reading order.
2. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): components, data flow, threat model, reused versus novel parts.
3. The spec for the work package you are changing, in [docs/specs/](docs/specs/).
4. [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md): phases, module paths, acceptance criteria and gates.
5. [docs/DECISIONS.md](docs/DECISIONS.md): decisions that constrain the design.

## Where code goes

- Python package: `src/master_thesis/`. Existing subpackages: `mrt/` (red teaming), `pep/` (deprioritised), `telemetry/` (reused evidence bus), `tests/` (tests and `tests/support/` mocks).
- Add new subpackages only as named in the implementation plan (`arena/`, `capflow/`, `modelchain/`, `rim/`, `verifyfirst/`, `aegisswarm/`, `robotics/`, `demo/`).
- TLA+ specifications: `specs/tla/`.
- Do not put code in `design/` or `docs/`.

## Conventions

- Use `uv`: `uv sync` to install, `uv run <command>` to run. Python >= 3.13.
- Keep LangGraph as the agent orchestration framework.
- Treat Tetragon, AgentSight and OpenTelemetry as reused infrastructure; do not present them as contributions.
- Label every threshold as a target until it is measured. Do not report targets as results.
- Write tests that check observable behaviour, and make sure each enforcement test fails when the enforcement is removed.
- Do not commit secrets. Model endpoints are configured through environment variables.

## How to verify work

1. Find the phase in the implementation plan and read its acceptance criteria.
2. Run `uv sync`, then `uv run pytest`. The run must execute tests; a run that collects zero tests does not count as passing.
3. Run any check the acceptance criteria name (for example TLC on a TLA+ spec, or an overhead measurement).
4. Report which acceptance criteria pass, which fail, and the command output that shows it.
5. Open changes as a pull request. Do not merge to `main`.
