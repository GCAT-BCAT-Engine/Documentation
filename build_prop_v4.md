# StegVerse Core Builds

## Purpose

This document defines the three-tier core build architecture for the StegVerse ecosystem.

The architecture establishes how StegVerse initializes, observes, governs, and extends itself through pre-core discovery, BCAT/GCAT enforcement, StegDB-backed source-of-truth records, canonical receipts, stage-by-stage validation, and tiered product deployment.

The first intentional package is the pre-core discovery package with BCAT/GCAT enforcement. It determines the behavior of the core build by identifying what is already present, what is usable, what is missing, what is incompatible, and what should be treated as extraneous before core build dynamics are committed.

StegDB is the canonical source structure and source of truth for the StegVerse ecosystem from the initial build forward. Discovery compares present reality against that canonical structure and emits the receipt history needed to determine how the ecosystem should begin or realign.

---

## Build Philosophy

Core-Light is the seed. Core-Addons are the branches. Core-Master is the ecosystem observer and governance recorder.

The infrastructure package is not the starting point. It is the convergence artifact produced after each stage works independently, emits receipts, validates itself, reconciles against StegDB or a StegDB canonical fixture, and composes safely with the next stage.

All builds are:

- Headless-terminal-first: runs on iSH, a-Shell, SSH, desktop, server, and CI/CD.
- Platform-agnostic: works across GitHub, GitLab, Bitbucket, or local filesystem.
- Device-agnostic: no GUI, no web UI, no WASM dependency.
- Receipt-aware: every state transition emits a canonical receipt.
- Enforcement-aware: discovery and core operations are evaluated against BCAT/GCAT constraints.
- StegDB-grounded: StegDB is the canonical ecosystem source structure and source of truth from initial build forward.
- Deterministic: canonical serialization, seed-based tests, and reproducible enforcement outputs.
- Stage-validating: no stage graduates into infrastructure until it proves itself independently.

---

## Primary Build Decision

The first package is:

```text
stegverse-discovery-enforced
```

Its purpose is to establish pre-core discovery with BCAT/GCAT enforcement, receipt-history generation, and StegDB canonical comparison.

This means the first build does not merely discover repository structure. It determines whether a repo, addon, product module, SDK module, or core package has sufficient evidence to be WIREd, REQUIREd, denied, initialized, rebuilt, ignored as NO_EFFECT, or classified as EXTRANEOUS.

Discovery becomes the first operational enforcement surface and the pre-core boundary that determines what the core build must become.

---

## Pre-Core Discovery Boundary

Discovery is not Core-Light pretending to exist early.

Discovery is the pre-core boundary that establishes that a StegVerse ecosystem is incoming and determines how the core build should proceed.

The discovery package must contain only the bootstrap primitives necessary to:

- inspect the present environment,
- compare present reality against StegDB canonical structure,
- emit canonical discovery receipts,
- compute BCAT/GCAT enforcement classifications,
- identify existing compatible components,
- identify missing required components,
- identify incompatible or unsafe components,
- identify extraneous components,
- pass forward a receipt history that entails the incoming ecosystem state.

### Pre-Core Discovery Rule

```text
Discovery runs before the core build is determined.

Discovery may inspect, classify, plan, and emit receipts.

Discovery may not commit ecosystem-level WIRE decisions unless StegDB canonical structure is available and the enforcement result permits it.
```

### Core Build Determination Rule

```text
If a core component is present and compatible:
    classify it as WIRE candidate
    emit receipt evidence
    reconcile with StegDB

If a core component is present but incompatible:
    classify it as REQUIRE or DENY
    prevent it from shaping the core build
    emit receipt evidence

If a component is present but not part of the canonical StegVerse build path:
    classify it as EXTRANEOUS
    prevent it from influencing core build dynamics
    emit receipt evidence

If a required component is missing:
    classify it as REQUIRE
    include it in the core build plan
    emit receipt evidence

If evidence is missing or unverifiable:
    classify as FAIL_CLOSED
    do not commit build dynamics
```

---

## Canonical Source of Truth

StegDB is the canonical source structure and source of truth for the StegVerse ecosystem from the initial build forward.

StegDB records:

- ecosystem manifests,
- org and repo identities,
- package identities,
- receipt indexes,
- WIRE and REQUIRE states,
- DENY, FAIL_CLOSED, NO_EFFECT, and EXTRANEOUS states,
- addon deployment states,
- core package states,
- discovery outcomes,
- enforcement outcomes,
- product deployment references,
- SDK deployment references,
- master-level governance records.

Local receipt storage remains valid as a deterministic fallback, evidence cache, and bootstrap record, but StegDB is the authoritative ecosystem source once initialized.

### Source-of-Truth Rule

```text
If StegDB canonical structure is available:
    read canonical ecosystem state from StegDB
    compare observed reality against StegDB
    write discovery and enforcement results to StegDB after admissible outcomes
    persist local receipts as verifiable evidence cache

If StegDB is not available during pre-core bootstrap:
    operate in bootstrap-local mode
    inspect, plan, and emit local receipts
    mark source_of_truth_status = BOOTSTRAP_LOCAL
    do not commit ecosystem-level WIRE decisions
    require StegDB reconciliation before ecosystem-level WIRE

If StegDB is expected but unavailable after initialization:
    FAIL_CLOSED for ecosystem-level governance
    allow local inspection only
    emit failure receipt
```

### Receipt-Backed Authority Rule

```text
StegDB is canonical because it indexes and reconciles verified receipt-backed records.

StegDB does not override receipt evidence without producing a new receipt-backed reconciliation record.
```

Every StegDB record created by discovery or core build operations should include:

```json
{
  "record_id": "stegdb-record-id",
  "record_version": "1",
  "receipt_id": "receipt-id",
  "payload_hash": "sha256:...",
  "source_event": "discovery|ingestion|plan|apply|verify",
  "enforcement_result": "ALLOW|DENY|FAIL_CLOSED|NO_EFFECT",
  "discovery_decision": "WIRE|REQUIRE|DENY|FAIL_CLOSED|NO_EFFECT|EXTRANEOUS"
}
```

---

## Enforcement Model

BCAT/GCAT enforcement is required at the discovery boundary and must be available to all core packages.

The enforcement model classifies proposed operations as:

```text
ALLOW
DENY
FAIL_CLOSED
NO_EFFECT
```

The discovery/build decision model classifies ecosystem integration outcomes as:

```text
WIRE
REQUIRE
DENY
FAIL_CLOSED
NO_EFFECT
EXTRANEOUS
```

### Separation of Enforcement and Integration

ALLOW and WIRE are not the same thing.

ALLOW is an enforcement transition result. WIRE is an ecosystem integration decision.

A transition can be ALLOW without becoming WIRE.

Example:

```json
{
  "enforcement_transition": "ALLOW",
  "discovery_decision": "REQUIRE",
  "reason": "Remediation plan is admissible, but the component is not yet ready to integrate."
}
```

### Transition Classification

| Classification | Meaning |
|---|---|
| ALLOW | Evidence is sufficient, confidence threshold is satisfied, and BCAT/GCAT constraints pass. |
| DENY | Evidence is sufficient, but one or more BCAT/GCAT constraints fail. |
| FAIL_CLOSED | Required evidence is missing, malformed, stale, unverifiable, or StegDB is unavailable when required. |
| NO_EFFECT | The operation produces no state transition and no effect-capable mutation. |

### Discovery Decision Classification

| Decision | Meaning |
|---|---|
| WIRE | Component is compatible with canonical structure and may be integrated. |
| REQUIRE | Component is missing, incomplete, stale, or requires remediation before integration. |
| DENY | Component or proposed operation violates enforcement constraints. |
| FAIL_CLOSED | Discovery cannot establish enough evidence to classify safely. |
| NO_EFFECT | Component is already aligned or the operation produces no build-relevant state transition. |
| EXTRANEOUS | Component exists but is outside the canonical StegVerse build path and must not influence core build dynamics. |

### Confidence Rule

```text
Confidence is necessary but not sufficient.

Low confidence produces FAIL_CLOSED.

High confidence with invariant failure produces DENY.

High confidence with invariant satisfaction may produce ALLOW.

High confidence must never override BCAT/GCAT invariant failure.
```

### Required Enforcement Fields

Every enforced discovery result must record:

```json
{
  "enforcement": {
    "model": "GCAT_BCAT",
    "policy_version": "gcat-bcat.v0.1.0",
    "state": {
      "g": 0.25,
      "c": 0.25,
      "a": 0.20,
      "t": 0.30
    },
    "parameters": {
      "K": 1.0,
      "alpha": 1.0,
      "beta": 1.0,
      "gamma": 1.0
    },
    "gcat": {
      "lambda": 0.075,
      "invariant": -0.125,
      "admissible": true
    },
    "bcat": {
      "simplex_sum": 1.0,
      "simplex_valid": true,
      "lambda_b": 0.075,
      "invariant_b": -0.125,
      "admissible": true
    },
    "decision_basis": [
      "confidence_above_threshold",
      "gcat_invariant_satisfied",
      "bcat_simplex_valid",
      "bcat_invariant_satisfied"
    ]
  }
}
```

### Enforcement Rule

```text
No repo, addon, product module, SDK module, or core package may be WIREd into the ecosystem unless discovery emits an ALLOW enforcement result, a WIRE discovery decision, canonical receipt evidence, and StegDB record updates.
```

---

## Stage Independence Rule

Each stage must work independently before the stages are bundled into a solid infrastructure package.

A stage is independently valid when it can:

1. run in a headless terminal,
2. perform its own bounded responsibility,
3. emit a canonical receipt,
4. validate its own output,
5. reconcile with StegDB or a StegDB canonical fixture,
6. fail closed when required evidence is missing,
7. compose with the next stage without hidden assumptions.

Only after these conditions hold may the stages be bundled into a solid infrastructure package.

### Stage Order

```text
1. Pre-core discovery
2. Ingestion bootstrap
3. CGE and BCAT/GCAT enforcement
4. Canonical receipt handling
5. StegDB canonical comparison
6. Core-build planner
7. Apply boundary
8. Verify boundary
9. Core-Light reconciliation
10. Core-Addons deployment mapping
11. Core-Master observer
12. Infrastructure package
```

### Infrastructure Package Maturity Rule

```text
The StegVerse infrastructure package must not be treated as a monolithic first build.

It becomes valid only after each stage works independently and emits verifiable receipts.

No stage graduates into infrastructure until it can prove itself independently.
```

---

## Tier 1: Core-Light

### Purpose

Core-Light is the minimal viable seed of the StegVerse ecosystem.

Core-Light does not replace enforced discovery. Instead, it provides the primitive substrate that enforced discovery depends on, initializes, reconciles, or validates in conjunction with:

- canonical receipt creation,
- canonical serialization,
- payload hashing,
- optional signature metadata,
- local receipt persistence,
- receipt validation,
- ingestion,
- CGE,
- BCAT/GCAT enforcement helpers,
- StegDB bootstrap linkage.

If Core-Light is not functional, downstream governance cannot be trusted.

### Components

| Component | Responsibility | Rationale |
|---|---|---|
| Canonical Receipt Primitive | Immutable, verifiable record of state transitions | Without receipts, there is no evidence, replay, or audit trail. |
| Canonical Serialization | Deterministic JSON serialization for receipt payloads | Without canonicalization, hashes are not portable across platforms. |
| CGE | Fingerprint entities, hash states, compute BCAT/GCAT boundary values | Without CGE, receipts have no geometric validity. |
| Enforcement Engine | Classify operations as ALLOW, DENY, FAIL_CLOSED, or NO_EFFECT | Without enforcement, receipts only describe actions instead of governing them. |
| Ingestion Engine | Capture transitions from any source and emit canonical receipts | Without ingestion, transitions are not recorded. |
| Receipt Storage | Persist local receipt evidence for replay and bootstrap | Without storage, receipts evaporate. |
| Receipt Validation | Verify payload hashes, optional signatures, and tamper evidence | Without validation, receipts are untrustworthy. |
| StegDB Linkage | Reconcile local evidence with StegDB canonical state | Without StegDB linkage, ecosystem truth fragments. |

### File Tree

```text
core-light/
  README.md
  requirements.txt
  schema/
    receipt.schema.json
  src/
    receipt.py
    canonicalize.py
    cge.py
    enforcement.py
    ingestion.py
    validate.py
    storage_local.py
    stegdb_client.py
  tests/
    test_receipt.py
    test_canonicalization.py
    test_enforcement.py
    test_ingestion.py
    test_validate.py
    test_storage_local.py
    test_stegdb_client.py
  Dockerfile
  gitignore
```

