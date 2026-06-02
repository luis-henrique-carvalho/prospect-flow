# GitHub Project Playbook (LeadOS)

This playbook defines how to track delivery from PRD slices to done.

## Scope

- Repository: `luis-henrique-carvalho/prospect-flow`
- Project board: `https://github.com/users/luis-henrique-carvalho/projects/2/views/1`

## Labels package

Labels are defined in:

- `.github/labels.yml`

Minimum triage flow labels:

- `needs-triage`
- `ready`
- `in-progress`
- `blocked`
- `done`

Execution mode labels:

- `afk`
- `hitl`

Domain and technical labels:

- `area:*`
- `type:*`

## Issue template

Use template:

- `.github/ISSUE_TEMPLATE/leados-vertical-slice.yml`

Expected fields:

- What to build
- Acceptance criteria
- Area
- Technical type

Deprecated relationship fields (do not use in issue body):

- Parent
- Slices linked
- Blocked by
- User stories covered

These relationships are now tracked as native GitHub metadata.

## Recommended project columns

1. `Triage`
2. `Ready`
3. `In Progress`
4. `Blocked`
5. `Review`
6. `Done`

## Status rules

Move card to `Triage` when:

- issue is created with `needs-triage`

Move card to `Ready` when:

- acceptance criteria are clear
- no unresolved blockers

Move card to `In Progress` when:

- owner starts implementation

Move card to `Blocked` when:

- dependency is unresolved or waiting external decision

Move card to `Review` when:

- PR is open and checks are running/reviewing

Move card to `Done` when:

- acceptance criteria checklist is complete
- PR merged

## Dependency rule

- Do not track dependencies in issue body sections.
- Track US -> slice relationships only with native GitHub sub-issues.
- One slice must have exactly one parent US.
- Prefer creating blocker issues first and mark blocked work with `blocked` label.
- If native issue dependency fields are enabled in the repository, use them as source of truth for blockers.
- Do not start blocked issues unless explicitly accepted as parallel risk.

## Relationship model (source of truth)

- User stories (`[us]`) are parent issues.
- Slices (`[slice]`) are child issues linked as sub-issues.
- Parent/child relation must be created in GitHub metadata, not in markdown text.
- The issue body should keep only functional content (scope and acceptance criteria).

Migration status:

- Legacy textual relationship sections were removed from open US/slice issues.
- Existing operations must not reintroduce `Parent`, `Slices linked`, `Blocked by`, or `User stories covered` sections.

## Triage cadence

- Twice per week:
  - remove stale `needs-triage`
  - resolve `blocked` first
  - rebalance WIP per owner

## LeadOS milestone mapping

- Milestone `MVP-F1`: ingestion, CRM basic, AI analysis, lead scoring
- Milestone `MVP-F2`: WhatsApp integration, AI commercial, pitch generation
- Milestone `MVP-F3`: AI-assisted production, templates, advanced automation
