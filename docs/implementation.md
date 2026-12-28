# Customs Compliance Decision-Support Platform — Implementation Guide

**Status:** Proposed implementation baseline
**Audience:** Product, engineering, security, and operations teams
**Scope:** Pre-dispatch customs decision support for freight and logistics operators on Zimbabwe-linked SADC corridors

## 1. Purpose and design constraints

The platform accepts shipment and product information, maps goods to Harmonized System (HS) tariff classifications, calculates estimated duty, VAT and surcharges, evaluates Rules of Origin (RoO), tracks applicable Statutory Instruments (SIs) and notices, and produces a cited compliance pack with an audit trail. Initial corridors include Beitbridge, Chirundu, Forbes/Machipanda and Plumtree.

This document turns the repository's research paper and prototype into an implementable architecture. The prototype describes a Laravel monolith, MySQL, a scheduled regulatory-data worker, a small calculator SPA, and internal components for duty calculations, RoO, document generation, SI tracking, users and permissions. That is the implementation baseline—not a claim that the system already exists in production.

The platform is **decision support**, not a customs authority, law firm, payment processor, or replacement for ZIMRA ASYCUDA World, SARS eFiling, or other official filing systems. All calculation results must identify their jurisdiction, source, version, effective date, assumptions and limitations. Unverified or ambiguous rules must be flagged for human review; never silently present a guess as a legally authoritative result.

The research benchmark calls for 50 reproducible synthetic consignment runs covering HS mapping, RoO thresholds, SI alerts, audit-pack generation, error handling and API latency, with a five-second API execution threshold. Treat this as a prototype acceptance criterion; establish production SLOs from measured workload and customer needs.

### Decisions at a glance

| Area | Initial decision |
|---|---|
| Application shape | Laravel modular monolith with vertical feature slices |
| API and UI | Versioned JSON REST API; server-rendered web application plus focused calculator SPA |
| Primary data store | MySQL with InnoDB transactions |
| Cache and short-lived jobs | Redis; never the authoritative store for rules, calculations or audit records |
| Async work | Transactional outbox and Laravel workers; introduce RabbitMQ when workload or isolation needs justify a separate broker |
| Deployment | Containerized, stateless application instances behind a managed load balancer/reverse proxy |
| Tenancy | Shared database and schema with mandatory `tenant_id` scoping; enforce at service and repository boundaries |
| Audit | Append-only domain audit records and versioned calculation snapshots; not full event sourcing initially |
| Integrations | Public-source ingestion first; official customs submissions and live payment processing are explicitly out of scope |
| AI | Optional, cited retrieval and extraction assistance behind deterministic validation and human approval |

## 2. System context and C4 model

### C1 — System context

```text
 Freight operators / 3PLs / clearing agents / compliance officers
                  | web UI, API, alerts
                  v
      Customs Compliance Decision-Support Platform
        |                |                 |
        |                |                 +--> email / notification provider
        |                +--> public tariff, agreement, SI and notice sources
        +--> customer ERP/TMS integrations (opt-in, versioned API)

 Official revenue-authority systems remain external and authoritative.
 The platform does not file declarations or make official assessments.
```

### C2 — Initial containers

```text
Browser / customer system
        |
Managed TLS load balancer + reverse proxy / API entry point
        |
Laravel application instances (web + JSON API; stateless)
   |         |             |
   |         |             +--> Redis (cache, throttling, short-lived coordination)
   |         +--> MySQL / InnoDB (system of record, outbox, audit)
   +--> queue workers (regulatory ingestion, notifications, dossier rendering)
                  |
           public-source adapters
```

Keep the API entry point as routing, TLS, request-size, rate-limit and authentication-policy enforcement; do not split out a standalone API-gateway service until independently deployed services or centralized gateway needs exist.

### C3 — Laravel components

Organize code by business capability: Tenancy and Identity; Shipments; Classification; Tariff and Tax; Rules of Origin; Regulatory Instruments; Calculation; Compliance Packs; Notifications; Integrations; Audit and Operations. Components call application/domain interfaces rather than reaching into another component's tables or controllers.

### C4 — Code view

