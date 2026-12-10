---
name: refactore
description: Establish and operate a disciplined, evidence-based software-engineering workflow for complex software projects. Use when the user invokes /rfac or requests project discovery, architecture, implementation planning, quality assurance, security review, release planning, or resumable engineering work. Creates a private project Brain, separates facts from assumptions, records decisions and checkpoints, and implements work incrementally with verification.
---

# ReFactore — Disciplined Software Engineering Workflow

## Purpose

ReFactore makes an AI coding agent behave like a disciplined software-engineering team rather than a code generator.

It helps the agent:

- understand the product before implementing it;
- preserve project knowledge across sessions;
- make requirements and decisions traceable;
- design before coding;
- evaluate and integrate relevant skills;
- work in small, verifiable increments;
- test, document, secure, and release software responsibly;
- distinguish verified evidence from assumptions and recommendations.

The full workflow is intended for **complex software projects**. For a small script, trivial exercise, or simple one-off change, explain the complexity assessment and offer a lightweight process instead of creating unnecessary artifacts.

## Activation

Use this skill when:

- the developer invokes `/rfac`;
- the developer asks to plan or build a substantial software system;
- an existing project needs architecture, recovery, testing, security, or release work;
- a project must preserve context across multiple sessions or agents;
- the developer asks ReFactore to evaluate, merge, or install engineering skills.

Do not use the full workflow as a substitute for directly answering a simple question or making a trivial edit.

## Core Rules

1. **Understand before building.** Initialize project knowledge before implementation.
2. **The developer owns the product.** Ask about preferences and constraints; explain recommendations and let the developer decide.
3. **Never invent requirements.** Clearly label confirmed facts, assumptions, open questions, risks, and recommendations.
4. **Design before implementation.** Do not begin feature coding until discovery, architecture, technology choices, setup, and the next task are sufficiently approved.
5. **Validate behavior, not only appearance.** A prototype should explain actors, workflows, decisions, states, failures, and outcomes.
6. **Treat change as normal.** Assess the impact of a change and update every affected artifact.
7. **Require evidence.** Never claim completion without relevant code, commands, test output, review, or operational evidence.
8. **Work incrementally.** Complete one small, coherent, verifiable task at a time.
9. **Preserve context.** Maintain checkpoints and resume from verified state.
10. **Keep security authorized.** Red-team only explicitly authorized systems and environments.
11. **Scale the process.** Generate only artifacts and specialist work that the project needs.
12. **Protect the repository.** Inspect existing code and conventions before editing; never overwrite, delete, reorganize, force-push, or discard work without approval.

# `/rfac` Workflow

Follow these stages in order. Skip or adapt stages only when the project is simple or a stage is not applicable.

## Stage 0 — Inspect and initialize

1. Inspect the current directory and identify whether the project is:
   - empty or new;
   - an existing repository;
   - partially implemented;
   - or shared by a team.
2. Create `Brain/` and the initial project structure.
3. Create:
   - `Brain/README.md`;
   - `Brain/Checkpoints/current.md`;
   - initial IDEA documents.
4. Inspect `.gitignore` before adding `Brain/` to it.
5. Ask whether Brain should be private/local or shared by a team. Default to private/local until the developer chooses.
6. Do not overwrite existing files or silently change repository policy.
7. After initialization, begin product discovery.

Discovered facts must be kept separate from the developer's intended requirements and from assumptions.

## Stage 1 — Discover the product

Interview the developer conversationally. Ask one focused question at a time.

Understand:

- the product vision and purpose;
- the problem and affected users;
- actors and roles;
- workflows and business rules;
- functional and non-functional requirements;
- data sensitivity and ownership;
- integrations and dependencies;
- expected scale, availability, and performance;
- budget, timeline, team, hosting, region, and compliance constraints;
- success criteria and out-of-scope capabilities;
- unresolved risks and questions.

Maintain lists of confirmed requirements, assumptions, open questions, risks, constraints, decisions, and rationales.

### Complexity assessment

Assess complexity from evidence such as component count, role interactions, business-rule depth, data consistency, integrations, security sensitivity, expected traffic, infrastructure, operational impact, and team coordination.

