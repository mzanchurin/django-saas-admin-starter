# django-saas-admin-starter

Starter template for a **SaaS admin panel** built with Django, DRF, and PostgreSQL schemas (multi-tenant).  
The project demonstrates tenant isolation, role-based permissions, an admin panel for operators, and a billing stub ready to be integrated with real payment providers.

---

## Goals

This repository is meant to showcase:

- A basic **SaaS architecture** on top of Django
- **Multi-tenancy** using PostgreSQL schemas (one schema per tenant or shared schema with tenant scoping)
- **Role-based access control (RBAC)** inside each tenant
- A simple **admin panel** for operators and tenant admins
- A **billing stub** to illustrate how subscription/billing could be wired in

It is not intended to be a full production framework, but a **portfolio-ready starter**.

---

## Tech stack

- **Language:** Python
- **Web framework:** Django
- **API:** Django REST Framework (DRF)
- **Database:** PostgreSQL (with schemas for multi-tenancy)
- **Auth & permissions:** Django auth + DRF permissions
- **Admin UI:** Django Admin + minimal custom views

---

## Key concepts

### Tenants

A *tenant* represents a customer / company / workspace in a SaaS product.  
Each tenant has:

- Its own data, isolated from other tenants
- Its own users
- Its own roles and permissions
- Its own subscription/billing status (via billing stub)

### Multi-tenancy with PostgreSQL schemas

There are two classic patterns:

1. **Schema-per-tenant**  
   Each tenant lives in its own PostgreSQL schema. A middleware or DB router switches `search_path` based on the current tenant.

2. **Shared schema with tenant foreign key**  
   All tenants share the same tables, scoped by a `tenant` FK.

This starter is designed to illustrate the **schema-based** approach (conceptually) but can be adapted for shared-schema if needed.

---

## Features

### 1. Tenant isolation (multi-tenant)

- `Tenant` model for storing basic info:
  - Name, slug/subdomain, schema name
  - Created/updated timestamps
  - Billing status (via billing stub)
- Middleware or DB routing layer that:
  - Resolves the current tenant based on:
    - Subdomain, header, or JWT claim (depending on configuration)
  - Switches PostgreSQL schema for each request
- Constraints to ensure:
  - No cross-tenant data leaks
  - Admin/operator views that can explicitly switch tenants (for support)

### 2. Roles and permissions

- Role-based access control inside each tenant:
  - Example roles:
    - `owner` – full access for that tenant
    - `admin` – manage users/settings for that tenant
    - `member` – normal application user
    - `read_only` – limited read-only access
- DRF permissions:
  - Check that:
    - User belongs to the current tenant
    - User has the required role/permission for the endpoint
- Example mappings:
  - Only `owner`/`admin` can invite new users to a tenant.
  - Only `owner` can change billing plan (via billing stub).
  - `member` can access business data within that tenant.

### 3. Admin panel (SaaS operator + tenant admin)

Two “admin” perspectives:

1. **Platform operator (global admin)**
   - Access to all tenants
   - Can:
     - Create new tenants
     - Suspend tenants
     - View high-level metrics per tenant
   - Exposed mainly via Django Admin and/or DRF endpoints restricted to staff.

2. **Tenant admin (owner/admin role inside a tenant)**
   - Only sees data within their tenant
   - Can:
     - Manage users in that tenant
     - Assign roles (member/admin/read_only)
     - View tenant-specific audit log / settings
   - Exposed via DRF + basic HTML admin-like pages (or pure API for a future SPA).

### 4. Billing stub

A **billing stub** is included to show where billing logic would plug in:

- `BillingPlan` model:
  - Plan name (e.g. Free, Pro, Enterprise)
  - Limits (e.g. max users, max storage, feature flags)
- `Subscription` model:
  - `tenant`
  - `plan`
  - Status (trialing/active/past_due/canceled)
  - Trial start/end
  - Period start/end

The stub does **not** integrate with real payment providers (Stripe, Paddle, etc.), but is structured so that integration points are clear:

