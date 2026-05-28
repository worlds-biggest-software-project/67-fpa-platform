# Data Model Suggestion 4: OLAP-Native Star Schema with Columnar Analytics

> Project: FP&A Platform · Created: 2026-05-12

## Philosophy

This model is designed around the fundamental insight that FP&A is, at its core, an OLAP problem. Financial planning is multidimensional analysis: every number exists at the intersection of Account x Entity x Period x Scenario x Cost Centre x Department (and potentially more dimensions). The star schema makes this explicit: a central fact table holds the numeric measures (amounts, quantities, rates), surrounded by dimension tables that provide the slicing and dicing axes.

This approach directly mirrors how the most successful FP&A engines work internally. Anaplan's Hyperblock is a proprietary in-memory OLAP cube. Cube.dev exposes a star-schema semantic layer with MDX support. The traditional data warehousing world (Kimball methodology) has solved the multidimensional financial reporting problem with star and snowflake schemas for decades. By aligning the operational database with the analytical access pattern, we eliminate the ETL gap between where data is written and where it is queried.

The model is further optimised by pairing PostgreSQL (for OLTP operations: user management, workflow, CRUD on dimension members) with DuckDB or a columnar extension (pg_analytics / pg_mooncake) for analytical queries. Fact tables are partitioned by fiscal year and scenario, enabling fast range scans and aggregations. The star schema supports MDX-compatible query patterns for Excel PivotTable integration and DAX-compatible expressions for Power BI connectivity.

**Best for:** Platforms where multidimensional analysis is the primary access pattern, teams that need Excel PivotTable / Power BI integration via MDX or DAX, deployments that process millions of cells across many dimension combinations, and organisations that want to leverage existing OLAP tooling and BI infrastructure.

**Trade-offs:**
- Pro: Query patterns align perfectly with FP&A use cases (slice, dice, drill-down, roll-up, pivot)
- Pro: Pre-aggregation at multiple granularities provides sub-second dashboard response times
- Pro: Natural MDX/DAX compatibility for Excel and Power BI integration
- Pro: Columnar storage (DuckDB/pg_analytics) provides 10-100x compression and query speedup for analytical workloads
- Pro: Kimball-style slowly changing dimensions handle temporal queries cleanly
- Con: Star schema denormalization means some data redundancy in dimension tables
- Con: Write-heavy operations (bulk actuals import) need batch loading patterns
- Con: More complex infrastructure if pairing PostgreSQL + DuckDB
- Con: Pre-aggregation tables require maintenance (refresh on data change)
- Con: Less natural for transactional workflows (approvals, user management) than normalised OLTP

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| US GAAP / IFRS | Account dimension includes GAAP/IFRS classification attributes; conformed dimension enables dual-standard reporting |
| XBRL 2026 Taxonomy | Account dimension carries XBRL element mapping as SCD Type 2 attribute; taxonomy version tracked |
| ISO 8601 | Time dimension uses ISO 8601 period keys and duration notation |
| ISO 4217 | Currency dimension follows ISO 4217; exchange rate fact table enables multi-currency aggregation |
| ISO 3166 | Entity/geography dimension uses ISO 3166 codes |
| MDX | Star schema directly supports MDX query patterns; dimension hierarchies map to MDX levels |
| DAX | Fact/dimension structure compatible with DAX measure definitions in Power BI |
| OLAP (Kimball) | Follows Kimball dimensional modeling methodology with conformed dimensions |

---

## Dimension Tables

