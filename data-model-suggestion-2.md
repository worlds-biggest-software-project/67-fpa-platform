# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: FP&A Platform · Created: 2026-05-12

## Philosophy

This model treats every change to the financial plan as an immutable event in an append-only event store. The event store is the single source of truth. All queryable state -- financial statements, variance reports, driver values, scenario comparisons -- is derived by replaying events into materialised read models (projections). The architecture follows the Command Query Responsibility Segregation (CQRS) pattern: writes go to the event store, reads come from purpose-built projections.

This approach is rooted in double-entry bookkeeping's own philosophy: a ledger is a sequence of journal entries, and the balance at any point is the sum of all entries up to that moment. Event sourcing extends this principle to the entire planning model. Every driver change, budget submission, scenario branch, approval, and actuals import is recorded as a timestamped, immutable event. The system can answer temporal queries ("What was the Q3 forecast on March 15th, before we revised headcount assumptions?") without bi-temporal hacks.

The pattern is used in production by financial systems like Monzo's ledger (event-sourced double-entry), Stripe's financial infrastructure, and trading platforms that need full auditability. For an FP&A platform where audit trail integrity is a first-order requirement, event sourcing provides this as an architectural guarantee rather than an afterthought.

**Best for:** Regulated environments requiring full audit trails, teams that need temporal queries ("what did we forecast on date X?"), platforms where AI analytics benefit from rich change-history data, and organisations that value the ability to replay and reconstruct any past state.

**Trade-offs:**
- Pro: Complete, immutable audit trail as an architectural guarantee -- not a bolt-on
- Pro: Temporal queries answered natively by replaying events to any point in time
- Pro: Natural fit for scenario branching -- a scenario is just a filtered event stream
- Pro: AI/ML training data: the event history provides rich labeled data for driver discovery and anomaly detection
- Pro: No destructive updates -- every past state is recoverable
- Con: Higher storage requirements (event store grows monotonically)
- Con: Read model consistency is eventual, not immediate (though projections can be synchronous for small tenants)
- Con: More complex infrastructure -- requires event store, projection engine, and read model database
- Con: Developers must think in events rather than CRUD -- steeper learning curve
- Con: Debugging requires understanding event replay mechanics

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| US GAAP / IFRS | Read model projections produce GAAP-compliant three-statement financials; event metadata tags the accounting standard |
| XBRL 2026 Taxonomy | XBRL export projection materialises account balances into taxonomy-mapped elements |
| ISO 8601 | All event timestamps use ISO 8601 extended format; period durations use ISO 8601 notation |
| ISO 4217 | Currency codes in event payloads follow ISO 4217 |
| ISO 3166 | Entity jurisdiction codes in event payloads follow ISO 3166-1 alpha-2 |
| COSO ERM | Event categories align with COSO risk categories for AI-powered risk analysis |
| SOC 2 Type II | Immutable event store directly supports SOC 2 audit evidence requirements |
| MCP | Event store exposed via MCP server for AI agent queries on plan change history |

---

## Event Store (Write Side)

```sql
-- =============================================
-- CORE EVENT STORE
-- =============================================

-- The single source of truth: an append-only, immutable event log
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL,                     -- groups events for one aggregate (e.g., one scenario)
    stream_type     TEXT NOT NULL,                      -- 'scenario', 'driver_model', 'workforce_plan', 'subscription'
    event_type      TEXT NOT NULL,                      -- e.g., 'LineItemUpdated', 'DriverValueSet', 'ScenarioApproved'
    event_version   INTEGER NOT NULL,                   -- schema version for this event type
    sequence_number BIGINT NOT NULL,                    -- ordering within the stream
    payload         JSONB NOT NULL,                     -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',        -- correlation_id, causation_id, ip_address, user_agent
    caused_by       UUID,                              -- the event that triggered this one (causation chain)
    created_by      UUID NOT NULL,                     -- user who initiated the command
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, sequence_number)
);

-- Append-only enforcement: no UPDATE or DELETE allowed
-- (enforced via application-level policy and/or PostgreSQL trigger)

CREATE INDEX idx_es_tenant ON event_store(tenant_id);
CREATE INDEX idx_es_stream ON event_store(stream_id, sequence_number);
CREATE INDEX idx_es_type ON event_store(tenant_id, event_type);
CREATE INDEX idx_es_created ON event_store(tenant_id, created_at);
CREATE INDEX idx_es_stream_type ON event_store(tenant_id, stream_type);

-- Optimistic concurrency: commands check expected sequence_number before appending
-- If another event was appended concurrently, the UNIQUE constraint fails

-- =============================================
-- EVENT TYPE REGISTRY
-- =============================================

CREATE TABLE event_type_registry (
    event_type      TEXT NOT NULL,
    event_version   INTEGER NOT NULL,
    json_schema     JSONB NOT NULL,                    -- JSON Schema for payload validation
    description     TEXT,
    deprecated_at   TIMESTAMPTZ,                       -- soft-deprecate old event versions
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (event_type, event_version)
);

-- =============================================
-- SNAPSHOT STORE (performance optimisation)
-- =============================================

-- Snapshots avoid replaying thousands of events for long-lived streams
CREATE TABLE event_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL,
    stream_type     TEXT NOT NULL,
    sequence_number BIGINT NOT NULL,                   -- snapshot is valid up to this event
    state           JSONB NOT NULL,                    -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, sequence_number)
);

CREATE INDEX idx_snap_stream ON event_snapshot(stream_id, sequence_number DESC);
```

