# Design Specification: Journal–Topic Co-design Research System

**Date:** 2026-08-13  
**Repository:** `mahla-yazdani/review-journal-selector`  
**Design status:** Approved direction; written specification awaiting user review  
**Primary language:** Persian, with English scientific terms retained  

## 1. Objective

Build a reproducible system that jointly selects:

1. a credible **JCR Q1** journal with a verified **zero-mandatory-cost publication route**; and
2. a feasible, novel review topic that fits that journal and represents a defensible research gap.

The system covers three scientific clusters:

- Computer Science, Artificial Intelligence, Software Engineering, and Data Science;
- Medical/Health Informatics, Digital Health, and AI in Medicine; and
- Bioinformatics, Computational Biology, and Computational Biotechnology.

After selecting the strongest journal–topic pair, the system must produce a journal-aligned review design containing a Review Protocol, the applicable PRISMA framework, measurable KPIs, search strategy, screening and extraction methods, and a manuscript framework.

## 2. Scientific and operational principles

### 2.1 Journal–Topic Co-design

Neither the journal nor the topic is selected in isolation. Candidate journals first pass evidence-based eligibility checks. Topic opportunities are then derived from journal scope, recent review coverage, calls or thematic priorities when officially documented, and a preliminary research-gap scan. The final unit of comparison is a **journal–topic pair**.

### 2.2 Evidence before claims

- No Impact Factor, quartile, fee, review policy, article type, or publication timeline may be guessed.
- Each important journal claim must include a source URL, data year when applicable, verification date, and verification status.
- Missing data is recorded as `Unknown`.
- Located but insufficiently authenticated data is recorded as `Unverified`.
- Analytical conclusions are labelled `Inference` and are kept distinct from official statements.
- Conflicting evidence is preserved, ranked by source authority and freshness, and never silently reconciled.

### 2.3 Protocol gate

Journal discovery and topic-opportunity analysis may occur before the final Review Protocol because they are required for co-design. The actual literature review—formal searches, screening, extraction, synthesis, and manuscript claims—cannot begin until the protocol is complete and explicitly approved.

### 2.4 Public-repository constraint

The repository is currently public. Copyrighted article PDFs, credentials, private peer-review material, personal data, and unauthorized full text must never be committed. Before an unpublished full manuscript is added, repository visibility and disclosure risk must be reviewed explicitly.

## 3. Three-layer architecture

The repository separates control and institutional memory from the journal-bank implementation and the eventual article workspace.

### 3.1 Layer A — Control plane and durable memory

These root-level Markdown files are authoritative control documents and remain independent of journal-bank storage formats and manuscript files:

| File | Purpose | Required update trigger |
|---|---|---|
| `AGENTS.md` | Repository-wide instructions, agent roles, authority, and safety rules | Role, workflow, or policy change |
| `PLAN.md` | Current phased plan, dependencies, and next executable action | Phase or task-state change |
| `STATUS.md` | Concise current state: completed, verified, unknown, decisions, next step | Every meaningful work session |
| `MEMORY.md` | Stable project facts and durable context | New stable fact or retired assumption |
| `DECISIONS.md` | Decision log with rationale, alternatives, evidence, and date | Every material decision |
| `JOURNALBANK.md` | Human-readable overview of journal-bank design and current coverage | Schema, coverage, or bank-state change |
| `JOURNALSRULES.md` | Hard filters, scoring rules, definitions, and evidence policy | Selection-rule change |
| `KPI.md` | KPI catalogue, formulas, targets, current values, owners, and actions | Metric definition or value change |
| `PRISMA.md` | Applicable PRISMA version, item mapping, flow counts, and compliance state | Review type, protocol, or flow-count change |
| `PROTOCOL.md` | Control summary and approval state of the active Review Protocol | Any protocol revision or approval event |
| `HANDOFF.md` | Exact continuation brief for another agent or human | Before handoff and after material progress |
| `DIFF.md` | Human-readable summary of meaningful changes since the previous milestone | Every milestone or release |
| `QUALITY_GATES.md` | Entry/exit criteria for each phase | Gate or acceptance-rule change |
| `SOURCE_POLICY.md` | Source hierarchy, freshness, citation, and conflict rules | Source-policy change |
| `EVIDENCE_LEDGER.md` | Index of critical claims and their supporting records | Critical evidence added or superseded |
| `MANUSCRIPT_CONSTRAINTS.md` | Journal-specific article limits and structural requirements | Target journal or Guide for Authors change |
| `RISK_REGISTER.md` | KRI definitions, risks, likelihood, impact, mitigation, and response | Risk review or incident |
| `GLOSSARY.md` | Canonical definitions of project and scientific terms | New or changed term |

