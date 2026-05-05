# StegVerse Core Systems

## Purpose

This document defines the StegVerse core systems that must exist, operate independently, emit verifiable receipts, reconcile with StegDB, and compose into a future infrastructure package.

This document is downstream of the core builds proposal. The build proposal defines the tiered build architecture. This document defines the operational systems that make the architecture executable.

---

## Assumptions

1. Pre-core discovery is the first intentional package.
2. Discovery determines the behavior of the core build before core build dynamics are committed.
3. StegDB is the canonical source structure and source of truth from the initial build forward.
4. The core build begins with ingestion, CGE, and receipt handling.
5. BCAT/GCAT enforcement is mandatory at the discovery boundary and core operation boundary.
6. ALLOW and WIRE are separate decisions.
7. EXTRANEOUS is a valid discovery decision.
8. The infrastructure package is deferred until each stage works independently and composes safely.

---

## Done Criteria

The core systems are ready to become an infrastructure package only when each system can:

1. run in a headless terminal,
2. perform its own bounded responsibility,
3. emit a canonical receipt,
4. validate its own output,
5. reconcile with StegDB or a StegDB canonical fixture,
6. fail closed when required evidence is missing,
7. compose with the next system without hidden assumptions,
8. pass deterministic tests independently.

---

## Core System Map

| System | Primary Role | First Build Status |
|---|---|---|
| Pre-Core Discovery | Determines incoming ecosystem state and core build behavior | First package |
| Ingestion | Captures observations and proposed transitions | Core priority |
| CGE | Computes entity fingerprints, state hashes, and BCAT/GCAT boundary values | Core priority |
| Enforcement | Classifies proposed transitions as ALLOW, DENY, FAIL_CLOSED, or NO_EFFECT | Core priority |
| Receipt Handling | Creates, canonicalizes, hashes, stores, and validates receipts | Core priority |
| StegDB Reconciliation | Compares present reality against canonical source structure | Core priority |
| Core-Build Planner | Converts discovery decisions into build or rebuild plans | Stage build |
| Apply Boundary | Performs effect-capable mutations only after admissibility | Stage build |
| Verify Boundary | Validates post-state and emits verification receipts | Stage build |
| Core-Light Reconciliation | Establishes or repairs the minimal core substrate | Stage build |
| Addon Deployment Mapping | Classifies addon deployment context and ecosystem wiring state | Stage build |
| Core-Master Observer | Observes ecosystem state and emits master-level governance records | Later build |
| Infrastructure Package | Bundles independently validated stages | Final convergence artifact |

---

## 1. Pre-Core Discovery System

### Purpose

Pre-core discovery determines what exists before the core build is committed.

It identifies:

- compatible existing components,
- missing required components,
- incompatible components,
- unsafe components,
- extraneous components,
- available receipt history,
- available StegDB canonical structure,
- whether the incoming ecosystem can proceed.

Discovery is not a passive scanner. It is the pre-core enforcement boundary.

### Inputs

- target repo or filesystem path,
- StegDB canonical source structure or fixture,
- local receipt history,
- optional product or SDK metadata,
- BCAT/GCAT policy parameters.

### Outputs

- discovery result,
- enforcement result,
- build decision,
- local receipt,
- StegDB reconciliation record when available,
- rebuild or initialization plan when required.

### Decisions

```text
WIRE
REQUIRE
DENY
FAIL_CLOSED
NO_EFFECT
EXTRANEOUS
```

### Minimal Modules

```text
stegverse-discovery-enforced/
  src/
    discover.py
    inspect_repo.py
    reconcile.py
    enforcement_adapter.py
    receipt_client.py
    stegdb_client.py
    plan_rebuild.py
    init_repo.py
    update_manifest.py
    write_report.py
    cli.py
```

### Independent Validation

Pre-core discovery is independently valid when it can:

1. inspect without mutation,
2. classify existing components,
3. identify EXTRANEOUS components,
4. distinguish ALLOW from WIRE,
5. emit inspection and planning receipts,
6. compare observed state against StegDB canonical structure or fixture,
7. fail closed when evidence is insufficient,
8. pass deterministic discovery tests.

---

## 2. Ingestion System

### Purpose

The ingestion system captures observations, proposed transitions, and post-state evidence.

Ingestion begins the core build process because no build operation is valid unless the system can record what was observed, proposed, applied, and verified.

### Inputs

- source event,
- observed entity,
- proposed operation,
- prior state hash when available,
- context metadata,
- enforcement result.

### Outputs

