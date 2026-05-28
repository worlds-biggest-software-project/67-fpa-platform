# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: FP&A Platform · Created: 2026-05-12

## Philosophy

This model follows a fully normalized relational design where every business concept gets its own table with strict foreign key relationships. The chart of accounts, dimension hierarchies, driver definitions, scenario versions, and financial line items are all first-class entities with dedicated tables, constraints, and indexes. There is no JSONB flexibility -- every field is explicitly typed and relationally linked.

This approach mirrors how enterprise ERP systems (SAP, Oracle Financials, Dynamics 365) structure their general ledger and planning modules. It is the most natural fit for teams with strong SQL skills who value data integrity above all else. The schema enforces referential integrity at the database level, making it impossible to create orphaned drivers, dangling scenario references, or accounts that violate the chart-of-accounts hierarchy.

The trade-off is rigidity: adding a new dimension (e.g., a jurisdiction-specific field or a new driver type) requires a schema migration. For a domain like FP&A where the core entity structure is well-understood (accounts, periods, entities, scenarios, drivers), this rigidity is acceptable and even desirable -- the planning model should not drift silently.

**Best for:** Teams that prioritise data integrity, complex cross-entity queries, and regulatory/audit environments where every field must be explicitly defined and constrained.

**Trade-offs:**
- Pro: Maximum data integrity via foreign keys and CHECK constraints
- Pro: Excellent query performance for known access patterns with proper indexing
- Pro: Clear, self-documenting schema -- new developers understand the domain by reading DDL
- Pro: Standard SQL tooling works without any extensions
- Con: Schema migrations required for new dimensions or driver types
- Con: Higher table count increases join complexity for some queries
- Con: Less flexible for multi-jurisdiction variations in chart of accounts structure
- Con: Junction tables for many-to-many relationships add write overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| US GAAP / IFRS | Chart of accounts hierarchy follows GAAP account classification (Assets, Liabilities, Equity, Revenue, Expenses) with IFRS mapping table |
| XBRL 2026 Taxonomy | `xbrl_element` table maps each account to XBRL taxonomy elements for regulatory export |
| ISO 8601 | All period definitions use ISO 8601 duration notation (P1M, P3M, P1Y); timestamps are TIMESTAMPTZ |
| ISO 4217 | Currency codes stored as ISO 4217 three-letter codes with exchange rate tables |
| ISO 3166 | Jurisdiction/country codes for multi-entity consolidation |
| OpenAPI 3.1 | Schema designed for direct mapping to OpenAPI resource definitions |
| OAuth 2.0 / OIDC | User and tenant tables support SSO integration patterns |
| SCIM 2.0 | User provisioning fields align with SCIM schema attributes |

---

## Tenant & Identity Management

```sql
-- =============================================
-- TENANT & IDENTITY
-- =============================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,          -- URL-safe identifier
    plan_tier       TEXT NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    settings        JSONB NOT NULL DEFAULT '{}',   -- tenant-level config (fiscal year start, etc.)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    scim_external_id TEXT,                         -- SCIM 2.0 externalId for provisioning
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,                 -- budget_owner, fpa_analyst, cfo, viewer
    permissions     TEXT[] NOT NULL DEFAULT '{}',  -- array of permission strings
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, name)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES "user"(id),
    role_id         UUID NOT NULL REFERENCES role(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id)
);

CREATE INDEX idx_user_tenant ON "user"(tenant_id);
CREATE INDEX idx_role_tenant ON role(tenant_id);
```

## Organisational Structure

```sql
-- =============================================
-- ORGANISATIONAL HIERARCHY
-- =============================================

CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES legal_entity(id),  -- self-referential hierarchy
    name            TEXT NOT NULL,
    code            TEXT NOT NULL,                      -- short code (e.g., "US-HQ", "UK-SUB")
    country_code    CHAR(2) NOT NULL,                   -- ISO 3166-1 alpha-2
    functional_currency CHAR(3) NOT NULL,               -- ISO 4217
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE cost_centre (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    parent_id       UUID REFERENCES cost_centre(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    owner_user_id   UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE department (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES department(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE INDEX idx_entity_tenant ON legal_entity(tenant_id);
CREATE INDEX idx_entity_parent ON legal_entity(parent_id);
CREATE INDEX idx_cc_tenant ON cost_centre(tenant_id);
CREATE INDEX idx_cc_entity ON cost_centre(entity_id);
CREATE INDEX idx_dept_tenant ON department(tenant_id);
```