The canonical spellings are `AGENTS.md`, `HANDOFF.md`, and `PRISMA.md`. Compatibility pointer files named `AGENT.md`, `AGANTS.md`, `HANDSOFF.md`, and `PRISMA.PMD` will be retained because the user named them explicitly. Each pointer contains only the canonical target and must not become a competing source of truth.

Every authoritative control document includes:

- document owner;
- lifecycle state;
- last substantive update date;
- evidence or upstream dependencies;
- the event that requires its next update; and
- links to related canonical documents.

### 3.2 Layer B — Journal intelligence system

The journal bank is a technical subsystem under `journal-bank/`. Its internal formats are chosen for correctness, versionability, automation, and queryability rather than constrained by the root Markdown documents.

Proposed structure:

```text
journal-bank/
├── config/
├── schemas/
├── data/
│   ├── journals.csv
│   ├── metrics.csv
│   ├── fee-routes.csv
│   ├── review-policies.csv
│   ├── sources.csv
│   ├── topic-opportunities.csv
│   └── exclusions.csv
├── scripts/
├── tests/
├── reports/
└── build/
```

CSV tables are the reviewable source of truth. A generated SQLite database may be built under `journal-bank/build/` for relational queries and reporting. Generated databases are reproducible artifacts, not the only copy of evidence.

#### Journal evidence model

The normalized model must cover:

- journal identity, publisher, ISSN/eISSN, status, URLs, country, and subject categories;
- official Aims and Scope and evidence;
- accepted article types and accepted review types;
- unsolicited versus invitation-only Review policy;
- word and reference limits when officially stated;
- Journal Impact Factor, JIF year, JCR category, and JCR quartile;
- CiteScore, SJR, SJR quartile, SNIP, indexing, and their years/sources;
- publication model and every available publication route;
- mandatory APC, optional OA APC, submission fees, page charges, colour charges, and other mandatory charges;
- waiver policy and verified eligibility, kept separate from guaranteed zero-cost routes;
- review timing and acceptance rate only when supported by an official source;
- source authority, accessed date, verified-by field, status, conflicts, and notes;
- hard-filter status, exclusion reason, scores, rank, and shortlist status; and
- recent review coverage and evidence-based topic opportunities.

#### Q1 definition

The primary target is **JCR Q1 with an official Journal Impact Factor**. JCR quartile is always tied to a specific subject category and data year. SJR quartile is stored separately and must never substitute for JCR Q1. Where official JCR evidence is inaccessible, the record cannot pass the final verification gate merely because a secondary website reports Q1.

#### Zero-cost definition

A journal passes the cost hard filter only when the selected publication route has zero confirmed mandatory author charges. Allowed route classifications are:

- `Diamond OA — confirmed zero APC`;
- `Subscription/Non-OA — confirmed zero mandatory author charge`;
- `Hybrid subscription route — confirmed zero mandatory author charge`; or
- `Full waiver — confirmed for this project`, used only when eligibility and coverage are authoritative and sufficiently certain.

Optional Open Access charges do not disqualify a free subscription route. A generic waiver possibility does not count as free. Submission fees, page charges, mandatory colour charges, excess-length charges, and other unavoidable costs are included in the determination.

#### Discovery target and funnel

- Initial discovery target: at least 45 candidate journals, aiming for balanced coverage across the three clusters.
- Evidence-verified candidate set: journals with the critical official fields required for a hard-filter decision.
- Shortlist: journals that pass every hard filter.
- Final comparison: one primary journal and at least two alternatives.

The initial target is a coverage objective, not permission to lower evidence standards or manufacture candidates.

### 3.3 Layer C — Review and manuscript workspace

The review project is isolated under `review-project/`:

```text
review-project/
├── protocol/
├── search/
├── screening/
├── extraction/
├── quality/
├── synthesis/
├── prisma/
├── manuscript/
├── references/
└── reports/
```

The active full protocol lives under `review-project/protocol/`; root `PROTOCOL.md` is its control summary and approval pointer. The manuscript workspace is not populated with substantive claims until the protocol gate is passed.

## 4. Journal–topic selection workflow

### Gate 1 — Repository and rules readiness

- Control-plane documents exist and have a single source of truth.
- Schemas, validation rules, source policy, and definitions are executable or reviewable.
- The JCR Q1 and zero-cost definitions are locked.

### Gate 2 — Verified journal pool

- Candidate journals span all three clusters.
- Critical fields needed for hard filters are supported by current sources.
- Duplicate journals and discontinued or predatory candidates are handled.

### Gate 3 — Hard filter

A candidate must be active, credible, JCR Q1 under the chosen category/year, accept a relevant unsolicited Review type, have a confirmed zero-mandatory-cost route, and provide adequate official evidence. Failed candidates remain in `exclusions.csv` with reasons.

