# Database & Access Control Design

## Overview

AtlasFlow's data model supports a multi-tenant shelter operations workflow: client presence and occupancy, compliance inspections, case documentation, and a full audit trail — built on an organization-scoped schema with access rules enforced at the database layer.

- **20-table schema** covering the operational domain (presence/occupancy, inspections, case documentation, audit logging, and supporting reference data)
- **63 Row-Level Security policies** enforcing role-based access at the database layer
- **5 permission tiers**: super admin, org admin, director, case manager, ops staff — each with a defined, minimal set of allowed operations

Exact table names, column definitions, and policy SQL are not published here — this document explains the *approach*, not the literal schema.

## Tenant isolation, conceptually

Every tenant-scoped table carries an organization reference. Row-Level Security policies are based on the requesting user's role and organization, so access is enforced by the database engine rather than by application-layer checks alone. The diagram below shows the general pattern, not the exact logic of each policy.

```
Tenant isolation (conceptual)

User request
    |
    v
Session carries: user id, organization id, role
    |
    v
Query reaches PostgreSQL
    |
    v
RLS policy checks: does this row's organization match
                    the session's organization?  ---> if no, row is invisible
    |
    v
Role-based policy checks: does this role permit
                    this operation on this table? ---> if no, operation is denied
    |
    v
Result: only authorized rows, only for authorized operations
```

## Role tiers (conceptual mapping)

| Tier | General scope |
|---|---|
| Super admin | Cross-organization administrative access (platform level) |
| Org admin | Full access within their own organization |
| Director | Approval/oversight actions within their organization (e.g., shift-report approval) |
| Case manager | Day-to-day case and client-facing operations within their organization |
| Ops staff | Operational tasks (e.g., presence/occupancy logging) within their organization |

This is a conceptual mapping to explain the design, not a literal listing of the actual role permissions or policy logic.

## Audit trail

Every action that changes access-relevant state (a correction, an approval, a status change) is recorded with enough context to answer "who changed what, and when" — supporting both DHS compliance requirements and internal dispute resolution. The audit log itself is also protected by Row-Level Security.