## Chart of Accounts & Dimensions

```sql
-- =============================================
-- CHART OF ACCOUNTS
-- =============================================

CREATE TYPE account_type AS ENUM (
    'asset', 'liability', 'equity', 'revenue', 'expense', 'gain', 'loss'
);

CREATE TYPE account_balance_type AS ENUM ('debit', 'credit');

CREATE TABLE account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES account(id),
    code            TEXT NOT NULL,                      -- e.g., "4100", "5200.10"
    name            TEXT NOT NULL,
    account_type    account_type NOT NULL,
    balance_type    account_balance_type NOT NULL,
    is_header       BOOLEAN NOT NULL DEFAULT false,     -- rollup/summary account
    is_active       BOOLEAN NOT NULL DEFAULT true,
    display_order   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

-- GAAP-to-IFRS account mapping for dual-standard reporting
CREATE TABLE account_mapping (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    source_account_id UUID NOT NULL REFERENCES account(id),
    target_standard TEXT NOT NULL CHECK (target_standard IN ('GAAP', 'IFRS')),
    target_code     TEXT NOT NULL,
    target_name     TEXT NOT NULL,
    mapping_notes   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, source_account_id, target_standard)
);

-- XBRL taxonomy element mapping
CREATE TABLE xbrl_element (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    taxonomy_version TEXT NOT NULL,                     -- e.g., "2026-US-GAAP"
    element_name    TEXT NOT NULL,                      -- e.g., "us-gaap:Revenues"
    element_label   TEXT NOT NULL,
    period_type     TEXT NOT NULL CHECK (period_type IN ('instant', 'duration')),
    balance_type    TEXT CHECK (balance_type IN ('debit', 'credit')),
    data_type       TEXT NOT NULL,                      -- monetaryItemType, stringItemType, etc.
    UNIQUE(taxonomy_version, element_name)
);

CREATE TABLE account_xbrl_mapping (
    account_id      UUID NOT NULL REFERENCES account(id),
    xbrl_element_id UUID NOT NULL REFERENCES xbrl_element(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (account_id, xbrl_element_id)
);

-- Generic dimension for custom segmentation (product line, region, project, etc.)
CREATE TABLE dimension (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,                      -- e.g., "Product Line", "Region", "Project"
    code            TEXT NOT NULL,
    is_required     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE dimension_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dimension_id    UUID NOT NULL REFERENCES dimension(id),
    parent_id       UUID REFERENCES dimension_member(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    display_order   INTEGER NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(dimension_id, code)
);

CREATE INDEX idx_account_tenant ON account(tenant_id);
CREATE INDEX idx_account_parent ON account(parent_id);
CREATE INDEX idx_account_type ON account(tenant_id, account_type);
CREATE INDEX idx_dim_tenant ON dimension(tenant_id);
CREATE INDEX idx_dim_member_dim ON dimension_member(dimension_id);
CREATE INDEX idx_dim_member_parent ON dimension_member(parent_id);
```

## Time Periods

```sql
-- =============================================
-- TIME PERIODS & FISCAL CALENDAR
-- =============================================

CREATE TYPE period_granularity AS ENUM ('month', 'quarter', 'half_year', 'year');

CREATE TABLE fiscal_calendar (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    fiscal_year     INTEGER NOT NULL,
    period_key      TEXT NOT NULL,                      -- e.g., "2026-M01", "2026-Q1", "2026-H1", "2026"
    granularity     period_granularity NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    iso_duration    TEXT NOT NULL,                      -- ISO 8601: P1M, P3M, P6M, P1Y
    parent_period_id UUID REFERENCES fiscal_calendar(id), -- quarter -> year rollup
    display_order   INTEGER NOT NULL,
    UNIQUE(tenant_id, period_key)
);

CREATE INDEX idx_fiscal_tenant_year ON fiscal_calendar(tenant_id, fiscal_year);
CREATE INDEX idx_fiscal_granularity ON fiscal_calendar(tenant_id, granularity);
CREATE INDEX idx_fiscal_dates ON fiscal_calendar(start_date, end_date);
```

## Scenarios & Versions

