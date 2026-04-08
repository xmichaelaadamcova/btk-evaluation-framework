<!--
Sync Impact Report
Version change: 2.0.1 → 2.0.2
PATCH: enriched Epic Custom Fields tables with example values from BSDK-577;
  corrected types for Prioritization Reason and Ad-hoc level (Select, not
  free text); added Example value column to both tables.
No principles added, removed, or redefined.
Remaining TODOs:
  - Custom field keys for Prioritization Reason, Owner, Reviewer,
    Business owner, Technical contact, UX Designers, Ad-hoc level,
    Requirements Description, and Start date are labelled customfield_*
    and MUST be confirmed by fetching /rest/api/3/issue/BSDK-577 or via
    Atlassian MCP when available.
-->

# btk-evaluation-framework Constitution

## Core Principles

### I. Wrapper Repository

This repository is a specification-only wrapper. It contains no source code,
build artifacts, or deployable services. All implementation lives in downstream
repositories.

- No production source code, binaries, or deployable services MUST exist in
  this repository.
- Child repositories MUST be cloned into `repos/` and MUST NOT be tracked by
  this repository's git (`repos/` is treated as untracked external content).
- When running specification workflows, agents MUST browse `repos/` to
  discover child repositories and list each one with its name and a short
  description derived from its README, build files, or project structure.
- All spec artifacts (specifications, plans, tasks) MUST be committed directly
  to the default branch of this wrapper repository.

**Known child repositories** (as of last discovery):

| Repository | Description |
|---|---|
| `eval-system-proto` | Protocol buffer and gRPC definitions for the inno-eval service |
| `inno-alfred` | Accuracy Testing Platform replacing the Frankenstein ml_framework-based testing platform |
| `inno-batman` | Production-team tool for calling the Alfred accuracy testing platform; supports IFace and external model testing |
| `inno-eval` | Library of evaluation statistics and reports (ASCII tables, Plotly plots) with base interfaces for dataset readers |
| `inno-evalibrary` | Library presenting examples of evaluation systems |
| `inno-face-evaluation` | Identification and verification evaluation built on `inno-eval` |
| `inno-fingerprint-evaluation` | Fingerprint identification evaluation built on `inno-eval` |
| `sfe_toolkit` | Multi-modal biometric SDK in Rust (face, iris, palm, person, object, visual code, tattoo modalities) |

**Rationale**: Keeping this repository specification-only enforces clean
separation between the contract (what to build) and the implementation (how
it is built), enabling asynchronous, multi-team delivery against a single
authoritative spec source.

### II. Jira-Driven Specification

Every specification MUST be linked to a Jira ENGID initiative and MAY produce
a Jira Epic in the project's Epic-level Jira project.

- The ENGID initiative project key is `ENGID` and is consistent across all
  wrapper repositories.
- The Epic-level project key MUST be discovered dynamically: agents MUST ask
  the user for an example Epic key, fetch it via Atlassian MCP to determine
  the project key, discover all custom fields and their types, and classify
  each field as auto-filled or user-assigned (see Epic Custom Fields section).
- When an ENGID initiative ID is provided (via `/speckit.specify` argument or
  interactively), agents MUST fetch it via Atlassian MCP and use its content
  to enrich the specification. If no ENGID ID exists or is provided, agents
  MUST proceed without it.
- After a spec passes all compliance checks and has no outstanding
  clarifications, agents MUST prompt the user: "Create Epic?" Automatic Epic
  creation without explicit user confirmation is prohibited.
- Epics MUST be created in the discovered project with the ENGID initiative as
  parent using the native Jira parent field. Issue links MUST NOT be used to
  establish this parent–child hierarchy.
- The Epic description (standard Jira field) MUST contain only a short summary,
  the spec link, and the ENGID reference. Full spec content MUST go into the
  Requirements Description custom field.
- The spec link MUST be derived from `git remote -v` output; it MUST NOT be
  hardcoded. The GitLab base URL is `https://gitlab.ba.innovatrics.net/`
  followed by the repo path extracted from the remote URL.
- All Jira communication MUST use Atlassian MCP exclusively.

**Rationale**: Anchoring every spec to a Jira initiative and optional Epic
ensures bidirectional traceability between business intent (ENGID) and
engineering deliverables, and surfaces spec status in the team's existing
project management tooling without requiring manual copy-paste.

### III. No Branch Creation

This is a specification-only wrapper repository. Persistent feature branches
MUST NOT be created during specification workflows.

- If a speckit command (e.g., `/speckit.specify`) creates a feature branch,
  the agent MUST check out the default branch immediately afterward.
- The default branch name MUST be detected from git (e.g., via
  `git symbolic-ref refs/remotes/origin/HEAD`); it MUST NOT be hardcoded.
- All spec artifacts MUST be committed directly to the default branch.
- Branch reference fields in generated templates and plans MUST be set to
  `N/A (wrapper repo)` rather than a feature branch name.

**Rationale**: Branches are for implementation. A specification-only repository
has no feature branches; spec revisions are linear commits to the default
branch, keeping the audit trail simple and the repository uncluttered.

### IV. Spec Completeness

Every specification committed to this repository MUST contain all required
sections before it is considered complete and before any Jira Epic is created.

A specification is complete when it contains all of the following:

- **User scenarios** with explicit priority ordering (P1 = highest; P2, P3…).
- **Functional requirements** expressed with RFC 2119 keywords
  (MUST / SHOULD / MAY).
