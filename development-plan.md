# FP&A Platform -- Development Plan

> Project: FP&A Platform (Candidate #67)
> Created: 2026-05-25
> Status: Approved for development

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1: Foundation -- Data Model & API Skeleton](#phase-1-foundation----data-model--api-skeleton)
5. [Phase 2: Chart of Accounts & Dimensions](#phase-2-chart-of-accounts--dimensions)
6. [Phase 3: Planning Engine -- Driver-Based Modelling & Formulas](#phase-3-planning-engine----driver-based-modelling--formulas)
7. [Phase 4: Scenarios, Versioning & Approval Workflows](#phase-4-scenarios-versioning--approval-workflows)
8. [Phase 5: ERP Integration & Actuals Loading](#phase-5-erp-integration--actuals-loading)
9. [Phase 6: Financial Statements & Variance Reporting](#phase-6-financial-statements--variance-reporting)
10. [Phase 7: Workforce & Headcount Planning](#phase-7-workforce--headcount-planning)
11. [Phase 8: Multi-Entity Consolidation & Currency](#phase-8-multi-entity-consolidation--currency)
12. [Phase 9: AI Layer -- Variance Commentary & Natural Language Query](#phase-9-ai-layer----variance-commentary--natural-language-query)
13. [Phase 10: SaaS Metrics Module](#phase-10-saas-metrics-module)
14. [Phase 11: AI Layer -- Driver Discovery & Scenario Generation](#phase-11-ai-layer----driver-discovery--scenario-generation)
15. [Phase 12: Export, Compliance & Production Hardening](#phase-12-export-compliance--production-hardening)
16. [Definition of Done](#definition-of-done)

---

## Technology Decisions

### Data Model: Hybrid Relational + Event-Sourced Audit

**Decision:** Adopt the Hybrid Relational + JSONB model (Data Model Suggestion 3) as the primary operational schema, augmented with an append-only event log for audit trail integrity inspired by Data Model Suggestion 2.

**Rationale:**
- The hybrid model's 16-table schema provides the fastest path to MVP while supporting arbitrary custom dimensions via JSONB without schema migrations -- critical for serving diverse mid-market customers ($5M-$50M revenue) who are the primary target.
- Core entities (accounts, entities, periods, scenarios) retain full relational integrity with foreign keys, while tenant-specific metadata (XBRL mappings, jurisdiction config, custom dimensions) flexes via JSONB columns with GIN indexes.
- The normalized model (Suggestion 1, 33 tables) is too rigid for rapid iteration. The full CQRS model (Suggestion 2) introduces infrastructure complexity that is premature before product-market fit. The OLAP star schema (Suggestion 4) is optimal for analytics but awkward for transactional CRUD workflows.
- The append-only event log from Suggestion 2 is adopted strictly for the audit trail, satisfying SOC 2 and regulatory requirements without committing to full event sourcing infrastructure.
- If analytical query volume demands it post-MVP, fact/dimension tables from Suggestion 4 can be introduced as materialised read models alongside the hybrid operational schema.

### Language & Runtime

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **API Server** | TypeScript / Node.js (Fastify) | Fastify benchmarks at 30K+ req/s; native JSON serialisation aligns with JSONB-heavy schema; TypeScript provides type safety across API contracts |
| **Calculation Engine** | Rust (compiled to WASM + native) | DAG-based formula evaluation, topological sort, and cell recalculation are CPU-bound hot paths; Rust provides zero-cost abstractions and deterministic performance; WASM target enables browser-side preview |
| **Web Frontend** | React + TypeScript (Next.js) | Server components for initial page loads; client components for interactive grid editing; ecosystem has proven spreadsheet-like grid libraries (AG Grid, TanStack Table) |
| **Database** | PostgreSQL 16+ | JSONB with GIN indexes, recursive CTEs for hierarchy rollup, Row-Level Security for multi-tenancy, LISTEN/NOTIFY for real-time sync; the data models are already designed for Postgres |
| **Cache / Pub-Sub** | Redis 7+ | Calculation result caching, session storage, real-time scenario collaboration via pub/sub channels |
| **Job Queue** | BullMQ (Redis-backed) | Async jobs for actuals import, formula recalculation, report generation, and AI inference tasks |
| **AI/ML** | Python (FastAPI microservice) | LLM integration (Claude API) for variance commentary and NLQ; scikit-learn / statsmodels for driver discovery; isolated from main API for independent scaling |
| **Search** | PostgreSQL full-text + pg_trgm | Sufficient for account/driver/entity search at MVP scale; Elasticsearch deferred to post-MVP |

### Infrastructure

| Concern | Choice | Rationale |
|---------|--------|-----------|
| **Containerisation** | Docker + Docker Compose (dev), Kubernetes (prod) | Standard deployment target; Helm charts for self-hosted customers |
| **CI/CD** | GitHub Actions | Monorepo-friendly; matrix builds for API, engine, frontend, AI service |
| **Auth** | OpenID Connect (OIDC) via Auth.js | Supports Okta, Azure AD, Google; SCIM 2.0 endpoint for enterprise provisioning |
| **API Specification** | OpenAPI 3.1 | Machine-readable spec auto-generated from Fastify schemas; SDK generation for client libraries |
| **Object Storage** | S3-compatible (MinIO self-hosted, AWS S3 cloud) | Report exports, CSV uploads, Parquet snapshots for future DuckDB analytics |
| **Observability** | OpenTelemetry -> Grafana / Jaeger | Distributed tracing across API, calculation engine, and AI service |

### Monorepo Structure

The project uses a monorepo managed by Turborepo for build orchestration and pnpm workspaces for dependency management. The Rust calculation engine is integrated via napi-rs (Node native addon) for server-side use and wasm-pack for browser-side use.

---

## Project Structure

```
fpa-platform/
├── apps/
│   ├── api/                          # Fastify API server (TypeScript)
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── tenants/          # Tenant CRUD, settings
│   │   │   │   ├── users/            # User management, RBAC
│   │   │   │   ├── accounts/         # Chart of accounts, hierarchies
│   │   │   │   ├── entities/         # Legal entities, org structure
│   │   │   │   ├── periods/          # Fiscal calendar management
│   │   │   │   ├── scenarios/        # Scenario CRUD, approval workflow
│   │   │   │   ├── financials/       # Financial entries, line items
│   │   │   │   ├── drivers/          # Driver definitions, values, formulas
│   │   │   │   ├── workforce/        # Headcount planning
│   │   │   │   ├── consolidation/    # Multi-entity consolidation, FX
│   │   │   │   ├── integrations/     # ERP connectors, data sources
│   │   │   │   ├── saas-metrics/     # SaaS module (ARR, MRR, churn)
│   │   │   │   ├── reports/          # Financial statements, variance
│   │   │   │   ├── ai/              # AI proxy endpoints (NLQ, commentary)
│   │   │   │   └── audit/           # Audit log queries
│   │   │   ├── middleware/           # Auth, RBAC, tenant context, rate limiting
│   │   │   ├── plugins/             # Fastify plugins (db, redis, auth)
│   │   │   └── server.ts
│   │   ├── db/
│   │   │   ├── migrations/          # SQL migrations (node-pg-migrate)
│   │   │   └── seeds/               # Seed data (demo tenant, sample CoA)
│   │   ├── openapi/                 # Generated OpenAPI 3.1 spec
│   │   └── package.json
│   │
│   ├── web/                          # Next.js frontend
│   │   ├── src/
│   │   │   ├── app/                 # App router pages
│   │   │   │   ├── (auth)/          # Login, SSO callback
│   │   │   │   ├── dashboard/       # KPI tiles, quick actions
│   │   │   │   ├── planning/        # Budget/forecast grid editor
│   │   │   │   ├── scenarios/       # Scenario management, comparison
│   │   │   │   ├── reports/         # Financial statements, variance
│   │   │   │   ├── workforce/       # Headcount planning UI
│   │   │   │   ├── integrations/    # Data source config
│   │   │   │   ├── settings/        # Tenant config, users, CoA setup
│   │   │   │   └── ai/             # NLQ chat, AI insights panel
│   │   │   ├── components/
│   │   │   │   ├── grid/           # Spreadsheet-like data grid
│   │   │   │   ├── charts/         # Financial charts (waterfall, variance)
│   │   │   │   ├── forms/          # Input forms, approval dialogs
│   │   │   │   └── layout/         # Shell, sidebar, header
│   │   │   ├── hooks/              # React hooks (useScenario, useFinancials)
│   │   │   └── lib/                # API client, formatters, auth helpers
│   │   └── package.json
│   │
│   └── ai-service/                   # Python AI/ML microservice
│       ├── app/
│       │   ├── endpoints/           # FastAPI routes
│       │   ├── services/
│       │   │   ├── nlq.py           # Natural language query
│       │   │   ├── commentary.py    # Variance commentary generation
│       │   │   ├── driver_discovery.py  # Statistical driver correlation
│       │   │   ├── scenario_gen.py  # NL -> scenario branch
│       │   │   └── anomaly.py       # Actuals anomaly detection
│       │   ├── prompts/             # LLM prompt templates
│       │   └── models/              # ML model artifacts
│       ├── requirements.txt
│       └── Dockerfile
│
├── packages/
│   ├── engine/                       # Rust calculation engine
│   │   ├── src/
│   │   │   ├── dag.rs               # DAG construction & topological sort
│   │   │   ├── evaluator.rs         # Formula evaluation
│   │   │   ├── recalc.rs            # Incremental recalculation
│   │   │   └── lib.rs
│   │   ├── napi/                    # Node.js native addon bindings
│   │   ├── wasm/                    # WASM build target
│   │   └── Cargo.toml
│   │
│   ├── shared/                       # Shared TypeScript types & utilities
│   │   ├── src/
│   │   │   ├── types/               # Domain types (Account, Scenario, Driver)
│   │   │   ├── validators/          # Zod schemas for API payloads
│   │   │   ├── constants/           # Account types, period granularities
│   │   │   └── utils/               # Currency formatting, period math
│   │   └── package.json
│   │
│   └── db/                           # Database client & query helpers
│       ├── src/
│       │   ├── client.ts            # PostgreSQL connection pool
│       │   ├── queries/             # Type-safe query builders
│       │   └── row-level-security.ts
│       └── package.json
│
├── docker/
│   ├── docker-compose.yml           # Local dev stack (Postgres, Redis, API, Web, AI)
│   ├── Dockerfile.api
│   ├── Dockerfile.web
│   └── Dockerfile.ai
│
├── helm/                             # Kubernetes Helm chart for self-hosted
│   └── fpa-platform/
│
├── turbo.json                        # Turborepo pipeline config
├── pnpm-workspace.yaml
├── package.json
└── .github/
    └── workflows/
        ├── ci.yml                   # Lint, test, build on PR
        ├── release.yml              # Tag-based release pipeline
        └── docker.yml               # Container image builds
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    │
    ├──── Phase 2: Chart of Accounts & Dimensions
    │         │
    │         ├──── Phase 3: Planning Engine (Drivers & Formulas)
    │         │         │
    │         │         ├──── Phase 4: Scenarios & Approval Workflows
    │         │         │         │
    │         │         │         ├──── Phase 5: ERP Integration & Actuals
    │         │         │         │         │
    │         │         │         │         └──── Phase 6: Financial Statements & Variance
    │         │         │         │                   │
    │         │         │         │                   ├──── Phase 9: AI -- Commentary & NLQ
    │         │         │         │                   │         │
    │         │         │         │                   │         └──── Phase 11: AI -- Driver Discovery & Scenario Gen
    │         │         │         │                   │
    │         │         │         │                   └──── Phase 12: Export, Compliance & Production
    │         │         │         │
    │         │         │         └──── Phase 7: Workforce & Headcount Planning
    │         │         │
    │         │         └──── Phase 8: Multi-Entity Consolidation & Currency
    │         │
    │         └──── Phase 10: SaaS Metrics Module (can start after Phase 2)
    │
    └──── [All phases depend on Phase 1]

Parallelism opportunities:
  - Phase 7 (Workforce) and Phase 8 (Consolidation) can proceed in parallel after Phase 4
  - Phase 10 (SaaS Metrics) can proceed independently after Phase 2
  - Phase 9 (AI Commentary) and Phase 10 (SaaS Metrics) can proceed in parallel
  - Phase 11 (AI Driver Discovery) depends on Phase 9
  - Phase 12 (Production) depends on Phases 6, 7, 8, 9
```

---

## Phase 1: Foundation -- Data Model & API Skeleton

**Goal:** Establish the monorepo, database schema foundation, authentication, multi-tenancy, and a running API with health checks that all subsequent phases build on.

**Duration:** 3-4 weeks

### Task 1.1: Monorepo Scaffolding & Dev Environment

**What:** Initialize the monorepo with Turborepo, pnpm workspaces, and Docker Compose for local development. Set up CI pipeline.

**Design:**

```jsonc
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "dev": { "cache": false, "persistent": true }
  }
}
```

```yaml
# docker/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: fpa_dev
      POSTGRES_USER: fpa
      POSTGRES_PASSWORD: fpa_dev_pass
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  api:
    build: { context: .., dockerfile: docker/Dockerfile.api }
    ports: ["3001:3001"]
    depends_on: [postgres, redis]
    environment:
      DATABASE_URL: postgresql://fpa:fpa_dev_pass@postgres:5432/fpa_dev
      REDIS_URL: redis://redis:6379

  web:
    build: { context: .., dockerfile: docker/Dockerfile.web }
    ports: ["3000:3000"]
    depends_on: [api]

volumes:
  pgdata:
```

**Testing:**
- `docker compose up` starts all services without errors within 60 seconds
- `pnpm build` completes successfully for all packages
- `pnpm test` runs (even if no tests exist yet) without pipeline errors
- GitHub Actions CI workflow triggers on push and reports green
- Lint (ESLint + Prettier) passes on the scaffold code

### Task 1.2: Database Schema -- Tenant, User, and Audit Log

**What:** Create the initial PostgreSQL migration with tenant, user, and audit_log tables. Configure Row-Level Security for multi-tenancy.

**Design:**

```sql
-- migrations/001_foundation.sql

CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free',
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer',
    permissions     JSONB NOT NULL DEFAULT '[]',
    profile         JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB NOT NULL,
    request_metadata JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Row-Level Security
ALTER TABLE tenant ENABLE ROW LEVEL SECURITY;
ALTER TABLE "user" ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON tenant
    USING (id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY user_tenant_isolation ON "user"
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY audit_tenant_isolation ON audit_log
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE INDEX idx_user_tenant ON "user"(tenant_id);
CREATE INDEX idx_audit_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

**Testing:**
- Migration runs forward and backward (up/down) without errors
- Inserting a tenant and user succeeds with valid data
- Inserting a user with a non-existent tenant_id fails with FK violation
- RLS blocks cross-tenant reads when `app.current_tenant_id` is set
- Audit log INSERT succeeds; UPDATE and DELETE on audit_log are rejected (enforced by trigger or application policy)
- `UNIQUE(tenant_id, email)` prevents duplicate users within a tenant

### Task 1.3: Fastify API Server with Auth & Tenant Context

**What:** Set up the Fastify server with OIDC authentication, tenant context middleware, RBAC middleware, and health/readiness endpoints.

**Design:**

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import { dbPlugin } from './plugins/db';
import { authPlugin } from './plugins/auth';
import { tenantContextPlugin } from './plugins/tenant-context';
import { tenantRoutes } from './modules/tenants/routes';
import { userRoutes } from './modules/users/routes';

const app = Fastify({ logger: true });

// Plugins
app.register(dbPlugin);
app.register(authPlugin);
app.register(tenantContextPlugin);

// Health check (unauthenticated)
app.get('/health', async () => ({ status: 'ok', timestamp: new Date().toISOString() }));
app.get('/ready', async (req, reply) => {
  const dbOk = await app.db.query('SELECT 1');
  return { status: dbOk ? 'ready' : 'unavailable' };
});

// Routes
app.register(tenantRoutes, { prefix: '/api/v1/tenants' });
app.register(userRoutes, { prefix: '/api/v1/users' });

export default app;
```

```typescript
// apps/api/src/plugins/tenant-context.ts
import fp from 'fastify-plugin';

export const tenantContextPlugin = fp(async (app) => {
  app.addHook('onRequest', async (request, reply) => {
    if (request.url.startsWith('/health') || request.url.startsWith('/ready')) return;

    const tenantId = request.headers['x-tenant-id'] as string;
    if (!tenantId) {
      reply.code(400).send({ error: 'Missing X-Tenant-ID header' });
      return;
    }

    // Set RLS context for this request
    await app.db.query(`SET LOCAL app.current_tenant_id = '${tenantId}'`);
    request.tenantId = tenantId;
  });
});
```

**Testing:**
- `GET /health` returns `200 { status: "ok" }` without authentication
- `GET /ready` returns `200 { status: "ready" }` when DB is up; `503` when DB is down
- Requests without `X-Tenant-ID` header return `400`
- Requests without valid auth token return `401`
- `POST /api/v1/tenants` creates a tenant and returns the created record
- `GET /api/v1/tenants/:id` from a different tenant context returns `404` (RLS enforcement)
- Request/response payloads are validated against Zod schemas
- OpenAPI spec is generated and accessible at `/api/v1/docs`

### Task 1.4: Shared Types Package

**What:** Create the shared TypeScript package with domain types, Zod validators, and constants used across API and frontend.

**Design:**

```typescript
// packages/shared/src/types/tenant.ts
export interface Tenant {
  id: string;
  name: string;
  slug: string;
  planTier: 'free' | 'pro' | 'enterprise';
  config: TenantConfig;
  createdAt: string;
  updatedAt: string;
}

export interface TenantConfig {
  fiscalYearStartMonth: number;         // 1-12
  reportingCurrency: string;            // ISO 4217
  defaultAccountingStandard: 'GAAP' | 'IFRS';
  enabledModules: string[];
  customDimensionDefinitions: CustomDimension[];
}

export interface CustomDimension {
  code: string;
  name: string;
  required: boolean;
}
```

```typescript
// packages/shared/src/validators/tenant.ts
import { z } from 'zod';

export const createTenantSchema = z.object({
  name: z.string().min(1).max(255),
  slug: z.string().regex(/^[a-z0-9-]+$/).min(2).max(63),
  planTier: z.enum(['free', 'pro', 'enterprise']).default('free'),
  config: z.object({
    fiscalYearStartMonth: z.number().int().min(1).max(12).default(1),
    reportingCurrency: z.string().length(3).default('USD'),
    defaultAccountingStandard: z.enum(['GAAP', 'IFRS']).default('GAAP'),
  }).default({}),
});
```

**Testing:**
- `createTenantSchema.parse()` accepts valid payloads
- `createTenantSchema.parse()` rejects: missing name, invalid slug characters, invalid currency code length, fiscal month outside 1-12
- Types compile and are importable from both `apps/api` and `apps/web`
- `pnpm build` in the shared package produces correct declaration files

### Task 1.5: Next.js Frontend Shell

**What:** Scaffold the Next.js frontend with authentication flow, layout shell (sidebar, header), and a placeholder dashboard page.

**Design:**

```typescript
// apps/web/src/app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          <TenantProvider>
            <AppShell>{children}</AppShell>
          </TenantProvider>
        </AuthProvider>
      </body>
    </html>
  );
}
```

```typescript
// apps/web/src/components/layout/AppShell.tsx
export function AppShell({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen">
      <Sidebar items={[
        { label: 'Dashboard', href: '/dashboard', icon: 'LayoutDashboard' },
        { label: 'Planning', href: '/planning', icon: 'Calculator' },
        { label: 'Scenarios', href: '/scenarios', icon: 'GitBranch' },
        { label: 'Reports', href: '/reports', icon: 'FileText' },
        { label: 'Settings', href: '/settings', icon: 'Settings' },
      ]} />
      <main className="flex-1 overflow-auto p-6">{children}</main>
    </div>
  );
}
```

**Testing:**
- `pnpm dev` in `apps/web` starts the dev server on port 3000
- Unauthenticated users are redirected to `/login`
- After OIDC login, user lands on `/dashboard`
- Sidebar navigation renders all menu items and links to correct routes
- Layout is responsive: sidebar collapses on screens < 768px
- Lighthouse accessibility score >= 90

---

## Phase 2: Chart of Accounts & Dimensions

**Goal:** Implement the chart of accounts with hierarchical account structure, custom dimensions, fiscal calendar management, and the legal entity model.

**Duration:** 3-4 weeks

### Task 2.1: Account Table & Hierarchy

**What:** Create the account migration, API endpoints, and frontend for managing a hierarchical chart of accounts with GAAP/IFRS account type classification.

**Design:**

```sql
-- migrations/002_accounts.sql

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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

ALTER TABLE account ENABLE ROW LEVEL SECURITY;
CREATE POLICY account_tenant ON account
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE INDEX idx_account_tenant ON account(tenant_id);
CREATE INDEX idx_account_parent ON account(parent_id);
CREATE INDEX idx_account_type ON account(tenant_id, account_type);
CREATE INDEX idx_account_metadata ON account USING GIN (metadata);
```

```typescript
// apps/api/src/modules/accounts/routes.ts
app.get('/', { schema: listAccountsSchema }, listAccounts);           // GET /api/v1/accounts
app.get('/:id', { schema: getAccountSchema }, getAccount);            // GET /api/v1/accounts/:id
app.post('/', { schema: createAccountSchema }, createAccount);        // POST /api/v1/accounts
app.put('/:id', { schema: updateAccountSchema }, updateAccount);      // PUT /api/v1/accounts/:id
app.delete('/:id', { schema: deleteAccountSchema }, deleteAccount);   // DELETE /api/v1/accounts/:id
app.get('/tree', { schema: accountTreeSchema }, getAccountTree);      // GET /api/v1/accounts/tree
app.post('/import', { schema: importAccountsSchema }, importAccounts);// POST /api/v1/accounts/import
```

**Testing:**
- Create account with code "4100", name "Product Revenue", type "revenue" returns 201
- Create child account with `parent_id` set to the parent returns 201 and hierarchy is queryable
- `GET /api/v1/accounts/tree` returns nested JSON structure with correct parent-child relationships using recursive CTE
- Duplicate account code within same tenant returns 409 Conflict
- Account code uniqueness does NOT cross tenants (tenant A and tenant B can both have "4100")
- Delete account with child accounts returns 400 (cannot delete parent with children)
- Delete account with financial entries linked returns 400 (referential integrity)
- `account_type` must be one of the 7 valid types; invalid type returns 422
- Account metadata JSONB accepts arbitrary keys (xbrl_element, ifrs_mapping, tags)
- CSV import of 500 accounts completes in < 5 seconds
- Audit log records creation, update, and deletion of accounts

### Task 2.2: Legal Entity & Organisational Structure

**What:** Create legal entity management with hierarchical relationships, country codes (ISO 3166), and functional currency (ISO 4217).

**Design:**

```sql
-- migrations/003_entities.sql

CREATE TABLE legal_entity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES legal_entity(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    functional_currency CHAR(3) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);
```

**Testing:**
- Create entity "US-HQ" with country_code "US", currency "USD" returns 201
- Create child entity "UK-SUB" with parent "US-HQ" returns 201
- Entity hierarchy tree query returns correct nesting
- Invalid ISO 3166 country code in metadata is accepted (JSONB, validated at application layer)
- Invalid ISO 4217 currency code (not 3 chars) returns 422
- Entity with functional_currency "GBP" is stored correctly for later consolidation use

### Task 2.3: Fiscal Calendar

**What:** Create fiscal calendar management with support for non-January fiscal year starts, monthly/quarterly/annual granularity, and ISO 8601 duration notation.

**Design:**

```sql
-- migrations/004_fiscal_calendar.sql

CREATE TABLE fiscal_calendar (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    period_key      TEXT NOT NULL,
    fiscal_year     INTEGER NOT NULL,
    granularity     TEXT NOT NULL CHECK (granularity IN ('month', 'quarter', 'half_year', 'year')),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    iso_duration    TEXT NOT NULL,
    parent_period_id UUID REFERENCES fiscal_calendar(id),
    display_order   INTEGER NOT NULL,
    UNIQUE(tenant_id, period_key)
);
```

```typescript
// apps/api/src/modules/periods/service.ts
export async function generateFiscalCalendar(
  tenantId: string,
  fiscalYearStartMonth: number,
  startYear: number,
  endYear: number
): Promise<FiscalPeriod[]> {
  // Generate months, quarters, halves, and years
  // Link child periods to parent periods
  // Use ISO 8601 duration: P1M, P3M, P6M, P1Y
}
```

**Testing:**
- Generate fiscal calendar for FY2026 with January start produces 12 months, 4 quarters, 2 halves, 1 year = 19 records
- Generate with July fiscal year start produces correct date ranges (2026-M01 starts July 1, 2025)
- Period keys follow convention: "2026-M01", "2026-Q1", "2026-H1", "2026"
- Parent-child relationships: month -> quarter -> half -> year are correctly linked
- ISO durations: months = "P1M", quarters = "P3M", halves = "P6M", year = "P1Y"
- Regenerating an existing year is idempotent (upsert, not duplicate)
- `start_date` < `end_date` for every period
- Multi-year generation (2024-2028) produces correct year-over-year continuity

### Task 2.4: Custom Dimensions

**What:** Enable tenants to define custom dimensions (product line, region, project) that can be attached to financial entries via JSONB.

**Design:**

Custom dimensions are defined in `tenant.config.customDimensionDefinitions` and used as keys in the `financial_entry.dimensions` JSONB column. No separate dimension tables are needed (hybrid model advantage).

```typescript
// packages/shared/src/types/dimension.ts
export interface CustomDimension {
  code: string;          // e.g., "product_line"
  name: string;          // e.g., "Product Line"
  required: boolean;
  values?: string[];     // optional enum of allowed values
}

// Dimension validation at entry time
export function validateDimensions(
  entry: { dimensions: Record<string, string> },
  definitions: CustomDimension[]
): ValidationResult {
  for (const def of definitions) {
    if (def.required && !(def.code in entry.dimensions)) {
      return { valid: false, error: `Missing required dimension: ${def.name}` };
    }
    if (def.values && entry.dimensions[def.code] &&
        !def.values.includes(entry.dimensions[def.code])) {
      return { valid: false, error: `Invalid value for ${def.name}` };
    }
  }
  return { valid: true };
}
```

**Testing:**
- Tenant with `customDimensionDefinitions: [{ code: "region", name: "Region", required: true }]` rejects financial entries without `dimensions.region`
- Non-required dimensions can be omitted without error
- Dimensions with defined `values` array reject values not in the list
- GIN index on dimensions JSONB enables `@>` containment queries in < 10ms for 100K rows
- Dimension definitions can be updated without schema migration

### Task 2.5: Frontend -- Account & Entity Management

**What:** Build the settings UI for managing chart of accounts (tree view with drag-drop reordering), legal entities, and fiscal calendar.

**Design:**

```typescript
// apps/web/src/app/settings/accounts/page.tsx
export default function AccountsPage() {
  return (
    <PageLayout title="Chart of Accounts">
      <AccountToolbar onImport={handleImport} onAdd={handleAdd} />
      <AccountTree
        accounts={accounts}
        onReorder={handleReorder}
        onEdit={handleEdit}
        onDelete={handleDelete}
      />
    </PageLayout>
  );
}
```

**Testing:**
- Account tree renders with correct indentation for 3 levels of hierarchy
- Clicking "Add Account" opens a form; submitting creates the account and refreshes the tree
- Editing an account name updates it inline
- Drag-and-drop reordering updates `display_order` and persists on page reload
- CSV import button accepts a file and shows a preview before committing
- Error states (duplicate code, invalid type) display inline validation messages
- Entity management page shows entity hierarchy with country flags and currency codes
- Fiscal calendar page shows a year picker and displays periods in a grid

---

## Phase 3: Planning Engine -- Driver-Based Modelling & Formulas

**Goal:** Build the core calculation engine: driver definitions, formula language, DAG-based dependency resolution, and incremental recalculation.

**Duration:** 4-5 weeks

### Task 3.1: Rust Calculation Engine -- DAG & Topological Sort

**What:** Implement the directed acyclic graph (DAG) for formula dependencies and topological sort for correct evaluation ordering in Rust.

**Design:**

```rust
// packages/engine/src/dag.rs
use std::collections::{HashMap, HashSet, VecDeque};

#[derive(Debug, Clone)]
pub struct DependencyGraph {
    adjacency: HashMap<String, Vec<String>>,  // node -> [depends_on]
    reverse: HashMap<String, Vec<String>>,    // node -> [depended_by]
}

impl DependencyGraph {
    pub fn new() -> Self { /* ... */ }

    pub fn add_edge(&mut self, from: &str, to: &str) -> Result<(), CycleError> {
        // Add dependency: `from` depends on `to`
        // Check for cycles using DFS
    }

    pub fn topological_sort(&self) -> Result<Vec<String>, CycleError> {
        // Kahn's algorithm for topological ordering
        let mut in_degree: HashMap<&str, usize> = HashMap::new();
        let mut queue: VecDeque<&str> = VecDeque::new();
        let mut result: Vec<String> = Vec::new();
        // ... standard Kahn's implementation
    }

    pub fn dirty_subgraph(&self, changed_nodes: &[String]) -> Vec<String> {
        // Given a set of changed nodes, return all downstream nodes
        // that need recalculation (BFS from changed nodes via reverse edges)
    }
}
```

**Testing:**
- Linear chain A -> B -> C produces sort order [C, B, A] (dependencies first)
- Diamond dependency A -> B, A -> C, B -> D, C -> D produces valid topological order with D before B and C
- Cycle detection: A -> B -> C -> A returns `CycleError` with cycle path
- `dirty_subgraph(["B"])` in chain A -> B -> C returns ["B", "A"] (B and its dependents)
- Empty graph returns empty sort
- Single node with no dependencies returns [node]
- Graph with 10,000 nodes and 50,000 edges completes topological sort in < 10ms
- Concurrent modifications to the graph are safe (Rust borrow checker guarantees)

### Task 3.2: Formula Language & Evaluator

**What:** Implement a formula parser and evaluator that supports arithmetic operations, driver references, conditional logic, and financial functions.

**Design:**

```rust
// packages/engine/src/evaluator.rs

#[derive(Debug, Clone)]
pub enum Expr {
    Number(f64),
    DriverRef(String),                     // Reference to another driver: `headcount`
    AccountRef(String),                    // Reference to an account balance: `[4100]`
    BinaryOp(Box<Expr>, Op, Box<Expr>),   // +, -, *, /
    UnaryOp(UnaryOp, Box<Expr>),           // -x
    FnCall(String, Vec<Expr>),             // MAX(a, b), MIN(a, b), IF(cond, then, else)
    Comparison(Box<Expr>, CmpOp, Box<Expr>), // >, <, >=, <=, ==
}

pub fn parse(formula: &str) -> Result<Expr, ParseError> {
    // Recursive descent parser
    // Supports: headcount * avg_salary * (1 + benefit_rate)
    // Supports: IF(churn_rate > 0.1, revenue * 0.9, revenue)
    // Supports: MAX(projected_revenue, minimum_commitment)
    // Supports: [4100] + [4200]  (account references)
}

pub fn evaluate(
    expr: &Expr,
    context: &EvalContext,  // driver values + account balances for current cell
) -> Result<f64, EvalError> {
    match expr {
        Expr::Number(n) => Ok(*n),
        Expr::DriverRef(code) => context.get_driver(code)
            .ok_or(EvalError::UnknownDriver(code.clone())),
        Expr::AccountRef(code) => context.get_account(code)
            .ok_or(EvalError::UnknownAccount(code.clone())),
        Expr::BinaryOp(l, op, r) => {
            let lv = evaluate(l, context)?;
            let rv = evaluate(r, context)?;
            match op {
                Op::Add => Ok(lv + rv),
                Op::Sub => Ok(lv - rv),
                Op::Mul => Ok(lv * rv),
                Op::Div => {
                    if rv == 0.0 { return Err(EvalError::DivisionByZero); }
                    Ok(lv / rv)
                }
            }
        }
        // ... other cases
    }
}
```

**Testing:**
- `parse("headcount * avg_salary")` produces `BinaryOp(DriverRef("headcount"), Mul, DriverRef("avg_salary"))`
- `evaluate("100 * 1.25")` = 125.0
- `evaluate("headcount * avg_salary * (1 + benefit_rate)")` with context {headcount: 10, avg_salary: 100000, benefit_rate: 0.25} = 1,250,000
- `evaluate("revenue / 0")` returns `DivisionByZero` error, not infinity/NaN
- `evaluate("IF(churn_rate > 0.1, revenue * 0.9, revenue)")` with churn_rate=0.15, revenue=1000000 = 900,000
- `evaluate("MAX(100, 200)")` = 200
- `evaluate("[4100] + [4200]")` with account balances {4100: 500000, 4200: 200000} = 700,000
- Invalid formula `"headcount *"` returns `ParseError`
- Performance: 100,000 formula evaluations complete in < 100ms

### Task 3.3: Driver Definition & Value Storage

**What:** Create the driver database tables, API endpoints for defining drivers and storing driver values per scenario/entity/period.

**Design:**

```sql
-- migrations/005_drivers.sql

CREATE TABLE driver (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    category        TEXT,
    definition      JSONB NOT NULL,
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
    dimensions      JSONB NOT NULL DEFAULT '{}',
    source          TEXT DEFAULT 'manual',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_dv_unique ON driver_value(
    tenant_id, driver_id, scenario_id, entity_id, period_id,
    md5(dimensions::TEXT)
);
```

**Testing:**
- Create driver "headcount" with definition `{data_type: "integer", unit: "people", formula: null}` returns 201
- Create calculated driver "total_compensation" with formula "headcount * avg_salary * (1 + benefit_rate)" returns 201
- Setting driver value: POST with scenario_id, entity_id, period_id, value=10 returns 201
- Duplicate driver value (same scenario/entity/period/dimensions) returns 409 or upserts
- Querying driver values for a scenario returns all values across periods
- Driver with `source: "ai_suggested"` is stored and distinguishable from manual entries
- Batch update of 12 monthly driver values in one request succeeds

### Task 3.4: Incremental Recalculation Service

**What:** Wire the Rust engine into the API server via napi-rs. When a driver value changes, identify dirty cells via DAG traversal and recalculate only affected financial entries.

**Design:**

```typescript
// apps/api/src/modules/drivers/recalc-service.ts
import { DependencyGraph, evaluate } from '@fpa/engine';

export async function recalculate(
  tenantId: string,
  scenarioId: string,
  changedDriverCodes: string[]
): Promise<RecalcResult> {
  // 1. Load the tenant's formula DAG
  const dag = await loadDAG(tenantId);

  // 2. Find all downstream nodes affected by the change
  const dirtyNodes = dag.dirtySubgraph(changedDriverCodes);

  // 3. Get topological order for dirty nodes
  const evalOrder = dag.topologicalSort().filter(n => dirtyNodes.includes(n));

  // 4. For each dirty node, in order:
  //    a. Load its formula
  //    b. Load input values from DB (driver values + account balances)
  //    c. Evaluate the formula
  //    d. Write the result back to financial_entry or driver_value
  const results: CellUpdate[] = [];
  for (const nodeCode of evalOrder) {
    const formula = await getFormula(tenantId, nodeCode);
    const context = await buildEvalContext(tenantId, scenarioId, nodeCode);
    const result = evaluate(formula, context);
    await writeResult(tenantId, scenarioId, nodeCode, result);
    results.push({ code: nodeCode, value: result });
  }

  return { cellsRecalculated: results.length, updates: results };
}
```

**Testing:**
- Changing "headcount" from 10 to 12 triggers recalculation of "total_compensation" (headcount * avg_salary * (1 + benefit_rate))
- Only downstream formulas are recalculated, not unrelated drivers
- Recalculation of 50 dependent cells completes in < 500ms
- Results are persisted to the database and readable via financial entry queries
- Circular dependency in formulas returns an error, not an infinite loop
- Recalculation with missing input values returns a clear error identifying the missing driver
- Concurrent recalculations for different scenarios do not interfere (tenant + scenario isolation)

### Task 3.5: Frontend -- Planning Grid

**What:** Build an interactive spreadsheet-like grid for viewing and editing driver values across periods, with real-time formula recalculation feedback.

**Design:**

```typescript
// apps/web/src/app/planning/page.tsx
export default function PlanningPage() {
  const { scenario } = useScenario();
  const { entity } = useEntity();
  const { drivers, updateDriverValue } = useDriverValues(scenario.id, entity.id);

  return (
    <PageLayout title="Planning">
      <PlanningToolbar scenario={scenario} entity={entity} />
      <PlanningGrid
        drivers={drivers}
        periods={periods}
        onCellChange={async (driverId, periodId, value) => {
          await updateDriverValue(driverId, periodId, value);
          // Triggers recalculation and updates dependent cells
        }}
      />
    </PageLayout>
  );
}
```

**Testing:**
- Grid displays drivers as rows and periods (months) as columns
- Clicking a cell makes it editable; pressing Enter saves the value
- After saving a driver value, dependent formula cells update within 2 seconds
- Formula cells are visually distinct (greyed background) and not directly editable
- Tab key moves to the next cell; Shift+Tab moves backward
- Pasting a row of 12 monthly values from Excel works correctly
- Undo (Ctrl+Z) reverts the last cell change
- Grid handles 200 rows x 24 columns without scroll performance issues

---

## Phase 4: Scenarios, Versioning & Approval Workflows

**Goal:** Implement scenario management (budget, forecast, what-if), scenario branching, side-by-side comparison, and multi-step approval workflows.

**Duration:** 3-4 weeks

### Task 4.1: Scenario CRUD & Branching

**What:** Create the scenario table, API endpoints for creating/branching/comparing scenarios, and the concept of scenario types (budget, forecast, actual, what-if).

**Design:**

```sql
-- migrations/006_scenarios.sql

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
    approval_chain  JSONB NOT NULL DEFAULT '[]',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, name, fiscal_year)
);
```

```typescript
// apps/api/src/modules/scenarios/service.ts
export async function branchScenario(
  tenantId: string,
  baseScenarioId: string,
  name: string,
  createdBy: string
): Promise<Scenario> {
  // 1. Create new scenario with base_scenario_id reference
  // 2. Deep-copy all financial_entry rows from base scenario
  // 3. Deep-copy all driver_value rows from base scenario
  // 4. Deep-copy all headcount_entry rows from base scenario
  // 5. Return the new scenario
}
```

**Testing:**
- Create "Budget 2026" with type "budget" returns 201
- Create "What-If: Aggressive Hiring" branched from "Budget 2026" copies all financial and driver data
- Branched scenario has `base_scenario_id` pointing to the parent
- Branched scenario starts in "draft" status regardless of parent status
- Modifying the branched scenario does NOT affect the parent scenario
- Listing scenarios returns all scenarios for the tenant with status badges
- Scenario names must be unique within a tenant and fiscal year
- Branching a scenario with 5,000 financial entries completes in < 10 seconds
- Deleting a scenario with status "locked" returns 400

### Task 4.2: Financial Entry Table

**What:** Create the core financial_entry table that stores plan and actual amounts at the intersection of scenario/entity/account/period.

**Design:**

```sql
-- migrations/007_financial_entries.sql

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
    source          TEXT DEFAULT 'manual'
        CHECK (source IN ('manual', 'imported', 'calculated', 'ai_suggested')),
    notes           TEXT,
    last_modified_by UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_fe_unique ON financial_entry(
    tenant_id, scenario_id, entity_id, account_id, period_id,
    md5(dimensions::TEXT)
);
```

**Testing:**
- Create financial entry for account "4100", period "2026-M01", amount 150,000 returns 201
- Duplicate entry (same scenario/entity/account/period/dimensions) returns 409
- Entries with different dimensions (e.g., `{region: "NA"}` vs `{region: "EMEA"}`) are stored separately
- Bulk upsert of 500 entries completes in < 2 seconds
- Querying entries filtered by `dimensions @> '{"region": "NA"}'` returns correct subset
- Entry with `source: "calculated"` is marked as formula-derived

### Task 4.3: Approval Workflow

**What:** Implement multi-step approval workflows for scenario status transitions (draft -> submitted -> approved -> locked).

**Design:**

```typescript
// apps/api/src/modules/scenarios/approval-service.ts
export async function submitForApproval(
  scenarioId: string,
  submittedBy: string
): Promise<Scenario> {
  // 1. Validate scenario is in 'draft' status
  // 2. Load approval chain from scenario.approval_chain or tenant config
  // 3. Set status to 'submitted'
  // 4. Notify first approver (via webhook/email placeholder)
  // 5. Record in audit log
}

export async function approveStep(
  scenarioId: string,
  approverId: string,
  step: number,
  comment?: string
): Promise<Scenario> {
  // 1. Validate approver matches the expected approver for this step
  // 2. Update approval_chain JSONB: set step status to 'approved', acted_at
  // 3. If all steps approved, set scenario status to 'approved'
  // 4. Record in audit log
}
```

**Testing:**
- Submitting a draft scenario changes status to "submitted"
- Submitting a non-draft scenario returns 400
- Approver for step 1 can approve; wrong approver returns 403
- After all approval steps complete, scenario status becomes "approved"
- Rejecting at any step sets scenario status back to "draft" with rejection comment
- Approved scenario can be locked (status "locked"); locked scenario prevents edits
- Editing a financial entry in a locked scenario returns 403
- Approval actions are recorded in audit log with approver, timestamp, and comment

### Task 4.4: Scenario Comparison API

**What:** Build the API endpoint that compares two scenarios side-by-side, computing variances at every account/period intersection.

**Design:**

```typescript
// apps/api/src/modules/scenarios/comparison-service.ts
export async function compareScenarios(
  tenantId: string,
  baseScenarioId: string,
  compareScenarioId: string,
  entityId?: string,
  accountType?: string
): Promise<ComparisonResult[]> {
  // SQL: FULL OUTER JOIN of financial entries from both scenarios
  // Compute: variance_amount, variance_pct, is_favorable
  // Return: sorted by account display_order, then period display_order
}
```

**Testing:**
- Comparing Budget vs Actuals returns variance for every account/period cell
- Account with budget 100,000 and actual 95,000 shows variance -5,000 (-5.0%)
- Revenue variance: actual > budget is favorable; expense variance: actual < budget is favorable
- Accounts present in one scenario but not the other show the missing side as 0
- Filtering by entity_id returns only that entity's comparison
- Filtering by account_type "revenue" returns only revenue accounts
- Response includes account hierarchy rollups (header accounts sum their children)

### Task 4.5: Frontend -- Scenario Management & Comparison

**What:** Build the scenario list page, scenario branching dialog, approval workflow UI, and side-by-side comparison view.

**Testing:**
- Scenario list shows all scenarios with status badges (draft=grey, submitted=yellow, approved=green, locked=blue)
- "Branch Scenario" button opens a dialog to name the new branch; creating it shows a loading spinner then navigates to the new scenario
- Approval workflow UI shows the approval chain as a stepper; current step is highlighted
- Approve/Reject buttons are only visible to the designated approver
- Comparison view shows two scenarios side-by-side with variance column
- Variance column is color-coded: green for favorable, red for unfavorable
- Material variances (> 10%) are highlighted with a warning icon

---

## Phase 5: ERP Integration & Actuals Loading

**Goal:** Build the integration framework for connecting to ERP/accounting systems and loading actuals data into the "Actuals" scenario.

**Duration:** 3-4 weeks

### Task 5.1: Data Source Configuration

**What:** Create the data source management system for configuring ERP connections with OAuth 2.0 credential management.

**Design:**

```sql
-- migrations/008_data_sources.sql

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    sync_status     JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- Create data source for QuickBooks with OAuth config returns 201
- Connection config is stored encrypted (sensitive fields like tokens)
- Updating a data source preserves existing sync_status
- Listing data sources shows last sync time and status for each
- Deleting a data source with pending imports prompts confirmation

### Task 5.2: QuickBooks Online Connector

**What:** Implement the first ERP connector for QuickBooks Online using OAuth 2.0 and the QuickBooks Accounting API.

**Design:**

```typescript
// apps/api/src/modules/integrations/connectors/quickbooks.ts
export class QuickBooksConnector implements ERPConnector {
  async authenticate(authCode: string): Promise<OAuthTokens> {
    // Exchange auth code for access/refresh tokens via QBO OAuth endpoint
  }

  async fetchTrialBalance(companyId: string, periodStart: Date, periodEnd: Date): Promise<TrialBalanceRow[]> {
    // GET /v3/company/{companyId}/reports/TrialBalance
    // Map QBO account categories to FPA account codes using config.account_mapping
  }

  async fetchTransactions(companyId: string, since: Date): Promise<Transaction[]> {
    // GET /v3/company/{companyId}/query?query=SELECT * FROM JournalEntry WHERE ...
  }

  async syncActuals(dataSourceId: string): Promise<SyncResult> {
    // 1. Fetch trial balance for the configured period
    // 2. Map QBO accounts to FPA accounts using account_mapping
    // 3. Upsert financial_entry rows into the "Actuals" scenario
    // 4. Update data_source.sync_status
    // 5. Record in audit log
  }
}
```

**Testing:**
- OAuth flow: redirect to QBO auth, callback with code, exchange for tokens, store encrypted
- Token refresh: expired access token triggers automatic refresh using refresh token
- Trial balance import: 100 QBO accounts map to FPA accounts and create financial entries
- Unmapped QBO accounts are flagged in the sync result (not silently dropped)
- Duplicate sync for the same period upserts (updates amounts, does not duplicate entries)
- Sync status updates to "success" with row count on completion
- Sync failure updates status to "error" with error message
- Sync runs as a BullMQ background job; large imports do not block the API

### Task 5.3: CSV Import & Xero Connector Stub

**What:** Implement CSV file import for actuals and a stub connector for Xero (second ERP target).

**Design:**

```typescript
// apps/api/src/modules/integrations/connectors/csv.ts
export class CSVImporter implements ERPConnector {
  async importFile(
    tenantId: string,
    scenarioId: string,
    file: Buffer,
    columnMapping: CSVColumnMapping
  ): Promise<SyncResult> {
    // 1. Parse CSV with configurable column mapping
    // 2. Validate: account codes exist, periods exist, amounts are numeric
    // 3. Preview first 10 rows for user confirmation
    // 4. Upsert financial entries on confirmation
  }
}
```

**Testing:**
- CSV with columns [account_code, period, amount] imports correctly
- CSV with custom column names uses the provided column mapping
- Invalid account codes are flagged in a validation report (row number, value, error)
- Invalid amounts (non-numeric) are flagged
- Preview mode returns first 10 rows without persisting
- Import of 10,000 rows completes in < 30 seconds
- UTF-8 and Windows-1252 encodings are handled
- Xero connector stub implements the interface and returns "not yet implemented"

### Task 5.4: Continuous Sync & Scheduling

**What:** Implement scheduled sync jobs that periodically pull actuals from connected ERPs for continuous reforecast support.

**Design:**

```typescript
// apps/api/src/modules/integrations/sync-scheduler.ts
export function registerSyncJobs(queue: Queue) {
  // For each data source with sync_schedule != 'manual':
  // Schedule a repeating BullMQ job at the configured interval
  queue.add('erp-sync', { dataSourceId }, {
    repeat: { pattern: '0 */4 * * *' },  // every 4 hours
    attempts: 3,
    backoff: { type: 'exponential', delay: 60000 },
  });
}
```

**Testing:**
- Scheduled sync triggers at the configured interval (testable with short interval in dev)
- Failed sync retries up to 3 times with exponential backoff
- After 3 failures, sync status shows "error" with last error message and timestamp
- Manual "Sync Now" button triggers an immediate sync regardless of schedule
- Concurrent syncs for the same data source are prevented (job deduplication)
- Sync only imports data newer than the last successful sync cursor

### Task 5.5: Frontend -- Integration Setup & Sync Status

**What:** Build the UI for configuring data sources, running syncs, and viewing import history.

**Testing:**
- "Add Data Source" wizard walks through: select type (QuickBooks, Xero, CSV) -> configure connection -> map accounts -> test connection
- QuickBooks flow redirects to QBO OAuth consent screen and returns to app
- Account mapping UI shows QBO accounts on the left, FPA accounts on the right with drag-drop matching
- Sync status dashboard shows each data source with last sync time, row count, and status icon
- "Sync Now" button triggers an immediate sync with a progress indicator
- Import history shows past syncs with success/failure, row counts, and error details
- CSV import page has file upload, column mapping, preview, and confirm steps

---

## Phase 6: Financial Statements & Variance Reporting

**Goal:** Generate three-statement financial reports (P&L, Balance Sheet, Cash Flow) from plan/actual data, with budget-vs-actual variance analysis.

**Duration:** 3-4 weeks

### Task 6.1: P&L Statement Generator

**What:** Build the income statement report that aggregates financial entries by account hierarchy, respecting debit/credit conventions and account rollups.

**Design:**

```typescript
// apps/api/src/modules/reports/pnl-service.ts
export async function generatePnL(
  tenantId: string,
  scenarioId: string,
  entityId: string,
  fiscalYear: number,
  granularity: 'month' | 'quarter' | 'year'
): Promise<PnLReport> {
  // 1. Query financial entries for revenue + expense accounts
  // 2. Aggregate by account hierarchy using recursive CTE
  // 3. Apply debit/credit sign convention (revenue as positive, expense as negative)
  // 4. Compute subtotals: Gross Profit, Operating Income, Net Income
  // 5. Return structured report with header rows and detail rows

  const query = `
    WITH RECURSIVE account_tree AS (
      SELECT id, parent_id, code, name, account_type, balance_type,
             is_header, display_order, 0 AS depth
      FROM account
      WHERE tenant_id = $1 AND parent_id IS NULL
            AND account_type IN ('revenue', 'expense')
      UNION ALL
      SELECT a.id, a.parent_id, a.code, a.name, a.account_type, a.balance_type,
             a.is_header, a.display_order, at.depth + 1
      FROM account a
      JOIN account_tree at ON a.parent_id = at.id
    )
    SELECT
      at.code, at.name, at.account_type, at.is_header, at.depth,
      fc.period_key,
      COALESCE(SUM(fe.amount), 0) AS amount
    FROM account_tree at
    CROSS JOIN fiscal_calendar fc
    LEFT JOIN financial_entry fe
      ON fe.account_id = at.id AND fe.period_id = fc.id
      AND fe.scenario_id = $2 AND fe.entity_id = $3
    WHERE fc.tenant_id = $1 AND fc.fiscal_year = $4 AND fc.granularity = $5
    GROUP BY at.code, at.name, at.account_type, at.is_header,
             at.depth, at.display_order, fc.period_key, fc.display_order
    ORDER BY at.display_order, fc.display_order;
  `;
}
```

**Testing:**
- P&L for a scenario with revenue accounts (4100, 4200) and expense accounts (5100, 5200, 5300) returns correct subtotals
- Revenue amounts are shown as positive; expense amounts as negative
- Header accounts show the sum of their child accounts
- "Gross Profit" = Revenue - COGS
- "Net Income" = Revenue - all Expenses
- Monthly granularity returns 12 columns; quarterly returns 4; annual returns 1
- P&L with no financial entries returns all zeros (not empty)
- P&L respects custom dimension filtering (e.g., filter by region "NA")

### Task 6.2: Balance Sheet & Cash Flow Statement

**What:** Extend the report generator to produce Balance Sheet (point-in-time balances) and Cash Flow Statement (ASC 230 indirect method).

**Design:**

Balance Sheet: aggregates asset, liability, and equity accounts. Unlike P&L (period amounts), balance sheet shows cumulative balances at period end.

Cash Flow: derived from P&L and balance sheet movements using the indirect method (start with Net Income, adjust for non-cash items, add/subtract working capital changes).

**Testing:**
- Balance Sheet: Assets = Liabilities + Equity (accounting equation holds)
- Balance Sheet shows cumulative balances, not period-over-period changes
- Cash Flow: starts with Net Income from P&L
- Cash Flow: operating, investing, and financing sections classified by `account.metadata.cash_flow_classification`
- Cash Flow: ending cash equals beginning cash + net cash flow
- All three statements produce consistent results from the same underlying data

### Task 6.3: Variance Analysis Engine

**What:** Build the variance analysis service that compares any two scenarios and produces detailed variance reports with drill-down by account, entity, department, and custom dimensions.

**Design:**

```typescript
// apps/api/src/modules/reports/variance-service.ts
export interface VarianceRow {
  accountCode: string;
  accountName: string;
  periodKey: string;
  baseAmount: number;        // e.g., Budget
  compareAmount: number;     // e.g., Actuals
  varianceAmount: number;
  variancePct: number | null;
  isFavorable: boolean;
  materialityFlag: boolean;  // |variance_pct| > threshold
}

export async function generateVarianceReport(
  tenantId: string,
  baseScenarioId: string,
  compareScenarioId: string,
  options: {
    entityId?: string;
    accountTypes?: string[];
    materialityThreshold?: number;   // default 10%
    dimensionFilter?: Record<string, string>;
  }
): Promise<VarianceRow[]> { /* ... */ }
```

**Testing:**
- Revenue account: actual 120K vs budget 100K = +20K (+20.0%), favorable=true
- Expense account: actual 80K vs budget 100K = -20K (-20.0%), favorable=true (under-budget expense is favorable)
- Expense account: actual 120K vs budget 100K = +20K (+20.0%), favorable=false
- Budget 0, actual 50K = variance 50K, variance_pct = null (avoid division by zero)
- Materiality flag at 10% threshold: 5% variance is not flagged, 15% variance is flagged
- Drill-down by entity shows per-entity variances
- Drill-down by custom dimension (e.g., region) shows per-dimension variances
- Sorting by absolute variance percentage shows largest variances first

### Task 6.4: Frontend -- Financial Reports & Variance Dashboard

**What:** Build the report viewing pages with interactive financial statements and variance dashboards.

**Testing:**
- P&L report renders as a formatted table with account hierarchy indentation
- Header accounts are bold; detail accounts are regular weight
- Clicking a header account expands/collapses its children
- Period columns (months/quarters) are selectable via a toolbar toggle
- Variance dashboard shows a waterfall chart of the top 10 material variances
- Variance table is sortable by any column
- Color coding: green cells for favorable variances, red for unfavorable
- Print/PDF export produces a clean, branded report suitable for board presentation
- Report loads in < 2 seconds for a tenant with 500 accounts and 12 months

---

## Phase 7: Workforce & Headcount Planning

**Goal:** Build the workforce planning module for headcount modelling with compensation bands, benefit/tax calculations, and automatic roll-up to P&L expense accounts.

**Duration:** 3 weeks

### Task 7.1: Headcount Entry Table & Compensation Logic

**What:** Create the headcount planning table with role details stored in JSONB, and implement compensation calculation (base + benefits + taxes).

**Design:**

```sql
-- migrations/009_workforce.sql

CREATE TABLE headcount_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    scenario_id     UUID NOT NULL REFERENCES scenario(id),
    entity_id       UUID NOT NULL REFERENCES legal_entity(id),
    period_id       UUID NOT NULL REFERENCES fiscal_calendar(id),
    headcount       INTEGER NOT NULL DEFAULT 1,
    role_details    JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```typescript
// apps/api/src/modules/workforce/compensation-calc.ts
export function calculateTotalCost(roleDetails: RoleDetails): number {
  const baseSalary = roleDetails.base_salary;
  const benefitCost = baseSalary * (roleDetails.benefit_rate || 0.25);
  const taxCost = baseSalary * (roleDetails.tax_rate || 0);
  const equityValue = roleDetails.equity_grant_value || 0;
  const signingBonus = roleDetails.signing_bonus || 0;
  // Annualized total cost per head
  return baseSalary + benefitCost + taxCost + (equityValue + signingBonus) / 12;
}

export async function syncHeadcountToFinancials(
  tenantId: string,
  scenarioId: string,
  entityId: string
): Promise<void> {
  // 1. Sum headcount costs by department and period
  // 2. Map to expense accounts (5100 = Salaries, 5110 = Benefits, 5120 = Taxes)
  // 3. Upsert financial entries with source = 'calculated'
}
```

**Testing:**
- Create headcount entry: 5 Senior Engineers, L5, base $185K, benefit rate 25% = total $231,250/head/year
- Monthly financial entry for salaries account = (5 * 185,000) / 12 = $77,083.33
- Monthly financial entry for benefits account = (5 * 185,000 * 0.25) / 12 = $19,270.83
- Changing headcount from 5 to 7 triggers recalculation of salary and benefit entries
- Start_date in role_details prorates cost for partial months (hire in mid-month)
- Backfill positions (is_backfill: true) are tracked separately
- Headcount query grouped by department returns correct totals

### Task 7.2: Headcount Planning Grid

**What:** Build a planning grid specifically for workforce planning: rows are positions, columns are months, with inline editing.

**Testing:**
- Grid shows one row per unique role/department/band combination
- Columns show headcount per month with total cost row below
- Adding a new hire in July shows 0 headcount Jan-Jun, 1 headcount Jul-Dec
- Changing compensation band updates all affected months' costs
- Summary row shows total headcount and total cost per month
- Department filter shows only roles in the selected department
- Export to CSV includes all headcount details

---

## Phase 8: Multi-Entity Consolidation & Currency

**Goal:** Implement multi-entity financial consolidation with currency translation, intercompany elimination, and cumulative translation adjustment (CTA) tracking.

**Duration:** 3-4 weeks

### Task 8.1: Exchange Rate Management

**What:** Create exchange rate storage and management with support for spot, average, and historical rates.

**Design:**

```sql
-- migrations/010_consolidation.sql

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
    is_eliminated   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- Create exchange rate GBP/USD spot rate 1.2700 for 2026-03-31 returns 201
- Average rate for March 2026 is stored separately from spot rate
- Querying rate for a specific date returns the closest available rate (exact match first, then nearest prior date)
- Importing a CSV of 365 daily rates succeeds
- Historical rates cannot be modified after the period is locked

### Task 8.2: Currency Translation Engine

**What:** Translate entity financial entries from functional currency to reporting currency using appropriate rate types per account classification.

**Design:**

```typescript
// apps/api/src/modules/consolidation/translation-service.ts
export async function translateEntity(
  tenantId: string,
  scenarioId: string,
  entityId: string,
  reportingCurrency: string
): Promise<TranslationResult> {
  // Translation rules per GAAP/IFRS:
  // - Revenue & Expense accounts: average rate for the period
  // - Asset & Liability accounts: spot rate at period end
  // - Equity accounts: historical rate
  // - Retained Earnings: calculated (prior RE + translated NI)
  // - CTA (Cumulative Translation Adjustment): balancing entry in equity
}
```

**Testing:**
- UK subsidiary with GBP functional currency, USD reporting currency
- Revenue of GBP 100,000 with average rate 1.27 translates to USD 127,000
- Assets of GBP 500,000 with spot rate 1.25 translate to USD 625,000
- Equity at historical rate differs from current rate; difference goes to CTA
- CTA entry ensures Assets = Liabilities + Equity still balances
- Translation updates `amount_reporting` and `exchange_rate` columns on financial entries

### Task 8.3: Intercompany Elimination

**What:** Identify and eliminate intercompany transactions during consolidation (intercompany revenue/expense, receivables/payables).

**Testing:**
- US-HQ charges UK-SUB management fee of $50,000: both sides are identified
- Elimination removes the revenue from US-HQ P&L and the expense from UK-SUB P&L
- Intercompany receivable/payable are eliminated from both balance sheets
- Auto-matching detects matching amounts between entities; unmatched amounts are flagged
- Elimination journal entries are generated and visible in the consolidated view
- Net consolidated revenue excludes all intercompany amounts

### Task 8.4: Consolidated Financial Statements

**What:** Generate consolidated P&L, Balance Sheet, and Cash Flow that sum all entities, apply eliminations, and show CTA.

**Testing:**
- Consolidated P&L = sum of all entity P&Ls in reporting currency, minus intercompany eliminations
- Consolidated Balance Sheet balances (A = L + E) after all eliminations and CTA
- Drill-down from consolidated line item shows contribution by entity
- Entity with consolidation_method "equity" only contributes its share of net income, not full revenue/expense
- Report header shows "Consolidated" with reporting currency

---

## Phase 9: AI Layer -- Variance Commentary & Natural Language Query

**Goal:** Integrate LLM-powered AI for automated variance commentary and natural language querying of financial data.

**Duration:** 3-4 weeks

### Task 9.1: AI Service Setup (Python/FastAPI)

**What:** Set up the Python AI microservice with FastAPI, Claude API integration, and prompt engineering infrastructure.

**Design:**

```python
# apps/ai-service/app/main.py
from fastapi import FastAPI
from anthropic import Anthropic

app = FastAPI(title="FPA AI Service")
client = Anthropic()

@app.post("/api/v1/ai/variance-commentary")
async def variance_commentary(request: VarianceCommentaryRequest):
    # 1. Receive structured variance data from the API server
    # 2. Build prompt with financial context
    # 3. Call Claude API with prompt caching for repeated context
    # 4. Return structured commentary
    pass

@app.post("/api/v1/ai/nlq")
async def natural_language_query(request: NLQRequest):
    # 1. Receive natural language question
    # 2. Convert to SQL using schema context
    # 3. Execute query against read-only database connection
    # 4. Format results as natural language response
    pass
```

**Testing:**
- AI service health check returns 200
- Service starts and connects to the main API database (read-only)
- Claude API key is configured and authentication succeeds
- Request without valid API key returns 401
- Timeout handling: if Claude API takes > 30 seconds, return a timeout error

### Task 9.2: Variance Commentary Generation

**What:** Generate plain-English variance commentary for management reports by sending structured variance data to the Claude API.

**Design:**

```python
# apps/ai-service/app/services/commentary.py
COMMENTARY_PROMPT = """
You are an FP&A analyst generating variance commentary for a management report.

Given the following budget-vs-actual variance data:
{variance_data}

Generate a concise, professional commentary that:
1. Highlights the top 3-5 material variances by absolute dollar impact
2. For each variance, explain the likely driver (e.g., "Revenue was $50K above budget
   driven by higher-than-expected new customer acquisition")
3. Identifies any concerning trends
4. Recommends actions where appropriate

Format: 2-3 paragraphs of board-ready prose. No bullet points.
Currency: {currency}. Fiscal period: {period}.
"""

async def generate_commentary(
    variance_data: list[VarianceRow],
    currency: str,
    period: str,
    additional_context: str = ""
) -> str:
    response = await client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": COMMENTARY_PROMPT.format(
                variance_data=format_variance_table(variance_data),
                currency=currency,
                period=period,
            )
        }],
    )
    return response.content[0].text
```

**Testing:**
- Commentary generation for 20 variance rows returns coherent English prose in < 10 seconds
- Commentary mentions the top material variances by name and dollar amount
- Commentary uses the correct currency symbol (USD -> $, GBP -> pounds)
- Commentary does not hallucinate account names or amounts not in the input data
- Empty variance data returns a message indicating no material variances
- Commentary is deterministic enough to be useful (temperature=0 or low)
- Prompt caching reduces latency on repeated queries for the same tenant context

### Task 9.3: Natural Language Query (NLQ)

**What:** Allow users to ask financial questions in plain English ("What was Q1 revenue by product line?") and receive data-backed answers.

**Design:**

```python
# apps/ai-service/app/services/nlq.py
NLQ_SYSTEM_PROMPT = """
You are a financial data assistant for an FP&A platform. Convert user questions
into SQL queries against the following schema:

Tables: financial_entry, account, legal_entity, fiscal_calendar, scenario, driver_value
Key relationships: financial_entry.account_id -> account.id, etc.

Rules:
- Always filter by tenant_id = {tenant_id}
- Default to the current active budget scenario unless specified
- Use account.account_type to classify revenue vs expense
- Period keys follow format "2026-M01", "2026-Q1"
- Return the SQL query and a natural-language summary of results
- NEVER modify data (no INSERT, UPDATE, DELETE)
"""

async def answer_question(
    question: str,
    tenant_id: str,
    scenario_id: str
) -> NLQResponse:
    # 1. Generate SQL from natural language
    # 2. Validate SQL is read-only (no mutations)
    # 3. Execute against read-only DB connection
    # 4. Summarize results in natural language
    # 5. Return both the data and the summary
```

**Testing:**
- "What was total revenue in Q1 2026?" returns correct sum of revenue accounts for periods M01-M03
- "Show me the top 5 expense accounts by amount" returns a sorted list with correct amounts
- "How does headcount compare between budget and actuals?" returns a comparison
- SQL injection attempts ("DROP TABLE...") are blocked by read-only validation
- Ambiguous questions receive a clarification request, not a wrong answer
- Response includes both the data table and a natural language summary
- Unsupported questions (e.g., "What is the meaning of life?") receive a polite redirect

### Task 9.4: Frontend -- AI Chat Panel & Commentary Integration

**What:** Build the AI chat interface for NLQ and integrate commentary generation into the variance report view.

**Testing:**
- AI chat panel slides in from the right side of the screen
- Typing a question and pressing Enter sends the query and shows a loading indicator
- Response displays both a data table and a natural language summary
- "Generate Commentary" button on the variance report page produces a text block
- Commentary can be copied to clipboard or inserted into a report export
- Chat history is preserved within the session
- Error states (AI service down, timeout) show user-friendly messages

---

## Phase 10: SaaS Metrics Module

**Goal:** Build the optional SaaS metrics module for subscription tracking, MRR movements, and SaaS KPI calculation (ARR, NRR, churn, CAC, LTV).

**Duration:** 2-3 weeks

### Task 10.1: Subscription & MRR Tables

**What:** Create the subscription tracking and MRR movement tables with cohort analysis support.

**Design:**

```sql
-- migrations/011_saas_metrics.sql

CREATE TABLE subscription (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     TEXT NOT NULL,
    customer_name   TEXT NOT NULL,
    mrr             NUMERIC(14, 2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    status          TEXT NOT NULL CHECK (status IN ('active', 'churned', 'paused', 'trial')),
    cohort_month    TEXT NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- Create subscription with MRR $10,000 and cohort "2025-06" returns 201
- ARR is correctly calculated as MRR * 12 = $120,000
- MRR movement of type "expansion" with amount $2,000 updates subscription MRR to $12,000
- Churned subscription status changes to "churned" with churn MRR movement
- Cohort analysis query groups subscriptions by signup month

### Task 10.2: SaaS KPI Calculator

**What:** Compute period-level SaaS metrics: total MRR/ARR, net new MRR, logo churn rate, revenue churn rate, NRR, CAC, LTV, LTV/CAC ratio.

**Design:**

```typescript
// apps/api/src/modules/saas-metrics/kpi-calculator.ts
export async function calculateSaaSKPIs(
  tenantId: string,
  periodKey: string
): Promise<SaaSMetricsSnapshot> {
  const movements = await getMRRMovements(tenantId, periodKey);
  const priorMRR = await getTotalMRR(tenantId, previousPeriod(periodKey));

  const newMRR = sum(movements.filter(m => m.type === 'new'));
  const expansionMRR = sum(movements.filter(m => m.type === 'expansion'));
  const contractionMRR = sum(movements.filter(m => m.type === 'contraction'));
  const churnedMRR = sum(movements.filter(m => m.type === 'churn'));
  const netNewMRR = newMRR + expansionMRR - contractionMRR - churnedMRR;
  const totalMRR = priorMRR + netNewMRR;

  const nrr = (priorMRR + expansionMRR - contractionMRR - churnedMRR) / priorMRR;
  const logoChurnRate = churnedCustomerCount / priorCustomerCount;
  const revenueChurnRate = churnedMRR / priorMRR;

  return { totalMRR, totalARR: totalMRR * 12, newMRR, expansionMRR,
           contractionMRR, churnedMRR, netNewMRR, nrr, logoChurnRate,
           revenueChurnRate, /* ... */ };
}
```

**Testing:**
- Prior MRR $100K + new $10K + expansion $5K - contraction $2K - churn $3K = total MRR $110K
- NRR = ($100K + $5K - $2K - $3K) / $100K = 100% = 1.00
- Logo churn: 2 customers churned out of 100 = 2.0%
- Revenue churn: $3K churned out of $100K = 3.0%
- ARR = MRR * 12 = $1,320K
- Period with zero prior MRR handles gracefully (avoid division by zero)

### Task 10.3: Frontend -- SaaS Metrics Dashboard

**What:** Build the SaaS metrics dashboard with MRR waterfall chart, cohort retention grid, and KPI tiles.

**Testing:**
- KPI tiles show current MRR, ARR, NRR, logo churn rate, customer count
- MRR waterfall chart shows new + expansion - contraction - churn = net new per month
- Cohort retention grid shows monthly retention percentage by signup cohort
- Stripe import (if configured) pulls subscription data automatically
- CSV import for subscription data works with column mapping

---

## Phase 11: AI Layer -- Driver Discovery & Scenario Generation

**Goal:** Implement advanced AI features: automated statistical driver discovery and conversational scenario generation from plain-English prompts.

**Duration:** 3-4 weeks

### Task 11.1: Automated Driver Discovery

**What:** Analyse historical data to discover statistical correlations between operational metrics (driver values) and financial outcomes.

**Design:**

```python
# apps/ai-service/app/services/driver_discovery.py
import pandas as pd
from scipy import stats
from sklearn.linear_model import LinearRegression

async def discover_drivers(
    tenant_id: str,
    target_account_code: str,
    lookback_months: int = 24,
    min_correlation: float = 0.7
) -> list[DriverCorrelation]:
    # 1. Load historical actuals for the target account
    # 2. Load all driver values for the same periods
    # 3. Compute Pearson correlation between each driver and the account
    # 4. Run linear regression for drivers above threshold
    # 5. Return ranked list of discovered drivers with:
    #    - correlation coefficient
    #    - p-value
    #    - regression coefficient (sensitivity)
    #    - plain-English explanation

    target_series = await load_account_history(tenant_id, target_account_code, lookback_months)
    driver_series = await load_all_driver_history(tenant_id, lookback_months)

    correlations = []
    for driver_code, values in driver_series.items():
        r, p = stats.pearsonr(target_series, values)
        if abs(r) >= min_correlation and p < 0.05:
            reg = LinearRegression().fit(values.reshape(-1, 1), target_series)
            correlations.append(DriverCorrelation(
                driver_code=driver_code,
                correlation=r,
                p_value=p,
                coefficient=reg.coef_[0],
                explanation=f"A 1-unit increase in {driver_code} is associated with "
                           f"a ${reg.coef_[0]:,.0f} change in {target_account_code}"
            ))

    return sorted(correlations, key=lambda x: abs(x.correlation), reverse=True)
```

**Testing:**
- Given 24 months of revenue data and driver values (headcount, deal_count, avg_deal_size), discover that deal_count * avg_deal_size has the highest correlation to revenue
- Discovered driver with r=0.92, p<0.01 is ranked first
- Driver with r=0.30 is excluded (below 0.7 threshold)
- Explanation text is accurate and human-readable
- Discovery with < 6 months of data returns a warning about insufficient history
- Discovery with no correlating drivers returns an empty result, not an error
- API response includes the option to "Apply" a discovered driver as a formula

### Task 11.2: Conversational Scenario Generation

**What:** Allow users to describe scenarios in plain English ("What if we hire 20 engineers in Q3 and churn increases 5%?") and automatically generate a branched scenario with the described changes.

**Design:**

```python
# apps/ai-service/app/services/scenario_gen.py
SCENARIO_GEN_PROMPT = """
You are an FP&A scenario modeler. Given a natural-language scenario description and
the current model structure, generate a structured list of changes to apply.

Current model drivers: {driver_list}
Current accounts: {account_list}
Current headcount: {headcount_summary}
Base scenario: {base_scenario_name} ({base_scenario_type})

User request: {user_request}

Generate a JSON array of changes:
[
  {"type": "driver_change", "driver_code": "...", "period_keys": [...], "new_value": ...},
  {"type": "headcount_change", "department": "...", "period_key": "...", "headcount_delta": ..., "role": "...", "band": "..."},
  {"type": "assumption_note", "text": "..."}
]

Be precise. Only change what the user described. If the request is ambiguous, ask for clarification.
"""

async def generate_scenario_from_prompt(
    tenant_id: str,
    base_scenario_id: str,
    user_prompt: str
) -> ScenarioChangeSet:
    # 1. Load model context (drivers, accounts, headcount)
    # 2. Send to Claude with the system prompt
    # 3. Parse the structured response
    # 4. Validate all referenced drivers, accounts, periods exist
    # 5. Return the change set for user review before applying
```

**Testing:**
- "Hire 20 engineers in Q3" generates headcount changes for July, August, September with correct department and band
- "Increase churn by 5 percentage points" generates driver_change for churn_rate adding 0.05 to existing value
- "Cut marketing spend by 30% in H2" generates financial entry changes for marketing expense accounts in Jul-Dec
- Generated changes are returned for review, NOT automatically applied
- After user confirms, changes are applied by branching the base scenario and modifying the branch
- Ambiguous prompt ("make things better") returns a clarification request
- Invalid references (non-existent driver code) are caught during validation

### Task 11.3: Frontend -- AI Discovery & Scenario Chat

**What:** Build the UI for reviewing driver discovery results and for the conversational scenario generation flow.

**Testing:**
- Driver discovery results show a ranked table with correlation bars and "Apply" buttons
- Clicking "Apply" creates a driver-account link with the discovered formula
- Scenario generation chat shows a text input; user types a prompt and sees proposed changes
- Proposed changes are displayed as a diff-like view (before/after for each change)
- "Apply" button branches the scenario and applies all changes
- "Edit" button allows modifying individual changes before applying
- Loading states and error handling for AI service timeouts

---

## Phase 12: Export, Compliance & Production Hardening

**Goal:** Add XBRL export, board pack generation, production security hardening, and operational readiness.

**Duration:** 3-4 weeks

### Task 12.1: XBRL Export

**What:** Map financial data to XBRL taxonomy elements and generate Inline XBRL output for SEC regulatory submissions.

**Design:**

```typescript
// apps/api/src/modules/reports/xbrl-export.ts
export async function generateXBRL(
  tenantId: string,
  scenarioId: string,
  entityId: string,
  fiscalYear: number,
  taxonomy: string  // "2026-US-GAAP"
): Promise<XBRLDocument> {
  // 1. Load financial entries for the entity/scenario/year
  // 2. For each account with an xbrl_element in metadata, map the amount
  // 3. Generate XBRL instance document with:
  //    - Context elements (entity, period, scenario)
  //    - Unit elements (currency)
  //    - Fact elements (amounts mapped to taxonomy elements)
  // 4. Validate against EDGAR filing specification
  // 5. Return as XML string
}
```

**Testing:**
- Revenue account mapped to "us-gaap:Revenues" produces correct XBRL fact element
- Period context uses ISO 8601 duration (P1Y for annual, P3M for quarterly)
- Currency unit uses ISO 4217 code
- Generated XBRL validates against the 2026 US GAAP taxonomy XSD
- Accounts without XBRL mappings are excluded with a warning
- Export includes both instant (balance sheet) and duration (P&L) period types

### Task 12.2: Board Pack Export (PDF/PPTX)

**What:** Generate formatted board pack exports with financial statements, variance analysis, charts, and AI-generated commentary.

**Testing:**
- PDF export produces a multi-page document with: cover page, P&L, Balance Sheet, Cash Flow, Variance Analysis, Commentary
- Charts (waterfall, bar, line) render correctly in the PDF
- PowerPoint export produces slides with the same content
- Branding (logo, colours) is configurable per tenant
- Export completes in < 30 seconds for a full board pack

### Task 12.3: Security Hardening

**What:** Implement production security measures: API rate limiting, input sanitization, encryption at rest, CORS policy, CSP headers.

**Testing:**
- Rate limiting: 100 requests/minute per user; 429 returned on excess
- SQL injection via JSONB dimension values is impossible (parameterised queries)
- XSS via account names is prevented (output encoding in frontend)
- CORS: only allowed origins can make API requests
- CSP headers prevent inline script execution
- Sensitive config (OAuth tokens, API keys) is encrypted at rest in the database
- All API responses include appropriate cache-control headers
- Authentication tokens expire after 1 hour; refresh tokens after 30 days
- Failed login attempts trigger account lockout after 5 failures

### Task 12.4: MCP Server for AI Agent Integration

**What:** Expose an MCP (Model Context Protocol) server so external AI agents can query plan data, execute scenarios, and retrieve variance explanations.

**Design:**

```typescript
// apps/api/src/modules/mcp/server.ts
export const mcpTools = [
  {
    name: 'get_financial_summary',
    description: 'Get P&L, Balance Sheet, or Cash Flow for a scenario and period',
    parameters: { scenario_name: 'string', statement: 'string', period: 'string' },
  },
  {
    name: 'get_variance',
    description: 'Compare two scenarios and return material variances',
    parameters: { base_scenario: 'string', compare_scenario: 'string' },
  },
  {
    name: 'ask_financial_question',
    description: 'Ask a natural language question about the financial plan',
    parameters: { question: 'string' },
  },
];
```

**Testing:**
- MCP server responds to tool discovery requests with correct schema
- `get_financial_summary` returns formatted financial data
- `get_variance` returns material variances with explanations
- `ask_financial_question` proxies to the NLQ service
- Authentication is enforced (API key or OAuth token)
- Rate limiting applies to MCP endpoints

### Task 12.5: Observability, Monitoring & Documentation

**What:** Set up OpenTelemetry tracing, Prometheus metrics, health dashboards, and API documentation.

**Testing:**
- API requests produce distributed traces visible in Jaeger/Grafana
- Key metrics are exposed: request latency (p50, p95, p99), error rate, recalculation time, DB connection pool utilization
- Alert rules fire for: error rate > 5%, p99 latency > 5s, DB connection pool > 80%
- OpenAPI 3.1 spec is published and accessible at `/api/v1/docs`
- API documentation includes request/response examples for every endpoint
- README and CONTRIBUTING docs are complete for open-source launch

---

## Definition of Done

A phase is considered **done** when ALL of the following criteria are met:

### Code Quality
- [ ] All tasks in the phase are implemented and code-reviewed
- [ ] TypeScript strict mode passes with zero errors
- [ ] Rust code compiles with zero warnings (`cargo clippy -- -D warnings`)
- [ ] ESLint and Prettier pass with zero violations
- [ ] No `any` types in TypeScript (exceptions must be documented)

### Testing
- [ ] Unit tests cover all business logic with >= 80% line coverage
- [ ] Integration tests cover all API endpoints (happy path + error cases)
- [ ] Database migrations run forward and backward without data loss
- [ ] All specific test cases listed in the phase pass
- [ ] Performance benchmarks meet stated thresholds (where specified)

### Security
- [ ] No secrets in code or configuration files
- [ ] All user inputs are validated (Zod schemas on API, parameterised SQL queries)
- [ ] RLS policies enforced on all tenant-scoped tables
- [ ] Authentication required on all non-health endpoints

### Documentation
- [ ] API endpoints documented in OpenAPI spec (auto-generated from Fastify schemas)
- [ ] Database migration includes comments explaining non-obvious design decisions
- [ ] Complex algorithms (DAG sort, formula evaluation, consolidation logic) have inline documentation
- [ ] CHANGELOG updated with summary of changes in this phase

### Deployment
- [ ] Docker images build successfully
- [ ] `docker compose up` starts the full stack from scratch
- [ ] CI pipeline passes (lint, test, build) on the phase branch
- [ ] No breaking changes to existing API contracts (or migration guide provided)
- [ ] Database migration is backward-compatible (can roll back without data loss)
