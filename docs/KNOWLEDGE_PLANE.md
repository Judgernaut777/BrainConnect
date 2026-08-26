# The Knowledge plane

**BrainConnect is the Knowledge plane of the [Connect ecosystem](https://github.com/Judgernaut777/Connect):
trusted durable memory, provenance, candidates, contradiction, supersession, recall,
memory-provider interoperability, and human-controlled trust promotion.**

This document confirms and consolidates the Knowledge plane's ecosystem responsibilities and
points at the shipped design contracts that already implement them. It is a map, not a new
design — each responsibility below already lives in a doc or in code, cited inline.

> **Status: mostly shipped behavior, with the organization-scale parts marked design
> direction.** BrainConnect `0.1.2rc1` ships the trusted-memory ledger, provenance,
> candidates, contradiction, supersession, recall, scopes, and read-only foreign-store
> federation. The organization ownership model (owner fields, onboarding) is design direction,
> as [ORGANIZATION_AWARE_SETUP.md](ORGANIZATION_AWARE_SETUP.md) states in its own voice.

---

## What the Knowledge plane owns

Trusted durable memory and everything that governs *whether a claim is trusted*: candidate
generation, provenance, contradiction detection, duplicate detection, impact analysis,
promotion, rejection, supersession, and retirement. The design contract is
[LEDGER_SPEC.md](LEDGER_SPEC.md); the shipped-status authority is [STATUS.md](STATUS.md).

Two load-bearing properties, unchanged at any scale:

- **Agents propose; humans promote.** Everything captured lands `pending` and becomes trusted
  memory only when a human promotes it. No external service, organizational role, or setup
  agent may bypass that gate ([LEDGER_SPEC.md](LEDGER_SPEC.md), [INTEGRATIONS.md](INTEGRATIONS.md)).
- **Retrieval can never widen trust**, and a wider scope never widens trust either. The search
  backend nominates rows by id; the ledger alone answers for status, scope, and confidence.

## Memory ownership: personal, team, department, organization

Ownership boundaries are expressed with the **scope** primitive the ledger already has: a
private scope per user (personal memory), shared project/team scopes, and a department-wide
scope with team scopes nested beneath it. Under the organization model a memory store also
gains an **owner** (individual, team, department, organization, shared group). This is
specified in [ORGANIZATION_AWARE_SETUP.md](ORGANIZATION_AWARE_SETUP.md) as design direction.

## No silent merging of personal and organizational memory

**Memory stores that cannot be merged safely are surfaced, not merged.** Two personal ledgers,
or a personal and a department ledger, are not silently fused when a user joins an
organization — merging trust boundaries is exactly the operation the human gate exists to
prevent doing implicitly. Personal memory stays personal on join; transferring a store to team
or department ownership is an explicit choice in the migration preview, never a side effect of
accepting an invitation ([ORGANIZATION_AWARE_SETUP.md](ORGANIZATION_AWARE_SETUP.md)).

## External memory-provider interoperability, transfer, and federation

BrainConnect must remain compatible with external memory providers. It already does this two
ways:

- **A pluggable retrieval backend** underneath the trust boundary, so a vector store or graph
  index can be swapped in without moving trust ([LEDGER_SPEC.md](LEDGER_SPEC.md)).
- **Read-only foreign-store federation.** A federated store (e.g. Decima) remains the authority
  for its own content; BrainConnect never copies a foreign item into its ledger and never
  stands up a second knowledge store ([FEDERATION.md](FEDERATION.md), [OKF.md](OKF.md) for the
  export/import contract).

On import or federation into a parent organization, a department's memory boundaries and
promotion history are **preserved** — the department is not rebuilt.

## Review-item integration with the Work plane — no duplicate ticketing

BrainConnect owns *memory-specific* intelligence (candidates, provenance, contradiction,
duplicate detection, impact analysis, promotion, rejection, supersession, retirement). It does
**not** build a general ticketing system: the source-of-truth split in
[LEDGER_SPEC.md](LEDGER_SPEC.md) assigns **review tickets to AgentConnect**, and BrainConnect
records its own decisions as pending candidate provenance and **emits into AgentConnect's
observability event model** rather than defining a competing event stream or timeline.

AgentConnect may represent pending memory decisions as work items, and external workflow
systems may consume them too. A shared **`GovernanceItem`** interface may *later* let
BrainConnect, ToolConnect, ComputeConnect, and AgentConnect expose human-review requirements
without each building a separate ticketing platform. That interface does **not** exist in this
repository today; when it is introduced it belongs to the ecosystem, and BrainConnect would
expose its promotion/rejection/supersession decisions through it rather than re-implementing
review workflow. Recorded here as forward direction, not current behavior.

## Data-minimization guarantees

Memory content stays local and in the customer's custody:

- The live ledger is local SQLite (default `~/.wiki-brain/wiki.db`), outside the working tree;
  the generated wiki is a local projection.
- The `brainconnect` command makes **zero model calls** by construction; there are no API keys
  in the project.
- **No external service may write trusted memory**, and federation is read-only — BrainConnect
  appends nothing to a foreign store.
- Optional event-bus publishing (reserved) is metadata-only; memory content is never
  transmitted to a central Connect service.

See the ecosystem data matrix:
[Connect DATA_AND_COMPLIANCE_BOUNDARIES.md](https://github.com/Judgernaut777/Connect/blob/main/DATA_AND_COMPLIANCE_BOUNDARIES.md).

## Not the Knowledge plane: the control model

The fine-tuned orchestration controller (`qwen3-4b-control-v12`) historically carried the
name **`brainconnect-control-model`**. It is **not** part of BrainConnect and never runs
inside it. It is a **Work-plane** artifact, renamed `connect-control-model` and owned by
AgentConnect — see
[AgentConnect ADR 0010](https://github.com/Judgernaut777/AgentConnect/blob/main/docs/adr/0010-control-model-plane-ownership.md).

The reason is this repository's own boundary, not a new rule. Six of the model's seven
decision modes — ROUTE, ASSIGN, REVIEW_PLAN, MONITOR, RECOVER, CLASSIFY — are capabilities
[ADR 0008](adr/0008-orchestration-boundary.md) delegates to AgentConnect, under a binding
prohibition against duplicating AgentConnect's router, delegation, governor, or
observability model. A BrainConnect-resident model whose dominant output is a routing
decision sits across that line; the name was the last thing still saying otherwise.

Nothing here changes: the `brainconnect` command still makes **zero model calls**, and
`brainconnect-librarian` remains the only part of this product that uses a model, still
only to *draft* candidates for human promotion.

## See also

- [LEDGER_SPEC.md](LEDGER_SPEC.md) — the trust rule every consumer must obey.
- [ORGANIZATION_AWARE_SETUP.md](ORGANIZATION_AWARE_SETUP.md) — ownership, scopes, safe-merge (design direction).
- [FEDERATION.md](FEDERATION.md) · [OKF.md](OKF.md) — memory-provider interoperability.
- [STATUS.md](STATUS.md) — what ships today.
- [Connect PRODUCT_THESIS.md](https://github.com/Judgernaut777/Connect/blob/main/PRODUCT_THESIS.md) — where the Knowledge plane sits.