```sql
-- =============================================
-- DIMENSION: TENANT (conformed)
-- =============================================

CREATE TABLE dim_tenant (
    tenant_key      SERIAL PRIMARY KEY,                -- surrogate key for joins
    tenant_id       UUID NOT NULL UNIQUE,              -- natural/business key
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    plan_tier       TEXT NOT NULL,
    reporting_currency CHAR(3) NOT NULL,
    fiscal_year_start_month INTEGER NOT NULL DEFAULT 1,
    -- SCD Type 1: overwritten on change
    effective_from  TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_current      BOOLEAN NOT NULL DEFAULT true
);

-- =============================================
-- DIMENSION: TIME (conformed, pre-populated)
-- =============================================

CREATE TABLE dim_time (
    time_key        SERIAL PRIMARY KEY,
    period_key      TEXT NOT NULL,                      -- "2026-M01", "2026-Q1", "2026-H1", "2026"
    calendar_date   DATE,                              -- NULL for non-daily granularity
    fiscal_year     INTEGER NOT NULL,
    fiscal_quarter  INTEGER,                           -- 1-4
    fiscal_month    INTEGER,                           -- 1-12
    fiscal_half     INTEGER,                           -- 1-2
    granularity     TEXT NOT NULL,                      -- 'day', 'week', 'month', 'quarter', 'half_year', 'year'
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    iso_duration    TEXT NOT NULL,                      -- P1D, P1W, P1M, P3M, P6M, P1Y
    is_ytd          BOOLEAN NOT NULL DEFAULT false,
    quarter_label   TEXT,                              -- "Q1 2026"
    month_label     TEXT,                              -- "Jan 2026"
    year_label      TEXT,                              -- "FY 2026"
    -- Hierarchy for drill-down: Day -> Week -> Month -> Quarter -> Half -> Year
    parent_month_key INTEGER REFERENCES dim_time(time_key),
    parent_quarter_key INTEGER REFERENCES dim_time(time_key),
    parent_year_key INTEGER REFERENCES dim_time(time_key),
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key)
);

CREATE UNIQUE INDEX idx_dim_time_key ON dim_time(tenant_key, period_key);
CREATE INDEX idx_dim_time_year ON dim_time(tenant_key, fiscal_year);
CREATE INDEX idx_dim_time_grain ON dim_time(tenant_key, granularity);

-- =============================================
-- DIMENSION: ACCOUNT (conformed, SCD Type 2)
-- =============================================

CREATE TABLE dim_account (
    account_key     SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    account_id      UUID NOT NULL,                     -- natural key
    account_code    TEXT NOT NULL,
    account_name    TEXT NOT NULL,
    account_type    TEXT NOT NULL,                      -- asset, liability, equity, revenue, expense
    balance_type    TEXT NOT NULL,                      -- debit, credit
    is_header       BOOLEAN NOT NULL DEFAULT false,
    -- Hierarchy levels for drill-down
    level_1_code    TEXT,                              -- top-level grouping (e.g., "4000 Revenue")
    level_1_name    TEXT,
    level_2_code    TEXT,                              -- sub-grouping (e.g., "4100 Product Revenue")
    level_2_name    TEXT,
    level_3_code    TEXT,                              -- detail (e.g., "4110 SaaS Revenue")
    level_3_name    TEXT,
    -- Financial statement classification
    statement       TEXT NOT NULL,                      -- income_statement, balance_sheet, cash_flow
    cash_flow_class TEXT,                              -- operating, investing, financing
    -- Standards mapping
    gaap_classification TEXT,                          -- ASC codification reference
    ifrs_classification TEXT,                          -- IAS/IFRS reference
    xbrl_element    TEXT,                              -- e.g., "us-gaap:Revenues"
    xbrl_taxonomy   TEXT,                              -- e.g., "2026-US-GAAP"
    -- SCD Type 2 tracking
    effective_from  DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_to    DATE DEFAULT '9999-12-31',
    is_current      BOOLEAN NOT NULL DEFAULT true,
    display_order   INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_dim_acct_tenant ON dim_account(tenant_key);
CREATE INDEX idx_dim_acct_type ON dim_account(tenant_key, account_type);
CREATE INDEX idx_dim_acct_current ON dim_account(tenant_key, is_current) WHERE is_current = true;
CREATE INDEX idx_dim_acct_code ON dim_account(tenant_key, account_code);

-- =============================================
-- DIMENSION: ENTITY (conformed, SCD Type 2)
-- =============================================

CREATE TABLE dim_entity (
    entity_key      SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    entity_id       UUID NOT NULL,
    entity_code     TEXT NOT NULL,
    entity_name     TEXT NOT NULL,
    country_code    CHAR(2) NOT NULL,                  -- ISO 3166
    country_name    TEXT NOT NULL,
    region          TEXT,                              -- e.g., "North America", "EMEA", "APAC"
    functional_currency CHAR(3) NOT NULL,              -- ISO 4217
    consolidation_method TEXT NOT NULL DEFAULT 'full', -- full, equity, proportional
    parent_entity_code TEXT,
    -- Hierarchy for drill-down
    level_1_name    TEXT,                              -- group/holding level
    level_2_name    TEXT,                              -- region level
    level_3_name    TEXT,                              -- entity level
    -- SCD Type 2
    effective_from  DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_to    DATE DEFAULT '9999-12-31',
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_dim_entity_tenant ON dim_entity(tenant_key);
CREATE INDEX idx_dim_entity_current ON dim_entity(tenant_key, is_current) WHERE is_current = true;

-- =============================================
-- DIMENSION: SCENARIO
-- =============================================

CREATE TABLE dim_scenario (
    scenario_key    SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    scenario_id     UUID NOT NULL,
    scenario_name   TEXT NOT NULL,
    scenario_type   TEXT NOT NULL,                      -- budget, forecast, actual, what_if
    fiscal_year     INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
    base_scenario_id UUID,
    created_by_name TEXT,
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_dim_scenario_tenant ON dim_scenario(tenant_key);
CREATE INDEX idx_dim_scenario_type ON dim_scenario(tenant_key, scenario_type);

-- =============================================
-- DIMENSION: COST CENTRE
-- =============================================

CREATE TABLE dim_cost_centre (
    cost_centre_key SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    cost_centre_id  UUID,
    cost_centre_code TEXT NOT NULL,
    cost_centre_name TEXT NOT NULL,
    entity_code     TEXT,
    owner_name      TEXT,
    -- Hierarchy
    level_1_code    TEXT,
    level_1_name    TEXT,
    level_2_code    TEXT,
    level_2_name    TEXT,
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_dim_cc_tenant ON dim_cost_centre(tenant_key);

-- =============================================
-- DIMENSION: DEPARTMENT
-- =============================================

CREATE TABLE dim_department (
    department_key  SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    department_id   UUID,
    department_code TEXT NOT NULL,
    department_name TEXT NOT NULL,
    -- Hierarchy
    parent_code     TEXT,
    level_1_name    TEXT,
    level_2_name    TEXT,
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_dim_dept_tenant ON dim_department(tenant_key);

-- =============================================
-- DIMENSION: CURRENCY
-- =============================================

CREATE TABLE dim_currency (
    currency_key    SERIAL PRIMARY KEY,
    currency_code   CHAR(3) NOT NULL UNIQUE,           -- ISO 4217
    currency_name   TEXT NOT NULL,
    decimal_places  INTEGER NOT NULL DEFAULT 2,
    symbol          TEXT
);

-- Pre-populate with common currencies
INSERT INTO dim_currency (currency_code, currency_name, decimal_places, symbol) VALUES
    ('USD', 'US Dollar', 2, '$'),
    ('EUR', 'Euro', 2, '€'),
    ('GBP', 'British Pound', 2, '£'),
    ('JPY', 'Japanese Yen', 0, '¥'),
    ('CAD', 'Canadian Dollar', 2, 'C$'),
    ('AUD', 'Australian Dollar', 2, 'A$'),
    ('CHF', 'Swiss Franc', 2, 'CHF'),
    ('CNY', 'Chinese Yuan', 2, '¥'),
    ('INR', 'Indian Rupee', 2, '₹'),
    ('SGD', 'Singapore Dollar', 2, 'S$');

-- =============================================
-- DIMENSION: DRIVER
-- =============================================

CREATE TABLE dim_driver (
    driver_key      SERIAL PRIMARY KEY,
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    driver_id       UUID NOT NULL,
    driver_code     TEXT NOT NULL,
    driver_name     TEXT NOT NULL,
    data_type       TEXT NOT NULL,                      -- numeric, percentage, currency, integer
    unit            TEXT,
    category        TEXT,                              -- revenue, cost, operational
    linked_accounts TEXT[],                            -- array of account codes this driver affects
    is_current      BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_dim_driver_tenant ON dim_driver(tenant_key);
```

