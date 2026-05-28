# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: FP&A Platform · Created: 2026-05-12

## Philosophy

This model uses a hybrid approach: core structural entities (tenants, entities, accounts, scenarios, periods) are fully relational with foreign keys and constraints, while variable, tenant-specific, and jurisdiction-dependent data lives in JSONB columns. The design recognises that FP&A platforms serve companies with wildly different chart-of-accounts structures, driver definitions, metric taxonomies, and reporting requirements -- and that forcing all of this variation into rigid relational tables creates either an explosion of nullable columns or an unwieldy EAV pattern.

The hybrid approach is the dominant pattern in modern SaaS platforms (Stripe's API objects, Shopify's metafields, Linear's custom properties). PostgreSQL's JSONB support -- with GIN indexes, containment operators, and JSON path queries -- makes this a production-ready pattern rather than a compromise. The key discipline is deciding what goes relational (anything that needs foreign keys, joins, or GROUP BY) and what goes JSONB (anything that varies per tenant, is queried by containment rather than exact match, or evolves faster than the schema migration cycle).

For an FP&A platform, this means: the chart of accounts hierarchy, entity structure, fiscal calendar, and scenario metadata are relational. But driver definitions, custom dimensions, SaaS metric configurations, workforce planning attributes, and jurisdiction-specific fields live in JSONB -- enabling each tenant to extend the data model without schema migrations.

**Best for:** Rapid MVP development, multi-jurisdiction deployments where chart-of-accounts and driver structures vary widely, platforms that need to support diverse customer configurations without per-tenant schema changes, and teams that want relational integrity for core data with document-store flexibility for the edges.

**Trade-offs:**
- Pro: Fastest time to MVP -- new features and tenant-specific fields require zero schema migrations
- Pro: Supports arbitrary custom dimensions and driver types without junction tables
- Pro: Single-table queries for complex objects (no 5-table joins to reconstruct a line item with its dimensions)
- Pro: GIN-indexed JSONB queries perform well for containment and existence checks
- Pro: Easy API serialisation -- JSONB columns map directly to JSON API responses
- Con: No foreign key enforcement on JSONB references -- data integrity depends on application logic
- Con: JSONB query syntax is less familiar to SQL developers (->>, @>, jsonb_path_query)
- Con: Schema validation requires pg_jsonschema extension or application-level enforcement
- Con: Harder to write complex GROUP BY / aggregate queries across JSONB fields
- Con: JSONB storage is less space-efficient than typed columns for fields that exist on every row

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| US GAAP / IFRS | Core account hierarchy is relational; GAAP/IFRS mapping stored in account metadata JSONB field |
| XBRL 2026 Taxonomy | XBRL element mapping stored in account metadata JSONB; export reads from this field |
| ISO 8601 | All timestamps TIMESTAMPTZ; period definitions use ISO 8601 duration in period metadata |
| ISO 4217 | Currency codes in relational columns where used for joins; in JSONB where contextual |
| ISO 3166 | Country codes in entity JSONB metadata for jurisdiction-specific configuration |
| JSON Schema | JSONB columns validated against registered JSON Schemas per tenant/entity type |
| OpenAPI 3.1 | JSONB fields map directly to OpenAPI `additionalProperties` patterns |
| pg_jsonschema | PostgreSQL extension used for CHECK constraints on JSONB columns |

---

## Core Relational Structure

```sql
-- =============================================
-- TENANT & IDENTITY (fully relational)
-- =============================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "fiscal_year_start_month": 1,
    --   "reporting_currency": "USD",
    --   "default_accounting_standard": "GAAP",
    --   "enabled_modules": ["core", "saas_metrics", "workforce"],
    --   "custom_dimension_definitions": [
    --     {"code": "product_line", "name": "Product Line", "required": false},
    --     {"code": "region", "name": "Region", "required": true}
    --   ]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer',     -- budget_owner, fpa_analyst, cfo, admin, viewer
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["scenario:create", "scenario:approve", "entity:US-HQ:write", "entity:UK-SUB:read"]
    profile         JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE INDEX idx_user_tenant ON "user"(tenant_id);
CREATE INDEX idx_user_role ON "user"(tenant_id, role);
```

## Organisation & Accounts

```sql
-- =============================================
-- LEGAL ENTITIES (relational hierarchy + JSONB metadata)
-- =============================================

CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES legal_entity(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    functional_currency CHAR(3) NOT NULL,              -- ISO 4217 (relational for joins)
    is_active       BOOLEAN NOT NULL DEFAULT true,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "country_code": "US",                         -- ISO 3166
    --   "state": "CA",
    --   "tax_id": "12-3456789",
    --   "incorporation_date": "2020-01-15",
    --   "entity_type": "subsidiary",
    --   "consolidation_method": "full",               -- full, equity, proportional
    --   "minority_interest_pct": 0,
    --   "intercompany_partner_codes": ["UK-SUB", "DE-SUB"],
    --   "local_gaap_standard": "US-GAAP",
    --   "jurisdiction_specific": {
    --     "state_tax_rate": 0.0884,
    --     "local_filing_requirements": ["Form 100", "Schedule P"]
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE INDEX idx_entity_tenant ON legal_entity(tenant_id);
CREATE INDEX idx_entity_parent ON legal_entity(parent_id);
CREATE INDEX idx_entity_metadata ON legal_entity USING GIN (metadata);

-- =============================================
-- CHART OF ACCOUNTS (relational hierarchy + JSONB for mappings)
-- =============================================

CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES account(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    account_type    TEXT NOT NULL CHECK (account_type IN (
        'asset', 'liability', 'equity', 'revenue', 'expense', 'gain', 'loss'
    )),
    balance_type    TEXT NOT NULL CHECK (balance_type IN ('debit', 'credit')),
    is_header       BOOLEAN NOT NULL DEFAULT false,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    display_order   INTEGER NOT NULL DEFAULT 0,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "xbrl_element": "us-gaap:Revenues",
    --   "xbrl_taxonomy": "2026-US-GAAP",
    --   "ifrs_mapping": {"code": "Revenue", "standard": "IFRS", "ias_reference": "IAS 1.82(a)"},
    --   "gaap_codification": "ASC 606",
    --   "cash_flow_classification": "operating",       -- operating, investing, financing
    --   "statement": "income_statement",                -- income_statement, balance_sheet, cash_flow
    --   "is_intercompany": false,
    --   "tags": ["recurring", "product"],
    --   "custom_attributes": {
    --     "department_allocation_rule": "headcount_weighted",
    --     "consolidation_rule": "sum"
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE INDEX idx_account_tenant ON account(tenant_id);
CREATE INDEX idx_account_parent ON account(parent_id);
CREATE INDEX idx_account_type ON account(tenant_id, account_type);
CREATE INDEX idx_account_metadata ON account USING GIN (metadata);
```

## Time Periods & Scenarios

```sql
-- =============================================
-- FISCAL CALENDAR (fully relational)
-- =============================================

CREATE TABLE fiscal_calendar (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_key      TEXT NOT NULL,                      -- "2026-M01", "2026-Q1", "2026"
    fiscal_year     INTEGER NOT NULL,
    granularity     TEXT NOT NULL CHECK (granularity IN ('month', 'quarter', 'half_year', 'year')),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    iso_duration    TEXT NOT NULL,                      -- ISO 8601: P1M, P3M, P1Y
    parent_period_id UUID REFERENCES fiscal_calendar(id),
    display_order   INTEGER NOT NULL,
    UNIQUE(tenant_id, period_key)
);

CREATE INDEX idx_fiscal_tenant_year ON fiscal_calendar(tenant_id, fiscal_year);

-- =============================================
-- SCENARIOS (relational + JSONB assumptions)
-- =============================================

CREATE TABLE scenario (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    scenario_type   TEXT NOT NULL CHECK (scenario_type IN ('budget', 'forecast', 'actual', 'what_if')),
    fiscal_year     INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft'
        CHECK (status IN ('draft', 'submitted', 'approved', 'locked', 'archived')),
    base_scenario_id UUID REFERENCES scenario(id),
    assumptions     JSONB NOT NULL DEFAULT '{}',
    -- assumptions example:
    -- {
    --   "revenue_growth_rate": 0.15,
    --   "hiring_plan": "aggressive",
    --   "churn_assumption": 0.05,
    --   "fx_rates": {"GBP_USD": 1.27, "EUR_USD": 1.08},
    --   "notes": "Board-approved Q2 reforecast with revised headcount"
    -- }
    approval_chain  JSONB NOT NULL DEFAULT '[]',
    -- approval_chain example:
    -- [
    --   {"step": 1, "approver_id": "uuid", "status": "approved", "acted_at": "2026-03-15T10:30:00Z"},
    --   {"step": 2, "approver_id": "uuid", "status": "pending", "acted_at": null}
    -- ]
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, name, fiscal_year)
);

CREATE INDEX idx_scenario_tenant ON scenario(tenant_id);
CREATE INDEX idx_scenario_type ON scenario(tenant_id, scenario_type);
```

## Financial Data (The Hybrid Core)

```sql
-- =============================================
-- FINANCIAL LINE ITEMS (relational keys + JSONB dimensions)
-- =============================================

CREATE TABLE financial_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    amount          NUMERIC(20, 4) NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL,
    amount_reporting NUMERIC(20, 4),
    exchange_rate   NUMERIC(18, 8),
    dimensions      JSONB NOT NULL DEFAULT '{}',
    -- dimensions example:
    -- {
    --   "cost_centre": "ENG-001",
    --   "department": "Engineering",
    --   "product_line": "Enterprise",
    --   "region": "North America",
    --   "project": "Project Alpha",
    --   "custom_1": "value_1"
    -- }
    source          TEXT DEFAULT 'manual'
        CHECK (source IN ('manual', 'imported', 'calculated', 'ai_suggested')),
    notes           TEXT,
    last_modified_by UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Unique constraint on the core relational dimensions + JSONB hash for custom dimensions
-- This prevents duplicate entries while allowing flexible dimension combinations
CREATE UNIQUE INDEX idx_fe_unique ON financial_entry(
    tenant_id, scenario_id, entity_id, account_id, period_id,
    md5(dimensions::TEXT)
);

CREATE INDEX idx_fe_scenario ON financial_entry(scenario_id);
CREATE INDEX idx_fe_entity ON financial_entry(entity_id);
CREATE INDEX idx_fe_account ON financial_entry(account_id);
CREATE INDEX idx_fe_period ON financial_entry(period_id);
CREATE INDEX idx_fe_tenant_scenario ON financial_entry(tenant_id, scenario_id);
CREATE INDEX idx_fe_dimensions ON financial_entry USING GIN (dimensions);

-- Example: query all entries for a specific cost centre
-- SELECT * FROM financial_entry WHERE dimensions @> '{"cost_centre": "ENG-001"}';

-- Example: query entries that have a specific product line
-- SELECT * FROM financial_entry WHERE dimensions ? 'product_line';
```

## Driver-Based Modelling

```sql
-- =============================================
-- DRIVERS (definition in JSONB, values relational)
-- =============================================

CREATE TABLE driver (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    category        TEXT,
    definition      JSONB NOT NULL,
    -- definition example:
    -- {
    --   "data_type": "currency",
    --   "unit": "USD",
    --   "description": "Average deal size for new business",
    --   "linked_accounts": ["4100", "4200"],
    --   "formula": "new_customers * avg_deal_size",
    --   "formula_type": "multiply",
    --   "dependencies": ["new_customers"],
    --   "calculation_order": 3,
    --   "validation": {
    --     "min": 0,
    --     "max": 1000000,
    --     "warn_if_change_exceeds_pct": 50
    --   },
    --   "ai_config": {
    --     "auto_discover": true,
    --     "correlation_threshold": 0.7,
    --     "historical_lookback_months": 24
    --   }
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE driver_value (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    driver_id       UUID NOT NULL REFERENCES driver(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    value           NUMERIC(20, 6) NOT NULL,
    dimensions      JSONB NOT NULL DEFAULT '{}',       -- same dimension pattern as financial_entry
    source          TEXT DEFAULT 'manual',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_dv_unique ON driver_value(
    tenant_id, driver_id, scenario_id, entity_id, period_id,
    md5(dimensions::TEXT)
);

CREATE INDEX idx_dv_driver ON driver_value(driver_id);
CREATE INDEX idx_dv_scenario ON driver_value(scenario_id);
CREATE INDEX idx_dv_lookup ON driver_value(tenant_id, driver_id, scenario_id, period_id);
CREATE INDEX idx_dv_dimensions ON driver_value USING GIN (dimensions);

CREATE INDEX idx_driver_tenant ON driver(tenant_id);
CREATE INDEX idx_driver_definition ON driver USING GIN (definition);
```

## Workforce Planning

```sql
-- =============================================
-- WORKFORCE PLANNING (JSONB-heavy for role flexibility)
-- =============================================

CREATE TABLE headcount_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    headcount       INTEGER NOT NULL DEFAULT 1,
    role_details    JSONB NOT NULL,
    -- role_details example:
    -- {
    --   "title": "Senior Software Engineer",
    --   "department": "Engineering",
    --   "department_code": "ENG",
    --   "cost_centre": "ENG-001",
    --   "band": "L5",
    --   "base_salary": 185000.00,
    --   "currency": "USD",
    --   "benefit_rate": 0.25,
    --   "tax_rate": 0.0725,
    --   "total_cost": 240500.00,
    --   "start_date": "2026-07-01",
    --   "is_backfill": false,
    --   "requisition_id": "REQ-2026-0142",
    --   "hiring_manager": "Jane Smith",
    --   "location": "San Francisco, CA",
    --   "remote_status": "hybrid",
    --   "equity_grant_value": 50000,
    --   "signing_bonus": 15000,
    --   "custom_attributes": {
    --     "visa_sponsorship": false,
    --     "security_clearance": "none"
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hc_scenario ON headcount_entry(scenario_id);
CREATE INDEX idx_hc_entity ON headcount_entry(entity_id);
CREATE INDEX idx_hc_period ON headcount_entry(period_id);
CREATE INDEX idx_hc_role ON headcount_entry USING GIN (role_details);

-- Example: all engineering hires in Q3
-- SELECT * FROM headcount_entry
-- WHERE role_details @> '{"department": "Engineering"}'
--   AND scenario_id = :scenario_id;

-- Example: total cost by department
-- SELECT
--   role_details->>'department' AS department,
--   SUM(headcount) AS total_headcount,
--   SUM((role_details->>'total_cost')::NUMERIC * headcount) AS total_cost
-- FROM headcount_entry
-- WHERE tenant_id = :tenant_id AND scenario_id = :scenario_id
-- GROUP BY role_details->>'department';
```

## Consolidation & FX

```sql
-- =============================================
-- CONSOLIDATION (relational + JSONB details)
-- =============================================

CREATE TABLE exchange_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    rate_date       DATE NOT NULL,
    rate_type       TEXT NOT NULL CHECK (rate_type IN ('spot', 'average', 'historical')),
    rate            NUMERIC(18, 8) NOT NULL,
    source          TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, from_currency, to_currency, rate_date, rate_type)
);

CREATE TABLE intercompany_transaction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    details         JSONB NOT NULL,
    -- details example:
    -- {
    --   "source_entity": "US-HQ",
    --   "target_entity": "UK-SUB",
    --   "account_code": "4500",
    --   "amount": 250000.00,
    --   "currency": "USD",
    --   "elimination_type": "intercompany_revenue",
    --   "matching_status": "auto_matched",
    --   "counterpart_account": "5500",
    --   "fx_difference": 150.00,
    --   "notes": "Management fee Q1 2026"
    -- }
    is_eliminated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fx_lookup ON exchange_rate(tenant_id, from_currency, to_currency, rate_date);
CREATE INDEX idx_ic_scenario ON intercompany_transaction(scenario_id, period_id);
CREATE INDEX idx_ic_details ON intercompany_transaction USING GIN (details);
```

## Integration & Actuals

```sql
-- =============================================
-- DATA SOURCES & IMPORTS
-- =============================================

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example (QuickBooks):
    -- {
    --   "provider": "quickbooks",
    --   "oauth_token_ref": "vault://qb-token-123",
    --   "company_id": "1234567890",
    --   "sync_schedule": "daily",
    --   "account_mapping": {
    --     "qb:Income:Sales": "4100",
    --     "qb:Expense:Payroll": "5100",
    --     "qb:Expense:Rent": "5200"
    --   },
    --   "last_sync_cursor": "2026-03-01T00:00:00Z",
    --   "entity_mapping": {"1": "US-HQ"}
    -- }
    sync_status     JSONB NOT NULL DEFAULT '{}',
    -- sync_status example:
    -- {
    --   "last_sync_at": "2026-03-15T08:30:00Z",
    --   "status": "success",
    --   "rows_imported": 1247,
    --   "errors": [],
    --   "next_sync_at": "2026-03-16T08:30:00Z"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ds_tenant ON data_source(tenant_id);
```

## SaaS Metrics Module

```sql
-- =============================================
-- SAAS METRICS (JSONB-rich for flexible metric definitions)
-- =============================================

CREATE TABLE subscription (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     TEXT NOT NULL,                      -- Stripe subscription ID or equivalent
    customer_name   TEXT NOT NULL,
    mrr             NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    status          TEXT NOT NULL CHECK (status IN ('active', 'churned', 'paused', 'trial')),
    cohort_month    TEXT NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "plan": "Enterprise",
    --   "billing_interval": "annual",
    --   "arr": 120000.00,
    --   "start_date": "2025-06-01",
    --   "renewal_date": "2026-06-01",
    --   "seats": 25,
    --   "per_seat_price": 400.00,
    --   "discount_pct": 0,
    --   "payment_method": "invoice",
    --   "industry": "financial_services",
    --   "company_size": "201-500",
    --   "acquisition_channel": "outbound",
    --   "cac": 15000.00,
    --   "csm_owner": "Sarah Chen"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, external_id)
);

CREATE TABLE mrr_movement (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    subscription_id UUID NOT NULL REFERENCES subscription(id),
    period_key      TEXT NOT NULL,
    movement_type   TEXT NOT NULL CHECK (movement_type IN (
        'new', 'expansion', 'contraction', 'churn', 'reactivation'
    )),
    amount          NUMERIC(14, 2) NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "reason": "upgraded from Pro to Enterprise",
    --   "seats_before": 10,
    --   "seats_after": 25,
    --   "mrr_before": 4000.00,
    --   "mrr_after": 10000.00
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sub_tenant ON subscription(tenant_id);
CREATE INDEX idx_sub_cohort ON subscription(tenant_id, cohort_month);
CREATE INDEX idx_sub_details ON subscription USING GIN (details);
CREATE INDEX idx_mrr_period ON mrr_movement(tenant_id, period_key);
```

## Audit Trail

```sql
-- =============================================
-- AUDIT LOG
-- =============================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB NOT NULL,
    -- changes example:
    -- {
    --   "field": "amount",
    --   "old_value": 150000.00,
    --   "new_value": 175000.00,
    --   "dimensions": {"cost_centre": "ENG-001", "department": "Engineering"},
    --   "context": {"scenario": "Budget 2026", "period": "2026-M03", "account": "4100"}
    -- }
    request_metadata JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

## Example Queries

```sql
-- P&L with custom dimension filtering (JSONB containment)
SELECT
    a.code AS account_code,
    a.name AS account_name,
    fc.period_key,
    SUM(fe.amount) AS amount
FROM financial_entry fe
JOIN account a ON a.id = fe.account_id
JOIN fiscal_calendar fc ON fc.id = fe.period_id
WHERE fe.tenant_id = :tenant_id
  AND fe.scenario_id = :scenario_id
  AND a.account_type IN ('revenue', 'expense')
  AND fc.fiscal_year = 2026
  AND fe.dimensions @> '{"product_line": "Enterprise"}'  -- JSONB containment
GROUP BY a.code, a.name, fc.period_key, a.display_order, fc.display_order
ORDER BY a.display_order, fc.display_order;

-- Breakdown by any custom dimension (dynamic pivot)
SELECT
    fe.dimensions->>'product_line' AS product_line,
    fc.period_key,
    SUM(fe.amount) AS total_revenue
FROM financial_entry fe
JOIN account a ON a.id = fe.account_id
JOIN fiscal_calendar fc ON fc.id = fe.period_id
WHERE fe.tenant_id = :tenant_id
  AND fe.scenario_id = :scenario_id
  AND a.account_type = 'revenue'
  AND fc.fiscal_year = 2026
  AND fe.dimensions ? 'product_line'                    -- has this dimension
GROUP BY fe.dimensions->>'product_line', fc.period_key
ORDER BY product_line, fc.period_key;

-- Driver values with JSONB dimension slicing
SELECT
    d.code AS driver_code,
    d.name AS driver_name,
    fc.period_key,
    dv.value,
    dv.dimensions->>'cost_centre' AS cost_centre
FROM driver_value dv
JOIN driver d ON d.id = dv.driver_id
JOIN fiscal_calendar fc ON fc.id = dv.period_id
WHERE dv.tenant_id = :tenant_id
  AND dv.scenario_id = :scenario_id
  AND d.code = 'headcount'
  AND dv.dimensions @> '{"department": "Engineering"}'
ORDER BY fc.display_order;

-- Find all accounts mapped to a specific XBRL element
SELECT code, name, metadata->>'xbrl_element' AS xbrl_element
FROM account
WHERE tenant_id = :tenant_id
  AND metadata @> '{"xbrl_element": "us-gaap:Revenues"}';

-- Workforce cost summary with JSONB aggregation
SELECT
    he.role_details->>'department' AS department,
    he.role_details->>'band' AS band,
    COUNT(*) AS positions,
    SUM(he.headcount) AS total_headcount,
    SUM((he.role_details->>'total_cost')::NUMERIC * he.headcount) AS total_cost
FROM headcount_entry he
WHERE he.tenant_id = :tenant_id
  AND he.scenario_id = :scenario_id
GROUP BY he.role_details->>'department', he.role_details->>'band'
ORDER BY department, band;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Identity | 2 | tenant, user (roles embedded in user JSONB) |
| Organisation | 1 | legal_entity (metadata in JSONB) |
| Chart of Accounts | 1 | account (XBRL/IFRS mappings in JSONB metadata) |
| Time Periods | 1 | fiscal_calendar |
| Scenarios | 1 | scenario (assumptions & approval chain in JSONB) |
| Financial Data | 1 | financial_entry (custom dimensions in JSONB) |
| Driver Modelling | 2 | driver, driver_value |
| Workforce Planning | 1 | headcount_entry (role details in JSONB) |
| Consolidation & FX | 2 | exchange_rate, intercompany_transaction |
| Integration | 1 | data_source (config & status in JSONB) |
| SaaS Metrics | 2 | subscription, mrr_movement |
| Audit | 1 | audit_log |
| **Total** | **16** | ~50% fewer tables than normalized model |

---

## Key Design Decisions

1. **JSONB for dimensions, not for amounts** -- financial amounts, currency codes, and foreign keys to core entities remain relational columns with proper types and constraints. JSONB is used only for variable metadata and custom dimension tagging. This ensures aggregation queries (SUM, GROUP BY) work on native NUMERIC types.

2. **GIN indexes on every JSONB column** -- the `@>` containment operator with GIN indexes provides sub-millisecond lookups for dimension filtering. Without GIN indexes, JSONB queries would require full table scans.

3. **MD5 hash for JSONB uniqueness** -- since PostgreSQL cannot include JSONB columns directly in UNIQUE constraints, the unique index on `financial_entry` uses `md5(dimensions::TEXT)` to prevent duplicate entries with the same dimension combination.

4. **Roles and permissions in JSONB** -- instead of a separate `role` and `user_role` junction table, permissions are stored as a JSONB array on the user record. This simplifies the schema for the common case where permission checks are done at the application level.

5. **Approval chain in scenario JSONB** -- the approval workflow is embedded in the scenario record as a JSONB array rather than a separate table. This keeps the scenario record self-contained and simplifies the API response.

6. **Driver definition as JSONB** -- the driver's formula, dependencies, validation rules, and AI configuration are all stored in a single JSONB `definition` column. This allows each tenant to define arbitrarily complex driver configurations without schema changes.

7. **Headcount role details in JSONB** -- compensation bands, benefits, equity grants, and location-specific attributes vary enormously across jurisdictions and company types. JSONB accommodates this variation without nullable columns or separate lookup tables per jurisdiction.

8. **Intercompany transactions as JSONB documents** -- each intercompany transaction is a self-contained document with source/target entity codes, amounts, and matching status. This simplifies the elimination process compared to the normalized model's separate table approach.

9. **Data source config in JSONB** -- each ERP integration (QuickBooks, Xero, NetSuite) has completely different configuration requirements. JSONB stores provider-specific config (OAuth tokens, account mappings, sync cursors) without provider-specific tables.

10. **~50% fewer tables** -- by consolidating junction tables, lookup tables, and metadata tables into JSONB columns on their parent records, the schema drops from 33 tables (normalized model) to 16 tables, dramatically reducing join complexity and migration overhead.