### Gate 4 — Topic-opportunity analysis

For leading journals, the system examines:

- official scope and target audience;
- accepted review types and structural constraints;
- recent review articles and saturated themes;
- emerging or under-synthesized intersections across computing, medicine, and biotechnology;
- availability and quality of primary studies;
- feasibility of a systematic search and defensible synthesis; and
- potential scientific or practical value.

Each proposed topic is labelled as an analytical proposal until a preliminary gap scan supports it. Journal attractiveness alone is not evidence of a research gap.

### Gate 5 — Journal–topic pair scoring

Only pairs that pass hard filters receive a final score. The established 100-point journal score is applied after a topic exists:

- Scope Fit: 35;
- Review policy fit: 20;
- scientific credibility, indexing, quartile, and metrics: 20;
- review/publication timing: 10;
- policy and evidence transparency: 5; and
- manuscript feasibility and structural fit: 10.

Cost is a hard filter and cannot be offset by other scores. Topic opportunity receives a separate evidence-based assessment for novelty, evidence availability, interdisciplinary value, feasibility, and usefulness. The recommendation explains both assessments rather than hiding them in one opaque number.

### Gate 6 — Method and protocol

The selected topic determines the review method:

- focused effectiveness or association question: Systematic Review, with PICO/PICOC where justified;
- broad emerging field or concept mapping: Scoping Review with PCC and PRISMA-ScR;
- computing research classification: Systematic Mapping Study or SLR with suitable software-engineering guidance;
- quantitative synthesis: Meta-analysis only when compatible outcome data exist;
- qualitative evidence: an appropriate qualitative synthesis and appraisal framework.

The full protocol covers RQs, databases, syntax-specific search strings, dates, eligibility, deduplication, screening, exclusion reasons, quality assessment, risk of bias where applicable, extraction, synthesis, protocol deviations, PRISMA mapping, timeline, milestones, KPIs, KRIs, and approval.

## 5. Manuscript constraints and journal alignment

`MANUSCRIPT_CONSTRAINTS.md` becomes authoritative only after a target journal is selected and its current Guide for Authors is verified. It records:

- allowed Review type and whether prior inquiry is required;
- total word limit and abstract word limit;
- required headings and article structure;
- target or maximum words for each section;
- reference limit when officially specified;
- table, figure, supplement, and graphical-abstract limits;
- formatting and reporting checklists;
- mandatory declarations and data/code availability requirements;
- submission-system constraints; and
- source URL and verification date for every constraint.

No universal number of references or included studies will be invented. If the journal specifies a reference limit, that limit controls. Otherwise, reference sufficiency is based on complete coverage of relevant evidence. The number of reviewed studies is an outcome of the reproducible search and eligibility process and is reported through PRISMA, not chosen to make the paper appear substantial.

For planning and KPI purposes, each manuscript section records:

| Field | Meaning |
|---|---|
| Section name | Journal-aligned heading |
| Required/optional | Based on official instructions |
| Word target | Derived from total limit and section function |
| Current words | Measured automatically |
| Citation target/status | Coverage target and validated citations |
| Evidence dependency | RQ, table, synthesis, or analysis required first |
| Completion criteria | Objective definition of done |
| Current completion | Evidence-based percentage |

Reliable evidence is prioritized in this order: primary research and authoritative datasets; systematic reviews used for context and gap comparison; official standards and guidelines; and high-quality secondary sources for background only. Retractions, duplicate reports, predatory sources, and unsupported web claims are excluded or explicitly flagged.

## 6. Skills, agents, and orchestration

### 6.1 Repository skills

At least twelve bounded skills will live in separate directories so each can have its own `SKILL.md`:

1. `journal-discovery`
2. `jcr-metrics-verification`
3. `fee-route-verification`
4. `review-policy-audit`
5. `source-evidence-audit`
6. `scope-fit-analysis`
7. `topic-opportunity-mining`
8. `journal-hard-filter`
9. `journal-ranking`
10. `review-method-selection`
11. `protocol-design`
12. `prisma-compliance`
13. `kpi-kri-monitoring`
14. `manuscript-journal-fit`

Every skill defines when it applies, required inputs, exact workflow, evidence rules, output schema, validation checks, stop conditions, and handoff requirements. Skills cannot weaken root safety or scientific-integrity rules.

### 6.2 Agent roles

Agent briefs are stored under `agents/` for:

- journal discovery;
- bibliometric verification;
- fee verification;
- Review-policy verification;
- scope and topic-gap analysis;
- protocol architecture;
- PRISMA auditing;
- KPI/KRI management;
- manuscript constraint extraction;
- evidence and contradiction review; and
- release-quality review.

### 6.3 Orchestrator