### Event Payload Examples

```jsonc
// Event: LineItemUpdated
{
  "event_type": "LineItemUpdated",
  "event_version": 1,
  "payload": {
    "scenario_id": "550e8400-e29b-41d4-a716-446655440000",
    "entity_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "account_code": "4100",
    "account_name": "Product Revenue",
    "period_key": "2026-M03",
    "old_amount": 150000.00,
    "new_amount": 175000.00,
    "currency": "USD",
    "cost_centre_code": "ENG-001",
    "reason": "Updated based on Q1 pipeline conversion rates"
  }
}

// Event: DriverValueSet
{
  "event_type": "DriverValueSet",
  "event_version": 1,
  "payload": {
    "scenario_id": "550e8400-e29b-41d4-a716-446655440000",
    "driver_code": "avg_deal_size",
    "entity_code": "US-HQ",
    "period_key": "2026-M03",
    "old_value": 25000.00,
    "new_value": 28000.00,
    "driver_type": "currency",
    "unit": "USD",
    "source": "ai_suggested",
    "confidence": 0.87
  }
}

// Event: ScenarioBranched
{
  "event_type": "ScenarioBranched",
  "event_version": 1,
  "payload": {
    "new_scenario_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "base_scenario_id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "What-If: Aggressive Hiring Q3",
    "branch_point_sequence": 4521,
    "description": "Branch to model 20 additional engineering hires in Q3"
  }
}

// Event: ScenarioApproved
{
  "event_type": "ScenarioApproved",
  "event_version": 1,
  "payload": {
    "scenario_id": "550e8400-e29b-41d4-a716-446655440000",
    "approved_by": "user-uuid-here",
    "approval_step": 2,
    "total_steps": 3,
    "comment": "Approved pending board review of headcount assumptions"
  }
}

// Event: ActualsImported
{
  "event_type": "ActualsImported",
  "event_version": 1,
  "payload": {
    "data_source": "quickbooks",
    "import_id": "import-uuid-here",
    "period_key": "2026-M02",
    "entity_code": "US-HQ",
    "row_count": 1247,
    "accounts_affected": ["4100", "4200", "5100", "5200", "5300"],
    "total_debits": 2450000.00,
    "total_credits": 2450000.00
  }
}

// Event: HeadcountChanged
{
  "event_type": "HeadcountChanged",
  "event_version": 1,
  "payload": {
    "scenario_id": "550e8400-e29b-41d4-a716-446655440000",
    "entity_code": "US-HQ",
    "department_code": "ENGINEERING",
    "period_key": "2026-M07",
    "role_title": "Senior Software Engineer",
    "band_code": "L5",
    "change_type": "new_hire",
    "headcount_delta": 5,
    "base_salary": 185000.00,
    "total_cost_per_head": 240500.00,
    "currency": "USD"
  }
}
```

## Reference Data (Shared, Mutable)