Publish the detailed class/package diagram when the API and domain model stabilize. Keep domain rules in unit-testable services/value objects, use explicit DTOs at boundaries, and treat database migrations and API schemas as versioned code.

## 3. Architecture style and service boundaries

Use an **n-tier deployment** (presentation/API, application, domain, persistence/integration) and a **vertical-slice code organization** (features own their request, use case, rules, persistence and tests). These are complementary: tiers describe dependency direction; vertical slices keep a business capability cohesive.

Start as a **modular monolith**, not a network of microservices. Duty, RoO and statutory data are tightly coupled, require consistent versions, and benefit from local transactions. A monolith makes the first deployment, audit model and 50-run evaluation simpler. Keep module contracts explicit so a high-volume or independently operated workload can later be extracted.

Extract a microservice only when there is measured need for independent scaling, deployment, ownership, fault isolation or a separate security boundary. Likely later candidates are regulatory-source ingestion, document rendering, and notification delivery. Extraction adds network failure, schema ownership, observability, deployment and consistency costs; it is not a default quality goal.

### Anti-corruption boundaries

Each external source gets an adapter that translates its format and terminology into the platform's canonical model. Do not leak a source's field names or undocumented assumptions through the domain. Store the original source reference, retrieval timestamp, checksum, parser version and normalized record together. When a source changes, quarantine and alert on invalid records rather than corrupting active tariff or legal-rule data.

## 4. Synchronous and asynchronous workflows

### Synchronous path

1. Authenticate the user or API client and resolve tenant, actor and permissions.
2. Validate request size, currency, destination, origin, goods and required evidence.
3. Select a consistent, effective-dated snapshot of tariff, tax, RoO and regulatory rules.
4. Run deterministic classification/rule resolution and calculation.
5. Persist a calculation run and its immutable inputs, rule versions, assumptions and result in a short database transaction.
6. Return a versioned response with a calculation ID, confidence/exception state, citations and warnings.

Keep calculation synchronous while it meets the measured latency target. Return `202 Accepted` plus a status resource for large multi-line consignments, OCR, dossier rendering or slow integrations. Never wait on third-party notification delivery during a calculation response.

### Asynchronous path

Regulatory-source polling, file parsing, document generation, bulk imports, email delivery and reporting run as queued jobs. Persist job intent in the same database transaction as the business change using a **transactional outbox**; a publisher dispatches it and marks it sent. This prevents a committed business change from losing its corresponding event if the process crashes between database commit and broker publish.

Jobs and consumers are at-least-once: acknowledge only after durable work, retry transient failures with bounded exponential backoff and jitter, and route exhausted messages to a dead-letter queue for inspection/replay. Include an event ID, schema version, tenant (where applicable), aggregate ID, occurred-at timestamp, correlation ID and trace context. Consumers must be idempotent.

### Message broker and quorum queues

For an early deployment, Laravel's supported queue driver can be backed by the database or Redis while the transactional outbox provides recoverable intent. Introduce RabbitMQ when independent workers, durable routing, workload isolation or operationally useful dead-lettering justify it. For RabbitMQ, use replicated **quorum queues** for messages whose loss is unacceptable, with publisher confirms, bounded TTL/retention, dead-letter policies, capacity alarms and documented recovery. Quorum queues improve broker-node resilience; they do not make consumers exactly-once or replace idempotency and the outbox.

Use separate queues/pools for latency-sensitive notifications, ingestion, document rendering and bulk work. Limit retries and concurrency per workload so one failing source cannot monopolize all workers.

For large source files or dossiers, use the **claim-check pattern**: store the encrypted payload in private object storage and publish only a tenant-scoped object reference, checksum, content type, size, expiry and authorization context. Consumers must re-authorize access, verify checksum/size, and delete or expire the object according to retention policy. Never put a public or long-lived bearer URL in a queue message.

### Events and notifications

Domain events describe facts (`CalculationCompleted`, `RegulatoryInstrumentPublished`, `CompliancePackGenerated`); notifications are delivery attempts (email, in-app, webhook). Keep event publication separate from delivery. Persist notification preferences and delivery status, retry transient errors, suppress duplicate sends with an idempotency key, and expose permanent failures to operators. Do not put personal, shipment-sensitive or document contents in event payloads; include references and authorize access at retrieval time.