## Fact Tables

```sql
-- =============================================
-- FACT: FINANCIAL PLAN/ACTUALS (grain: one row per account/entity/period/scenario/CC/dept)
-- =============================================

CREATE TABLE fact_financial (
    -- Dimension foreign keys (surrogate keys for star-join performance)
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    time_key        INTEGER NOT NULL REFERENCES dim_time(time_key),
    account_key     INTEGER NOT NULL REFERENCES dim_account(account_key),
    entity_key      INTEGER NOT NULL REFERENCES dim_entity(entity_key),
    scenario_key    INTEGER NOT NULL REFERENCES dim_scenario(scenario_key),
    cost_centre_key INTEGER REFERENCES dim_cost_centre(cost_centre_key),
    department_key  INTEGER REFERENCES dim_department(department_key),
    currency_key    INTEGER NOT NULL REFERENCES dim_currency(currency_key),

    -- Measures
    amount_local    NUMERIC(20, 4) NOT NULL DEFAULT 0,  -- in functional/local currency
    amount_reporting NUMERIC(20, 4),                    -- translated to reporting currency
    exchange_rate_used NUMERIC(18, 8),

    -- Metadata
    source          TEXT DEFAULT 'manual',              -- manual, imported, calculated
    last_modified_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Composite primary key on all dimensions
    PRIMARY KEY (tenant_key, time_key, account_key, entity_key, scenario_key,
                 COALESCE(cost_centre_key, 0), COALESCE(department_key, 0))
);

-- Partitioning by tenant and fiscal year for large deployments
-- CREATE TABLE fact_financial PARTITION BY LIST (tenant_key);

-- Indexes optimised for common OLAP access patterns
CREATE INDEX idx_ff_scenario ON fact_financial(scenario_key);
CREATE INDEX idx_ff_account ON fact_financial(account_key);
CREATE INDEX idx_ff_time ON fact_financial(time_key);
CREATE INDEX idx_ff_entity ON fact_financial(entity_key);
CREATE INDEX idx_ff_tenant_time ON fact_financial(tenant_key, time_key);

-- =============================================
-- FACT: DRIVER VALUES (grain: one row per driver/entity/period/scenario)
-- =============================================

CREATE TABLE fact_driver (
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    time_key        INTEGER NOT NULL REFERENCES dim_time(time_key),
    driver_key      INTEGER NOT NULL REFERENCES dim_driver(driver_key),
    entity_key      INTEGER NOT NULL REFERENCES dim_entity(entity_key),
    scenario_key    INTEGER NOT NULL REFERENCES dim_scenario(scenario_key),
    cost_centre_key INTEGER REFERENCES dim_cost_centre(cost_centre_key),

    -- Measures
    value           NUMERIC(20, 6) NOT NULL,
    source          TEXT DEFAULT 'manual',

    last_modified_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (tenant_key, time_key, driver_key, entity_key, scenario_key,
                 COALESCE(cost_centre_key, 0))
);

CREATE INDEX idx_fd_driver ON fact_driver(driver_key);
CREATE INDEX idx_fd_scenario ON fact_driver(scenario_key);

-- =============================================
-- FACT: HEADCOUNT (grain: one row per role/entity/period/scenario/department)
-- =============================================

CREATE TABLE fact_headcount (
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    time_key        INTEGER NOT NULL REFERENCES dim_time(time_key),
    entity_key      INTEGER NOT NULL REFERENCES dim_entity(entity_key),
    scenario_key    INTEGER NOT NULL REFERENCES dim_scenario(scenario_key),
    department_key  INTEGER NOT NULL REFERENCES dim_department(department_key),
    cost_centre_key INTEGER REFERENCES dim_cost_centre(cost_centre_key),

    -- Role attributes (degenerate dimensions -- too variable for a separate dim table)
    role_title      TEXT NOT NULL,
    band_code       TEXT NOT NULL,

    -- Measures
    headcount       INTEGER NOT NULL DEFAULT 0,
    base_salary     NUMERIC(12, 2) NOT NULL,
    benefit_cost    NUMERIC(12, 2) NOT NULL DEFAULT 0,
    tax_cost        NUMERIC(12, 2) NOT NULL DEFAULT 0,
    total_cost      NUMERIC(12, 2) NOT NULL,
    currency_key    INTEGER NOT NULL REFERENCES dim_currency(currency_key),

    last_modified_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fhc_scenario ON fact_headcount(scenario_key);
CREATE INDEX idx_fhc_dept ON fact_headcount(department_key);
CREATE INDEX idx_fhc_time ON fact_headcount(time_key);

-- =============================================
-- FACT: EXCHANGE RATES (grain: one row per currency pair/date/type)
-- =============================================

CREATE TABLE fact_exchange_rate (
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    from_currency_key INTEGER NOT NULL REFERENCES dim_currency(currency_key),
    to_currency_key INTEGER NOT NULL REFERENCES dim_currency(currency_key),
    rate_date       DATE NOT NULL,
    rate_type       TEXT NOT NULL,                      -- spot, average, historical
    rate            NUMERIC(18, 8) NOT NULL,
    source          TEXT,
    PRIMARY KEY (tenant_key, from_currency_key, to_currency_key, rate_date, rate_type)
);

-- =============================================
-- FACT: MRR MOVEMENTS (grain: one row per subscription/period/movement_type)
-- =============================================

CREATE TABLE fact_mrr_movement (
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    time_key        INTEGER NOT NULL REFERENCES dim_time(time_key),
    subscription_id UUID NOT NULL,
    customer_name   TEXT NOT NULL,
    cohort_month    TEXT NOT NULL,
    plan_name       TEXT,
    movement_type   TEXT NOT NULL,                      -- new, expansion, contraction, churn, reactivation
    amount          NUMERIC(14, 2) NOT NULL,
    currency_key    INTEGER NOT NULL REFERENCES dim_currency(currency_key),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fmrr_time ON fact_mrr_movement(time_key);
CREATE INDEX idx_fmrr_type ON fact_mrr_movement(tenant_key, movement_type);
CREATE INDEX idx_fmrr_cohort ON fact_mrr_movement(tenant_key, cohort_month);

-- =============================================
-- FACT: INTERCOMPANY ELIMINATIONS
-- =============================================

CREATE TABLE fact_elimination (
    tenant_key      INTEGER NOT NULL REFERENCES dim_tenant(tenant_key),
    time_key        INTEGER NOT NULL REFERENCES dim_time(time_key),
    scenario_key    INTEGER NOT NULL REFERENCES dim_scenario(scenario_key),
    source_entity_key INTEGER NOT NULL REFERENCES dim_entity(entity_key),
    target_entity_key INTEGER NOT NULL REFERENCES dim_entity(entity_key),
    account_key     INTEGER NOT NULL REFERENCES dim_account(account_key),
    elimination_type TEXT NOT NULL,
    amount          NUMERIC(20, 4) NOT NULL,
    currency_key    INTEGER NOT NULL REFERENCES dim_currency(currency_key),
    is_auto_matched BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_felim_scenario ON fact_elimination(scenario_key, time_key);
```

