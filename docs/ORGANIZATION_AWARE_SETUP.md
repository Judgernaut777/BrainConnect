# Organization-aware setup — the Knowledge plane's part

**How BrainConnect participates when Connect is set up for an organization instead of a single
person.** The organizational model itself — onboarding profiles, import/attach/transfer/federate,
resource ownership — is a Connect management-plane concern, defined in
[Connect's `docs/ORGANIZATION_MODEL.md`](https://github.com/Judgernaut777/Connect/blob/main/docs/ORGANIZATION_MODEL.md).
This document says only what the **Knowledge plane** owns inside that model.

> **Status: design direction, not shipped.** BrainConnect `0.1.2rc1` already has the primitive this
> model leans on — **scopes** — and the beginnings of [delegation](DELEGATION.md),
> [federation](FEDERATION.md), and [roles](ROLES.md). It does **not** have an organization object, an
> owner field on a memory store, or an onboarding flow. Read this as the direction the Knowledge
> plane converges on, not current runtime; [docs/STATUS.md](docs/STATUS.md) is the authority on what
> ships today.

## Memory boundaries are scopes

Everything an organization needs from the Knowledge plane — *personal memory, shared project memory,
team-level memory boundaries, department-specific memory* — is expressed with the **scope** primitive
BrainConnect already has, not a new access model. Org-aware setup configures which scopes exist and
who may recall within them:

- **Personal memory** — a private scope per user; separate from any shared memory even after the user
  joins an organization.
- **Shared project / team memory** — scopes shared across a workspace or team; the *shared project
  memory* an onboarding profile offers a small group.
- **Department memory** — a department-wide scope, with team scopes nested beneath it, matching the
  policy gradient in the management-plane model.

The two invariants that make BrainConnect trustworthy are **unchanged at organizational scale** and
constrain how these boundaries behave:

- **Agents propose; humans promote.** Every capture lands `pending` and becomes trusted only when a
  human promotes it — no organizational role, and no setup agent, may bypass that gate. An org-aware
  setup that grants a *manager* role grants recall reach, never the authority to make something true.
- **Retrieval can never widen trust, and a wider scope never widens trust either.** Cross-team or
  cross-department recall returns more *rows*; it never upgrades their `status`, `scope`, or
  `confidence`. `trusted: true` remains the only authority signal.

## Ownership and migration

A memory store gains an **owner** (individual, team, department, organization, shared group) under
the org model, and one management-plane rule is especially sharp here:

- **Memory stores that cannot be merged safely are surfaced, not merged.** The migration preview
  names them explicitly. Two personal ledgers, or a personal and a department ledger, are not silently
  fused when a user joins an organization — merging trust boundaries is exactly the operation the
  human gate exists to prevent doing implicitly.
- **Personal memory stays personal on join.** Transferring a store to team or department ownership is
  an explicit choice in the migration preview, never a side effect of accepting an invitation.

When a department that already ran BrainConnect is imported or federated (see
[docs/FEDERATION.md](FEDERATION.md)), its **department memory boundaries and promotion history are
preserved** — the parent organization applies broader policy without re-litigating what the
department already promoted.

## Boundary

`trusted` is authority; it is not safety, and organizational scale does not change that. A
department-wide *promoted* claim can still carry an unmasked secret; safety engines subtract, they
never vouch. Org-aware setup widens *who can reach* trusted memory; it never lowers the bar for what
*becomes* trusted.

## See also

- [Connect · `docs/ORGANIZATION_MODEL.md`](https://github.com/Judgernaut777/Connect/blob/main/docs/ORGANIZATION_MODEL.md)
  — the full onboarding model this plane plugs into.
- [docs/DELEGATION.md](DELEGATION.md) · [docs/FEDERATION.md](FEDERATION.md) ·
  [docs/ROLES.md](ROLES.md) — the existing surfaces org-scale memory boundaries build on.
- [docs/STATUS.md](docs/STATUS.md) — what the Knowledge plane actually ships today.