```sql
-- =============================================
-- SCENARIOS & PLAN VERSIONS
-- =============================================

CREATE TYPE scenario_status AS ENUM ('draft', 'submitted', 'approved', 'locked', 'archived');

CREATE TABLE scenario (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,                      -- "Budget 2026", "Reforecast Q2", "Best Case"
    description     TEXT,
    scenario_type   TEXT NOT NULL CHECK (scenario_type IN ('budget', 'forecast', 'actual', 'what_if')),
    base_scenario_id UUID REFERENCES scenario(id),      -- branched from
    fiscal_year     INTEGER NOT NULL,
    status          scenario_status NOT NULL DEFAULT 'draft',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    approved_by     UUID REFERENCES "user"(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, name, fiscal_year)
);

-- Approval workflow for budget cycles
CREATE TABLE approval_workflow (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    step_order      INTEGER NOT NULL,
    approver_id     UUID NOT NULL REFERENCES "user"(id),
    status          TEXT NOT NULL CHECK (status IN ('pending', 'approved', 'rejected', 'skipped')),
    comment         TEXT,
    acted_at        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scenario_tenant ON scenario(tenant_id);
CREATE INDEX idx_scenario_type ON scenario(tenant_id, scenario_type);
CREATE INDEX idx_scenario_year ON scenario(tenant_id, fiscal_year);
CREATE INDEX idx_approval_scenario ON approval_workflow(scenario_id);
```

## Financial Data (Plan & Actuals)

```sql
-- =============================================
-- FINANCIAL LINE ITEMS (PLAN & ACTUALS)
-- =============================================

CREATE TABLE financial_line_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    cost_centre_id  UUID REFERENCES cost_centre(id),
    department_id   UUID REFERENCES department(id),
    amount          NUMERIC(20, 4) NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL,                   -- ISO 4217
    amount_reporting NUMERIC(20, 4),                    -- translated to reporting currency
    exchange_rate   NUMERIC(18, 8),                     -- rate used for translation
    notes           TEXT,
    last_modified_by UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, scenario_id, entity_id, account_id, period_id,
           cost_centre_id, department_id)
);

-- Dimension tagging for line items (supports arbitrary custom dimensions)
CREATE TABLE line_item_dimension (
    line_item_id    UUID NOT NULL REFERENCES financial_line_item(id) ON DELETE CASCADE,
    dimension_id    UUID NOT NULL REFERENCES dimension(id),
    member_id       UUID NOT NULL REFERENCES dimension_member(id),
    PRIMARY KEY (line_item_id, dimension_id)
);

CREATE INDEX idx_fli_scenario ON financial_line_item(scenario_id);
CREATE INDEX idx_fli_entity ON financial_line_item(entity_id);
CREATE INDEX idx_fli_account ON financial_line_item(account_id);
CREATE INDEX idx_fli_period ON financial_line_item(period_id);
CREATE INDEX idx_fli_tenant_scenario_period ON financial_line_item(tenant_id, scenario_id, period_id);
CREATE INDEX idx_fli_lookup ON financial_line_item(tenant_id, scenario_id, entity_id, account_id, period_id);
CREATE INDEX idx_lid_line_item ON line_item_dimension(line_item_id);
```

## Driver-Based Modelling

```sql
-- =============================================
-- DRIVER-BASED MODELLING
-- =============================================

CREATE TYPE driver_data_type AS ENUM ('numeric', 'percentage', 'currency', 'integer', 'boolean');

CREATE TABLE driver_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,                      -- e.g., "headcount", "avg_deal_size", "churn_rate"
    name            TEXT NOT NULL,
    description     TEXT,
    data_type       driver_data_type NOT NULL,
    unit            TEXT,                               -- e.g., "people", "USD", "%"
    category        TEXT,                               -- e.g., "revenue", "cost", "operational"
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

-- Links a driver to the account(s) it affects
CREATE TABLE driver_account_link (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    driver_id       UUID NOT NULL REFERENCES driver_definition(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    formula         TEXT NOT NULL,                      -- e.g., "headcount * avg_salary * (1 + benefit_rate)"
    link_type       TEXT NOT NULL CHECK (link_type IN ('multiply', 'add', 'formula')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(driver_id, account_id)
);

-- Actual driver values per scenario/entity/period
CREATE TABLE driver_value (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    driver_id       UUID NOT NULL REFERENCES driver_definition(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    cost_centre_id  UUID REFERENCES cost_centre(id),
    value           NUMERIC(20, 6) NOT NULL,
    source          TEXT CHECK (source IN ('manual', 'imported', 'calculated', 'ai_suggested')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, driver_id, scenario_id, entity_id, period_id, cost_centre_id)
);

-- Formula dependency graph (DAG) for calculation ordering
CREATE TABLE formula_dependency (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    source_driver_id UUID REFERENCES driver_definition(id),
    source_account_id UUID REFERENCES account(id),
    target_driver_id UUID REFERENCES driver_definition(id),
    target_account_id UUID REFERENCES account(id),
    dependency_order INTEGER NOT NULL,                  -- topological sort order
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (
        (source_driver_id IS NOT NULL OR source_account_id IS NOT NULL) AND
        (target_driver_id IS NOT NULL OR target_account_id IS NOT NULL)
    )
);

CREATE INDEX idx_driver_tenant ON driver_definition(tenant_id);
CREATE INDEX idx_driver_value_lookup ON driver_value(tenant_id, driver_id, scenario_id, period_id);
CREATE INDEX idx_formula_dep_source ON formula_dependency(source_driver_id);
CREATE INDEX idx_formula_dep_target ON formula_dependency(target_driver_id);
```

