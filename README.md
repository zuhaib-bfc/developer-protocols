# Prodigy Pro — Engineering Protocols & Disciplines

**Applies to:** All developers, DevOps, and reviewers working on Prodigy Pro backend, WMS, and related services

**Owner:** Zuhaib — Lead Architect

**Status:** v1.0 — mandatory

**Last updated:** 07 August 2026

---

> **How to use this document.** This is not a suggestion list. Every protocol below is a requirement. If you find yourself about to do something this document forbids, stop and escalate — do not proceed and explain afterwards. If a protocol here blocks something genuinely necessary, that is a gap in this document and it gets amended; it does not get quietly bypassed.
>
> This platform moves real client money through regulated exchange rails. The cost of a mistake here is not a bug report — it is a client's money in the wrong place, a regulatory finding, or a data breach.

---

## Table of Contents

1. [Branching Model](#1-branching-model)
2. [Branch Protection Rules](#2-branch-protection-rules)
3. [Code Review Protocol](#3-code-review-protocol)
4. [CI/CD Pipeline & Checks](#4-cicd-pipeline--checks)
5. [Infrastructure — Azure Container Apps](#5-infrastructure--azure-container-apps)
6. [Scheduled Jobs (Crons)](#6-scheduled-jobs-crons)
7. [Database — MongoDB Atlas](#7-database--mongodb-atlas)
8. [Secrets & Credential Management](#8-secrets--credential-management)
9. [Data Encryption & PII Protection](#9-data-encryption--pii-protection)
10. [Financial Correctness Rules](#10-financial-correctness-rules)
11. [Logging, Monitoring & Alerting](#11-logging-monitoring--alerting)
12. [Incident Response & Rollback](#12-incident-response--rollback)
13. [Project Tracking & Delivery Discipline](#13-project-tracking--delivery-discipline)
14. [Documentation Standards](#14-documentation-standards)
15. [Access Control, Onboarding & Offboarding](#15-access-control-onboarding--offboarding)
16. [Definition of Done](#16-definition-of-done)
17. [Quick Reference — Never Do This](#17-quick-reference--never-do-this)

---

## 1. Branching Model

### 1.1 Permanent branches

| Branch | Purpose | Who merges | Deploys to |
|---|---|---|---|
| `prod` (or `main`) | Production. Reflects exactly what is live. | **Authorised Production Manager only** | Azure Container App — Production |
| `uat` (or `pre-prod`) | Pre-production. Release candidate under CI verification. | Lead Architect / authorised reviewer | Azure Container App — Pre-Prod |
| `dev` | Active integration branch. All feature work lands here first. | Any developer, **after review approval** | Local / integration testing |

### 1.2 Working branches

| Prefix | Used for | Example |
|---|---|---|
| `feat/*` | New features | `feat/bse-ucc-registration` |
| `improve/*` | Bug fixes, refactors, performance, small enhancements | `improve/mandate-validation-error-handling` |
| `chore/*` | Dependency bumps, config, tooling, non-functional housekeeping | `chore/upgrade-nestjs-11` |
| `hotfix/*` | **Emergency production fixes only** — see §1.4 | `hotfix/xsip-duplicate-debit` |

**Naming rules:** lowercase, hyphen-separated, descriptive of the change, and where a ticket exists, include the ticket ID — `feat/PP-142-bse-mandate-registration`.

### 1.3 Standard promotion flow

```mermaid
flowchart LR
    A["feat/* or improve/*"] -->|"PR + 3-level review"| B["dev"]
    B -->|"integration testing passed"| C["uat"]
    C -->|"all CI checks green"| D["prod"]

    D -->|"CD trigger"| E["Azure Container App<br/>PRODUCTION"]
    C -->|"CD trigger"| F["Azure Container App<br/>PRE-PROD"]

    style D fill:#B0201B,color:#fff
    style C fill:#9C4221,color:#fff
    style B fill:#1F3A5F,color:#fff
```

**Rules:**
- Code moves **forward only**: `feat/*` → `dev` → `uat` → `prod`. Never skip a stage.
- Nothing enters `dev` without an approved PR (§3).
- Nothing enters `uat` until integration testing on `dev` has passed.
- Nothing enters `prod` until **all** CI checks on `uat` are green (§4) — and only the Production Manager performs that merge.
- Long-lived working branches are discouraged. Rebase onto `dev` regularly; a branch open more than ~5 working days should be questioned in standup.

### 1.4 Hotfix path (emergency production fixes)


```mermaid
flowchart LR
    P["prod"] -->|"branch from prod"| H["hotfix/*"]
    H -->|"expedited review<br/>(Zuhaib or Mindstack, min 1 human)"| U["uat"]
    U -->|"CI green + Production Manager"| P2["prod"]
    P2 -->|"MANDATORY back-merge"| D["dev"]

    style P2 fill:#B0201B,color:#fff
    style H fill:#9C4221,color:#fff
```

**Hotfix rules — all of them, every time:**
1. A hotfix is branched from `prod`, not from `dev`.
2. It is **expedited, not exempt**: CI still runs, and at least one human reviewer (Zuhaib or Mindstack) still approves. Automated review tiers may be skipped only if they are unavailable, never for speed alone.
3. The Production Manager still performs the merge to `prod`.
4. The hotfix **must** be back-merged into `dev` (and `uat`) in the same working day, or the fix will be silently reverted by the next normal release. This is non-negotiable and is a common source of repeat incidents.
5. Every hotfix requires a post-incident note (§12.3) — no exceptions, even for a one-line fix.

---

## 2. Branch Protection Rules

Configure in GitHub → Settings → Branches. These are enforced by the platform, not by trust.

### 2.1 `prod` / `main`

- ✅ Require a pull request before merging
- ✅ Require approvals: **minimum 1**, from the Production Manager or Lead Architect
- ✅ Dismiss stale approvals when new commits are pushed
- ✅ Require status checks to pass before merging (all CI checks, §4)
- ✅ Require branches to be up to date before merging
- ✅ Require conversation resolution before merging
- ✅ **Restrict who can push:** Production Manager + Lead Architect only
- ✅ Block force pushes
- ✅ Block deletions
- ✅ Require signed commits (recommended)
- ✅ Include administrators (**yes — admins are not exempt**)

### 2.2 `uat` / `pre-prod`

- ✅ Require a pull request before merging
- ✅ Require approvals: minimum 1 (Lead Architect or authorised reviewer)
- ✅ Require status checks to pass
- ✅ Require conversation resolution
- ✅ Block force pushes and deletions

### 2.3 `dev`

- ✅ Require a pull request before merging
- ✅ Require approvals: minimum 1 human reviewer (Mindstack or Zuhaib)
- ✅ Require conversation resolution before merging
- ✅ Require status checks (lint, unit tests, secret scan)
- ✅ Block force pushes

> **No one gets an exemption.** If a rule blocks a legitimate need, the rule is amended in this document and in GitHub — it is not temporarily disabled.

---

## 3. Code Review Protocol

Every PR into `dev`, `uat`, or `prod` passes **three levels**. All three are required; they catch different classes of problem and are not substitutes for each other.

```mermaid
flowchart TD
    PR["Pull Request opened"] --> L1["Level 1 — CodeRabbit<br/>automated diff review"]
    L1 --> L2["Level 2 — Claude Code review<br/>against project rubric"]
    L2 --> L3["Level 3 — Manual review<br/>Mindstack / Zuhaib"]
    L3 --> R{"All comments<br/>resolved?"}
    R -->|"No"| FIX["Author addresses comments"]
    FIX --> L3
    R -->|"Yes"| M["Merge approved"]

    style L3 fill:#1F3A5F,color:#fff
    style M fill:#2E6F40,color:#fff
```

### 3.1 Level 1 — CodeRabbit
Automated diff-level review. Catches style violations, common bug patterns, obvious security anti-patterns, dependency issues.
**Rule:** CodeRabbit findings are read and either fixed or explicitly answered. "It'll probably be caught in manual review" is not an acceptable response.

### 3.2 Level 2 — Claude Code review
Deeper, project-aware review. **This only adds value if it checks something different from CodeRabbit** — otherwise you have two generic passes and false confidence.

Maintain a `REVIEW_RUBRIC.md` in the repo that Claude Code is instructed to check every PR against. Example it can covers:

- No secrets, session IDs, full PANs, or full account numbers in logs
- Encrypted-field query patterns valid (equality/range only — no substring queries on encrypted fields)
- Money handled as decimal, never float (§10.1)
- Layering respected: controller → service → repository → adapter

### 3.3 Level 3 — Manual review (Mindstack / Author / Zuhaib)
Human judgment on correctness, architecture fit, and risk.

**Mindstack's sign-off is mandatory — not delegable — for any change touching:**
- Authentication or authorization
- Money movement (any order, mandate, or systematic plan)
- Encryption or key handling
- Exchange adapters (BSE/NSE)
- Database schema or migrations

**Mindstack provides review and second opinion on all other PRs.**

### 3.4 Author responsibilities

- **Keep PRs reviewable.** Target under ~400 changed lines. A 2,000-line PR does not get properly reviewed — it gets approved. Split it.
- **Write a real PR description:** what changed, why, how it was tested, what could break.
- **Link the ticket.**
- **Self-review your own diff before requesting review.** Half of review comments are things the author would have caught by reading their own diff once.
- **Never merge your own PR.**
- **Resolve every comment** — with a change or a reasoned reply. Do not silently close threads.

---

## 4. CI/CD Pipeline & Checks

### 4.1 What runs where

| Check | on `feat/*`/`improve/*` PR → `dev` | `dev` → `uat` | `uat` → `prod` |
|---|:---:|:---:|:---:|
| Lint / format (ESLint + Prettier) | ✅ | ✅ | ✅ |
| Type check (`tsc --noEmit`) | ✅ | ✅ | ✅ |
| Unit tests | ✅ | ✅ | ✅ |
| Integration tests (against UAT + synthetic data) | — | ✅ | ✅ |
| Test coverage threshold | ✅ | ✅ | ✅ |
| Secret scanning (gitleaks / GitHub secret scanning) | ✅ | ✅ | ✅ |
| Dependency vulnerability scan (`npm audit`, Snyk/Dependabot) | ✅ | ✅ | ✅ |
| SAST / static security analysis (CodeQL) | — | ✅ | ✅ |
| Container image build | — | ✅ | ✅ |
| Container image vulnerability scan (Trivy / Defender) | — | ✅ | ✅ |
| Build success | ✅ | ✅ | ✅ |
| DB migration dry-run | — | ✅ | ✅ |
| Smoke test post-deploy | — | ✅ | ✅ |

### 4.2 Hard rules

- **A red pipeline is never merged.** Not "re-run until green", not `--no-verify`, not a skipped check.
- **A flaky test is a defect.** Fix it or quarantine it with a ticket — do not normalise re-running until it passes.
- **Coverage thresholds:** minimum 70% overall; **90%+ on money-movement, calculation, and adapter-mapping code**. Coverage on financial logic is not negotiable down.
- Failed CI on `uat` or `prod` triggers an immediate notification to the Production Manager with the full build log (§11.3).

### 4.3 Deployment

- `uat` merge → automatic CD to **Azure Container App (Pre-Prod)**
- `prod` merge → automatic CD to **Azure Container App (Production)**
- **No manual deploys. No SSH into a container to patch anything. No editing files on a running instance.** If something can only be fixed by hand on a server, that is a bug in the pipeline and it gets fixed there.
- Every production deploy is **tagged** (`v1.4.2`) with a generated changelog.

---

## 5. Infrastructure — Azure Container Apps

### 5.1 Why Container Apps over the dedicated server

| Concern | Dedicated server (current) | Azure Container Apps (target) |
|---|---|---|
| Scaling | Manual, vertical only | Automatic horizontal scale on load |
| Cost at low traffic | Fixed, always-on | Scales down (to zero on non-prod) |
| Deployment | Manual pull + restart | Automated CD from branch |
| Consistency | "Works on the server" drift | Immutable container images |
| Patching | Manual OS maintenance | Managed platform |
| Rollback | Manual, error-prone | Revision-based, near-instant |
| Secrets | `.env` on disk | Key Vault + managed identity |

### 5.2 Environment topology

```mermaid
flowchart TB
    subgraph GH["GitHub"]
        UAT["uat branch"]
        PROD["prod branch"]
    end

    subgraph AZ["Azure"]
        ACR["Container Registry"]
        subgraph PP["Pre-Prod Environment"]
            CAPP["Container App — Pre-Prod"]
            KVU["Key Vault — UAT"]
        end
        subgraph PR["Production Environment"]
            CAPR["Container App — Production"]
            KVP["Key Vault — PROD"]
        end
        LA["Logic Apps — Scheduled Jobs"]
        MON["Azure Monitor / App Insights"]
    end

    subgraph MDB["MongoDB Atlas"]
        AU["Atlas — UAT cluster"]
        AP["Atlas — PROD cluster"]
    end

    UAT -->|CD| ACR --> CAPP
    PROD -->|CD| ACR2["Container Registry"] --> CAPR
    CAPP --> KVU --> AU
    CAPR --> KVP --> AP
    LA -->|"secured HTTPS trigger"| CAPR
    CAPP --> MON
    CAPR --> MON

    style CAPR fill:#B0201B,color:#fff
    style CAPP fill:#9C4221,color:#fff
```

### 5.3 Configuration standards

- **Strict environment isolation.** Pre-Prod must never be able to reach the production database, production Key Vault, or production exchange credentials. Verify this explicitly — do not assume.
- **Managed Identity** for Container App → Key Vault access. No connection strings or credentials in app settings.
- **Health probes required:** liveness and readiness endpoints (`/health/live`, `/health/ready`). Container Apps cannot scale or self-heal correctly without them.
- **Graceful shutdown:** the app must handle `SIGTERM` and finish in-flight requests before exiting, or scale-down events will drop live transactions.
- **Scale rules:** Production minimum 2 replicas (never scale to zero — cold starts on a live financial API are unacceptable). Pre-Prod may scale to zero to save cost.
- **Resource limits** (CPU/memory) explicitly set per app — never left at defaults.
- **Container image hygiene:** pinned base image versions (no `:latest`), run as non-root, multi-stage builds, no build tooling or secrets in the final image.
- **Statelessness is mandatory.** No in-memory session state, no local file writes, no in-process cron (§6). The app must be safe to run as N identical replicas.

---

## 6. Scheduled Jobs (Crons)

### 6.1 Migration approach

**Step 1 — Audit before migrating.** Inventory every cron currently on the dedicated server:

| Field | Detail to capture |
|---|---|
| Name & purpose | What business function does it serve? |
| Schedule | Frequency and timing |
| Last successful run | Is it even running? |
| Owner | Who understands it? |
| Status | **Active / Stale / Unknown** |

Anything marked **Stale** or **Unknown** is disabled and observed — **not migrated**. Migrating dead crons carries the mess forward. Anything still Unknown after 30 days of being disabled with no complaints is deleted.

**Step 2 — Migrate active crons to Azure Logic Apps.**

### 6.2 Architecture

Business logic **stays in the backend** (it needs the database and the domain code). Logic Apps only triggers it over HTTPS.

```mermaid
sequenceDiagram
    participant LA as Azure Logic App
    participant KV as Key Vault
    participant API as Container App (Backend)
    participant DB as MongoDB Atlas
    participant MON as Azure Monitor

    LA->>KV: fetch cron secret
    LA->>API: POST /internal/jobs/{job-name}<br/>header: X-Cron-Secret
    API->>API: validate secret
    alt secret invalid
        API->>MON: log UNAUTHORISED (IP, timestamp)
        API-->>LA: 401
    else secret valid
        API->>DB: execute job logic
        API->>MON: log outcome + duration
        API-->>LA: 200 + result summary
    end
    alt job failed or no response
        LA->>MON: raise alert
        MON->>MON: notify Production Manager
    end
```

### 6.3 Rules for every scheduled job

- **Secret-protected endpoint.** Every job endpoint requires `X-Cron-Secret` in the header, validated before any work happens. Invalid attempts are logged with source IP and timestamp — never executed.
- The secret lives in Key Vault, is rotated quarterly, and is **different per environment**.
- **Idempotent by design.** A retried trigger must not double-apply effects. Assume every job will be triggered twice at some point — because eventually it will be.
- **Timeout and overlap protection.** A job that runs long must not have a second instance start on top of it. Use a distributed lock.
- **Structured logging on every run:** job name, start time, duration, records processed, outcome, and on failure the full stack trace and cause.
- **Alert on failure AND on silence.** A job that fails loudly is fine. A job that silently stops running is how a month of missing portfolio updates goes unnoticed. Configure "expected run did not occur" alerts, not just failure alerts.
- Jobs are **never** scheduled in-process (`node-cron`, `setInterval`) — that breaks horizontal scaling and causes duplicate execution across replicas.

> **Note on tooling choice:** Logic Apps works well for schedule-and-call-HTTPS. If you later need retry policies, per-job resource limits, or long-running batch execution, **Azure Container Apps Jobs** is the closer fit for that pattern. Worth revisiting once the cron inventory is complete and the shape of the heavier jobs is clear.

---

## 7. Database — MongoDB Atlas

### 7.1 Migration to Atlas

| | |
|---|---|
| **From** | MongoDB on the dedicated application server |
| **To** | MongoDB Atlas — dedicated tier (M30+ for production) |
| **Why** | Auto-scaling, automated backups with point-in-time restore, native encryption support, managed patching, and removal of DB-on-app-server coupling |

**Separate clusters for Production and UAT.** Not separate databases on one cluster — separate clusters, so a UAT mistake cannot touch production data or capacity.

### 7.2 Configuration standards

- **Network access:** IP allowlist or Private Endpoint / VNet peering to Azure only. **Never `0.0.0.0/0`.**
- **Authentication:** per-application database users with least-privilege roles. No shared admin accounts. Application users get read/write to their own database only.
- **Backups:** continuous backup with point-in-time restore enabled on production.
- **Restore drills:** perform a **test restore quarterly**. An untested backup is not a backup — this is the single most commonly skipped protocol on this list.
- **Replica set reads:** route tolerant reads (portfolio history, MIS, reporting) to secondaries via read preference. Reads that must be strictly current (post-transaction confirmation) go to the primary.
- **Connection pooling:** tuned via driver `maxPoolSize` per service. No external pooler needed.
- **Shard key decision:** choose now (user-scoped is the natural candidate), even though sharding is deferred. Changing a shard key on a large collection later is painful and disruptive.

### 7.3 Schema & migration discipline

- All schema/document-shape changes go through **versioned migration scripts** (`migrate-mongo` or equivalent), committed to the repo, run by the pipeline.
- **Never** run an ad-hoc update against production data from a shell or GUI client. If a data fix is needed, it is a reviewed, versioned migration.
- Every migration must have a **tested rollback path** before it is merged.
- Migrations run against UAT first, always.
- Index changes are reviewed for build impact — a foreground index build on a large production collection will lock it.

---

## 8. Secrets & Credential Management

### 8.1 Where secrets live

| Environment | Secret store | Notes |
|---|---|---|
| Local development | `.env` file | **Never committed.** Must be in `.gitignore`. `.env.example` (placeholder values only) is committed as the template. |
| Feature branches | `.env` (local only) | Same rule — the file never reaches GitHub. |
| UAT / Pre-Prod | **Azure Key Vault — UAT instance** | Separate vault, separate credentials |
| Production | **Azure Key Vault — PROD instance** | Separate vault, separate credentials, tighter access policy |

> **Terminology note:** Azure's secret/key management service is **Azure Key Vault** (with **Managed HSM** for higher-assurance key storage). 

### 8.2 Runtime credential flow

```mermaid
sequenceDiagram
    participant APP as Container App
    participant MI as Managed Identity
    participant KV as Azure Key Vault
    participant DB as MongoDB Atlas

    APP->>MI: authenticate (no stored credential)
    MI->>KV: request master decryption key
    KV-->>APP: master key
    MI->>KV: request encrypted credential bundle
    KV-->>APP: encrypted credentials
    APP->>APP: decrypt credentials in memory
    APP->>DB: connect using decrypted credentials
    Note over APP: Credentials exist in memory only.<br/>Never written to disk, logs, or env vars.
```

### 8.3 Hard rules

- **No secret, credential, API key, connection string, or exchange password is ever committed to Git** — not in code, not in config, not in a comment, not in commit history.
- If a secret is committed: **it is compromised.** Rotate it immediately. Removing the commit is not sufficient — assume it was captured.
- Secrets are **never logged**, at any level, including debug.
- Secrets are **never** passed in URLs or query strings.
- Decrypted credentials exist **in memory only** — never written to disk, temp files, or environment variables at runtime.
- **Rotation:** exchange credentials and cron secrets rotated quarterly; immediately on any suspected exposure or when a team member with access leaves (§15.3).
- Secret scanning runs in CI on every PR (§4.1) — this is a safety net, not a substitute for discipline.

---

## 9. Data Encryption & PII Protection

### 9.1 What must be encrypted

Field-level encryption is required for:

- PAN numbers
- Bank account numbers and IFSC-linked account details
- KYC documents and identifiers
- Date of birth
- Aadhaar / government ID references
- Any field that identifies an individual and their financial position

### 9.2 Key hierarchy

```mermaid
flowchart TD
    MK["Master DB Decryption Key<br/>(Azure Key Vault)"] -->|"encrypts"| DEK["Data Encryption Keys (DEKs)<br/>stored in key vault collection"]
    DEK -->|"encrypt"| F1["PAN field"]
    DEK -->|"encrypt"| F2["Bank account field"]
    DEK -->|"encrypt"| F3["KYC document field"]

    KVP["Key Vault — PROD"] -.->|"separate"| KVU["Key Vault — UAT"]

    style MK fill:#1F3A5F,color:#fff
    style KVP fill:#B0201B,color:#fff
    style KVU fill:#9C4221,color:#fff
```

- Master key stored in Azure Key Vault, **separate instance per environment**, fetched at application runtime via Managed Identity.
- Data Encryption Keys are themselves encrypted by the master key.
- **UAT and Production key material is never shared.** A UAT key must not be able to decrypt production data — this is what makes synthetic-data testing genuinely safe.

### 9.3 Choosing the mechanism — CSFLE vs. Queryable Encryption

Both are client-side (the server never sees plaintext or holds keys). They differ in query capability, and **this choice must be made per collection before implementation**, not discovered mid-build. A single collection cannot use both.

| | CSFLE | Queryable Encryption (QE) |
|---|---|---|
| Equality queries | ✅ (deterministic encryption) | ✅ |
| **Range queries** | ❌ | ✅ (production-supported, MongoDB 8.0+) |
| Prefix/suffix/substring | ❌ | ⚠️ Public preview only — **not production-safe** |
| Per-user / per-tenant keys | ✅ | ❌ (single key per field) |

**Guidance:** default to **Queryable Encryption** for fields you need to look up (PAN, account identifiers) or query by range (dates). Use CSFLE only where QE's single-key model genuinely doesn't fit.

**Do not build any feature depending on partial/substring matching of an encrypted field.** That capability is not production-ready.

### 9.4 Operational consequences to plan for

- **Diagnostics are reduced on encrypted collections.** QE deliberately redacts fields from some diagnostic commands and omits operations from the query log. Query performance debugging there requires APM instrumentation — provision this rather than discovering it later.
- **WMS is affected.** WMS reads the same database directly, and MongoDB in-use encryption is enforced **client-side at the driver level** — so WMS needs its own encrypted-fields schema and key access, or encrypted fields return as ciphertext. See §9.5.
- **Search/index behaviour changes.** Verify every existing query against an encrypted field still works before migrating that field.

### 9.5 WMS access rules

- WMS renders PAN and bank account numbers **masked by default** (last 4 digits) in normal support and MIS views.
- Full-value reveal is restricted to specific compliance/escalation functions, and is a **deliberate, logged action** — not a default view.
- Target state: WMS migrates from direct DB access to consuming the backend's APIs, so encryption and key handling live in exactly one place. Until then, its decrypt capability is scoped and masked as above.

### 9.6 Migration is staged, never a single cutover

Production holds live plaintext data today. It is migrated in phases, and each phase is reversible:

1. Build and test encryption in UAT against **synthetic data only**.
2. Add encrypted fields **alongside** existing plaintext fields; backfill in a controlled background job. Both apps still read plaintext.
3. Verify — automated comparison of decrypted values against plaintext originals, plus manual spot checks.
4. Flip reads to encrypted fields **behind a feature flag**, small subset first.
5. Only after a clean production soak: remove plaintext fields.

At no point does any application have only a single unproven path to the data. A failure during transition is a flag flip, not a data recovery incident.

---

## 10. Financial Correctness Rules

> This section is arguably the most important one in this document. These are the mistakes that are silent, expensive, and very hard to reverse once they reach client statements.

### 10.1 Money is never a floating-point number

- Use **MongoDB `Decimal128`** for all monetary amounts, unit holdings, and NAV values. Never `Double`, never JavaScript `Number`.
- In TypeScript, use a decimal library (`decimal.js` / `big.js`) for all financial arithmetic. Never `+`, `-`, `*`, `/` on raw floats for money.
- **Why:** `0.1 + 0.2 !== 0.3` in floating point. At scale this produces reconciliation breaks that are extremely painful to trace back.

### 10.2 Rounding is explicit and consistent

- Rounding rules (mode and precision) are defined once, centrally, and applied consistently for amounts vs. units.
- Units are typically carried to more decimal places than currency — never round units to 2 decimals.
- Never rely on a default rounding behaviour without stating it in code.

### 10.3 Idempotency is mandatory

- Every endpoint that creates or modifies a transaction, mandate, or systematic plan **must** accept and honour an `Idempotency-Key`.
- A repeated request with the same key returns the original result — it does not create a second instruction.
- This is not optional for "simple" endpoints. A duplicate purchase is a correctness failure, not an edge case.

### 10.4 Dates, times, and exchange cutoffs

- Store all timestamps in **UTC**; display in **IST**. Never store local time without a timezone.
- **Exchange cutoff times are business logic, not a display concern.** An order placed at 15:01 IST is a different business day's order than one placed at 14:59. This must be handled explicitly and tested.
- **NAV date ≠ transaction date ≠ settlement date.** These are three distinct fields with three distinct meanings. Never conflate them.
- Test explicitly around: cutoff boundaries, weekends, exchange holidays, and month/financial-year ends.

### 10.5 Audit trail

- Every financial instruction is persisted **before** the exchange call is made — so a failed or timed-out exchange call leaves a recoverable record, never a lost instruction.
- Every exchange request and response is written to an append-only audit log (secrets redacted), sufficient to reconstruct exactly what was sent and what came back.
- Financial records are **never hard-deleted**. Corrections are new entries; the original stays. Use soft-delete or status transitions.

---

## 11. Logging, Monitoring & Alerting

### 11.1 Logging standards

- **Structured JSON logs only.** No `console.log`, no stray `print` statements in merged code.
- Every log line carries a **correlation ID** so a single user request can be traced end-to-end: API → service → adapter → exchange → response.
- **Never logged:** secrets, session IDs, full PANs, full bank account numbers, KYC document contents, passwords, OTPs. Mask or omit.
- Log levels used correctly: `ERROR` (needs attention), `WARN` (unexpected but handled), `INFO` (business events), `DEBUG` (development only, never enabled by default in production).

### 11.2 Monitoring

- Azure Monitor / Application Insights for application telemetry.
- MongoDB Atlas monitoring for database health.
- APM instrumentation required for encrypted collections (§9.4).
- Dashboards for: request latency, error rate, transaction success/failure rate, exchange API response times, cron success rate.

### 11.3 Alerting

| Trigger | Notify | Urgency |
|---|---|---|
| Production build/deploy failure | Production Manager + Lead Architect, **with full logs** | Immediate |
| Pre-Prod build failure | Development team | Same day |
| Any transaction-pipeline error | Production Manager + Lead Architect | Immediate |
| Cron job failure | Production Manager | Immediate |
| **Cron job did not run when expected** | Production Manager | Immediate |
| Exchange API unreachable / auth failure | Production Manager + Lead Architect | Immediate |
| Unauthorised cron-endpoint access attempt | Lead Architect | Same day |
| Error rate above threshold | Development team | Immediate |
| Atlas: high CPU / connection saturation / disk | DevOps | Immediate |

- **Alerts must be actionable.** An alert nobody acts on trains everyone to ignore alerts. Prune noisy alerts rather than muting them.
- Email alerting now; paging escalation (PagerDuty or equivalent) once a dedicated DevOps hire is in place — paging without a designated responder is just noise.

---

## 12. Incident Response & Rollback

### 12.1 Rollback procedure

Azure Container Apps is revision-based — rollback is a traffic shift to the previous revision, not a redeploy.

```mermaid
flowchart LR
    D["Bad deploy detected"] --> A["Shift traffic to<br/>previous revision"]
    A --> B["Confirm recovery"]
    B --> C["Investigate root cause<br/>on a branch, not in prod"]
    C --> E["Fix via hotfix/* flow (§1.4)"]

    style A fill:#B0201B,color:#fff
```

**Rule: recover first, investigate second.** Do not debug a broken production deployment while it is live and affecting clients. Roll back, then investigate.

**Database rollbacks are different and harder** — a schema migration may not be trivially reversible. This is why every migration requires a tested rollback path *before* it merges (§7.3).

### 12.2 Severity levels

| Sev | Meaning | Response |
|---|---|---|
| **SEV-1** | Money at risk, data breach, or transactions failing | Immediate, all-hands, Production Manager + Lead Architect notified now |
| **SEV-2** | Major feature broken, no money at risk | Same-day fix |
| **SEV-3** | Minor bug, workaround exists | Normal ticket queue |

### 12.3 Post-incident review

Required for every SEV-1 and SEV-2, and for **every hotfix regardless of severity**.

- **Blameless.** The goal is a system that fails the same way once, not finding someone to blame. People who fear blame hide incidents, which is far more dangerous than the incident.
- Documented: what happened, timeline, root cause, what fixed it, what prevents recurrence.
- Prevention actions become tickets with owners — not good intentions.

---

## 13. Project Tracking & Delivery Discipline

### 13.1 Tooling

- **Jira or ClickUp** as the single source of truth for work status. Pick one 
- Every PR links to its ticket. Every ticket reflects reality.
- Excel/Sheets is acceptable for high-level roadmap and management reporting, **not** as the working tracker.

### 13.2 Daily standup

- Fixed time, short, every working day. Mindstack attends.
- Three things per person: what moved yesterday, what's planned today, what's blocked.
- **Blockers are raised the day they appear** — not at the deadline. Absorbing a blocker silently until it becomes a missed deadline is a process failure, not heroism.

### 13.3 Feature prioritisation

- Features are defined in a strict, written priority order and worked in that order.
- Priority changes are a **decision**, made explicitly by the Lead Architect — not an informal reshuffle because something newer feels more urgent.
- **Status reporting is honest.** An at-risk item is flagged at-risk the moment it becomes apparent. Optimistic status reporting is the most expensive habit on a project like this, because it removes the option to react early.

### 13.4 Estimation

- Estimates include review time, testing, and deployment — not just coding time.
- If an estimate is missed, that is data for the next estimate, not a failure to hide.

---

## 14. Documentation Standards

### 14.1 What must exist and stay current

| Document | Contents |
|---|---|
| `README.md` | Setup, local run instructions, prerequisites |
| `ARCHITECTURE.md` | System design, module structure, Mermaid diagrams |
| `PRD.md` | Product requirements, scope, non-goals |
| `REVIEW_RUBRIC.md` | Project-specific checklist for Claude Code review (§3.2) |
| `ENGINEERING_PROTOCOLS.md` | This document |
| `docs/adr/` | Architecture Decision Records — one per significant decision |
| `docs/runbooks/` | Operational procedures: deploy, rollback, incident response, restore drill |
| `.env.example` | Every required environment variable, with placeholder values |
| API documentation | OpenAPI/Swagger, generated from code where possible |

### 14.2 Standards

- **Mermaid diagrams** for all flows, sequences, and architecture — they live in version control and diff properly, unlike image files.
- **Architecture Decision Records** capture *why*, not just what. When someone asks "why is this built this way" in a year, the ADR is the answer. Record the options considered and the reasoning, especially for decisions driven by an external system's quirks (e.g. NSE's inconsistent auth models).
- Documentation updates ship **in the same PR** as the change. Documentation updated "later" is documentation that is wrong.
- Non-obvious code carries a comment explaining *why*, not *what* the code does.

---

## 15. Access Control, Onboarding & Offboarding

### 15.1 Principle of least privilege

- Production access is granted by role and by need, not by seniority.
- **Production database write access:** Lead Architect and Production Manager only. Developers do not hold production DB credentials.
- Key Vault (PROD) access: minimum necessary set, reviewed quarterly.
- Every access grant is recorded — who, what, why, when.

### 15.2 Developer onboarding checklist

- [ ] GitHub access with correct team/role permissions
- [ ] Read and acknowledge this document
- [ ] Read `ARCHITECTURE.md` and `PRD.md`
- [ ] Local environment set up from `.env.example` (never a copy of someone's real `.env`)
- [ ] UAT access only — no production access by default
- [ ] Jira/ClickUp access
- [ ] Walkthrough of the branching model and review protocol
- [ ] First PR is a small one, to exercise the full flow end to end

### 15.3 Offboarding checklist — same day as departure


- [ ] GitHub access revoked
- [ ] Azure access revoked (Container Apps, Key Vault, Monitor)
- [ ] MongoDB Atlas user removed
- [ ] Jira/ClickUp access revoked
- [ ] VPN / network access revoked
- [ ] **Any shared credential that person had access to is rotated** — this is the step most often skipped, and it is the one that matters most
- [ ] Knowledge-transfer sessions completed and documented **before** the last working day
- [ ] Ownership of their tickets, branches, and runbook sections reassigned

---

## 16. Definition of Done

A task is **not** done until every one of these is true:

- [ ] Code written and self-reviewed
- [ ] Unit tests written and passing (coverage thresholds met, §4.2)
- [ ] Integration tests passing where applicable
- [ ] All three review levels passed, all comments resolved (§3)
- [ ] Documentation updated in the same PR (§14)
- [ ] Database migration written **with a tested rollback** if schema changed (§7.3)
- [ ] No secrets, PII, or debug logging introduced (§8, §11.1)
- [ ] Idempotency handled if the endpoint creates or modifies a financial instruction (§10.3)
- [ ] Monetary values use Decimal128 / decimal arithmetic (§10.1)
- [ ] Merged to `dev` and verified in integration testing
- [ ] Ticket updated to reflect actual status

"It works on my machine" is not done. "It's merged" is not done. The list above is done.

---

## 17. Quick Reference — Never Do This

| ❌ Never | ✅ Instead |
|---|---|
| Push directly to `prod` or `uat` | Open a PR through the standard flow |
| SSH into a server to patch code | Fix it in a branch, ship through the pipeline |
| Commit a `.env` or any secret | Use Key Vault; keep `.env` local and gitignored |
| Merge with a red pipeline | Fix the root cause |
| Re-run a flaky test until it passes | Treat it as a defect; fix or quarantine with a ticket |
| Run an ad-hoc update on production data | Write a reviewed, versioned migration |
| Use `float`/`Number` for money | `Decimal128` + decimal library |
| Log a PAN, account number, OTP, or secret | Mask it, or don't log it |
| Schedule a job in-process (`node-cron`) | Azure Logic App → secured endpoint |
| Mute a noisy alert | Fix the cause, or delete the alert |
| Skip review because it's "urgent" | Use the `hotfix/*` flow — expedited, not exempt |
| Merge your own PR | Get a reviewer |
| Approve a PR you didn't actually read | Say you don't have time; a rubber stamp is worse than no review |
| Debug a broken deploy in production | Roll back first, investigate after |
| Let a hotfix skip the back-merge to `dev` | Back-merge same day, always |
| Report green status on an at-risk item | Flag it the day you know |

---

## Amendment Process

This document is version-controlled. Changes are proposed via PR, reviewed by the Lead Architect, and communicated to the whole team on merge. If a protocol here is blocking legitimate work, that is a bug in this document — raise it and fix it here. Do not work around it silently.

**Every developer acknowledges this document on joining, and re-acknowledges on each major version change.**
