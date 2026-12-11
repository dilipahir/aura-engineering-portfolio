# Evidence and Claim Policy

This portfolio separates **implementation**, **execution evidence**, **independent reproduction**, and **production readiness**.

## Labels

- **Design only:** architecture proposal; no implementation or execution evidence claimed.
- **Implemented offline:** bounded source exists in a separate private workspace.
- **User-run tests passed:** the owner ran a named suite and reported results.
- **Publicly reproducible:** public code, fixtures, dependencies, and test commands allow independent execution.
- **Deployed:** running service, operational checks, and deployment evidence exist.

## Current evidence

| Claim | Status | Qualification |
| --- | --- | --- |
| Fictional evidence-verified weekly brief implemented | Implemented offline | Original code is private |
| Targeted weekly brief suite | User-run tests passed | 66 passed, 1 warning, 1.02 seconds |
| Standalone public reproduction | Not yet available | No public runnable demo is claimed |
| Live agent orchestration | Not demonstrated here | Scripted specialists only |
| Production-grade security and deployment | Not demonstrated | No production claim |

The reported test output includes a `PytestConfigWarning` for the unrecognized `asyncio_mode` setting. A passing test suite does not eliminate architectural limitations.

## Publication rules

1. Do not mirror the private repository or reuse its full Git history.
2. Use only fictional or authorized public data.
3. Do not expose tokens, credentials, internal endpoints, unresolved exploit details, or confidential plans.
4. Link each technical claim to a test, code sample, design artifact, or explicit limitation.
5. Do not describe design-only cloud architectures as deployed.
6. Review all material for disclosure, ownership, and security before release.