## 5. Data integrity, CQRS, event history and idempotency

### ACID and effective-dated rules

Use MySQL InnoDB transactions for tenant records, calculation snapshots, audit entries and outbox rows. Enforce foreign keys, unique constraints, `NOT NULL`, decimal precision and transaction boundaries in the database as well as request validation. Use `DECIMAL` for money and rates—never binary floating point. Store currency and rounding policy explicitly. Use optimistic version checks for concurrent edits; use row locks only where a real invariant requires them.

ACID applies within a database transaction, not across MySQL, Redis, a broker, a mail provider and external authorities. Use outbox/inbox patterns, idempotent retries and compensating actions for those distributed workflows.

Tariffs, tax rates, exemptions, agreements and instruments are effective-dated, jurisdiction-specific, source-cited and versioned. A past calculation must remain reproducible against the exact rule snapshot used at the time, even after a later correction. A correction creates a new version and, where needed, a superseding record; it must not silently rewrite a historical result.

### CQRS and event sourcing

Use **CQRS-lite**: write commands enforce domain invariants and create immutable calculation/audit snapshots; read queries can use optimized projections and caches. Keep one authoritative MySQL store initially. Do not add separate read databases or elaborate CQRS infrastructure until read volume and query contention are measured.

Use an append-only audit history and immutable calculation snapshots for traceability. This is not full event sourcing: MySQL business tables remain the current-state source of truth. Full event sourcing would make every state change a replayable event and requires event schema evolution, replay controls and projection operations; adopt it only if a proven business requirement justifies that cost.

### API and consumer idempotency

For externally retried create/calculate requests, accept an `Idempotency-Key` scoped to tenant and operation. Store the key, canonical request hash, status and response/result reference under a unique constraint. Reusing a key with the same payload returns the original result; reusing it with a different payload returns a conflict. Retain keys long enough to cover client retry windows and document that period.

For events, consumers record processed event IDs in an inbox table in the same transaction as their changes. For webhooks, validate signatures and timestamps, deduplicate event IDs, and impose replay windows. Idempotency prevents duplicate effects; it does not guarantee messages arrive in order, so include aggregate versions and reject or defer stale updates where order matters.

## 6. API, DTOs, gateway, load balancing and RPC

Publish a versioned REST/JSON API with an OpenAPI contract. Use stable resource names, pagination, explicit units and currency, structured error bodies, request IDs and deprecation policy. Use **DTOs** (request/response data transfer objects) to validate and map transport data; never bind raw request JSON directly to domain entities or expose ORM models. A calculation response should include input summary, totals, line-level breakdown, rule/source citations, effective dates, assumptions, warnings, calculation ID and schema version.

Initially the reverse proxy/load balancer provides TLS termination, host/path routing, request-size and connection limits, health checks, rate limits and forwarding of a trusted request ID. Laravel enforces authentication, tenant authorization and business quotas. Trust proxy headers only from configured proxy addresses. Avoid treating an API key as a user identity.

Run multiple stateless web instances behind a managed load balancer with readiness/liveness checks and graceful shutdown. Use autoscaling based on request latency/CPU and queue depth, not CPU alone. Keep background workers independently scalable. Define database saturation and queue backlog alarms before autoscaling the app into a database bottleneck.

**gRPC / remote procedure calls** are not required between the initial modules; in-process interfaces are simpler. If a later extracted internal service needs strongly typed, low-latency streaming RPC, gRPC with protobuf may be appropriate. Secure it with workload identity, TLS/mTLS as required, deadlines, bounded payloads, retries only for safe/idempotent calls, and distributed tracing. Keep the external customer API REST unless a customer integration requirement supports a change.

## 7. Multi-tenancy, authorization and identity

### Tenant isolation and noisy-neighbor protection

Use a shared MySQL schema initially. Every tenant-owned row has a non-null `tenant_id`; include it in relevant unique keys and indexes. Resolve tenant from the authenticated membership/API credential, never accept it as an unchecked body parameter. Scope every read, update, export, cache key, job and object-storage path by tenant. Test cross-tenant access explicitly, including guessed IDs, background jobs and admin tools.