## Pre-Aggregation Tables

```sql
-- =============================================
-- AGGREGATE: QUARTERLY FINANCIAL SUMMARY
-- Pre-computed rollup for dashboard queries
-- =============================================

CREATE TABLE agg_financial_quarterly (
    tenant_key      INTEGER NOT NULL,
    scenario_key    INTEGER NOT NULL,
    entity_key      INTEGER NOT NULL,
    account_key     INTEGER NOT NULL,
    fiscal_year     INTEGER NOT NULL,
    fiscal_quarter  INTEGER NOT NULL,
    amount_local    NUMERIC(20, 4) NOT NULL DEFAULT 0,
    amount_reporting NUMERIC(20, 4),
    refreshed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_key, scenario_key, entity_key, account_key, fiscal_year, fiscal_quarter)
);

-- =============================================
-- AGGREGATE: ANNUAL FINANCIAL SUMMARY
-- =============================================

CREATE TABLE agg_financial_annual (
    tenant_key      INTEGER NOT NULL,
    scenario_key    INTEGER NOT NULL,
    entity_key      INTEGER NOT NULL,
    account_key     INTEGER NOT NULL,
    fiscal_year     INTEGER NOT NULL,
    amount_local    NUMERIC(20, 4) NOT NULL DEFAULT 0,
    amount_reporting NUMERIC(20, 4),
    refreshed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_key, scenario_key, entity_key, account_key, fiscal_year)
);

-- =============================================
-- AGGREGATE: CONSOLIDATED (all entities summed)
-- =============================================

CREATE TABLE agg_consolidated (
    tenant_key      INTEGER NOT NULL,
    scenario_key    INTEGER NOT NULL,
    account_key     INTEGER NOT NULL,
    time_key        INTEGER NOT NULL,
    amount_consolidated NUMERIC(20, 4) NOT NULL DEFAULT 0,
    elimination_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    cta_amount      NUMERIC(20, 4) NOT NULL DEFAULT 0,
    net_amount      NUMERIC(20, 4) NOT NULL DEFAULT 0,
    reporting_currency CHAR(3) NOT NULL,
    refreshed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_key, scenario_key, account_key, time_key)
);

-- =============================================
-- AGGREGATE: VARIANCE (budget vs actuals/forecast pre-computed)
-- =============================================

CREATE TABLE agg_variance (
    tenant_key      INTEGER NOT NULL,
    base_scenario_key INTEGER NOT NULL,                -- typically budget
    compare_scenario_key INTEGER NOT NULL,             -- typically actuals
    account_key     INTEGER NOT NULL,
    entity_key      INTEGER NOT NULL,
    time_key        INTEGER NOT NULL,
    base_amount     NUMERIC(20, 4) NOT NULL DEFAULT 0,
    compare_amount  NUMERIC(20, 4) NOT NULL DEFAULT 0,
    variance_amount NUMERIC(20, 4) NOT NULL DEFAULT 0,
    variance_pct    NUMERIC(10, 4),
    is_favorable    BOOLEAN,                           -- depends on account type
    refreshed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_key, base_scenario_key, compare_scenario_key, account_key, entity_key, time_key)
);

-- =============================================
-- AGGREGATE: SAAS METRICS SNAPSHOT
-- =============================================

CREATE TABLE agg_saas_metrics (
    tenant_key      INTEGER NOT NULL,
    time_key        INTEGER NOT NULL,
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
    revenue_churn_rate NUMERIC(8, 6),
    refreshed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_key, time_key)
);
```