## Workforce Planning

```sql
-- =============================================
-- WORKFORCE & HEADCOUNT PLANNING
-- =============================================

CREATE TABLE compensation_band (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    band_code       TEXT NOT NULL,                      -- e.g., "L3", "L4", "L5"
    title           TEXT NOT NULL,
    base_salary_min NUMERIC(12, 2),
    base_salary_max NUMERIC(12, 2),
    currency        CHAR(3) NOT NULL,
    benefit_rate    NUMERIC(6, 4) NOT NULL DEFAULT 0.25, -- as decimal (25% = 0.25)
    tax_rate        NUMERIC(6, 4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, band_code)
);

CREATE TABLE headcount_plan (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    department_id   UUID NOT NULL REFERENCES department(id),
    cost_centre_id  UUID REFERENCES cost_centre(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    band_id         UUID NOT NULL REFERENCES compensation_band(id),
    role_title      TEXT NOT NULL,                      -- e.g., "Software Engineer", "Product Manager"
    headcount       INTEGER NOT NULL DEFAULT 1,
    base_salary     NUMERIC(12, 2) NOT NULL,
    total_cost      NUMERIC(12, 2) NOT NULL,           -- base + benefits + taxes
    start_date      DATE,
    is_backfill     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hc_scenario ON headcount_plan(scenario_id);
CREATE INDEX idx_hc_entity_dept ON headcount_plan(entity_id, department_id);
CREATE INDEX idx_hc_period ON headcount_plan(period_id);
```

## Consolidation

```sql
-- =============================================
-- CONSOLIDATION & CURRENCY
-- =============================================

CREATE TABLE exchange_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    from_currency   CHAR(3) NOT NULL,                   -- ISO 4217
    to_currency     CHAR(3) NOT NULL,                   -- ISO 4217
    rate_date       DATE NOT NULL,
    rate_type       TEXT NOT NULL CHECK (rate_type IN ('spot', 'average', 'historical')),
    rate            NUMERIC(18, 8) NOT NULL,
    source          TEXT,                               -- e.g., "ECB", "manual"
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, from_currency, to_currency, rate_date, rate_type)
);

CREATE TABLE intercompany_elimination (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    source_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    target_entity_id UUID NOT NULL REFERENCES legal_entity(id),
    account_id      UUID NOT NULL REFERENCES account(id),
    amount          NUMERIC(20, 4) NOT NULL,
    elimination_type TEXT NOT NULL CHECK (elimination_type IN (
        'intercompany_revenue', 'intercompany_expense',
        'intercompany_receivable', 'intercompany_payable',
        'intercompany_investment', 'intercompany_equity'
    )),
    is_auto_matched BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Cumulative Translation Adjustment (CTA) tracking
CREATE TABLE translation_adjustment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    cta_amount      NUMERIC(20, 4) NOT NULL,
    reporting_currency CHAR(3) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fx_lookup ON exchange_rate(tenant_id, from_currency, to_currency, rate_date);
CREATE INDEX idx_elim_scenario ON intercompany_elimination(scenario_id, period_id);
CREATE INDEX idx_cta_entity ON translation_adjustment(entity_id, period_id);
```

## ERP Integration & Actuals

