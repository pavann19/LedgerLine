# LedgerLine

[Documentation index](docs/README.md) | [Verified baseline and remaining limits](docs/VERIFICATION.md)

LedgerLine is a Java 21 / Spring Boot 4.0 financial-backend demonstration. It records same-currency account transfers as signed integer minor-unit postings in PostgreSQL, then publishes a transactional outbox to Kafka for asynchronous statements and daily summaries.

It is a case study implementation with executable invariants. Production operation, high availability, banking compliance, and universal performance guarantees are **UNVERIFIED**.

## Architecture

The ledger service commits transfer state and outbox records before asynchronous publication and projection.

```mermaid
flowchart LR
    C["Authenticated client"]
    L["Ledger service"]
    D["PostgreSQL: postings, balances, audit, outbox"]
    R["Outbox relay"]
    K["Kafka"]
    P["Projection service"]
    S["Statements"]
    U["Daily summaries"]
    C --> L
    L --> D
    D --> R
    R --> K
    K --> P
    P --> S
    P --> U
```

Simplified view; see [architecture](docs/ARCHITECTURE.md) for details.

## Financial model

Accounts start at zero. Customers may create `CUSTOMER` accounts and debit only accounts they own. Operators may create `OVERDRAFT` and `INTERNAL` accounts and access all accounts. Only `OVERDRAFT` permits a negative balance; demo funding is a balanced transfer from an operator-created overdraft account. There is no deposit, withdrawal, closure, refund, FX, or reversal endpoint.

Amounts are positive signed 64-bit integer minor units. No floating-point money, automatic decimal conversion, rounding, or FX is performed. Both accounts must have the same currency. Fractional JSON amounts and arithmetic overflow are rejected.

One PostgreSQL transaction writes the transaction header, debit and credit postings, balances, outbox event, and audit record. The default strategy locks the two balance rows in deterministic UUID order under READ COMMITTED. Optimistic and SERIALIZABLE alternatives are experimental comparisons with bounded retries. The deliberately unsafe variant 0 is blocked through the public API and as the default; internal experiments retain it as a negative control.

Transfers require `Idempotency-Key` (1â€“128 non-control characters). Keys are scoped to the authenticated subject and bound to a SHA-256 hash of the normalized request. A committed duplicate returns its existing transaction; a conflicting body returns 422. Retry an ambiguous timeout using the **same key and body**. Keys are retained without TTL. Account creation has no idempotency contract.

## Run locally

Prerequisites: Docker Desktop with its Linux engine available. The demonstration uses PostgreSQL 16 and Kafka. Published Compose ports bind to localhost.

```powershell
powershell -ExecutionPolicy Bypass -File scripts/local-demo.ps1
```

The script generates a random signing secret and short-lived local tokens, creates accounts, performs funding and customer transfers, checks replay and projection results, and writes a git-ignored summary containing tokens. Cold image builds can take longer than five minutes. The evaluator and post-load reused-stack check were verified locally on 2026-10-24; see the evidence boundaries below.

For manual Compose use, set `JWT_SECRET` to at least 32 random bytes and run `docker compose -f deploy/compose.yaml up --build -d`. Both services default to local HS256 JWT validation. Optional OAuth2 provider mode validates RS256 access tokens with issuer and audience checks; trusted issuers must supply `sub`, `exp`, and `roles`. Customer projection access additionally requires signed `accounts` claims. This repository does not provide login, password storage, refresh tokens, or revocation.

## Test

```powershell
.\mvnw.cmd clean verify -Pcoverage --batch-mode
```

