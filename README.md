# AURA — Agentic AI Engineering Portfolio

**Engineering agentic AI systems with verifiable outcomes, governed execution, and explicit trust boundaries.**

This public portfolio documents selected design decisions, reproducible techniques, and reference implementations from an ongoing personal AI engineering project. It focuses on *what can be demonstrated*, *what the tests establish*, and *what remains unsolved*.

> **Scope:** This is a curated, standalone showcase—not the AURA OS product repository, a production deployment, or a claim of autonomous general-purpose AI.

## Featured case study

### 01 · Evidence-verified project brief

**Status:** Documented engineering case study; original offline test suite reported **66 passed, 1 pytest configuration warning**. The underlying product repository is private; the public demo is not yet independently runnable.

A fictional weekly project brief illustrates a fail-closed reporting pipeline:

```text
Request → Source-access check → Pinned source/manifest
        → Deterministic specialist workflow
        → Evidence + replay verification → Review
        → Publication-time access recheck → Render or withhold
```

**What it demonstrates:** explicit input contracts, deterministic coordination, negative testing, evidence integrity checks, and refusal when conditions are not met.

**What it does not demonstrate:** live LLM agents, real-time revocation, source truth, sandboxed specialists, durable cloud dispatch, or production readiness.

[Read the case study](case-studies/01-evidence-verified-reporting.md) · [See the architecture diagram](architecture/evidence-verified-flow.md) · [Understand the evidence standard](EVIDENCE.md)

## Portfolio roadmap

| Case study | Focus | Public status |
| --- | --- | --- |
| Evidence-verified reporting | Provenance, review, deterministic replay | **Documented; standalone public demo pending** |
| Governed agent execution | Tool admission, authorization, failure containment | **Planned; evidence review pending** |
| Reliable multi-agent coordination | Dependency graphs, failure recovery, duplicate prevention | **Planned; evidence review pending** |
| Cloud AI reference architecture | Azure/AWS design, security, cost, observability | **Design-only; not deployed** |

[View the roadmap](ROADMAP.md).

## Engineering principles

- **Evidence over confident claims:** a plausible response is not the same as a verified result.
- **Fail closed:** rejected checks produce no report content.
- **Trust boundaries matter:** a deterministic replay is not authentication or proof of external truth.
- **Negative tests matter:** demonstrate what the system refuses, not just what it can produce.
- **Honest maturity labels:** distinguish prototype, tested offline workflow, reference design, and deployed system.

## About this portfolio

Built to demonstrate practical AI solution architecture and Python engineering, including workflow governance, safety boundaries, verification, and technical trade-offs. Some underlying product code and operational details are intentionally private. The public materials are original, curated explanations and are not a mirror of the private repository.

**Security:** Do not submit secrets, production credentials, proprietary datasets, or internal system details in issues or pull requests. See [Security policy](SECURITY.md).

**Reuse:** No software license has been selected for this repository. The presence of public files does not itself grant an open-source license.