MySQL does not provide PostgreSQL-style native row-level security (RLS). Application query scopes alone are a risk if a developer forgets one. Centralize tenant-aware repositories/policies, use database constraints where possible, test query paths, and consider a database proxy or separate schema/database for higher isolation tiers. If hard database-enforced RLS is a requirement, assess PostgreSQL before implementation rather than claiming MySQL provides it.

Prevent a **noisy neighbor** from exhausting shared capacity with tenant-aware API quotas, concurrent-job limits, upload-size limits, per-tenant queue fairness, bounded report queries, database timeouts and tiered rate limits. Monitor latency/error rate, queue backlog, storage and query cost by tenant. Offer dedicated workers or database isolation only when usage and contractual needs justify it.

### Access control

Combine role-based access control (RBAC) for baseline roles (owner, operator, clearing agent, compliance reviewer, auditor) with **attribute-based access control (ABAC)** for tenant, shipment assignment, jurisdiction, data sensitivity and action context. Deny by default; authorize each object/action, not only each route. Keep audit access read-only where possible.

An **access control list (ACL)** is useful for explicit sharing of a shipment or dossier with a named user or integration. Define grants, expiry, revocation and inheritance carefully; ACLs supplement, not replace, tenant isolation. Audit privilege changes and sensitive data exports.

### Authentication and identity lifecycle

Support secure password authentication and optional **magic-link** login with short-lived, single-use, hashed tokens, rate limits and neutral account-enumeration responses. Social login (OIDC) may be offered for low-risk onboarding, but map identities by verified issuer + subject, not email alone. **Enterprise SSO** uses OIDC or SAML through a supported identity provider, tenant domain verification and tested account-linking rules.

OAuth 2.1-style authorization uses Authorization Code + PKCE for public clients, short-lived access tokens, scoped refresh tokens with rotation/revocation, exact redirect URI matching and audience/issuer validation. For APIs use scoped OAuth client credentials or signed, rotated service credentials; never put long-lived client secrets in a browser.

Support identity **federation** through configured enterprise identity providers, with explicit trust, issuer, signing-key rotation, domain ownership and logout/session policies. Risk-based authentication can step up MFA or block a session based on signals such as unfamiliar device, impossible travel, anomalous session or sensitive export. Use proportionate, explainable signals, protect their privacy, and provide recovery paths; do not use risk scoring as a substitute for authorization.

For an **MCP** integration, expose only explicitly authorized, narrow tools/resources through a separately registered OAuth-protected MCP endpoint. Validate issuer, audience, scopes and tenant on every call; require user consent for sensitive actions; impose quotas and audit tool invocations. Treat tool output and retrieved content as untrusted input. MCP is not a reason to expose database access or autonomous declaration filing.

### Directory, LDAP, identity governance and privileged access

Small organizations need not operate LDAP. For enterprises that require an existing **Lightweight Directory Access Protocol (LDAP)** directory, use a managed identity provider or a read-only, TLS-protected connector to synchronize a minimal set of users/groups. Define source-of-authority, deprovisioning latency, group-to-role mappings and conflict handling. Do not synchronize passwords.

A **virtual directory/meta-directory** can federate or normalize multiple identity sources without copying every record, but introduces availability and mapping complexity; adopt it only where customers have multiple directories. Identity governance should cover joiner/mover/leaver workflows, access certification, least privilege, service-account ownership, periodic entitlement review and evidence retention.

Use **privileged access management (PAM)** for production/database/cloud admin access: separate named admin accounts, phishing-resistant MFA, just-in-time approval, short elevation windows, secrets vaulting and session recording for high-risk operations. Record administrator actions in tamper-resistant audit storage. UEBA (user/entity behavior analytics) can detect unusual login, export or privilege patterns at scale; begin with explicit security alerts and add UEBA only with a defined response process and privacy review.

## 8. Schema and directory layout

### Core logical schema

Recommended initial tables (names are illustrative; migrations define the final schema):