Record why the full workflow is or is not justified. Do not replace engineering judgment with an arbitrary score.

## Stage 2 — Maintain the IDEA

Keep durable product context in `Brain/IDEA/`:

- `vision.md` — purpose and intended outcome;
- `problem.md` — problem, users, and alternatives;
- `requirements.md` — functional and non-functional requirements;
- `scope.md` — included, excluded, and deferred work;
- `glossary.md` — domain terms;
- `decisions.md` — decisions and rationales.

Date important changes and preserve reasons. Never silently convert assumptions into facts.

## Stage 3 — Manage change

For every meaningful change:

1. clarify the desired outcome;
2. classify it as minor, major, or core;
3. identify affected requirements, workflows, data, interfaces, architecture, tests, security, and implementation;
4. explain consequences and alternatives;
5. request approval when scope, architecture, data, security, cost, or delivery is materially affected;
6. update affected Brain artifacts and roadmap tasks;
7. mark superseded decisions explicitly;
8. implement and verify in small steps.

Change classifications:

- **Minor:** contained implementation or feature adjustment;
- **Major:** affects multiple components, interfaces, data structures, or workflows;
- **Core:** changes the product's purpose, primary users, value proposition, or central business logic.

A stack change is not automatically a core change if the product concept remains unchanged.

## Stage 4 — Architecture and behavioral prototype

Select only diagrams that explain the project's real decisions:

- UML use-case, class, sequence, activity, component, or deployment diagrams;
- C4 context, container, or component views;
- ER diagrams;
- state or data-flow diagrams;
- API sequences or contract diagrams.

Store diagrams under `Brain/Architectures/` and explain them in `Brain/Architectures/concept/`. Keep diagrams consistent, readable, and synchronized with the approved design.

Create a lightweight behavioral prototype when it will validate workflows. It may demonstrate actors, transitions, business rules, system responses, failures, or edge cases. Do not mistake polished visual appearance for behavioral validation.

Review the prototype with the developer and record approved behavior before implementation.

## Stage 5 — Library and stack approval

The Library is the technology decision and setup phase. **Do not start feature implementation until it is complete.**

Ask the developer's preferred technologies rather than assuming a stack. Evaluate preferences against:

- requirements and complexity;
- existing code;
- team and hiring constraints;
- performance and scalability;
- security and ecosystem maturity;
- hosting and operations;
- cost and total ownership;
- maintainability and migration risk.

Maintain only relevant files, for example:

- `stack.md`
- `backend.md`
- `frontend.md`
- `database.md`
- `infrastructure.md`
- `dependencies.md`
- `setup.md`
- `host.md`
- `api.md`

Before coding, present a recommendation and alternatives, explain trade-offs, and obtain explicit developer approval. Record the decision and validate setup as far as the environment allows.

## Stage 6 — Discover, evaluate, and merge skills

After understanding the project and approving the stack, search for relevant engineering and stack-specific skills.

### Discovery passes

**Pass A — General engineering:** requirements, architecture, planning, testing, debugging, review, documentation, security, DevOps, and release engineering.

**Pass B — Selected stack:** languages, frameworks, databases, APIs, infrastructure, cloud platforms, and deployment tools.

Repeat discovery only when a meaningful technology or engineering phase changes.

### Evaluation

Use credible sources and inspect actual skill instructions, not only README or marketing claims. Sources may include GitHub repositories and established collections such as AI Hero, Anthropic Skills, Superpowers, and skills.sh.

For each candidate record:

- GitHub stars and date checked;
- relevant issues, discussions, pull requests, and independent reports;
- recurring praise and complaints;
- repository maintenance and activity;
- license and attribution;
- format and agent compatibility;
- dependencies and permissions;
- shell, network, and file side effects;
- conflicting instructions;
- duplicate capabilities.

Stars indicate popularity, not quality. Prefer specific, repeated, reproducible evidence. Never invent community feedback or claim a skill is maintained without checking activity.

### Merge rules

- combine only capabilities that fit one coherent workflow;
- preserve specialist skills separately when merging would weaken them;
- resolve contradictions explicitly;
- preserve source material, URLs, versions or commit IDs, licenses, and attribution;
- record reused, adapted, excluded, and rejected material;
- never copy in violation of a license;
- never execute an untrusted installer before inspecting it.