- Endpoints like:
  - `POST /api/billing/tenant/<tenant_id>/change-plan/`
  - `GET /api/billing/tenant/<tenant_id>/subscription/`
- Placeholders for:
  - Webhook handlers (e.g. `/webhooks/stripe/`)
  - Redirect URLs (checkout, customer portal)

---

## Architecture & Components

> Exact module/file names can be adjusted when implementing the code.  
> This is a conceptual layout.

### Models

- `saas_app.models.Tenant`
  - Tenant metadata and schema name
- `saas_app.models.TenantUser`
  - Link between Django `User` and `Tenant`
  - Role field (owner/admin/member/read_only)
- `saas_app.models.BillingPlan`
  - Plan configuration and limits
- `saas_app.models.Subscription`
  - Current subscription state per tenant

(Optional: an `AuditLog` model for tracking important actions.)

### Multi-tenancy layer

- `saas_app.middleware.CurrentTenantMiddleware`
  - Resolves tenant from request (subdomain/header/token)
  - Stores current tenant in thread-local or request state
- `saas_app.db_router.TenantRouter` or a custom connection wrapper
  - Adjusts PostgreSQL `search_path` for the current tenant
- Management commands:
  - `create_tenant` – create tenant + schema + migrations

### API (DRF)

- Authentication:
  - Standard Django/DRF auth (can later be combined with JWT from the auth project).
- Key endpoints:
  - `POST /api/tenants/` (operator only, or self-service sign-up)
  - `GET /api/tenants/me/` – current tenant info
  - `GET /api/tenants/<id>/` – operator-only tenant detail
  - `POST /api/tenants/<id>/users/` – invite/add users, set roles
  - `PATCH /api/tenants/<id>/users/<user_id>/role/` – update role

- Billing stub endpoints:
  - `GET /api/billing/plans/` – list available plans
  - `GET /api/billing/tenant/<tenant_id>/subscription/`
  - `POST /api/billing/tenant/<tenant_id>/change-plan/`

### Admin panel

- **Django Admin:**
  - `Tenant`, `BillingPlan`, `Subscription`, `TenantUser` registered for operator use
- Optional **custom HTML pages**:
  - Tenant admin dashboard:
    - Tenant profile
    - User management (within tenant)
    - Billing plan info (read-only or via stub actions)

---

## Typical flows

### 1. Tenant creation (operator flow)

1. Operator logs into Django Admin.
2. Creates a new `Tenant` record.
3. Management logic creates the PostgreSQL schema, runs migrations.
4. Operator optionally creates a first `TenantUser` with role `owner`.

### 2. Self-service sign-up (SaaS flow)

1. User hits `POST /api/tenants/` (sign-up endpoint).
2. New `Tenant` created with default plan (e.g. Free or Trial).
3. New Django `User` created or linked, and `TenantUser` with role `owner`.
4. Tenant schema is created and initialized.

### 3. Tenant-scoped access

1. User logs into the system (auth is out of scope for this project, can be combined with another auth project).
2. Request includes:
   - Subdomain (e.g. `acme.example.com`), or
   - Tenant header, or
   - Tenant ID in token
3. Middleware resolves current tenant and sets DB schema accordingly.
4. All queries go against the tenant’s schema.

### 4. Role & permissions

1. A tenant owner accesses the “Users” section.
2. Owner invites another user and assigns role `admin` or `member`.
3. API endpoints check:
   - User belongs to the current tenant
   - User has a role allowed for the action
4. Unauthorized actions are blocked (403).

### 5. Billing stub flow

1. Tenant owner opens billing page:
   - Current plan, limits, status from `Subscription`.
2. Owner selects a new plan via:
   - `POST /api/billing/tenant/<tenant_id>/change-plan/`
3. Stub updates `Subscription` without real payment.
4. Integration points exist where real billing provider hooks could be added later.

---

## Getting started (conceptual)

> This is a suggested flow for when the project is implemented.  
> Actual commands and file names may differ.

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/django-saas-admin-starter.git
cd django-saas-admin-starter