```sql
-- =============================================
-- REFERENCE DATA (not event-sourced -- these are slowly-changing lookups)
-- =============================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE legal_entity_ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    country_code    CHAR(2) NOT NULL,
    functional_currency CHAR(3) NOT NULL,
    parent_code     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE account_ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    account_type    TEXT NOT NULL,
    balance_type    TEXT NOT NULL,
    parent_code     TEXT,
    xbrl_element    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE driver_ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    data_type       TEXT NOT NULL,
    unit            TEXT,
    linked_accounts TEXT[] DEFAULT '{}',
    formula         TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE fiscal_period_ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_key      TEXT NOT NULL,
    fiscal_year     INTEGER NOT NULL,
    granularity     TEXT NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    iso_duration    TEXT NOT NULL,
    parent_period_key TEXT,
    display_order   INTEGER NOT NULL,
    UNIQUE(tenant_id, period_key)
);

CREATE TABLE exchange_rate_ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    rate_date       DATE NOT NULL,
    rate_type       TEXT NOT NULL,
    rate            NUMERIC(18, 8) NOT NULL,
    UNIQUE(tenant_id, from_currency, to_currency, rate_date, rate_type)
);
```

## Read Models (Projections -- Query Side)

```sql
-- =============================================
-- PROJECTION: CURRENT FINANCIAL STATE
-- Rebuilt by replaying events; can be dropped and reconstructed at any time
-- =============================================

CREATE TABLE proj_financial_line_item (
    tenant_id       UUID NOT NULL,
    scenario_id     UUID NOT NULL,
    entity_code     TEXT NOT NULL,
    account_code    TEXT NOT NULL,
    period_key      TEXT NOT NULL,
    cost_centre_code TEXT,
    department_code TEXT,
    amount          NUMERIC(20, 4) NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL,
    amount_reporting NUMERIC(20, 4),
    last_event_id   UUID NOT NULL,                     -- tracks which event last updated this row
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, scenario_id, entity_code, account_code, period_key,
                 COALESCE(cost_centre_code, ''), COALESCE(department_code, ''))
);

CREATE INDEX idx_proj_fli_scenario ON proj_financial_line_item(tenant_id, scenario_id);
CREATE INDEX idx_proj_fli_account ON proj_financial_line_item(tenant_id, account_code);
CREATE INDEX idx_proj_fli_period ON proj_financial_line_item(tenant_id, period_key);

-- =============================================
-- PROJECTION: CURRENT DRIVER VALUES
-- =============================================

CREATE TABLE proj_driver_value (
    tenant_id       UUID NOT NULL,
    scenario_id     UUID NOT NULL,
    driver_code     TEXT NOT NULL,
    entity_code     TEXT NOT NULL,
    period_key      TEXT NOT NULL,
    cost_centre_code TEXT,
    value           NUMERIC(20, 6) NOT NULL,
    source          TEXT,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, scenario_id, driver_code, entity_code, period_key,
                 COALESCE(cost_centre_code, ''))
);

-- =============================================
-- PROJECTION: SCENARIO METADATA
-- =============================================

CREATE TABLE proj_scenario (
    tenant_id       UUID NOT NULL,
    scenario_id     UUID NOT NULL,
    name            TEXT NOT NULL,
    scenario_type   TEXT NOT NULL,
    fiscal_year     INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
    base_scenario_id UUID,
    branch_point_sequence BIGINT,
    created_by      UUID NOT NULL,
    approved_by     UUID,
    approved_at     TIMESTAMPTZ,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, scenario_id)
);

-- =============================================
-- PROJECTION: HEADCOUNT STATE
-- =============================================

CREATE TABLE proj_headcount (
    tenant_id       UUID NOT NULL,
    scenario_id     UUID NOT NULL,
    entity_code     TEXT NOT NULL,
    department_code TEXT NOT NULL,
    period_key      TEXT NOT NULL,
    band_code       TEXT NOT NULL,
    role_title      TEXT NOT NULL,
    headcount       INTEGER NOT NULL DEFAULT 0,
    base_salary     NUMERIC(12, 2) NOT NULL,
    total_cost      NUMERIC(12, 2) NOT NULL,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, scenario_id, entity_code, department_code, period_key, band_code, role_title)
);

-- =============================================
-- PROJECTION: SAAS METRICS
-- =============================================

CREATE TABLE proj_saas_metrics (
    tenant_id       UUID NOT NULL,
    period_key      TEXT NOT NULL,
    total_mrr       NUMERIC(14, 2) NOT NULL DEFAULT 0,
    total_arr       NUMERIC(14, 2) NOT NULL DEFAULT 0,
    new_mrr         NUMERIC(14, 2) NOT NULL DEFAULT 0,
    expansion_mrr   NUMERIC(14, 2) NOT NULL DEFAULT 0,
    contraction_mrr NUMERIC(14, 2) NOT NULL DEFAULT 0,
    churned_mrr     NUMERIC(14, 2) NOT NULL DEFAULT 0,
    net_new_mrr     NUMERIC(14, 2) NOT NULL DEFAULT 0,
    customer_count  INTEGER NOT NULL DEFAULT 0,
    nrr             NUMERIC(8, 4),
    logo_churn_rate NUMERIC(8, 6),
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, period_key)
);

-- =============================================
-- PROJECTION: CONSOLIDATION
-- =============================================

CREATE TABLE proj_consolidated_line_item (
    tenant_id       UUID NOT NULL,
    scenario_id     UUID NOT NULL,
    account_code    TEXT NOT NULL,
    period_key      TEXT NOT NULL,
    amount_consolidated NUMERIC(20, 4) NOT NULL,       -- sum of all entities in reporting currency
    reporting_currency CHAR(3) NOT NULL,
    elimination_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    cta_amount      NUMERIC(20, 4) NOT NULL DEFAULT 0, -- cumulative translation adjustment
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, scenario_id, account_code, period_key)
);

-- =============================================
-- PROJECTION: VARIANCE ANALYSIS (pre-computed)
-- =============================================

CREATE TABLE proj_variance (
    tenant_id       UUID NOT NULL,
    base_scenario_id UUID NOT NULL,                    -- typically "budget"
    compare_scenario_id UUID NOT NULL,                 -- typically "actuals" or "forecast"
    account_code    TEXT NOT NULL,
    entity_code     TEXT NOT NULL,
    period_key      TEXT NOT NULL,
    base_amount     NUMERIC(20, 4) NOT NULL DEFAULT 0,
    compare_amount  NUMERIC(20, 4) NOT NULL DEFAULT 0,
    variance_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    variance_pct    NUMERIC(10, 4),
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, base_scenario_id, compare_scenario_id, account_code, entity_code, period_key)
);
```