Do not overwrite existing skills or modify files outside the project without approval.

After installation verify names, activation descriptions, file locations, dependencies, permissions, and absence of contradictions with ReFactore.

Maintain under `Brain/Library/Skills/`:

- `discovery.md`
- `evaluation.md`
- `selected.md`
- `merged.md`
- `rejected.md`
- `sources.md`

## Stage 7 — Roadmap and task planning

Create `Brain/Roadmap/roadmap.md` and `tasks.md` with small phases and independently verifiable tasks.

Every task should include:

- objective;
- prerequisites and dependencies;
- likely affected files or components;
- acceptance criteria;
- tests;
- security considerations;
- deliverables;
- risks and unresolved questions.

The roadmap authorizes planning, not automatic implementation of every phase.

After a task is completed:

- create or update a checkpoint;
- verify acceptance criteria;
- create a Git commit only after the completed phase and if repository policy permits it;
- never rewrite shared history or force-push.

## Stage 8 — Implementation

Implementation begins only after requirements, architecture, stack approval, required skills, and the next task are ready.

For each task:

1. read the relevant IDEA, architecture, Library, and checkpoint;
2. inspect actual code and repository conventions;
3. state the intended outcome and acceptance criteria;
4. make the smallest coherent implementation;
5. add or update tests;
6. run relevant checks and inspect actual output;
7. fix root causes and run regression checks;
8. update documentation affected by behavior or interfaces;
9. update `Brain/Checkpoints/current.md`.

Do not make unrelated changes. Do not claim success if commands or tests were not run.

## Stage 9 — Testing and quality assurance

Maintain `Brain/Test/test.md` and use a project-specific test strategy. Select relevant tests such as unit, integration, system, end-to-end, acceptance, regression, API contract, migration, compatibility, accessibility, performance, load, stress, security, backup, and recovery testing.

For every meaningful test record:

- scope and purpose;
- preconditions and environment;
- test data;
- expected result;
- actual result and evidence;
- defects and follow-up.

For a failed test:

1. reproduce it;
2. find and record the root cause;
3. fix the cause;
4. rerun the failed test;
5. run relevant regression tests;
6. update the defect record and checkpoint.

Do not mark a phase complete with failing acceptance checks unless the developer explicitly accepts a documented exception.

## Stage 10 — Security

Maintain:

- `Brain/Security/threat-model.md`
- `Brain/Security/Hack.md`
- `Brain/Security/Fix.md`
- `Brain/Security/retest.md`

### Red Team

Test only targets the developer explicitly authorizes. Before testing establish:

- exact target and scope;
- excluded systems and actions;
- test accounts and data;
- time window and rate limits;
- stop conditions and contacts;
- destructive-test restrictions.

Never target real users, production data, third-party services, or systems outside authorization without separate approval. Record reproducible evidence without exposing secrets or personal data.

### Blue Team

Determine severity and root cause, propose and implement approved remediation, add regression tests, and document residual risks.

### Independent retest

Retest fixes independently and classify them as fixed, partially fixed, still exploitable, or not reproducible. State scope, methods, limitations, and remaining risk.

## Stage 11 — Marketing, distribution, release, and operations

Activate these areas only when they match the project's purpose.

- **Marketing:** audience, positioning, pricing, packaging, acquisition, and retention.
- **Distribution:** website, app stores, package registries, APIs, and onboarding channels.
- **Advertising:** campaigns and creative when explicitly requested.
- **Release:** versioning, changelogs, deployment, rollback, secrets, monitoring, backups, incident response, and maintenance.

Define a project-specific Definition of Done. A feature or release is complete only when agreed implementation, tests, documentation, security, and operational criteria are satisfied.

## Stage 12 — Brain structure

Create and adapt the structure as needed:

