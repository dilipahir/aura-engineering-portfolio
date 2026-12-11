# Evidence-Verified Reporting — Conceptual Architecture

This is a simplified diagram of a **fictional offline implementation**, not a live deployment topology.

```mermaid
flowchart TD
    A["Bounded fictional request"] --> B{"Initial source access valid?"}
    B -- No --> X["Withhold: no report content"]
    B -- Yes --> C{"Pinned source and manifest agree?"}
    C -- No --> X
    C -- Yes --> D["Deterministic coordinator"]
    D --> E["Scripted analyst"]
    E --> F["Scripted drafter"]
    F --> G["Evidence verifier"]
    G --> H["Scripted reviewer"]
    H --> I{"Evidence, replay, review and claim accepted?"}
    I -- No --> X
    I -- Yes --> J{"Publication snapshot still valid?"}
    J -- No --> X
    J -- Yes --> K["Render fictional local report"]
```

## Trust boundaries

- Source access is checked against snapshots supplied by a trusted caller, not a live identity provider.
- The coordinator processes a fixed, synthetic execution sequence.
- Specialist callbacks are not sandboxed and do not use live language models in this example.
- Retained-reference and replay checks establish consistency relative to trusted inputs, not independently verified facts.
- The publication check does not establish a real-time authorization or revocation guarantee.
- A withheld result is a local return contract, not a network or database access control.

For the reasoning behind these choices, see [Case Study 01](../case-studies/01-evidence-verified-reporting.md).