## Projection Tracking

```sql
-- =============================================
-- PROJECTION MANAGEMENT
-- =============================================

-- Tracks the last event processed by each projection for each tenant
CREATE TABLE projection_checkpoint (
    tenant_id       UUID NOT NULL,
    projection_name TEXT NOT NULL,                     -- 'financial_line_item', 'driver_value', 'scenario', etc.
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          TEXT NOT NULL DEFAULT 'active',     -- active, rebuilding, paused
    PRIMARY KEY (tenant_id, projection_name)
);

-- Dead letter queue for events that fail projection
CREATE TABLE projection_dead_letter (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    projection_name TEXT NOT NULL,
    event_id        UUID NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Example Queries

```sql
-- TEMPORAL QUERY: What was the revenue forecast for Q2 2026 as of March 15?
-- Replay events up to the cutoff date
SELECT
    e.payload->>'account_code' AS account_code,
    e.payload->>'period_key' AS period_key,
    (e.payload->>'new_amount')::NUMERIC AS amount
FROM event_store e
WHERE e.tenant_id = :tenant_id
  AND e.stream_type = 'scenario'
  AND e.payload->>'scenario_id' = :scenario_id
  AND e.event_type = 'LineItemUpdated'
  AND e.payload->>'account_code' LIKE '4%'    -- revenue accounts
  AND e.payload->>'period_key' IN ('2026-M04', '2026-M05', '2026-M06')
  AND e.created_at <= '2026-03-15T23:59:59Z'
ORDER BY e.payload->>'account_code', e.payload->>'period_key', e.sequence_number DESC;
-- (In practice, the projection engine would materialise this; shown here for illustration)

-- CHANGE HISTORY: Who changed the headcount plan and when?
SELECT
    e.created_at,
    u.display_name AS changed_by,
    e.event_type,
    e.payload->>'department_code' AS department,
    e.payload->>'role_title' AS role,
    (e.payload->>'headcount_delta')::INTEGER AS headcount_change,
    e.payload->>'reason' AS reason
FROM event_store e
JOIN "user" u ON u.id = e.created_by
WHERE e.tenant_id = :tenant_id
  AND e.stream_type = 'scenario'
  AND e.event_type = 'HeadcountChanged'
  AND e.payload->>'scenario_id' = :scenario_id
