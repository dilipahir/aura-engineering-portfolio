# Case Study 01 — Evidence-Verified AI Reporting

**Type:** Offline, fictional engineering case study  
**Verification:** 66 targeted tests passed in a user-run local suite; 1 pytest configuration warning; public reproducible demo pending  
**Production status:** Not deployed

## The problem

AI-assisted project reports can contain unsupported claims, use outdated material, or release content after a relevant permission change. A report needs more than a fluent answer: it needs bounded inputs, explicit checks, evidence, and a safe refusal path.

## Design

The private prototype implements a fixed fictional workflow:

1. Validate that the request is within an explicitly permitted scope.
2. Evaluate a caller-supplied access snapshot before releasing a fictional source.
3. Require the source to match a pinned manifest and digest.
4. Run a deterministic sequence of scripted analyst, drafter, and reviewer tasks, with verification steps.
5. Validate retained evidence and deterministic replay against trusted inputs.
6. Require an accepted review and exact expected claim.
7. Check a second caller-supplied access snapshot before constructing the local text result.
8. Render the fictional brief or return a content-free refusal.

[Architecture flow](../architecture/evidence-verified-flow.md)

## Engineering decisions

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Fixed workflow instead of autonomous routing | Reproducible state transitions | Limited flexibility |
| Pinned source version/digest | Detects unexpected input changes | Does not prove source truth |
| Evidence and replay checks | Detects internal inconsistency relative to retained inputs | Does not authenticate a compromised trust root |
| Publication-time access recheck | Can catch changed supplied permissions | Not real-time revocation |
| Content-free refusal | Limits content exposure on known failure paths | Depends on caller honoring the return contract |

## Evidence and limitations

A targeted local pytest run reported **66 passed, 1 warning in 1.02 seconds**. The warning was an unknown pytest `asyncio_mode` configuration option. The tests and raw output reside in the private engineering workspace; the public repository does not yet provide an independently runnable reproduction. This is therefore **reported local evidence**, not independent public verification.

The case study uses scripted specialists and fictional source data. It does **not** demonstrate model reasoning quality, a Python sandbox, authenticated access, real-time permission enforcement, operational persistence, cloud recovery, or production deployment.

## Interview walkthrough

**Challenge:** Prevent unsupported or stale content from reaching a report.  
**Architecture:** Access and manifest checks surround a deterministic specialist workflow; evidence, replay, and review checks gate rendering.  
**Validation:** Positive and negative tests cover expected rendering, permission failures, unsupported claims, review veto, and evidence tampering.  
**Learning:** Internal consistency, external truth, and authorization are different properties; they require separate controls and evidence.

## Next improvement

Publish a standalone fictional demo with its own tests, documented Python dependencies, and repeatable output. It should be independently executable without access to private product code or infrastructure.