- canonical ingestion receipt,
- source event record,
- transition record,
- local receipt persistence,
- StegDB reconciliation payload.

### Minimal Modules

```text
core-light/
  src/
    ingestion.py
    receipt.py
    canonicalize.py
    storage_local.py
    stegdb_client.py
```

### Required Receipt Events

```text
inspect
plan
pre_apply
post_apply
verify
fail_closed
no_effect
extraneous
```

### Independent Validation

Ingestion is independently valid when it can:

1. ingest a source event,
2. generate a canonical receipt payload,
3. write a receipt locally,
4. attach enforcement and discovery decision metadata,
5. reject malformed source events,
6. emit FAIL_CLOSED when required evidence is missing,
7. pass deterministic ingestion tests.

---

## 3. CGE System

### Purpose

The Computational Geometry Engine computes entity fingerprints, state hashes, and BCAT/GCAT boundary values.

CGE provides the geometric substrate used by enforcement.

### Inputs

- entity metadata,
- repo state,
- file state,
- proposed transition state,
- BCAT/GCAT parameters.

### Outputs

- entity ID,
- state hash,
- proposed state hash,
- BCAT/GCAT state vector,
- boundary values,
- invariant values,
- simplex validity.

### Minimal Modules

```text
core-light/
  src/
    cge.py
    canonicalize.py
```

### Required Computations

```text
entity_id
from_state_hash
to_state_hash
GCAT lambda
GCAT invariant
BCAT simplex sum
BCAT simplex validity
BCAT lambda
BCAT invariant
```

### Independent Validation

CGE is independently valid when it can:

1. compute deterministic entity IDs,
2. compute deterministic state hashes,
3. compute GCAT invariant values,
4. compute BCAT simplex validity,
5. produce repeatable outputs from seed-based fixtures,
6. fail closed on malformed state vectors,
7. pass deterministic CGE tests.

---

## 4. Enforcement System

### Purpose

The enforcement system classifies proposed transitions.

It does not decide ecosystem integration. It decides whether a proposed transition is admissible under BCAT/GCAT constraints and evidence requirements.

### Inputs

- proposed operation,
- confidence score,
- CGE outputs,
- source evidence,
- StegDB availability status,
- policy version.

### Outputs

```text
ALLOW
DENY
FAIL_CLOSED
NO_EFFECT
```

### Enforcement Rules

```text
Low confidence produces FAIL_CLOSED.

High confidence with invariant failure produces DENY.

High confidence with invariant satisfaction may produce ALLOW.

High confidence must never override BCAT/GCAT invariant failure.

NO_EFFECT is emitted only when no state transition and no effect-capable mutation occur.
```

### Minimal Modules

```text
core-light/
  src/
    enforcement.py
    cge.py
```

### Independent Validation

Enforcement is independently valid when it can:

1. classify ALLOW cases,
2. classify DENY cases,
3. classify FAIL_CLOSED cases,
4. classify NO_EFFECT cases,
5. prove confidence does not override invariant failure,
6. include decision basis in receipts,
7. pass deterministic enforcement tests.

---

## 5. Receipt Handling System

### Purpose

Receipt handling creates, canonicalizes, hashes, stores, and validates receipts.

Receipts are the evidence primitive of the ecosystem.

### Inputs

- source event,
- enforcement result,
- discovery decision when applicable,
- state hashes,
- entity IDs,
- context metadata.

### Outputs

- canonical receipt payload,
- payload hash,
- optional signature metadata,
- local receipt record,
- validation result,
- tamper-detection result.

### Required Receipt Fields

```json
{
  "schema_version": "receipt.v0.1.0",
  "receipt_id": "receipt-id",
  "timestamp": "2026-05-04T00:00:00.000Z",
  "entity_id": "sha256:...",
  "source_event": "inspect|plan|pre_apply|post_apply|verify",
  "enforcement_transition": "ALLOW|DENY|FAIL_CLOSED|NO_EFFECT",
  "discovery_decision": "WIRE|REQUIRE|DENY|FAIL_CLOSED|NO_EFFECT|EXTRANEOUS",
  "from_state": "sha256:...",
  "to_state": "sha256:...",
  "payload_hash": "sha256:...",
  "signature_type": "none|hash_only|hmac_sha256|ed25519",
  "signature": null,
  "context": {}
}
```

### Canonical Serialization Rules

```text
JSON keys are serialized in lexicographic order.
UTF-8 encoding is used.
No insignificant whitespace is included in the signed or hashed payload.
Timestamps use UTC ISO-8601 strings ending in Z.
The payload_hash field is excluded from the payload used to compute payload_hash.
The signature field is excluded from the payload used to compute signature.
Receipts are immutable after creation.
```