`orchestration/ORCHESTRATOR.md` defines a state-machine workflow. The orchestrator assigns independent evidence tasks in parallel, prevents an agent from approving its own high-risk claim, merges results only through schemas, and stops at human approval gates. Every handoff includes inputs, outputs, sources, unresolved conflicts, changed files, tests, and the next allowed action.

## 7. KPI and KRI design

KPI groups include:

- control-document freshness and cross-link validity;
- journal discovery coverage;
- critical-field completeness;
- official-source verification rate;
- JIF/JCR, cost-route, scope, and Review-policy verification rates;
- duplicate and stale-record rates;
- hard-filter pass count and shortlist count;
- topic-gap evidence completeness;
- protocol completion and approval;
- search, screening, full-text retrieval, extraction, quality-assessment, and PRISMA progress;
- manuscript words, citations, RQ coverage, figures/tables, reference validation, and readiness.

Every KPI stores definition, formula, baseline, target, current value, unit, owner, review frequency, source, status, and corrective action. Cohen's Kappa is calculated only when two independent reviewers exist.

KRI monitoring covers stale metrics, ambiguous costs, JCR/SJR confusion, invitation-only Review policies, scope mismatch, insufficient studies, poor search precision/recall, full-text attrition, low evidence quality, hidden charges, policy changes, selection bias, protocol deviations, PRISMA incompleteness, and public-disclosure risk.

## 8. Automation and validation

Python tooling and GitHub Actions will validate:

- CSV schemas, enumerations, dates, and required fields;
- ISSN/eISSN and journal-name duplicates;
- source URL presence and verification age;
- JIF year and separation of JCR and SJR quartiles;
- cost-route logic and mandatory-charge contradictions;
- invitation-only and Review-type eligibility;
- hard-filter and scoring determinism;
- stale data and missing sources;
- control-document metadata and canonical-link consistency;
- KPI formulas and impossible percentages;
- PRISMA count arithmetic;
- manuscript word counts and journal constraints; and
- generated Markdown reports.

Tests are written before or alongside each behavior, and generated outputs never overwrite manually curated evidence without an explicit, reviewable operation.

## 9. Update contract

The control plane is updated as part of the same change that modifies its underlying state:

- a schema change updates `JOURNALBANK.md`, `JOURNALSRULES.md`, `DIFF.md`, and relevant decisions;
- a source or journal-status change updates the evidence ledger, status, KPIs, and risks;
- a target-journal change updates manuscript constraints, protocol summary, PRISMA mapping, plan, and handoff;
- a protocol change updates the full protocol, root summary, deviation log, PRISMA mapping, and KPIs;
- every milestone updates `STATUS.md`, `PLAN.md`, `HANDOFF.md`, `DIFF.md`, and `MEMORY.md` when durable facts changed.

Automation reports stale or inconsistent documents, but scientific decisions remain human-reviewable.

## 10. Error handling

- Validation failures block shortlist generation and publication of derived reports.
- Source conflicts produce an explicit conflict record and cannot be resolved solely by scoring.
- Missing critical evidence prevents hard-filter passage.
- A changed journal policy invalidates affected downstream scores and manuscript constraints until reverified.
- A failed protocol gate prevents formal review execution.
- Agent disagreement is escalated through the evidence ledger and decision log.

## 11. Implementation sequence

1. Create and link the control-plane documents and compatibility pointers.
2. Create skills, agent briefs, orchestrator rules, schemas, and quality gates.
3. Implement journal tables, validation tests, scripts, reports, and CI.
4. Discover and verify journals across the three clusters.
5. Run hard filters and document exclusions.
6. Analyze topic opportunities for qualifying journals.
7. Compare journal–topic pairs and select one primary plus two alternatives.
8. Select the review method and write the full protocol for approval.
9. Configure PRISMA, KPI/KRI/OKR, search, screening, and extraction assets.
10. Derive manuscript constraints from the selected journal and prepare execution.

## 12. Acceptance criteria

The designed system is acceptable when:

- control, journal-bank, and manuscript layers are structurally separate;
- every canonical document has an owner and update contract;
- compatibility pointer files do not duplicate authoritative content;
- at least twelve valid, bounded skills and the required agent/orchestrator briefs exist;
- journal records are reproducible from versioned evidence tables;
- JCR Q1, SJR Q1, and JIF are correctly separated and dated;
- no journal passes the cost gate without a verified zero-mandatory-cost route;
- excluded journals remain auditable;
- at least three final journal–topic options are evidence-backed;
- the selected method and PRISMA extension fit the selected question;
- the protocol is complete and approved before formal review execution;
- manuscript section length, reference constraints, included-study counts, and source quality are transparently controlled; and
- automated tests and GitHub Actions detect schema, evidence, calculation, and documentation inconsistencies.