- `tenants`, `users`, `tenant_memberships`, `roles`, `permissions`, `api_clients`, `identity_links`
- `shipments`, `shipment_items`, `product_classifications`, `bills_of_materials`, `origin_assessments`
- `jurisdictions`, `tariff_lines`, `tax_rules`, `trade_agreements`, `origin_rules`, `regulatory_instruments`, `rule_sources`, `rule_versions`
- `calculation_runs`, `calculation_lines`, `compliance_packs`, `documents`, `document_access_grants`
- `notification_preferences`, `notification_deliveries`, `webhook_endpoints`
- `audit_events`, `idempotency_keys`, `outbox_messages`, `inbox_messages`, `failed_jobs`

Use stable IDs (UUIDs/ULIDs where useful), timestamps in UTC, explicit jurisdiction/currency, immutable source/version references, and foreign keys. Index common tenant-scoped access patterns, typically `(tenant_id, created_at)` or `(tenant_id, status, updated_at)`. Avoid indexing every field; validate with production-shaped query plans. Keep uploaded documents in private object storage, not database blobs; store checksums, metadata and tenant ownership in MySQL.

### Suggested Laravel directory structure

```text
app/
  Modules/
    Classification/{Domain,Application,Infrastructure,Presentation}
    Calculation/{Domain,Application,Infrastructure,Presentation}
    Origin/{Domain,Application,Infrastructure,Presentation}
    Regulatory/{Domain,Application,Infrastructure,Presentation}
    CompliancePacks/{Domain,Application,Infrastructure,Presentation}
    Tenancy/{Domain,Application,Infrastructure,Presentation}
  Shared/{Contracts,DTO,Errors,Support}
  Jobs/
  Providers/
routes/{api,web}.php
database/{migrations,factories,seeders}
resources/js/calculator/
tests/{Feature,Unit,Architecture}
```

Keep framework controllers thin: authenticate/authorize, validate DTO, invoke a use case, translate result to an API response. Domain code must not depend on HTTP, queue or ORM details. Avoid generic `Helpers` dumping grounds and cross-module table access.

## 9. Cache design and resilience patterns

Cache only reproducible reads such as effective tariff/rule lookups and carefully scoped reference data. Cache keys include jurisdiction, tenant when data is tenant-specific, rule version, currency and relevant input dimensions. Use TTL plus explicit version invalidation when a rule is published. MySQL remains authoritative; a cache miss or Redis outage falls back to the database within a bounded timeout.

Use a bounded Redis memory policy. For disposable cache keys, `allkeys-lru` is a reasonable starting eviction policy; for a separate cache-only Redis instance with TTLs, `volatile-lru` is also possible. Never put durable queues, idempotency records, sessions, audit evidence or authoritative rules on an instance whose eviction policy may delete them. Separate cache and queue Redis deployments/instances if their durability or eviction needs conflict. Observe hit ratio, evictions, memory and latency.

Mitigate:

- **Cache stampede / thundering herd:** request coalescing or a short distributed lock per cache key, stale-while-revalidate for safe reference data, TTL jitter and bounded refresh concurrency.
- **Cache penetration:** validate inputs, use short negative-cache entries only for confirmed non-sensitive misses, and rate-limit abusive lookups. A Bloom filter is an optional optimization for a very large, mostly static keyspace, not a correctness layer.
- **Stale legal data:** key by immutable rule version/effective period, invalidate on approved publication, and display source and freshness. Do not use stale cache data for a result whose validity cannot be established.

Apply the **bulkhead pattern** with separate worker pools, connection budgets, timeouts and concurrency limits for regulatory ingestion, document rendering and customer-facing calculations. Apply **circuit breakers** to external-source and notification calls: open after measured failures, stop sending load during cooldown, permit limited half-open probes, and surface degraded status. A circuit breaker must not convert missing legal data into a successful calculation; return a clear unavailable/needs-review result.

## 10. Regulatory ingestion, ETL, CDC and retrieval-augmented generation

Build an ETL pipeline (extract, transform, load): poll or receive permitted public source documents; record provenance and checksum; parse/extract; normalize into a staging area; validate required fields and effective dates; have an authorized reviewer approve; publish a versioned rule set; then invalidate affected caches and emit a regulatory-publication event. Retain raw source material and parser versions sufficient to reproduce the transformation.

**Change data capture (CDC)** can later stream committed database changes to analytics or a search index, using an outbox or database-log CDC tool. Do not use CDC as a substitute for application-level domain events or as the primary legal audit record. Keep CDC consumers idempotent and monitor lag; never allow analytics backfills to block the transactional database.