Note: `gitignore` is displayed without its leading dot for iOS/mobile readability. The actual repository file must be named `.gitignore`.

### Logic

```text
If Core-Light is functional:
    receipts can be emitted
    local receipt evidence can be validated
    ingestion can begin the build process
    BCAT/GCAT helpers are available
    StegDB reconciliation can occur
    enforced discovery can evaluate ecosystem state

If Core-Light is not functional:
    discovery returns UNKNOWN or FAIL_CLOSED
    repo and addon WIRE operations are blocked
    StegDB reconciliation is blocked
    Core-Master has insufficient evidence to govern
```

### Operational Constraint

Core-Light must be self-observing. It must ingest its own initialization, emit its own genesis receipt, validate its own receipt chain, and reconcile its own identity with StegDB.

---

## Tier 1A: Discovery with BCAT/GCAT Enforcement

### Purpose

Discovery with BCAT/GCAT enforcement is the first intentional package and the pre-core build boundary.

It is responsible for evaluating existing repos, new repos, addons, product modules, SDK modules, and core packages before they are admitted into the StegVerse ecosystem or used to determine core build behavior.

Discovery is not a passive scanner. It is an evidence-first enforcement surface.

### Components

| Component | Responsibility |
|---|---|
| Discovery Orchestrator | Coordinates StegDB reads, local inspection, receipt reads, and enforcement evaluation. |
| Bootstrap Receipt Primitive | Emits discovery-stage receipts before the full core is finalized. |
| Bootstrap Ingestion | Captures discovery-stage observations and proposed transitions. |
| Bootstrap CGE | Computes enough entity fingerprints and BCAT/GCAT boundary values to classify pre-core state. |
| Receipt Client | Queries local receipts and StegDB receipt indexes. |
| StegDB Client | Reads and writes canonical ecosystem state. |
| Repo Inspector | Observes repo files without mutating them. |
| Reconciliation Engine | Produces WIRE, REQUIRE, DENY, FAIL_CLOSED, NO_EFFECT, or EXTRANEOUS decisions. |
| BCAT/GCAT Enforcement Adapter | Evaluates proposed discovery outcomes against enforcement constraints. |
| Plan Generator | Produces rebuild, initialize, or remediation plans. |
| Manifest Updater | Updates StegDB-backed manifests only after ALLOW and WIRE. |
| Report Writer | Emits local reports and receipt-backed evidence summaries. |

### File Tree

```text
stegverse-discovery-enforced/
  README.md
  requirements.txt
  schema/
    discovery_result.schema.json
    rebuild_plan.schema.json
    repo_manifest.schema.json
  fixtures/
    stegdb_canonical/
      ecosystem_manifest.json
      components.jsonl
      packages.jsonl
      receipts_index.jsonl
  src/
    discover.py
    bootstrap_receipt.py
    bootstrap_ingestion.py
    bootstrap_cge.py
    receipt_client.py
    stegdb_client.py
    inspect_repo.py
    reconcile.py
    enforcement_adapter.py
    plan_rebuild.py
    init_repo.py
    update_manifest.py
    write_report.py
    cli.py
    providers/
      base.py
      github.py
      gitlab.py
      bitbucket.py
      local.py
  tests/
    test_discover.py
    test_bootstrap_receipt.py
    test_bootstrap_ingestion.py
    test_bootstrap_cge.py
    test_receipt_client.py
    test_stegdb_client.py
    test_reconcile.py
    test_enforcement_adapter.py
    test_plan_rebuild.py
    test_init_repo.py
    test_update_manifest.py
  Dockerfile
  gitignore
```

Note: `gitignore` is displayed without its leading dot for iOS/mobile readability. The actual repository file must be named `.gitignore`.

### Discovery Decision Matrix

