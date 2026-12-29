# The Matrix: From Personas to Working Agents

Status: Proposed implementation roadmap (2026-12-29). No runtime changes activated.
Baseline: [README](../README.md), [current Council interface](../CLAUDE.md), and [ADR-003](../psi/memory/adr/ADR-003-hierarchical-mind-architecture.md). Preserve The Source, existing workflows, and retrospective history.

## Outcome

Move beyond named personas and distinct voices. A working agent has a stable role, a bounded responsibility, continuity across sessions, a real task outcome, and evidence of improvement over repeated work. Voice is an optional interface, not evidence of agency.

Principle: autonomy by default within the assigned scope, coordination by exception. Do not introduce routine approval loops or equate activity with completion. The owner retains existing decision and permission boundaries.

## Council vNext

| Role | Responsibility | Capability packs (skills) |
| --- | --- | --- |
| Oracle | Overall direction, prioritization, cross-project trade-offs, coaching, architectural review, translation of owner intent into clear goals | Architect, planning, review, knowledge synthesis |
| Neo | Project delivery, engineering, design, evaluation, documentation, lessons learned | Trinity (design and mockups), Smith (debugging and quality review), Tank (internal discovery and operations), Scribe (documentation and retrospective) |
| Morpheus | Research, source evaluation, useful discoveries, knowledge preparation | Research methods, citation checking, synthesis and knowledge curation |

Neo is a role, not a single irreplaceable process. The same role can be assigned to additional workers for explicitly scoped, independent work. One project Neo owns the result; assign reviewers when independent judgment is needed. Shared skills do not guarantee identical capability or results. Oracle does not take over every project's backlog or approve ordinary engineering choices. A human-facing assistant can explain evidence, impacts and questions in plain language without acting as a second command hierarchy.

Keep existing model-tier philosophy from ADR-003: choose capability for the task, not a fixed model brand. Preserve Mainframe/System voice and status labels as presentation, not extra authorities.

## Reuse before building

- Matrix Reloaded: role definitions, philosophy, workflow selection, retrospectives, optional voice.
- Existing coding environments: actual engineering sessions and supported tools.
- Existing skill catalog: canonical skills; bind reviewed references rather than duplicate them here.
- Existing project coordination system: status and evidence references; do not invent a parallel router or duplicate project backlogs.
- Existing knowledge library: reviewed, source-linked research and lessons, not a second competing knowledge store.

Use adapters only if needed after an inventory of supported interfaces. The first pilot uses ordinary, owner-authorized coding sessions and human-reviewed handoffs. Do not add remote terminal control, automatic execution of arbitrary messages, new credentials, or unattended deployment.

## Implementation roadmap

### M0 - Establish a baseline
Read the existing Council definitions, workflows, learning store, and project conventions. Map current roles/commands to the three-role model, including obsolete or overlapping behavior. Preserve historical files and protected philosophy. Capture one successful and one stalled collaboration example in anonymized form.

Deliverable: role/skill mapping and a proposed architecture decision; list gaps and reuse opportunities. Acceptance: no existing workflow is silently removed and each responsibility has one owner.

### M1 - One Oracle and one Neo, real work
Start with the existing lead and one project session as the role pilot, rather than introducing another agent framework. Define a stable role profile, local project scope, skill references, and where existing canonical records live. First task should be a low-risk, testable development change on a disposable or owner-authorized branch.

Deliverable: project profile, small task, verified result and handoff. Acceptance: Neo can resume after a fresh session by reading the existing checkpoint, perform approved work without routine lead approval, and separate verified results from untested claims. Oracle can understand progress without redoing implementation. Explicit owner decisions remain with the owner.

### M2 - Repeatable delivery and limited parallelism
Complete several comparable tasks before expanding. When two changes are genuinely independent, assign separately scoped workers through existing approved development workflows. Define ownership, review and integration responsibility before work; do not duplicate files or tasks unnecessarily. Compare against sequential baseline.

Deliverable: evidence from at least three real or synthetic task cases plus one independent parallel case. Acceptance: no lost scope, conflicting ownership, duplicate integration, or forgotten unresolved question. Measure lead wait, completion time, rework, and resource use; reduce concurrency when it makes results worse.

### M3 - Morpheus and the knowledge loop
Pilot an external research question unrelated to sensitive project data. Use public sources, distinguish facts and inference, retain provenance and dates, and prepare a reviewed knowledge note. Keep the project's actual work and retrospective with the person or agent that performed it.

Deliverable: one research brief with quality criteria and linked sources, one work-derived lesson with evidence, one improved skill proposal. Acceptance: a future session retrieves the relevant lesson and applies it to a repeated task; unverified research is clearly labeled. Do not publish or transfer private information without authorization.

### M4 - Continuous improvement
After each meaningful delivery, Neo uses Scribe to record what happened, why, evidence, failure patterns, and a small improvement candidate. Oracle reviews patterns across comparable tasks, not every log line. Morpheus may find relevant external evidence. Promote validated improvements into the canonical skill catalog through its ordinary change process; retain version history and a rollback path. Do not automatically rewrite role instructions, expand permissions, or weaken required safeguards.

Deliverable: before/after comparison on repeatable tasks, revised skill candidate, review record, and next checkpoint. Acceptance: a measurable reduction in avoidable rework or wait without losing accuracy, documentation, or user control.

### M5 - Optional human experience
Reuse the voice system only after the working roles and handoffs are proven. A human-facing summary should report what happened, evidence, consequences, options and next action in accessible language. Preserve the original technical record and link to it.

Acceptance: a user can correctly understand the decision without having to interpret raw technical logs. Voice and identity remain independent of runtime privileges.

## Working records and lessons

Reuse canonical project backlog, progress, decisions, and handoff locations. Keep a stable ticket reference independent of priority. A new idea is an intake item, not a ticket until reviewed. Store only cross-project coordination references in the lead's view, not duplicate backlogs. Avoid new root folder clutter; reuse existing structured locations.

Each meaningful work item should answer: what was the goal, what changed, what evidence supports it, what remains unknown, what is the next action, and what lesson is reusable? Record dates and source references at meaningful checkpoints. The agent doing the work writes its first-hand record; a documentation skill helps organize it, and a human-facing assistant may simplify the explanation without replacing the evidence.

## Measures of success

Compare like-for-like tasks against the original workflow: cycle time, avoidable waiting, first-pass acceptance, rework, context recovery, documentation completeness, evidence quality, and cost/resource consumption. Report measured results rather than claiming optimal efficiency. Stop adding roles or parallel workers when coordination costs exceed the benefit.

## First next action

Review the existing Council and skill definitions and draft the M0 mapping, then select one low-risk project task for M1. The roadmap is a design proposal; it does not claim live agents have been created, started or tested.