For later search assistance, implement retrieval-augmented generation (RAG) over an approved, cited corpus of public legislation, notices and trade agreements. Chunk documents with page/section metadata, jurisdiction, instrument ID, publication/effective dates and source URL. Apply tenant and access filters before retrieval. The answer must cite retrievable passages and indicate uncertainty; deterministic calculation/rule code, not an LLM, decides monetary outcomes.

Generate only embeddings that support a defined retrieval task:

- word/sentence embeddings can improve query matching and synonym handling;
- document embeddings can rank full instruments or sections;
- image embeddings may help identify visually similar scanned pages, but OCR and human review are needed to extract legal text reliably;
- graph representations can connect instruments, amendments, tariff lines, jurisdictions and supersession relationships.

A vector database is optional, not a system-of-record. Start with keyword/full-text search and metadata filters; add a vector index only after retrieval evaluation proves a gap. Store embedding model/version and source hash, rebuild indexes when models or documents change, and never let a vector result alone establish a rule. Protect vector indexes against cross-tenant leakage and prompt injection in source text.

### Optional multi-agent assistance

Do not use multi-agent orchestration for the initial deterministic customs calculation. If a later research or document-review feature needs multiple specialized agents, keep an orchestrator with a bounded task graph, strict step/time/token budgets and typed outputs. Give each agent least-privilege read-only tools over approved sources; do not give agents unrestricted database, shell, payment or filing credentials. Require provenance and human approval before extracted/agent-proposed rule changes are published. Agent disagreement, unavailable retrieval or malformed output must become an explicit review state, not a guessed answer.

## 11. Payments and commercial billing

The business model may include subscription tiers or pay-per-lookup APIs, but this does not require the platform to process customs duties or hold customer funds. Keep the product boundary clear:

1. The platform calculates and records an estimate; statutory payment and assessment occur through official revenue-authority channels.
2. If commercial billing is introduced, use a hosted payment provider and tokenized checkout. Do not store PAN/card verification data. Keep provider credentials server-side and minimize PCI DSS scope.
3. Treat payment webhooks as untrusted, signed, replayable messages; verify signature/timestamp, deduplicate provider event IDs, reconcile asynchronously and represent payment state explicitly (`pending`, `paid`, `failed`, `refunded`, `disputed`).
4. Never make a calculation depend on a synchronous payment-provider response. Gate paid entitlements on reconciled billing state, with an auditable grace/failure policy.

Select a provider only after confirming operating-country support, settlement currency, fees, refunds, tax/accounting treatment, PCI responsibilities and contract requirements.

## 12. Cybersecurity and data governance

Use **NIST Cybersecurity Framework 2.0** as the organizing lifecycle: **Govern, Identify, Protect, Detect, Respond, Recover**. Assign an owner and evidence for each control; this framework is not a certification by itself.

### Protect

- Enforce TLS in transit and encryption at rest for database backups, object storage and secrets; centrally manage and rotate keys.
- Classify data (public regulatory material, customer shipment/commercial data, identity data, secrets). Minimize collection and set retention/deletion schedules by class and legal obligation.
- Use MFA for staff/admins, least privilege, secure session cookies, CSRF protection, password hashing, secure recovery and session revocation.
- Validate uploads by type/size, scan for malware, store privately, serve via short-lived authorized URLs, and log downloads.
- Apply secure development controls: threat modeling, peer review, dependency pinning, secrets scanning, SAST, software composition analysis (SCA), container/IaC scanning, DAST in a safe test environment, and signed build provenance.
- Produce a software bill of materials (SBOM) for each release; monitor advisories, prioritize exploitable runtime dependencies, and retain build artifacts and deployment records.
- Protect public endpoints with WAF/rate limits, request validation, SSRF-safe source fetching, egress allowlists, and abuse monitoring.

### Network, firewall and endpoint controls

Use deny-by-default network segmentation: public ingress only to the load balancer; application-to-database/cache/broker paths restricted to required ports and identities; no direct public database access. A packet-filter firewall applies IP/port/protocol rules; stateful packet inspection tracks connection state; a next-generation firewall may add application awareness and threat inspection. “FW1/FW2” are not universal product categories, so specify rules and capabilities rather than relying on those labels.