| Evidence State | Enforcement State | Decision |
|---|---|---|
| Valid receipts and StegDB match | BCAT/GCAT pass | WIRE |
| Valid receipts but file or manifest drift exists | BCAT/GCAT pass for remediation | REQUIRE |
| Valid evidence but BCAT/GCAT fail | Constraint violation | DENY |
| Missing evidence | Cannot evaluate | FAIL_CLOSED |
| StegDB unavailable after initialization | Canonical truth unavailable | FAIL_CLOSED |
| Already compliant and no mutation needed | No state transition | NO_EFFECT |
| Bootstrap-local receipts only | Pending StegDB reconciliation | REQUIRE |
| Present but outside canonical build path | Must not shape core build | EXTRANEOUS |

### Operating Modes

```text
inspect:
    observe only
    no mutation
    emits inspection receipt

plan:
    propose rebuild or initialization
    no mutation
    emits planning receipt

apply:
    effect-capable mutation
    requires ALLOW enforcement and WIRE or REQUIRE-compatible plan
    emits pre-apply and post-apply receipts

verify:
    validate post-state
    reconcile with StegDB
    emits verification receipt
```

### Apply Boundary

```text
inspect never mutates
plan never mutates
verify never mutates except emitting verification receipts
apply is the only mutating command
```

Apply requires:

```text
valid plan
plan hash matches receipt
enforcement_transition = ALLOW
StegDB canonical structure available or explicitly marked bootstrap-local
pre-apply receipt emitted
post-apply receipt emitted
```

---

## Tier 2: Core-Addons

### Purpose

Core-Addons are extensions that build upon Core-Light and enforced discovery.

They are not required for the ecosystem to exist, but they are required for the ecosystem to become useful in customer-facing, SDK-facing, and product-facing environments.

Addons may be deployed in:

- the customer-facing product repo,
- SDK environments for developers,
- dedicated addon repos,
- internal governance or operations repos.

Addons are only WIREd into the core framework if they have valid receipt history, StegDB identity records, and ALLOW transitions under BCAT/GCAT enforcement.

### Component Categories

| Category | Components | Deployment Context |
|---|---|---|
| Discovery | Receipt-aware enforced discovery, reconciliation, manifest updates | Core package and SDK tooling |
| Identity | StegID entity identification and fingerprinting | Product repo, SDK, internal tooling |
| Intelligence | StegBrain pattern recognition and anomaly detection | Product repo or dedicated addon |
| Agency | StegAgents autonomous actors within sandboxes | Product repo, SDK, sandbox environments |
| Communication | StegTalk inter-entity messaging protocol | Product repo or SDK |
| Seeding | StegSeed deterministic test generation | SDK and testing repos |
| Finance | Fin-Co cost tracking and ROI computation | Product repo or internal ops |
| Continuity | Continuity state persistence and recovery | Product repo or dedicated continuity repo |
| Healing | StegVerse-Healer self-repair mechanisms | Product repo or operations repo |
| Bridge | hybrid-collab-bridge LLM adapter and multi-agent coordination | SDK, product repo, internal tooling |
| Database | StegDB structured storage, query, indexing | Canonical ecosystem source of truth |
| Publishing | Publisher for papers, social media, and LinkedIn provenance | Product or publishing repo |
| Vault | TV/TVC TrustVault and TrustVaultController | Product repo, security repo, SDK integration |

### Logic

```text
If Core-Light is functional and StegDB is available and addon has ALLOW history:
    WIRE addon into the ecosystem
    update StegDB manifest
    emit addon WIRE receipt

If Core-Light is functional and addon has no receipt history:
    REQUIRE ingestion and discovery enforcement
    do not WIRE
    emit REQUIRE receipt

If addon receipts show DENY or FAIL_CLOSED:
    REQUIRE remediation
    block manifest update
    emit blocking receipt

If addon is present but outside the canonical build path:
    mark EXTRANEOUS
    prevent influence on core build dynamics
    emit EXTRANEOUS receipt

If Core-Light is not functional:
    addon status is UNKNOWN
    no addon can be meaningfully WIREd
    repair Core-Light first

If StegDB is unavailable after ecosystem initialization:
    ecosystem-level addon WIRE operations FAIL_CLOSED
    local inspection may continue
```

### Operational Constraint

Addons are not self-hosting. They depend on Core-Light for receipt infrastructure and on StegDB for canonical ecosystem identity.

An addon may be product-deployed or SDK-deployed, but it does not become ecosystem-WIREd until enforced discovery records an ALLOW outcome and WIRE decision in StegDB.

---

## Tier 3: Core-Master

