# Feature Specifications

Spec-driven development (SDD) source of truth for **this** application.  
No application code may be written unless it maps to a requirement in one of these files.

**Methodology:** [framework.md](./framework.md) — how to write, trace, and ship feature specs.  
**Student guide (requirements):** [writing-feature-requirements.md](./writing-feature-requirements.md) — stories, FRs, initial data model, Gherkin AC.  
**Student guide (design):** [writing-feature-design.md](./writing-feature-design.md) — ownership, API, screens, test map, DoD, out of scope.  
**Student guide (living reference):** [reference/writing-living-reference.md](./reference/writing-living-reference.md) — update api / data-model / behavior in the same PR.

*(Examples in the writing guides often cite the OC CS Speckit Todo sample app — use them as patterns for your product.)*

**Sprints** live in your agile tool — they are **not** part of these specs.

## Feature catalog

| ID | File | Branch | Depends on |
|----|------|--------|------------|
| 1 | [feature-1-user-authorization.md](./feature-1-user-authorization.md) | `feature/1-user-authorization` | — |
| 2 | [feature-2-company-and-warehouse-maintenance.md](./feature-2-company-and-warehouse-maintenance.md) | `feature/2-company-and-warehouse-maintenance` | 1 |
| 3 | [feature-3-item-maintenance.md](./feature-3-item-maintenance.md) | `feature/3-item-maintenance` | 1 |
| 4 | [feature-4-worker-maintenance.md](./feature-4-worker-maintenance.md) | `feature/4-worker-maintenance` | 1, 2 |
| 5 | [feature-5-supplier-maintenance.md](./feature-5-supplier-maintenance.md) | `feature/5-supplier-maintenance` | 1, 3 |
| 6 | [feature-6-customer-maintenance.md](./feature-6-customer-maintenance.md) | `feature/6-customer-maintenance` | 1 |
| 7 | [feature-7-route-maintenance.md](./feature-7-route-maintenance.md) | `feature/7-route-maintenance` | 2, 4, 6 |
| 8 | [feature-8-inventory-management.md](./feature-8-inventory-management.md) | `feature/8-inventory-management` | 2, 3, 4 |
| 9 | [feature-9-supplier-orders.md](./feature-9-supplier-orders.md) | `feature/9-supplier-orders` | 2, 3, 5 |
| 10 | [feature-10-supplier-order-receiving.md](./feature-10-supplier-order-receiving.md) | `feature/10-supplier-order-receiving` | 8, 9 |
| 11 | [feature-11-put-away.md](./feature-11-put-away.md) | `feature/11-put-away` | 8, 10 |
| 12 | [feature-12-customer-orders.md](./feature-12-customer-orders.md) | `feature/12-customer-orders` | 3, 6, 7, 8 |
| 13 | [feature-13-order-picking.md](./feature-13-order-picking.md) | `feature/13-order-picking` | 8, 12 |
| 14 | [feature-14-order-shipping.md](./feature-14-order-shipping.md) | `feature/14-order-shipping` | 7, 8, 13 |
| 15 | [feature-15-order-delivery.md](./feature-15-order-delivery.md) | `feature/15-order-delivery` | 4, 14 |
| 16 | [feature-16-manager-reports.md](./feature-16-manager-reports.md) | `feature/16-manager-reports` | 8, 10, 13, 14, 15 |

New features: follow [framework.md](./framework.md#feature-spec-template) — **Status**, **Input**, **FR-00N**, **SC-00N**, **Key Entities**, Gherkin, **Agent implementation request**, **Definition of Done**.

**Branch roles:** `main` = scaffold-only starter kit · `dev` = integration · `feature/N-*` = feature work (branch from `dev`).

## Living reference

Keep snapshots in sync when schema, API, or product rules change — **in the same PR as implementation** (required DoD; see [Merge checklist + Agility sync](./framework.md#merge-checklist--agility-sync)). Each `feature-N-*.md` includes an **Agent implementation request** block so Cursor updates reference during implementation ([framework.md](./framework.md#agent-implementation-request)). Spec evolution after merge: [prefer a new feature delta](./framework.md#spec-evolution-after-merge).

| File | Purpose |
|------|---------|
| [reference/README.md](./reference/README.md) | How to maintain reference docs |
| [reference/writing-living-reference.md](./reference/writing-living-reference.md) | Student guide — writing/updating living reference |
| [reference/data-model.md](./reference/data-model.md) | Current database tables (update in feature PR when schema changes) |
| [reference/api.md](./reference/api.md) | Current REST API (update in feature PR when API changes) |
| [reference/behavior.md](./reference/behavior.md) | Current product rules (update in feature PR when rules change) |

## Related

- Cursor rules: `.cursor/rules/`
- ADRs: `docs/adr/`
- Quality attributes (NFRs): `docs/nfr/`
- Starter kit notes: `docs/STARTER-KIT.md`