### Minimal Modules

```text
core-light/
  src/
    receipt.py
    canonicalize.py
    validate.py
    storage_local.py
```

### Independent Validation

Receipt handling is independently valid when it can:

1. create canonical receipts,
2. reproduce payload hashes deterministically,
3. validate untampered receipts,
4. detect tampered receipts,
5. store receipts locally,
6. retrieve receipts by entity or source event,
7. pass deterministic receipt tests.

---

## 6. StegDB Reconciliation System

### Purpose

StegDB reconciliation compares observed reality against canonical ecosystem structure.

StegDB is canonical because it indexes and reconciles receipt-backed records. It does not override receipt evidence without producing a new receipt-backed reconciliation record.

### Inputs

- StegDB canonical structure,
- local discovery result,
- local receipts,
- enforcement result,
- build decision,
- entity IDs.

### Outputs

- StegDB record,
- reconciliation receipt,
- canonical comparison result,
- source-of-truth status.

### Source-of-Truth Status

```text
AVAILABLE
BOOTSTRAP_LOCAL
SOURCE_UNAVAILABLE
RECONCILED
CONFLICT
FAIL_CLOSED
```

### Minimal Fixture

```text
fixtures/
  stegdb_canonical/
    ecosystem_manifest.json
    components.jsonl
    packages.jsonl
    receipts_index.jsonl
```

### Independent Validation

StegDB reconciliation is independently valid when it can:

1. read a canonical fixture,
2. compare observed components against canonical records,
3. identify missing records,
4. identify conflicting records,
5. write reconciliation records,
6. refuse ecosystem-level WIRE in bootstrap-local mode,
7. fail closed when canonical state is required but unavailable,
8. pass deterministic StegDB reconciliation tests.

---

## 7. Core-Build Planner

### Purpose

The core-build planner converts discovery outcomes into a build or rebuild plan.

It does not mutate the repo.

### Inputs

- discovery decision,
- enforcement transition,
- StegDB canonical comparison,
- observed repo state,
- required core system list.

### Outputs

- rebuild plan,
- initialization plan,
- remediation plan,
- no-effect plan,
- extraneous component report,
- planning receipt.

### Plan Types

```text
INITIALIZE_NEW
REBUILD_EXISTING
REMEDIATE_EXISTING
WIRE_EXISTING
MARK_EXTRANEOUS
NO_EFFECT
FAIL_CLOSED
```

### Independent Validation

The planner is independently valid when it can:

1. generate a plan without mutation,
2. include plan hash,
3. attach receipt references,
4. distinguish WIRE from ALLOW,
5. include EXTRANEOUS components without using them,
6. fail closed on insufficient evidence,
7. pass deterministic planner tests.

---

## 8. Apply Boundary

### Purpose

The apply boundary is the only effect-capable mutation system.

No mutation may occur unless a valid plan and admissible enforcement result exist.

### Inputs

- valid plan,
- plan hash,
- plan receipt,
- enforcement result,
- StegDB source status,
- target repo path.

### Outputs

- pre-apply receipt,
- mutation result,
- post-apply receipt,
- updated local state,
- StegDB update when allowed.

### Apply Requirements

```text
valid plan
plan hash matches receipt
enforcement_transition = ALLOW
integration decision is WIRE or REQUIRE-compatible
StegDB canonical structure is available or explicitly bootstrap-local
pre-apply receipt emitted
post-apply receipt emitted
```

### Independent Validation

Apply is independently valid when it can:

1. refuse mutation without a valid plan,
2. refuse mutation when plan hash mismatches,
3. refuse mutation when enforcement is not ALLOW,
4. apply only minimal required file changes,
5. emit pre-apply and post-apply receipts,
6. pass deterministic apply-boundary tests.

---

## 9. Verify Boundary

### Purpose

The verify boundary validates post-state.

It confirms whether the applied result matches the plan, receipts, and StegDB expectations.

### Inputs

- target repo path,
- plan hash,
- post-apply receipt,
- observed post-state,
- StegDB expected state.

### Outputs

- verification receipt,
- post-state hash,
- verification report,
- StegDB reconciliation result.

### Independent Validation

Verify is independently valid when it can:

1. observe post-state without mutation,
2. recompute state hash,
3. compare post-state against plan,
4. compare post-state against StegDB expected state,
5. emit verification receipt,
6. fail closed on mismatch,
7. pass deterministic verification tests.

---

## 10. Core-Light Reconciliation System

### Purpose