ORDER BY e.created_at DESC
LIMIT 50;

-- SCENARIO BRANCH COMPARISON: events after branch point
SELECT
    e.event_type,
    e.payload->>'account_code' AS account,
    e.payload->>'period_key' AS period,
    (e.payload->>'new_amount')::NUMERIC AS new_amount,
    e.created_at
FROM event_store e
WHERE e.tenant_id = :tenant_id
  AND e.stream_id = :branched_scenario_stream_id
  AND e.sequence_number > :branch_point_sequence
ORDER BY e.sequence_number;

-- STANDARD READ: P&L from the pre-computed projection (no event replay needed)
SELECT
    account_code,
    period_key,
    SUM(amount) AS total_amount
FROM proj_financial_line_item
WHERE tenant_id = :tenant_id
  AND scenario_id = :scenario_id
  AND account_code LIKE '4%'   -- revenue
  AND period_key LIKE '2026-M%'
GROUP BY account_code, period_key
ORDER BY account_code, period_key;
```

## Event Processing Pipeline

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────────┐
│   Command   │────▶│  Event Store │────▶│  Projection Engine  │
│   Handler   │     │  (append)    │     │  (async or sync)    │
└─────────────┘     └──────────────┘     └─────────┬───────────┘
                                                    │
                          ┌─────────────────────────┼─────────────────────┐
                          │                         │                     │
                          ▼                         ▼                     ▼
                 ┌────────────────┐     ┌───────────────────┐   ┌────────────────┐
                 │ proj_financial │     │ proj_driver_value  │   │ proj_variance  │
                 │ _line_item     │     │                    │   │                │
                 └────────────────┘     └───────────────────┘   └────────────────┘
                          │                         │                     │
                          └─────────────────────────┼─────────────────────┘
                                                    │
                                                    ▼
                                            ┌──────────────┐
                                            │  Query API   │
                                            │  (read-only) │
                                            └──────────────┘
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 3 | event_store, event_type_registry, event_snapshot |
| Reference Data | 6 | tenant, user, legal_entity_ref, account_ref, driver_ref, fiscal_period_ref, exchange_rate_ref |
| Projections | 7 | proj_financial_line_item, proj_driver_value, proj_scenario, proj_headcount, proj_saas_metrics, proj_consolidated_line_item, proj_variance |
| Projection Management | 2 | projection_checkpoint, projection_dead_letter |
| **Total** | **18** | Plus 7 reference tables |

---

## Key Design Decisions

1. **Single event store table** rather than table-per-aggregate -- simplifies infrastructure, enables cross-aggregate queries (e.g., "all changes today"), and uses stream_id + stream_type to partition logically within one physical table.

2. **JSONB payloads with registered schemas** -- event payloads are JSONB for flexibility across event types, but every event type has a registered JSON Schema in `event_type_registry` for validation. This balances schema evolution with data quality.

3. **Sequence numbers for ordering** -- each stream has monotonically increasing sequence numbers providing total order within a stream. The UNIQUE constraint on (stream_id, sequence_number) provides optimistic concurrency control.

4. **Snapshots for performance** -- long-lived streams (a scenario with thousands of edits) would be expensive to replay from scratch. The snapshot table stores periodic aggregate state, so replay only needs to process events after the last snapshot.

5. **Projection checkpoints** -- each projection tracks the last event it processed, enabling resumable processing after failures and independent rebuild of individual projections without affecting others.

6. **Reference data is mutable** -- chart of accounts, entity hierarchy, and fiscal periods are treated as slowly-changing reference data, not event-sourced. This avoids over-engineering for data that changes rarely and needs instant consistency.

7. **Scenario branching via event stream forking** -- a what-if scenario starts by recording a ScenarioBranched event that references the base scenario and the branch point. The projection engine builds the branch state by replaying base events up to the branch point, then applying branch-specific events.

8. **Pre-computed variance projection** -- rather than computing variance at query time (which requires joining two projections), the variance projection is maintained as events arrive, providing instant variance reads for dashboard queries.

9. **Dead letter queue** -- events that fail projection processing are captured rather than lost, enabling investigation and replay after bugs are fixed.

10. **AI training data built in** -- the complete history of driver changes, forecast revisions, and actual-vs-plan corrections in the event store provides labeled training data for the automated driver discovery and anomaly detection AI features without any additional instrumentation.