## Operational Tables (OLTP)

```sql
-- =============================================
-- OPERATIONAL: USER MANAGEMENT & WORKFLOWS
-- These are OLTP tables, not part of the star schema
-- =============================================

CREATE TABLE op_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE op_approval_workflow (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL,
    step_order      INTEGER NOT NULL,
    approver_id     UUID NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    comment         TEXT,
    acted_at        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE op_data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT DEFAULT 'idle',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE op_formula (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    driver_code     TEXT NOT NULL,
    formula_text    TEXT NOT NULL,
    dependencies    TEXT[] NOT NULL DEFAULT '{}',
    calculation_order INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, driver_code)
);

CREATE TABLE op_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       TEXT NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_op_audit_tenant ON op_audit_log(tenant_id, created_at DESC);
```

## Example Queries

```sql
-- CLASSIC OLAP: P&L with drill-down by entity and quarter
SELECT
    da.level_1_name AS account_group,
    da.account_name,
    de.entity_name,
    dt.quarter_label,
    SUM(ff.amount_reporting) AS amount
FROM fact_financial ff
JOIN dim_account da ON da.account_key = ff.account_key
JOIN dim_entity de ON de.entity_key = ff.entity_key
JOIN dim_time dt ON dt.time_key = ff.time_key
JOIN dim_scenario ds ON ds.scenario_key = ff.scenario_key
WHERE ff.tenant_key = :tenant_key
  AND ds.scenario_type = 'budget'
  AND ds.fiscal_year = 2026
  AND da.account_type IN ('revenue', 'expense')
  AND da.is_current = true
  AND dt.granularity = 'month'
GROUP BY da.level_1_name, da.account_name, de.entity_name,
         dt.quarter_label, da.display_order
ORDER BY da.display_order, dt.quarter_label;

-- VARIANCE ANALYSIS from pre-aggregated table (sub-millisecond)
SELECT
    da.account_name,
    de.entity_name,
    dt.month_label,
    av.base_amount AS budget,
    av.compare_amount AS actual,
    av.variance_amount,
    av.variance_pct,
    av.is_favorable
FROM agg_variance av
JOIN dim_account da ON da.account_key = av.account_key
JOIN dim_entity de ON de.entity_key = av.entity_key
JOIN dim_time dt ON dt.time_key = av.time_key
WHERE av.tenant_key = :tenant_key
  AND av.base_scenario_key = :budget_key
  AND av.compare_scenario_key = :actuals_key
  AND ABS(av.variance_pct) > 10                        -- material variances only
ORDER BY ABS(av.variance_pct) DESC;

-- ROLL-UP: Consolidated group P&L
SELECT
    da.level_1_name AS line_item,
    dt.quarter_label,
    ac.net_amount AS consolidated_amount,
    ac.elimination_amount,
    ac.cta_amount
FROM agg_consolidated ac
JOIN dim_account da ON da.account_key = ac.account_key
JOIN dim_time dt ON dt.time_key = ac.time_key
WHERE ac.tenant_key = :tenant_key
  AND ac.scenario_key = :scenario_key
  AND da.statement = 'income_statement'
  AND dt.granularity = 'quarter'
  AND dt.fiscal_year = 2026
ORDER BY da.display_order, dt.fiscal_quarter;

-- DRILL-DOWN: Revenue by product line and month
-- (requires a dim_product or degenerate dimension approach)
SELECT
    da.account_name,
    dt.month_label,
    SUM(ff.amount_local) AS revenue
FROM fact_financial ff
JOIN dim_account da ON da.account_key = ff.account_key
JOIN dim_time dt ON dt.time_key = ff.time_key
WHERE ff.tenant_key = :tenant_key
  AND ff.scenario_key = :scenario_key
  AND da.account_type = 'revenue'
  AND dt.fiscal_year = 2026
  AND dt.granularity = 'month'
GROUP BY da.account_name, dt.month_label, dt.fiscal_month, da.display_order
ORDER BY da.display_order, dt.fiscal_month;

-- SAAS METRICS: MRR waterfall chart data
SELECT
    dt.month_label,
    SUM(CASE WHEN fm.movement_type = 'new' THEN fm.amount ELSE 0 END) AS new_mrr,
    SUM(CASE WHEN fm.movement_type = 'expansion' THEN fm.amount ELSE 0 END) AS expansion,
    SUM(CASE WHEN fm.movement_type = 'contraction' THEN -fm.amount ELSE 0 END) AS contraction,
    SUM(CASE WHEN fm.movement_type = 'churn' THEN -fm.amount ELSE 0 END) AS churn,
    SUM(CASE WHEN fm.movement_type = 'reactivation' THEN fm.amount ELSE 0 END) AS reactivation
FROM fact_mrr_movement fm
JOIN dim_time dt ON dt.time_key = fm.time_key
WHERE fm.tenant_key = :tenant_key
  AND dt.fiscal_year = 2026
  AND dt.granularity = 'month'
GROUP BY dt.month_label, dt.fiscal_month
ORDER BY dt.fiscal_month;

-- COHORT RETENTION: NRR by signup month cohort
SELECT
    fm.cohort_month,
    dt.month_label AS current_month,
    SUM(fm.amount) AS mrr
FROM fact_mrr_movement fm
JOIN dim_time dt ON dt.time_key = fm.time_key
WHERE fm.tenant_key = :tenant_key
  AND fm.movement_type != 'new'
GROUP BY fm.cohort_month, dt.month_label, dt.fiscal_month
ORDER BY fm.cohort_month, dt.fiscal_month;

-- HEADCOUNT: Total compensation by department and band
SELECT
    dd.department_name,
    fh.band_code,
    SUM(fh.headcount) AS total_heads,
    SUM(fh.total_cost) AS total_compensation
FROM fact_headcount fh
JOIN dim_department dd ON dd.department_key = fh.department_key
JOIN dim_time dt ON dt.time_key = fh.time_key
WHERE fh.tenant_key = :tenant_key
  AND fh.scenario_key = :scenario_key
  AND dt.fiscal_year = 2026
  AND dt.granularity = 'month'
GROUP BY dd.department_name, fh.band_code
ORDER BY dd.department_name, fh.band_code;
```