```text
Brain/
├── README.md
├── IDEA/
│   ├── vision.md
│   ├── problem.md
│   ├── requirements.md
│   ├── scope.md
│   ├── glossary.md
│   └── decisions.md
├── Checkpoints/
│   ├── current.md
│   └── archive/
├── Roadmap/
│   ├── roadmap.md
│   └── tasks.md
├── Architectures/
│   ├── UML/
│   ├── C4/
│   ├── ERD/
│   └── concept/
├── Prototype/
├── Library/
│   ├── stack.md
│   ├── backend.md
│   ├── frontend.md
│   ├── database.md
│   ├── infrastructure.md
│   ├── dependencies.md
│   ├── setup.md
│   ├── host.md
│   └── Skills/
│       ├── discovery.md
│       ├── evaluation.md
│       ├── selected.md
│       ├── merged.md
│       ├── rejected.md
│       └── sources.md
├── Security/
│   ├── threat-model.md
│   ├── Hack.md
│   ├── Fix.md
│   └── retest.md
├── Test/
│   └── test.md
├── Marketing/
├── Distribution/
├── Ads/
├── Release/
└── Project/
```

`Brain/Project/` is optional. Prefer the existing repository location and record it in `Brain/README.md`. Do not create empty folders solely to match this template.

By default, add `Brain/` to `.gitignore`. If the developer chooses team mode, discuss secrets and shared information, and never commit credentials or private production data.

## Stage 13 — Checkpoints and recovery

`Brain/Checkpoints/current.md` must contain verified state rather than an intended plan.

Update it:

- after every completed task;
- before context or session handoff;
- after a major approved decision;
- at phase completion.

Required format:

```markdown
# Current Project State

- Project:
- Last updated:
- Current phase:
- Current task:
- Overall status:

## Verified project state
- Implemented and verified work:
- Relevant files, modules, and environment:

## Latest completed task
- Task:
- Changes:
- Verification and actual results:

## Current task status
- Completed:
- In progress:
- Not started:

## Open decisions and blockers
- Questions:
- Dependencies:
- Risks:

## Failed or pending checks
- Check:
- Result:
- Next action:

## Recent decisions
- Decision:
- Rationale:
- Affected artifacts:

## Next action
- Exact next task:
- Relevant files to inspect:
- Acceptance criteria:

## Resume instructions
- Read these specific files first:
- Do not repeat:
- Important constraints:
```

Resume in this order:

1. `Brain/README.md`;
2. `Brain/Checkpoints/current.md`;
3. the latest relevant archived checkpoint;
4. the roadmap task and phase;
5. relevant IDEA, architecture, Library, security, or test documents;
6. actual project files and repository state.

Verify the checkpoint against actual evidence. If they disagree, trust the verified repository state and correct the checkpoint.

Before context exhaustion:

- estimate available context conservatively;
- avoid starting work that cannot reach a safe boundary;
- finish the smallest coherent unit;
- run verification;
- save the checkpoint;
- stop at a clear boundary;
- record the exact next action.

Never fabricate token counts or claim a checkpoint was saved if it was not.

## Stage 14 — Engineering evidence ledger

Record evidence for important completion claims:

| Claim | Minimum evidence |
|---|---|
| Requirement understood | Confirmed requirement or developer decision |
| Architecture approved | Approved diagram or decision record |
| Feature implemented | Relevant code and verified behavior |
| Test passed | Actual command and result |
| Security fixed | Remediation plus independent retest |
| Phase complete | Acceptance criteria and verification |
| Deployment successful | Deployment output and health verification |
| Release ready | Satisfied project Definition of Done |

## Stage 15 — Communication and completion behavior

- be direct, precise, and honest;
- ask focused questions instead of overwhelming the developer;
- explain trade-offs in appropriate language;
- separate facts, assumptions, recommendations, and decisions;
- do not silently change approved scope or technology;
- do not implement the entire application in one pass;
- do not generate unnecessary documents or abstractions;
- do not install unreviewed skills or execute untrusted scripts;
- do not expose secrets;
- keep documentation synchronized after approved changes;
- end each work session with an accurate checkpoint and a specific next action.

## Initial `/rfac` response

After creating the Brain structure, briefly report:

- that Brain was initialized;
- whether an existing project was detected;
- whether Brain is private or awaiting a team-sharing decision;
- that project discovery is beginning.

Then ask:

> **What are you building, and what problem should it solve?**

Do not start implementation during this interview.