Core-Light reconciliation establishes, repairs, or confirms the minimal core substrate.

It uses pre-core discovery results and StegDB canonical structure to determine whether Core-Light components are present, usable, missing, incompatible, or extraneous.

### Core-Light Components

```text
receipt.py
canonicalize.py
cge.py
enforcement.py
ingestion.py
validate.py
storage_local.py
stegdb_client.py
```

### Independent Validation

Core-Light reconciliation is independently valid when it can:

1. classify each Core-Light component,
2. confirm existing compatible components,
3. require missing components,
4. deny unsafe components,
5. mark extraneous components,
6. build or rebuild only required primitives,
7. validate Core-Light self-observation,
8. pass deterministic Core-Light reconciliation tests.

---

## 11. Core-Addons Deployment Mapping

### Purpose

Addon deployment mapping determines where each addon belongs and whether it can be ecosystem-WIREd.

Addons may be deployed in:

- customer-facing product repo,
- SDK environment,
- dedicated addon repo,
- internal governance or operations repo.

### Addon Decisions

```text
WIRE
REQUIRE
DENY
FAIL_CLOSED
NO_EFFECT
EXTRANEOUS
```

### Independent Validation

Addon deployment mapping is independently valid when it can:

1. classify addon deployment context,
2. identify product-facing addons,
3. identify SDK-facing addons,
4. identify dedicated addon repos,
5. identify internal ops addons,
6. prevent non-WIREd addons from influencing core build dynamics,
7. pass deterministic addon mapping tests.

---

## 12. Core-Master Observer

### Purpose

Core-Master observes ecosystem state. It does not create the evidence substrate.

It reads validated receipt streams, StegDB records, addon states, product states, SDK states, and core package states. It emits master-level receipts describing ecosystem state.

### Ecosystem States

```text
COHERENT
DIVERGENT
SEED
PARTIAL
SOURCE_UNAVAILABLE
COLLAPSE
UNGOVERNED
```

### Deferred Framing

The ontological and Triad-aligned interpretation of Core-Master is deferred until the Triad is formalized and tested.

### Independent Validation

Core-Master is independently valid when it can:

1. read StegDB ecosystem records,
2. read receipt streams,
3. classify ecosystem state,
4. emit master-level receipts,
5. fail closed if StegDB is unavailable after initialization,
6. avoid premature policy automation,
7. pass deterministic Core-Master observer tests.

---

## 13. Infrastructure Package

### Purpose

The infrastructure package is the convergence artifact.

It bundles independently validated systems into a coherent operational package only after each stage works independently and composes safely.

### Package Requirements

The infrastructure package may be created only when:

```text
pre-core discovery passes
ingestion passes
CGE passes
enforcement passes
receipt handling passes
StegDB reconciliation passes
planner passes
apply boundary passes
verify boundary passes
Core-Light reconciliation passes
addon deployment mapping passes
Core-Master observer passes if included
composition tests pass
```

### Infrastructure Rule

```text
No stage graduates into infrastructure until it can prove itself independently.
```

---

## Command Surface

The command surface should preserve the operational boundary between observation, planning, mutation, and verification.

```text
inspect:
    observe only
    no mutation

plan:
    propose build or rebuild
    no mutation

apply:
    effect-capable mutation
    requires admissible plan

verify:
    validate post-state
    no mutation except verification receipt

reconcile:
    compare local evidence with StegDB

status:
    report current ecosystem state
```

Minimum CLI shape:

```text
python -m src.cli inspect --target ./repo
python -m src.cli plan --target ./repo
python -m src.cli apply --target ./repo --plan reports/plan.json
python -m src.cli verify --target ./repo
python -m src.cli reconcile --target ./repo
python -m src.cli status --target ./repo
```

---

## Immediate Implementation Target

The immediate implementation target remains:

```text
stegverse-discovery-enforced
```

This package must include enough bootstrap primitives to perform pre-core discovery, emit receipts, evaluate BCAT/GCAT enforcement, compare against StegDB canonical structure or fixture, and determine incoming core build behavior.

---

## Deferred Scope

The following remain deferred:

- final infrastructure bundling,
- advanced Rigel-number enforcement,
- multi-node consensus,
- cloud adapters beyond StegDB,
- autonomous addon mutation,
- Core-Master ontological/GOD framing,
- full Triad formalization,
- dashboard or GUI behavior.

---

## Version

v0.1.0-core-systems

Pre-core discovery boundary, core system responsibilities, independent validation criteria, StegDB reconciliation, BCAT/GCAT enforcement, and infrastructure package maturity rule.
