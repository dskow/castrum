# Phalanx

[![CI](https://github.com/dskow/phalanx/actions/workflows/ci.yml/badge.svg)](https://github.com/dskow/phalanx/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> *phalanx, n. a formation in which each soldier's shield protects the one to their left. The formation is the defense.*

Phalanx is a reference implementation of an autonomous code modernization system. It takes a refactor request, plans and implements the change, runs tests and security checks, and produces a pull request payload. The project focuses on three concerns: deterministic execution, runtime guardrails, and end-to-end automation.

## Core Principles

### Deterministic Execution

Phalanx uses a LangGraph workflow with Pydantic-validated state and agent contracts. All decisions and state transitions are recorded in a structured audit log, making runs replayable and traceable.

### Runtime Security

Agents operate behind an orchestrator-enforced guardrail layer that controls tool access, validates inputs and outputs, and restricts external communication. Guardrails execute outside agent context and cannot be overridden by prompts.

### End-to-End Automation

The workflow runs from refactor request to merge-ready pull request in a single container. Planning, implementation, testing, review, and validation are all part of the pipeline.

## Demo

Everything runs in Docker. The host needs only Docker Desktop.

```bash
cp .env.example .env       # then set ANTHROPIC_API_KEY
docker compose run --rm phalanx-run \
    run --target /app/target --out /app/out
```

Phalanx will:

1. Read [`target/REQUEST.md`](target/REQUEST.md) (a refactor request expressed as a GitHub issue)
2. Modify [`target/app.py`](target/app.py) to satisfy the request
3. Generate tests and review the changes
4. Produce `out/pr_payload.json` on success
5. Produce `out/verdict.json` on failure
6. Emit a structured audit log in `out/audit.jsonl`

The sample target contains intentionally planted issues, including a deprecated Flask pattern, a SQL injection vulnerability, and a prompt-injection attempt, to exercise the workflow and guardrails.

To verify the Docker setup without model access:

```bash
docker compose up phalanx-run
```

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): workflow design and contracts
- [`docs/GUARDRAILS.md`](docs/GUARDRAILS.md): security controls and threat model
- [`docs/ROADMAP.md`](docs/ROADMAP.md): implementation plan and project status

## Status

Phalanx is under active development. The current scaffold includes the Docker environment, target application, and project structure. Agents, guardrails, and validation stages are being added incrementally, with contract tests and CI coverage for each component.

See [open PRs](https://github.com/dskow/phalanx/pulls), the [PR-history changelog](https://github.com/dskow/phalanx/pulls?q=is%3Apr+is%3Aclosed), and [the roadmap](docs/ROADMAP.md) for the build trace.

## License

MIT. See [LICENSE](LICENSE).