- **Measurable, technology-agnostic success criteria** (no implementation
  details in success criteria).
- **Assumptions and scope boundaries** explicitly stated.
- **ENGID initiative reference** — the ENGID key recorded in the spec header,
  or an explicit note that none exists.
- **Epic key** from the discovered Jira project — added to the spec header
  after Epic creation.

A spec with any required section missing or containing a `NEEDS CLARIFICATION`
token MUST NOT proceed to Epic creation.

**Rationale**: Incomplete specs produce mis-scoped Epics and downstream
rework. Enforcing completeness at the spec layer prevents ambiguity from
propagating into planning and implementation.

### V. Traceability

All artifacts produced in this repository MUST maintain an unbroken
traceability chain from business initiative to downstream implementation.

The required chain is:

```
ENGID initiative → Feature spec → Epic → Downstream implementation
```

- Every spec MUST record the ENGID key in its header.
- Every spec MUST record the Epic key in its header once the Epic is created.
- Epic descriptions MUST reference the spec link and the ENGID key.
- The spec link in the Epic MUST be the canonical GitLab URL derived from
  `git remote -v` (see Principle II).
- Downstream repositories listed in `repos/` MUST be referenced in tasks and
  plans to close the traceability chain to implementation.

**Rationale**: Without an explicit chain, auditors and engineers cannot
determine why a piece of work was done, which initiative it serves, or where
its implementation lives. Traceability is a first-class requirement for a
specification-only wrapper repository.

## Epic Custom Fields

Discovered from example Epic **BSDK-577** (project: `BSDK`). Custom field
keys marked `customfield_*` MUST be confirmed via the Jira REST API
(`/rest/api/3/issue/BSDK-577`) or Atlassian MCP when available.

**Auto-filled fields** — agents derive and populate these from the spec
content or the ENGID initiative without prompting the user:

| Display name | Jira field key | Type | Example value | Source |
|---|---|---|---|---|
| Reporter | `reporter` | User | Michaela Adamcova | Git user / spec author |
| Priority | `priority` | Priority | Medium | Derived from spec priority (P1 → High, P2 → Medium, P3 → Low) |
| Parent | `parent` | Issue | *(ENGID key)* | ENGID initiative key from spec header |
| Prioritization Reason | `customfield_*` | Select | Roadmap | Set to "Roadmap" when work originates from an ENGID initiative |
| Requirements Description | `customfield_*` | Text (rich) | *(full spec)* | Full spec content + GitLab spec link (derived from `git remote -v`) |

**User-assigned fields** — agents MUST prompt the user for these; they
require human judgment and cannot be derived from the spec:

| Display name | Jira field key | Type | Example value | Notes |
|---|---|---|---|---|
| Assignee | `assignee` | User | Unassigned | Who owns the Epic |
| Owner | `customfield_*` | User | Michaela Adamcova | Team/person accountable for delivery |
| Reviewer | `customfield_*` | User | None | Technical reviewer |
| Business owner | `customfield_*` | User | None | Business stakeholder |
| Technical contact | `customfield_*` | User | None | Technical lead / point of contact |
| UX Designers | `customfield_*` | Multi-user | None | Design team members |
| Start date | `startDate` | Date | 2026-04-19 | Sprint / planning decision |
| Due date | `duedate` | Date | None | Deadline |
| Labels | `labels` | Label array | biometric_toolkit | Tagging / categorisation |
| Fix versions | `fixVersions` | Version | None | Target release |
| Ad-hoc level | `customfield_*` | Select | Roadmap | Planned vs ad-hoc categorisation; requires human judgment |

## Compliance Checks

Every specification MUST pass all nine compliance checks before an Epic is
created:

1. **Jira integration offered** — agent has offered to link an ENGID initiative
   and/or create an Epic; user has acknowledged.
2. **No branch persisted** — default branch is checked out; no feature branch
   remains after the spec workflow completes.
3. **Required spec sections present** — all six sections from Principle IV are
   present and non-empty.
4. **All checklists passed** — spec reviewed against the full
   `/speckit.checklist`; all items resolved.
5. **No outstanding clarifications** — no `NEEDS CLARIFICATION` tokens remain
   anywhere in the spec.
6. **User prompted before Epic creation** — agent has explicitly asked "Create
   Epic?" and received affirmative confirmation; no silent auto-creation.
7. **Epic uses native parent field** — the ENGID initiative is set as the
   Epic's parent via the native Jira parent field, not via issue links.
8. **Epic Requirements Description populated** — full spec content and the
   GitLab spec link are present in the Requirements Description custom field.
9. **Auto-filled custom fields populated** — all fields classified as
   auto-filled in the Epic Custom Fields table above are set.

## Governance

This constitution supersedes all other project guidance and informal
conventions. Any team member may propose an amendment. Amendments require:

1. A commit to the default branch updating this file with a written rationale
   (direct commit; no feature branch per Principle III).
2. Review and acknowledgement by at least one other team member.
3. A review of all impacted templates and skill files for alignment.
4. An increment to the constitution version per semantic versioning rules:
   - **MAJOR**: backward-incompatible removal or redefinition of a principle.
   - **MINOR**: new principle or section added, or materially expanded guidance.
   - **PATCH**: clarifications, wording, or typo fixes.

Agents MUST surface non-compliance to the user before proceeding. Compliance
checks (above) MUST be verified on every specification workflow.

**Version**: 2.0.2 | **Ratified**: 2026-04-08 | **Last Amended**: 2026-04-08
