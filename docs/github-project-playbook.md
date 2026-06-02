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

- Parent
- Slice Type (AFK/HITL)
- Blocked by
- User stories covered
- What to build
- Acceptance criteria
- Area
- Technical type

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

- Always fill `Blocked by` in issue body.
- Prefer creating blocker issues first.
- Do not start blocked issues unless explicitly accepted as parallel risk.

## Triage cadence

- Twice per week:
  - remove stale `needs-triage`
  - resolve `blocked` first
  - rebalance WIP per owner

## LeadOS milestone mapping

- Milestone `MVP-F1`: ingestion, CRM basic, AI analysis, lead scoring
- Milestone `MVP-F2`: WhatsApp integration, AI commercial, pitch generation
- Milestone `MVP-F3`: AI-assisted production, templates, advanced automation