## DuckDB Integration Pattern

```sql
-- For analytical workloads, export fact tables to Parquet and query with DuckDB
-- This provides 10-100x speedup for large aggregations

-- Export to Parquet (run periodically or on data change)
-- COPY (SELECT * FROM fact_financial WHERE tenant_key = :tk) TO 's3://analytics/fact_financial.parquet';

-- DuckDB query (in-process, no separate server)
-- SELECT
--   da.account_name,
--   dt.quarter_label,
--   SUM(ff.amount_reporting) AS total
-- FROM read_parquet('s3://analytics/fact_financial.parquet') ff
-- JOIN read_parquet('s3://analytics/dim_account.parquet') da ON da.account_key = ff.account_key
-- JOIN read_parquet('s3://analytics/dim_time.parquet') dt ON dt.time_key = ff.time_key
-- GROUP BY da.account_name, dt.quarter_label;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Dimension Tables | 8 | dim_tenant, dim_time, dim_account, dim_entity, dim_scenario, dim_cost_centre, dim_department, dim_currency, dim_driver |
| Fact Tables | 5 | fact_financial, fact_driver, fact_headcount, fact_exchange_rate, fact_mrr_movement, fact_elimination |
| Aggregate Tables | 5 | agg_financial_quarterly, agg_financial_annual, agg_consolidated, agg_variance, agg_saas_metrics |
| Operational (OLTP) | 5 | op_user, op_approval_workflow, op_data_source, op_formula, op_audit_log |
| **Total** | **23** | 9 dims + 6 facts + 5 aggs + 5 ops |

---

## Key Design Decisions

1. **Surrogate integer keys** -- dimension tables use SERIAL surrogate keys rather than UUID primary keys. Integer joins are 2-4x faster than UUID joins in PostgreSQL, and fact tables with 6-7 dimension keys benefit significantly from the smaller row width.

2. **SCD Type 2 for account and entity** -- when an account is renamed or an entity's consolidation method changes, a new row is inserted with updated effective dates. This preserves historical accuracy: reports for Q1 2025 show the account names and entity structure as they were at that time.

3. **Pre-aggregation tables** -- quarterly, annual, consolidated, and variance aggregates are maintained by the application (or a materialised view refresh job). Dashboard queries hit these tables directly, providing sub-millisecond response times regardless of underlying data volume.

4. **Fact table partitioning** -- fact_financial can be partitioned by tenant_key (list partitioning) for multi-tenant isolation, or by fiscal year (range partitioning) for time-based query performance. The schema includes commented partitioning syntax.

5. **Degenerate dimensions** -- role_title and band_code in fact_headcount are degenerate dimensions (stored directly in the fact table) because they are too variable and fine-grained to warrant separate dimension tables.

6. **Separate operational tables** -- user management, approval workflows, and data source configuration are OLTP workloads that do not fit the star schema pattern. These use standard normalised tables prefixed with `op_` and are not joined to fact tables.

7. **Time dimension pre-population** -- dim_time is generated in advance for a multi-year range (e.g., 2020-2030) at multiple granularities. This enables join-based filtering rather than date arithmetic.

8. **DuckDB hybrid architecture** -- for tenants with millions of cells, fact tables can be exported to Parquet and queried with DuckDB (embedded, no server required). This provides columnar compression and vectorised execution without changing the schema or API.

9. **Currency as conformed dimension** -- rather than storing currency codes as CHAR(3) in fact tables, a dim_currency table provides consistent labels, symbols, and decimal precision across all fact tables.

10. **MDX/DAX compatibility** -- the hierarchical level columns (level_1_name, level_2_name, level_3_name) in dimension tables map directly to MDX hierarchy levels and DAX relationship paths, enabling native Excel PivotTable and Power BI connectivity without a translation layer.