```sql
-- =============================================
-- INTEGRATION & ACTUALS LOADING
-- =============================================

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL CHECK (source_type IN (
        'quickbooks', 'xero', 'netsuite', 'sage', 'dynamics365',
        'csv_upload', 'api', 'manual'
    )),
    connection_config JSONB NOT NULL DEFAULT '{}',       -- encrypted connection details
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT CHECK (sync_status IN ('idle', 'syncing', 'success', 'error')),
    sync_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE actuals_import (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    data_source_id  UUID NOT NULL REFERENCES data_source(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),  -- the "Actuals" scenario
    import_date     TIMESTAMPTZ NOT NULL DEFAULT now(),
    row_count       INTEGER NOT NULL DEFAULT 0,
    status          TEXT NOT NULL CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
    error_log       TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ds_tenant ON data_source(tenant_id);
CREATE INDEX idx_import_source ON actuals_import(data_source_id);
```

## SaaS Metrics Module

```sql
-- =============================================
-- SAAS METRICS (OPTIONAL MODULE)
-- =============================================

CREATE TABLE subscription (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     TEXT NOT NULL,                      -- external customer identifier
    customer_name   TEXT NOT NULL,
    plan_name       TEXT NOT NULL,
    mrr             NUMERIC(14, 2) NOT NULL,            -- current MRR
    arr             NUMERIC(14, 2) GENERATED ALWAYS AS (mrr * 12) STORED,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    start_date      DATE NOT NULL,
    end_date        DATE,
    status          TEXT NOT NULL CHECK (status IN ('active', 'churned', 'paused', 'trial')),
    cohort_month    TEXT NOT NULL,                      -- e.g., "2025-06" (signup month)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE mrr_movement (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    subscription_id UUID NOT NULL REFERENCES subscription(id),
    period_key      TEXT NOT NULL,                      -- e.g., "2026-03"
    movement_type   TEXT NOT NULL CHECK (movement_type IN (
        'new', 'expansion', 'contraction', 'churn', 'reactivation'
    )),
    amount          NUMERIC(14, 2) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE saas_metric_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_key      TEXT NOT NULL,
    total_mrr       NUMERIC(14, 2) NOT NULL,
    total_arr       NUMERIC(14, 2) NOT NULL,
    new_mrr         NUMERIC(14, 2) NOT NULL DEFAULT 0,
    expansion_mrr   NUMERIC(14, 2) NOT NULL DEFAULT 0,
    contraction_mrr NUMERIC(14, 2) NOT NULL DEFAULT 0,
    churned_mrr     NUMERIC(14, 2) NOT NULL DEFAULT 0,
    net_new_mrr     NUMERIC(14, 2) NOT NULL DEFAULT 0,
    customer_count  INTEGER NOT NULL DEFAULT 0,
    logo_churn_rate NUMERIC(8, 6),                     -- as decimal
    revenue_churn_rate NUMERIC(8, 6),
    nrr             NUMERIC(8, 4),                     -- net revenue retention as decimal (1.10 = 110%)
    cac             NUMERIC(14, 2),
    ltv             NUMERIC(14, 2),
    ltv_cac_ratio   NUMERIC(8, 4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, period_key)
);

CREATE INDEX idx_sub_tenant ON subscription(tenant_id);
CREATE INDEX idx_sub_cohort ON subscription(tenant_id, cohort_month);
CREATE INDEX idx_mrr_movement_period ON mrr_movement(tenant_id, period_key);
CREATE INDEX idx_saas_snapshot ON saas_metric_snapshot(tenant_id, period_key);
```

## Audit Trail

```sql
-- =============================================
-- AUDIT TRAIL
-- =============================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    user_id         UUID REFERENCES "user"(id),
    action          TEXT NOT NULL,                      -- 'create', 'update', 'delete', 'approve', 'import'
    entity_type     TEXT NOT NULL,                      -- 'financial_line_item', 'driver_value', 'scenario', etc.
    entity_id       UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id, created_at DESC);
```

## Example Queries