Integration, concurrency, property, and Kafka failure tests require real Docker infrastructure. Unavailable infrastructure is a failed/unverified run, never a pass. CI runs the suite, builds images, emits SBOMs, and blocks actionable HIGH/CRITICAL Trivy findings while preserving raw scan results. Spring Boot 4.0.10 manages Spring Framework 7.0.11, with Kafka clients 4.2.2 and Tomcat 11.0.29 pinned above its BOM; no active vulnerability applicability exceptions remain. [Migration checks](https://github.com/pavann19/LedgerLine/actions/runs/40176097472) passed 55 Java tests, five policy tests, and both image gates. See [evidence boundaries](docs/EVIDENCE.md) for runtime results and historical release scope.

## Documentation

The temporary Boot 4 Azure validation on 2026-10-25 passed 51,744 load transfers with zero HTTP failures across the existing 20/100-VU profiles. The 100-VU profile measured 213 transfers/s and 546 ms p95; recovery, duplicate-event and 103,578-posting backup/restore checks passed. Resources were deleted. See [measured cloud results and limits](docs/AZURE_BOOT4_VALIDATION.md); a continuously hosted demo is not provided.

The transfer-query optimization removes four PostgreSQL statements per fresh transfer using the safe strategies and passed 59 regression tests. Its first repeated Azure validation failed on latency thresholds and projection catch-up ([details](docs/TRANSFER_QUERY_OPTIMIZATION.md)). After further write and projection changes, two 150-second runs on 2026-10-26 on Premium SSD v2 storage passed, at 322.83 and 329.80 transfers/s with p95 362.01 and 341.11 ms and no HTTP failures. The same application on P15 storage reached 172–173 transfers/s and missed the target, so this is not a code-only gain. These are two bounded runs at commit `38db442`, not sustained production performance, and main has changed since. See [full results and limits](docs/PERFORMANCE_RECOVERY_2026-10-26.md).

The [current local investigation](docs/PERFORMANCE_RESULTS_2026-11-03.md) profiles connection pools, transaction phases, PostgreSQL queries, JVM resources and Kafka lag. It includes a reproducible baseline patch, all matched runs and shared-host limitations. See the [backend checklist](docs/ENGINEERING_CHECKLIST.md) for tested correctness, structured tracing and CI gates.

- [Five-minute case study walkthrough](docs/PROJECT_WALKTHROUGH.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security boundaries](docs/SECURITY.md)
- [OAuth2, OpenAPI and rate limiting](docs/API_SECURITY.md)
- [Recovery and reconciliation interfaces](docs/RECOVERY_AND_RECONCILIATION.md)
- [Financial invariants](docs/FINANCIAL_INVARIANTS.md)
- [API usage](docs/api-examples.md)
- [Database and deployment](docs/DATABASE_DEPLOYMENT.md)
- [Testing and failure matrix](docs/TESTING.md)
- [Evidence boundaries](docs/EVIDENCE.md)
- [Image vulnerability applicability](security/README.md)
- [Isolation experiment method](docs/experiments/01-isolation.md)

The database user in local Compose has administrative privileges. Direct SQL can alter balances without postings, append to old transactions, disable triggers, or truncate history. SQL administrators and Kafka publishers are trusted. Projection data is eventually consistent and is never the balance authority. No guarantee of exactly-once end-to-end processing, uninterrupted delivery, deadlock elimination across all strategies, or safe internet deployment is made.

The [hosted Java 21 reactor](https://github.com/pavann19/LedgerLine/actions/runs/41318940329)
passed 106 tests for runtime revision `43c8a0c` on 1 November 2026, together with
the history scan and both image/SBOM/vulnerability gates. The separate
[worker checks](https://github.com/pavann19/LedgerLine/actions/runs/41318940317)
also passed. Each later PR must pass its own checks. The original two-account
latency gate remains failed; a separate many-account workload cannot replace it.
See the recovery guide for migration and rollback limits.

## License

Original project code is licensed under [Apache-2.0](LICENSE). Dependency licenses
and distribution obligations are retained in [third-party notices](THIRD_PARTY_NOTICES.txt).

## Contributing and maintenance

See [contributing](CONTRIBUTING.md), [maintenance rules](MAINTAINING.md) and [security reporting](SECURITY.md). Changes reach `main` through reviewed PRs and required checks.