### Purpose

Core-Master is the ecosystem-level observer and governance recorder.

It does not create the evidence substrate. It reads validated receipt streams, StegDB records, addon states, product states, SDK states, and core package states. It emits master-level receipts describing ecosystem coherence, divergence, collapse, partial operation, source unavailability, or ungoverned operation.

The more formal ontological and Triad-aligned interpretation of Core-Master should be deferred until the Triad is formalized and tested.

### Components

| Component | Responsibility |
|---|---|
| Monitoring | Cross-org and cross-product receipt aggregation. |
| Master Discovery | Ecosystem-wide scan across orgs, repos, product modules, and SDK modules. |
| Governance Recorder | Records ecosystem state decisions without overreaching into premature policy automation. |
| Fiduciary Kernel | Future trust computation and verifiable simulation spaces after formal testing. |
| Master Records | Immutable audit trail of master-level observations and governance records. |
| Status Reporter | Text-based headless ecosystem status output. |

### File Tree

```text
core-master/
  README.md
  requirements.txt
  config/
    ecosystem-manifest.toml
  src/
    master_discovery.py
    governance_recorder.py
    fiduciary.py
    monitoring.py
    anomaly.py
    master_records.py
    status.py
  tests/
    test_master_discovery.py
    test_governance_recorder.py
    test_monitoring.py
    test_master_records.py
  Dockerfile
  gitignore
```

Note: `gitignore` is displayed without its leading dot for iOS/mobile readability. The actual repository file must be named `.gitignore`.

### Logic

```text
If Core-Light is functional and StegDB is available and addons are WIREd:
    Core-Master observes all canonical records
    Core-Master detects ecosystem divergence
    Core-Master emits master-level receipts
    Core-Master updates master records

If Core-Light is functional and addons have REQUIRE items:
    Core-Master records divergence
    Core-Master blocks coherence claims
    Core-Master emits divergence receipts

If Core-Light is not functional:
    Core-Master enters FAIL_CLOSED
    ecosystem manifest is frozen
    master-level decisions become NO_EFFECT except failure recording
    human intervention is required

If StegDB is unavailable after initialization:
    Core-Master enters FAIL_CLOSED for governance
    local observation may continue as non-authoritative
    master records show canonical source unavailable
```

### Operational Constraint

Core-Master is not self-hosting. It depends on Core-Light for receipt infrastructure, StegDB for canonical ecosystem truth, and Core-Addons for operational data.

Core-Master must fail closed if its evidence substrate or canonical source of truth is unavailable.

---

## Dependency Model

```text
Core-Master:
    observes Core-Light, Core-Addons, product repos, SDK modules, StegDB records, and master records

Core-Addons:
    depend on Core-Light and StegDB
    emit receipts through Core-Light-compatible infrastructure
    become WIREd only through enforced discovery

Discovery with BCAT/GCAT Enforcement:
    runs as the pre-core boundary
    reads available Core-Light-compatible receipts
    reads and writes StegDB records when canonical structure is available
    evaluates WIRE, REQUIRE, DENY, FAIL_CLOSED, NO_EFFECT, and EXTRANEOUS states
    determines the incoming core build behavior

Core-Light:
    provides receipts, canonicalization, CGE, enforcement helpers, ingestion, local storage, validation, and StegDB bootstrap linkage

StegDB:
    canonical source structure and source of truth for ecosystem identity, records, manifests, and enforcement outcomes
```

---

## Ecosystem State Matrix

| Core-Light | StegDB | Addons | Core-Master | Ecosystem State |
|---|---|---|---|---|
| Functional | Available | All WIREd | Observing | COHERENT |
| Functional | Available | Some REQUIRE | Observing | DIVERGENT |
| Functional | Available | None WIREd | Not installed | SEED |
| Functional | Available | Some WIREd | Not installed | PARTIAL |
| Functional | Unavailable after initialization | Any | FAIL_CLOSED | SOURCE_UNAVAILABLE |
| Broken | Any | Unknown | FAIL_CLOSED | COLLAPSE |
| Functional | Available | All WIREd | FAIL_CLOSED | UNGOVERNED |

---

## Receipt Flow