```sql
-- P&L for a scenario, entity, and fiscal year (monthly breakdown)
SELECT
    a.code AS account_code,
    a.name AS account_name,
    fc.period_key,
    SUM(fli.amount) AS amount
FROM financial_line_item fli
JOIN account a ON a.id = fli.account_id
JOIN fiscal_calendar fc ON fc.id = fli.period_id
WHERE fli.tenant_id = :tenant_id
  AND fli.scenario_id = :scenario_id
  AND fli.entity_id = :entity_id
  AND fc.fiscal_year = 2026
  AND fc.granularity = 'month'
  AND a.account_type IN ('revenue', 'expense')
GROUP BY a.code, a.name, fc.period_key, fc.display_order
ORDER BY a.display_order, fc.display_order;

-- Variance: Budget vs Actuals
SELECT
    a.code,
    a.name,
    fc.period_key,
    budget.amount AS budget_amount,
    actuals.amount AS actual_amount,
    (actuals.amount - budget.amount) AS variance,
    CASE WHEN budget.amount != 0
         THEN ((actuals.amount - budget.amount) / budget.amount * 100)
         ELSE NULL END AS variance_pct
FROM account a
CROSS JOIN fiscal_calendar fc
LEFT JOIN financial_line_item budget
    ON budget.account_id = a.id AND budget.period_id = fc.id
    AND budget.scenario_id = :budget_scenario_id
LEFT JOIN financial_line_item actuals
    ON actuals.account_id = a.id AND actuals.period_id = fc.id
    AND actuals.scenario_id = :actuals_scenario_id
WHERE a.tenant_id = :tenant_id
  AND fc.fiscal_year = 2026
  AND fc.granularity = 'month'
ORDER BY a.display_order, fc.display_order;

-- Recursive CTE: Account hierarchy rollup
WITH RECURSIVE account_tree AS (
    SELECT id, parent_id, code, name, 0 AS depth
    FROM account
    WHERE tenant_id = :tenant_id AND parent_id IS NULL
    UNION ALL
    SELECT a.id, a.parent_id, a.code, a.name, at.depth + 1
    FROM account a
    JOIN account_tree at ON a.parent_id = at.id
)
SELECT * FROM account_tree ORDER BY depth, code;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Identity | 4 | tenant, user, role, user_role |
| Organisation | 3 | legal_entity, cost_centre, department |
| Chart of Accounts & Dimensions | 6 | account, account_mapping, xbrl_element, account_xbrl_mapping, dimension, dimension_member |
| Time Periods | 1 | fiscal_calendar |
| Scenarios & Workflow | 2 | scenario, approval_workflow |
| Financial Data | 2 | financial_line_item, line_item_dimension |
| Driver Modelling | 4 | driver_definition, driver_account_link, driver_value, formula_dependency |
| Workforce Planning | 2 | compensation_band, headcount_plan |
| Consolidation & FX | 3 | exchange_rate, intercompany_elimination, translation_adjustment |
| Integration | 2 | data_source, actuals_import |
| SaaS Metrics | 3 | subscription, mrr_movement, saas_metric_snapshot |
| Audit | 1 | audit_log |
| **Total** | **33** | |

---

## Key Design Decisions

1. **Separate tables for every dimension** rather than EAV or JSONB -- ensures referential integrity and enables type-safe queries without JSON path expressions.

2. **Self-referential hierarchies** (account.parent_id, legal_entity.parent_id, cost_centre.parent_id) using adjacency list pattern -- simplest to maintain and works well with PostgreSQL recursive CTEs for rollup queries.

3. **Financial line items as intersection table** -- the `financial_line_item` table acts as the central fact table intersecting scenario, entity, account, period, cost centre, and department. The UNIQUE constraint prevents duplicate entries.

4. **Custom dimensions via junction table** -- the `line_item_dimension` table allows arbitrary custom dimensions without schema changes, while keeping the core dimensions (entity, account, period, cost centre) as direct foreign keys for query performance.

5. **Explicit formula dependency graph** -- the `formula_dependency` table stores DAG edges for the calculation engine, enabling topological sort for correct evaluation order without runtime dependency discovery.

6. **XBRL as reference data** -- XBRL taxonomy elements are stored as a separate reference table with a many-to-many mapping to accounts, supporting taxonomy version upgrades without schema changes.

7. **SaaS metrics as optional module** -- the subscription, MRR movement, and snapshot tables are independent of the core planning schema, allowing deployment without them for non-SaaS companies.

8. **Audit trail via JSONB snapshots** -- while the rest of the schema avoids JSONB, the audit log uses JSONB for old/new value snapshots since audit data is write-once/read-rarely and the schema of audited entities varies.

9. **ISO standards throughout** -- ISO 4217 for currencies, ISO 3166 for countries, ISO 8601 for period durations, ensuring interoperability with external systems.

10. **Multi-tenant via tenant_id column** -- every business table includes a tenant_id foreign key, supporting PostgreSQL Row-Level Security policies for data isolation without schema-per-tenant complexity.