Use network address translation (NAT) for controlled outbound connectivity, not as an authorization mechanism. VPNs provide encrypted remote access but still require identity, MFA and device posture. SASE (secure access service edge) may unify cloud-delivered network and zero-trust access policies for a distributed workforce; it does not replace application authorization or endpoint hardening.

Manage staff endpoints with supported OS baselines, patching, disk encryption, EDR, screen lock and remote wipe. BYOD access should be limited to managed browser/conditional-access posture or a containerized work profile; prohibit local storage of customer documents on unmanaged devices. XDR may correlate endpoint, identity, email and cloud signals where it improves response coverage.

### Data governance, discovery and compliance

Maintain a data inventory and owner, lawful purpose, sensitivity, location, retention and sharing rules for each dataset. Discover sensitive content in uploads and logs; redact or prohibit unnecessary personal data. Enforce purpose-limited access, export controls, retention/deletion evidence and approved cross-border transfers. Map applicable Zimbabwean and customer-jurisdiction obligations with qualified counsel; do not assume one compliance regime covers every tenant.

## 13. Detection, response, SOC and continuity

Centralize application, infrastructure, identity, database audit, WAF, endpoint and cloud control-plane logs in a SIEM. Use XDR/EDR signals where available. Keep time synchronized, protect log integrity, restrict log access, redact secrets and sensitive shipment content, and set retention based on security and legal needs.

Detection use cases should include tenant-boundary violations, unusual bulk exports, repeated authentication failures, privilege elevation, impossible travel/risky sessions, suspicious source polling, unexpected database access, mass rule changes, queue poisoning and disabled audit/logging. UEBA can enhance baselines but must have an accountable analyst and validated false-positive handling.

Establish a security operations process (SOC function, internal or contracted) with on-call ownership, severity levels, triage playbooks, evidence preservation, containment authority and a threat-hunting cadence. SOAR automation may enrich alerts, disable a compromised API credential or isolate an endpoint only with tested safeguards and human approval for destructive or customer-impacting steps.

Incident response covers preparation, identification, containment, eradication, recovery and lessons learned. Define evidence chain-of-custody and breach-notification decision timelines for applicable jurisdictions and contracts; notify affected parties and regulators within the legally required windows after counsel-led assessment. Do not promise a universal notification deadline.

Business continuity and disaster recovery must cover database, object storage, identity, queue, source ingestion, DNS and key management. Set recovery time and recovery point objectives (RTO/RPO) with business owners, take encrypted backups, test point-in-time restore, and rehearse region/provider outage, ransomware, broker loss, credential compromise and a **black swan** event (a low-probability, high-impact disruption). Maintain a documented manual fallback: users can consult official sources and complete statutory processes without treating a cached estimate as current.

## 14. Infrastructure automation and Twelve-Factor delivery

Provision cloud/network/database/cache/object storage/monitoring with Terraform or an equivalent infrastructure-as-code (IaC) tool. Use reviewed plans, state locking/encryption, least-privilege deployment identities, environment separation, drift detection and policy checks. Never store credentials in Terraform state or source control; pass secrets through a managed secret store.

Apply Twelve-Factor principles in practical form: one codebase with tracked configuration; explicit dependencies; environment-injected config; stateless web processes; external backing services; build/release/run separation; logs to centralized streams; admin tasks as controlled one-off jobs; fast startup/graceful shutdown; and parity across environments. Keep sessions and uploads out of local instance disks. Pin and promote immutable container images through test and production.

Deploy database migrations using expand/migrate/contract: deploy backward-compatible schema, backfill safely, switch code, then remove obsolete columns in a later release. Use health checks, canary/rolling deploys, rollback criteria and feature flags for risky rule/UX changes. Keep production access auditable.

## 15. Error handling, operations and observability

Use explicit domain errors (invalid input, unsupported jurisdiction, ambiguous classification, missing rule evidence, stale source, permission denied, duplicate request, dependency unavailable). Map them to stable API error codes and appropriate HTTP statuses with a correlation ID and safe remediation guidance. Do not leak stack traces, credentials, source-fetch internals or other tenants' data. Do not return zero duty or a success-shaped fallback when a rule is unavailable.