```text
Pre-core discovery emits:
    receipt: discovery/inspect repo=example decision=REQUIRE enforcement_transition=ALLOW confidence=0.95

Core-Light emits:
    receipt: core-light/ingestion transition=ALLOW confidence=0.95

StegDB records:
    record: ecosystem/repo/example decision=WIRE source=discovery receipt_id=...

Core-Addon emits:
    receipt: addon/discovery-wire target=StegDB transition=ALLOW confidence=0.92

Core-Master emits:
    receipt: master/eco-state state=COHERENT confidence=0.89
```

Every component emits receipts. StegDB records canonical ecosystem state. Core-Master reads receipts and StegDB records, then emits master-level governance records.

---

## Build Order

| Step | Action | Validation |
|---|---|---|
| 1 | Build pre-core discovery with BCAT/GCAT enforcement | Discovery tests pass and enforcement classifications are deterministic. |
| 2 | Load StegDB canonical source structure or fixture | StegDB client can read canonical ecosystem identity records. |
| 3 | Run discovery against present environment | Existing, missing, compatible, incompatible, and extraneous components are classified. |
| 4 | Begin core build with ingestion, CGE, and receipt handling | Core build starts from receipt-producing primitives. |
| 5 | Reconcile Core-Light primitives | Receipt, canonicalization, ingestion, validation, and local storage tests pass. |
| 6 | Reconcile discovery outcomes into StegDB | StegDB records match receipt-backed outcomes. |
| 7 | Prepare Core-Addon deployment pathways | Addon deployment records distinguish product, SDK, dedicated repo, and internal ops contexts. |
| 8 | Build Core-Master observer | Master reads StegDB and receipts, emits ecosystem state records. |
| 9 | Run integration test | Receipt flow is verified across discovery, Core-Light, StegDB, addon records, and Core-Master. |
| 10 | Bundle infrastructure package | Only after each stage independently passes and composes safely. |

---

## Immediate Build Scope

The immediate build is:

```text
stegverse-discovery-enforced
```

### Done Criteria

The first build is done when it can:

1. inspect a repo without mutation,
2. read local receipt evidence,
3. read StegDB canonical source structure or a StegDB canonical fixture,
4. evaluate BCAT/GCAT enforcement constraints,
5. classify outcomes as WIRE, REQUIRE, DENY, FAIL_CLOSED, NO_EFFECT, or EXTRANEOUS,
6. distinguish ALLOW enforcement from WIRE integration,
7. generate rebuild or initialization plans,
8. emit canonical receipts for inspect, plan, apply, and verify operations,
9. update StegDB only after ALLOW and an integration-compatible decision,
10. fail closed when evidence or canonical source-of-truth requirements are not satisfied,
11. prove that confidence never overrides BCAT/GCAT invariant failure,
12. run deterministic tests successfully.

---

## Deferred Scope

The following are intentionally deferred:

- full Triad formalization,
- Core-Master ontological/GOD framing,
- advanced fiduciary kernel behavior,
- compliance deadlines,
- dashboard or GUI behavior,
- multi-node consensus,
- advanced Rigel-number enforcement,
- cloud storage adapters beyond StegDB,
- autonomous mutation by addons without discovery enforcement,
- final infrastructure package bundling before independent stage validation.

---

## Version

v0.4.0-core-builds

Pre-core discovery-first BCAT/GCAT enforcement, StegDB canonical source structure, stage independence, Core-Light substrate, Core-Addons deployment model, Core-Master observer, and infrastructure package maturity rule.

---

## Next Steps

| Priority | Component | Description |
|---|---|---|
| 1 | Pre-Core Discovery Enforcement Implementation | Build `stegverse-discovery-enforced`. |
| 2 | StegDB Canonical Fixture | Define initial ecosystem records and canonical identity schema for deterministic testing. |
| 3 | Core Build Primitive Reconciliation | Ensure ingestion, CGE, receipt handling, validation, and storage primitives align with enforced discovery. |
| 4 | Addon Deployment Mapping | Define which addons deploy in product repo, SDK, dedicated repo, or internal ops. |
| 5 | Stage Validation Harness | Test each stage independently before bundling. |
| 6 | Core-Master Observer | Build master records only after discovery, StegDB, and Core-Light behavior are tested. |
| 7 | Infrastructure Package | Bundle only after independent stage validation and composition tests pass. |