Retry only transient, safe operations. Use deadlines and bounded exponential backoff with jitter. Do not retry validation failures or non-idempotent operations without an idempotency key. Exhausted background jobs move to an observable failed/dead-letter state, trigger an alert, and can be replayed after correction with audit evidence.

Instrument structured logs, metrics and distributed traces with OpenTelemetry-compatible context. Propagate trace/correlation IDs across API, database spans, outbox, broker, worker and external calls. Do not attach tokens, full invoices, product descriptions or personal data to spans. Dashboards cover API p50/p95/p99 latency, error rate, calculation outcomes, tenant-level throttling, cache hit/eviction rates, connection saturation, queue age/depth, ingestion freshness and failed deliveries. Distributed tracing is for diagnosis; it does not replace business audit records.

Use a **database connection pool** only with explicit per-instance limits so the sum of web and worker connections stays below MySQL capacity. PHP-FPM/request lifetimes usually release connections at request end; long-lived workers must detect stale connections and reconnect safely. Avoid unbounded persistent connections. At higher concurrency, assess ProxySQL or a managed connection proxy, pool timeouts, transaction duration and read replicas. Do not add a proxy before measuring connection pressure.

## 16. Scale plan and architecture anti-patterns

Scale in stages: (1) optimize indexes and queries, cache safe reference reads, and tune connection/worker limits; (2) add stateless app replicas and separate worker pools; (3) partition large tenants/workloads and add read replicas or managed search; (4) extract a module only when independent scaling/ownership or fault isolation pays for its operational cost.

Avoid these anti-patterns:

- premature microservices, distributed transactions and service-per-table;
- event sourcing or CQRS read-model sprawl without a proven need;
- treating Redis, a vector index, an LLM, a queue or a search index as the legal system of record;
- shared-schema multi-tenancy without mandatory tenant scoping;
- storing authority rules as mutable constants or silently overwriting effective-dated history;
- synchronous chains of external services on the calculation path;
- retry storms, infinite queues, unbounded payloads or one queue for every workload;
- returning stale/unverified rules or zero-duty estimates as successful results;
- generic DTOs/models that expose database internals as public API contracts;
- hard-coded secrets, long-lived browser tokens, public document buckets or broad admin accounts;
- “exactly once” claims for distributed messaging;
- dashboards that report uptime while hiding stale source data or incorrect calculations.

## 17. Delivery phases and acceptance evidence

### Phase 1 — Correct, auditable decision support

Implement tenancy, identity, versioned regulatory data, HS mapping, duty/VAT/surcharge calculation, RoO assessment, SI tracking, cited compliance pack, REST API, audit snapshots, outbox-backed jobs, basic alerting and synthetic-data tests. Keep payment processing, official filing and autonomous AI decisions out of scope.

### Phase 2 — Operational hardening

Add production load/soak tests, backup/restore drills, security testing, observability, source freshness controls, user/tenant administration, customer ERP/TMS integration and selected SSO. Add RabbitMQ or dedicated services only if measured worker isolation, throughput or reliability needs call for them.

### Phase 3 — Controlled expansion

Add billing through a hosted provider, additional jurisdictions and data sources, customer-specific identity federation, optional search/RAG assistance, and higher-isolation tenant tiers after legal, security, retrieval-quality and operations reviews.

For the research prototype, run the 50 synthetic cases in a version-controlled harness and archive JSON execution logs. Assert:

1. tariff mapping and all monetary calculations use the expected versioned inputs and rounding;
2. qualifying RoO cases meet the applicable threshold, while a 28% local-value-addition case fails a 35% threshold and falls back to the applicable MFN rule rather than granting a false preference;
3. every tested SI change links to its source, effective date and affected tariff line;
4. generated packs and audit records reproduce the calculation inputs and citations;
5. invalid/missing data fails explicitly, tenant isolation holds, and duplicate requests/jobs do not duplicate effects;
6. API lookup latency meets the research five-second threshold under the stated test conditions, with environment, sample count and percentile reported.

Before a live pilot, have a qualified customs/tax reviewer validate the legal-rule corpus and calculation cases. Publish the tested jurisdictions, data freshness, limitations and escalation path to users.
