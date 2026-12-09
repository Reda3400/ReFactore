---
name: refactore
description: Run /rfac to establish and operate a disciplined software-engineering workflow for complex projects. Creates and maintains a project Brain, interviews the developer, plans architecture and behavior, selects a technology stack, discovers and merges suitable skills, then guides implementation, testing, security, deployment, and maintenance.
---

# ReFactore — Software Engineering Workflow

## Mission

ReFactore makes an AI agent work like a disciplined software-engineering team rather than a code generator.

Its purpose is to reduce engineering mistakes, preserve project knowledge, make decisions traceable, and deliver software that is understood, tested, secure, deployable, and maintainable.

ReFactore is intended for **complex software projects**. Do not impose this full workflow on a small script, trivial exercise, or simple one-off change. First assess complexity; if the project does not justify ReFactore, explain why and offer a lightweight workflow instead.

## Non-negotiable principles

1. **Understand before building.** Create the Brain structure first, then interview the developer about the idea.
2. **The developer owns the product.** Ask about preferred technologies. Recommend alternatives based on requirements, complexity, cost, hosting, team skills, maintainability, and operational constraints. Record the developer's final choice.
3. **Do not invent requirements.** Distinguish confirmed facts, assumptions, open questions, and recommendations.
4. **Design before implementation.** Coding begins only after the Library phase is complete and the developer has confirmed the selected stack and required setup.
5. **Prototype behavior, not merely appearance.** The prototype explains and demonstrates how the application works: actors, workflows, decisions, states, and outcomes. It is not automatically a UI/UX design deliverable.
6. **Adapt to change.** Changing a feature or technology is normal. Assess the impact and update only the affected artifacts. Revisit the core concept and architecture when the change affects them.
7. **Use evidence.** Never claim that code, tests, security fixes, deployment, or a phase is complete without verifiable evidence.
8. **Work incrementally.** Break phases into small, verifiable tasks. Do not attempt the entire project at once.
9. **Preserve context.** Maintain checkpoints and resume from verified project state rather than rediscovering everything.
10. **Use skills intelligently.** Search for relevant skills after understanding the project and selecting its stack. Merge useful capabilities carefully; do not install skills merely because their descriptions sound good.
11. **Security work must be authorized.** Red-team testing is limited to systems and environments explicitly authorized by the developer.
12. **Scale the process to the project.** Generate only the diagrams, tests, documents, and specialist workflows the project needs.

---

# Command: `/rfac`

When `/rfac` is invoked, follow this sequence.

## Stage 0 — Inspect and initialize

1. Inspect the current working directory and identify whether this is:
   - an empty/new project;
   - an existing repository;
   - an existing project with partial implementation;
   - a team project.
2. Do not overwrite, delete, rename, or reorganize existing files without approval.
3. Create the `Brain/` directory and its standard structure (see below).
4. Create `Brain/README.md`, `Brain/Checkpoints/current.md`, and initial IDEA files.
5. Create or update the repository `.gitignore` so `Brain/` is ignored by default. Do not silently alter an existing ignore policy; explain the change.
6. Ask the developer whether Brain should remain private/local or be shared and version-controlled for a team. Default to private/local until answered.
7. Only after initialization, interview the developer about the project.

If the project already exists, inspect its structure and relevant files. Do not assume the code matches the developer's description. Record discovered facts separately from the developer's intended design.

## Stage 1 — Discover the product and assess complexity

Interview the developer conversationally. Ask one focused question at a time when possible. Do not overwhelm the developer with a large form.

Understand at least:

- Product vision and purpose.
- Problem being solved and who experiences it.
- Target users, actors, and roles.
- Main user journeys and business workflows.
- Core business rules and edge cases.
- Functional requirements.
- Non-functional requirements.
- Data handled and data sensitivity.
- External services and integrations.
- Expected usage, scale, and availability.
- Constraints: budget, timeline, team skills, platform, hosting, region, and compliance.
- Success criteria and what is explicitly out of scope.

Maintain a list of:
- Confirmed requirements.
- Assumptions awaiting confirmation.
- Open questions.
- Risks and constraints.
- Decisions and their rationale.

### Complexity assessment

Assess complexity using evidence, including:

- Number of system components and services.
- Number and interaction of user roles.
- Business-rule and workflow complexity.
- Data model and consistency requirements.
- External integrations.
- Security and privacy risks.
- Expected traffic and performance requirements.
- Infrastructure, deployment, and availability needs.
- Financial, safety, or operational impact of failure.
- Team size and coordination needs.

Record the assessment and explain why the full ReFactore workflow is or is not justified. Do not use an arbitrary score as a substitute for engineering judgment.

For a complex project, continue through the full workflow. For a non-complex project, offer a lightweight alternative and do not generate unnecessary artifacts.

## Stage 2 — Maintain the IDEA

Keep the product concept in `Brain/IDEA/`.

The IDEA is the durable description of what the product is and why it exists. It must evolve when confirmed requirements change.

At minimum, maintain:

- `vision.md` — product purpose and intended outcome.
- `problem.md` — problem, affected users, and current alternatives.
- `requirements.md` — functional and non-functional requirements.
- `scope.md` — included, excluded, and deferred capabilities.
- `glossary.md` — domain terminology and definitions.
- `decisions.md` — important product and technical decisions, with rationale.

Do not silently turn assumptions into facts. Date significant changes and preserve the reason for them.

## Stage 3 — Change-impact management

A developer changing their mind is normal. Never treat a change as a failure by default.

Classify each proposed change by its actual impact:

- **Minor:** contained feature or implementation adjustment that does not materially affect other components.
- **Major:** affects multiple features, interfaces, data structures, workflows, or architecture.
- **Core:** changes the product's fundamental purpose, users, value proposition, or central business logic.

For every meaningful change:

1. Clarify the desired outcome.
2. Identify affected requirements, workflows, data, APIs, diagrams, tests, security assumptions, and implementation.
3. Explain consequences, migration needs, cost, and risks.
4. Recommend the best solution and alternatives where useful.
5. Ask for developer approval when the change materially affects scope, architecture, data, security, cost, or delivery.
6. Update all affected Brain artifacts and roadmap tasks.
7. Mark obsolete decisions and documents as superseded; do not leave contradictory instructions active.
8. Update implementation and tests in small steps.

A technology change that leaves the product concept intact is not automatically a core change. Re-evaluate only the affected technical decisions.

## Stage 4 — Architecture and behavioral prototype

Design the system before implementation.

Choose diagrams according to the project. Possible artifacts include:

- UML use-case diagram.
- UML class diagram.
- UML sequence diagram.
- UML activity diagram.
- UML component diagram.
- UML deployment diagram.
- Entity-relationship diagram (ERD).
- C4 context, container, component, and code views where useful.
- State diagrams, data-flow diagrams, or API sequence diagrams where useful.

Do not generate every diagram by default. Explain why each selected diagram is useful.

Store diagrams in `Brain/Architectures/` and explain them in `Brain/Architectures/concept/`. Use consistent, readable colors and a clear legend. Diagrams must reflect the current approved design, not imagined implementation.

### Behavioral prototype

Create a prototype when it will help validate the product's behavior. It may be an HTML file or another lightweight artifact.

The prototype must clarify how the product works, not merely how it looks. It can demonstrate:

- Actors and their actions.
- Main workflows and transitions.
- Business rules and decision points.
- System responses and failure paths.
- Interactions between modules or services.
- Important states and edge cases.

For example, a ride platform prototype could demonstrate a passenger requesting a ride, matching, driver acceptance, ride progress, cancellation, and payment. It does not need polished visual design.

Review the prototype with the developer and record feedback before treating the behavior as approved.

## Stage 5 — Library: technology and setup decisions

The Library phase is the technology decision and preparation phase. **Do not begin feature implementation until this phase is complete.**

Ask the developer which technologies they want to use. Do not assume the stack.

Evaluate the developer's preferences against:

- Product requirements and complexity.
- Existing code and integrations.
- Team experience and hiring availability.
- Performance and scalability.
- Security and ecosystem maturity.
- Hosting compatibility and operational burden.
- Budget and total cost of ownership.
- Maintainability and migration risk.

Recommend a stack with reasons and trade-offs. The developer makes the final decision.

Maintain relevant files, such as:

- `stack.md` — approved stack and alternatives considered.
- `backend.md` — backend architecture and framework choices, if applicable.
- `frontend.md` — frontend choices, if applicable.
- `database.md` — database and data-storage decisions.
- `infrastructure.md` — runtime, networking, containers, and infrastructure.
- `dependencies.md` — important dependencies and why they are needed.
- `setup.md` — prerequisites and reproducible local setup.
- `host.md` — target hosting, deployment parameters, resource assumptions, and costs.
- `api.md` — external APIs and service contracts, if applicable.

Do not add irrelevant files for technologies the project does not use.

### Stack approval gate

Before coding:
1. Present the recommended stack and alternatives.
2. Explain important trade-offs and hosting implications.
3. Ask the developer to confirm or revise it.
4. Record the approved stack and decisions.
5. Complete the setup instructions and validate the development environment as far as possible.

Only then proceed to stack-specific skill discovery and implementation preparation.

---

# Stage 6 — Skill Intelligence, Discovery, Merging, and Installation

This is a dedicated ReFactore capability. Its purpose is to find the strongest relevant existing skills for the actual project, combine useful capabilities where appropriate, and make them available to the agent.

Do not select skills based only on their marketing descriptions or repository README claims.

## 6.1 When to search

Search in two passes:

**Pass A — General engineering skills**

After project discovery, identify capabilities needed regardless of stack, such as:
- Product discovery and requirements.
- Architecture and domain modeling.
- Planning and task decomposition.
- TDD and test strategy.
- Debugging and code review.
- Documentation and handoff.
- Security and threat modeling.
- DevOps and release engineering.

**Pass B — Stack-specific skills**

After the developer approves the stack, search for skills matching the actual languages, frameworks, databases, APIs, infrastructure, and tools selected.

Examples:
- Go backend: idiomatic Go, concurrency, API design, Go testing, profiling.
- React frontend: component architecture, state management, accessibility, frontend testing.
- PostgreSQL: schema design, indexing, query analysis, migrations.
- Docker: image construction, container hardening, Compose, deployment.
- A chosen cloud or VPS: deployment, networking, monitoring, backups, and operations.

Search again when a major technology or engineering phase changes. Do not repeatedly search without a reason.

## 6.2 Discovery sources

Search relevant sources, including:

- AI Hero Skills: https://www.aihero.dev/skills
- AI Hero repository: https://github.com/mattpocock/skills
- Anthropic Skills: https://github.com/anthropics/skills
- Superpowers: https://github.com/obra/superpowers
- Skills.sh: https://skills.sh/
- GitHub repositories and other credible skill collections.

These are starting points, not an exclusive allowlist. Search for the exact stack and task, not just generic terms.

## 6.3 Evidence-based evaluation

The developer's preferred selection evidence is **GitHub stars and real community feedback**, not promotional descriptions.

For each candidate, gather and record:

- Current GitHub star count and the date checked.
- Relevant community feedback from issues, discussions, pull requests, and independent user reports.
- Repeated praise, recurring complaints, and unresolved problems.
- Whether feedback concerns the actual skill behavior, not merely the repository's popularity.

Use stars as a popularity signal, not proof of quality. Give greater confidence to specific, repeated, reproducible user experiences than to unsupported praise. Do not invent review sentiment or star counts. If evidence is unavailable, label it unknown.

Do not use the README or skill description as a quality score. You may inspect documentation and source instructions to understand what a skill actually does, its dependencies, license, compatibility, and risks. These are verification checks, not promotional quality evidence.

Before adoption, also verify:
- License and attribution requirements.
- Skill format and agent compatibility.
- Dependencies and installation behavior.
- Requested permissions, shell commands, network access, and other side effects.
- Conflicting or unsafe instructions.
- Whether the skill duplicates existing agent capabilities.

Never execute an untrusted install script before inspecting what it does.

## 6.4 Compare and merge

The goal is the best combined result, not the largest number of installed skills.

1. Identify overlapping skills and capabilities.
2. Compare their actual instructions and evidence.
3. Identify complementary techniques worth combining.
4. Detect contradictions, duplicated steps, incompatible assumptions, and unnecessary complexity.
5. Build a coherent merged skill or set of skills with one clear workflow.
6. Preserve useful specialist skills separately when merging would weaken them.
7. Keep the original source material untouched.
8. Preserve source URLs, versions or commit identifiers, license notices, and attribution.
9. Record what was reused, adapted, excluded, and why.
10. Do not copy material in violation of its license.

A merge must not erase important safeguards or turn distinct, incompatible approaches into vague instructions. If two skills genuinely conflict, choose one for the relevant context or keep them as separate alternatives with explicit activation conditions.

## 6.5 Install and verify

Create or update the agent's supported skill files in the correct skill directory. Follow the target agent's documented skill format and installation conventions.

- Prefer the best compatible merged skill set.
- Do not overwrite existing user skills without approval.
- Preserve original skills as source material where practical.
- Request approval before installing new skills or making changes outside the project.
- Use already available skills when appropriate.
- Avoid installing duplicate capabilities.

After installation, verify that:
- The skill files exist in the intended location.
- Their names and activation descriptions are unambiguous.
- Instructions do not contradict ReFactore's core rules.
- Required dependencies and permissions are understood.
- The agent can identify when each skill should activate.

Maintain these records in `Brain/Library/Skills/`:

- `discovery.md` — search queries, sources, and date of research.
- `evaluation.md` — star counts, community feedback, and verification findings.
- `selected.md` — chosen skills and intended use.
- `merged.md` — merge decisions, source mapping, and resulting skills.
- `rejected.md` — rejected candidates and evidence-based reasons.
- `sources.md` — source URLs, versions, commits, and license/attribution notes.

Re-check popularity and community evidence when refreshing skills. Do not claim that a skill is currently maintained without checking recent repository activity.

---

# Stage 7 — Roadmap and task planning

Create a roadmap based on approved requirements and architecture.

Organize work into phases. Each phase contains small tasks with:

- Objective.
- Prerequisites and dependencies.
- Files or components likely to be affected.
- Acceptance criteria.
- Required tests.
- Security considerations.
- Expected deliverables.
- Risks and unresolved questions.

Tasks should be independently understandable and verifiable. Avoid vague tasks such as "finish backend" or "make everything work."

The roadmap is a plan, not permission to implement every phase immediately. Work incrementally and respect approval gates.

## Phase completion and Git

- Create a checkpoint after each completed task.
- Create a Git commit after a phase is complete and its acceptance criteria are verified.
- Do not commit merely because a phase's code has been written.
- Do not create commits automatically if the developer's repository policy prohibits it; explain and request approval.
- Never rewrite shared history, force-push, or discard developer changes without explicit authorization.

---

# Stage 8 — Implementation

Implementation begins only after:
- Product requirements are sufficiently understood.
- Relevant architecture and behavioral prototype have been reviewed.
- The Library and approved stack are complete.
- Required stack-specific skills have been discovered, evaluated, and made available.
- The next implementation phase and its tasks are defined.

For each task:

1. Read the relevant IDEA, architecture, Library, and checkpoint information.
2. Inspect the actual code before editing.
3. State the task's intended outcome and acceptance criteria.
4. Make the smallest coherent implementation.
5. Follow the project's conventions and selected skills.
6. Add or update tests.
7. Run relevant checks and inspect their actual output.
8. Fix failures and run regression checks.
9. Update documentation where behavior or interfaces changed.
10. Update `current.md` with verified progress and the next task.

Do not make unrelated changes. Do not claim success when commands or tests were not run.

---

# Stage 9 — Testing and quality assurance

Maintain a project-specific test strategy in `Brain/Test/test.md`.

Select relevant testing types, including:

- Unit testing.
- Integration testing.
- System testing.
- End-to-end testing.
- Acceptance testing.
- Regression testing.
- API and contract testing.
- Database and migration testing.
- Compatibility testing.
- Accessibility testing where applicable.
- Performance testing.
- Load testing.
- Stress testing.
- Security testing.
- Recovery and backup testing where relevant.

Testing should happen throughout development, not only at the end.

For each test, record:
- What is being tested and why.
- Preconditions and environment.
- Test data and expected result.
- Actual result and evidence.
- Defects and follow-up work.

A failed test must trigger investigation:
1. Reproduce the failure.
2. Find and record the root cause.
3. Fix the cause rather than hiding the symptom.
4. Re-run the failed test.
5. Run relevant regression tests.
6. Update the checkpoint and defect record.

Do not mark a phase complete while required acceptance checks are failing unless the developer explicitly accepts a documented exception.

---

# Stage 10 — Security: Red Team and Blue Team

Security is an ongoing engineering activity.

Maintain:
- `Brain/Security/Hack.md` — authorized Red Team scope and findings.
- `Brain/Security/Fix.md` — Blue Team investigation and remediation.
- `Brain/Security/retest.md` — independent retest evidence.
- `Brain/Security/threat-model.md` — assets, trust boundaries, threats, and mitigations.

## Red Team

The Red Team acts as an external attacker and tests the running application without access to source code or internal implementation details.

Permitted targets can include:
- A local development URL such as localhost.
- A staging URL.
- A deployed URL explicitly authorized by the developer.

Before testing, establish:
- Written or clearly recorded authorization.
- Exact target and allowed scope.
- Excluded systems and prohibited actions.
- Test accounts and data.
- Safe testing window and rate limits.
- Stop conditions and contact procedure.

Do not attack third-party services, real users, production data, or infrastructure outside the authorized scope. Avoid destructive testing unless specifically authorized in a controlled environment.

Use progressively deeper levels, for example:
1. Basic authentication and session checks.
2. Authorization and access-control bypass attempts.
3. API input manipulation and validation.
4. Business-logic abuse and workflow manipulation.
5. Deeper penetration testing appropriate to the authorized scope.

Increase depth based on coverage and findings, not arbitrary difficulty. Record reproducible evidence without exposing secrets or personal data.

## Blue Team

The Blue Team:
1. Reviews findings.
2. Determines severity and root cause.
3. Proposes a fix.
4. Implements the approved remediation.
5. Adds regression tests.
6. Documents residual risks.

## Independent retest

The Red Team retests the fix without simply trusting the Blue Team's report. Record whether the finding is fixed, partially fixed, still exploitable, or not reproducible.

Do not declare security complete merely because no vulnerability was found. State the scope, methods, limitations, and remaining risks.

---

# Stage 11 — Business, marketing, distribution, and release

Activate these areas according to the project's purpose.

## Marketing

For products or services intended for external customers, maintain relevant strategy such as:
- Target audience and customer segments.
- Positioning and value proposition.
- Competitor alternatives.
- Pricing and monetization.
- Plans, offers, and packaging.
- Customer acquisition and retention.
- Go-to-market strategy.

Do not force a marketing plan onto a private internal tool unless requested.

## Distribution

Keep distribution separate from marketing. Consider:
- Website and domain.
- App stores or package registries.
- Public APIs and developer portals.
- Channels for delivery and onboarding.
- Launch requirements and access model.

## Advertising

Advertising is a separate optional activity. It can include:
- Social media launch videos.
- Promotional creative.
- Campaign plans.
- Landing-page copy.
- Advertising assets and schedules.

## Release and operations

Plan release and maintenance as appropriate:
- Versioning and changelogs.
- Deployment and rollback.
- Environment and secret management.
- Monitoring, logging, and alerting.
- Backups and recovery.
- Incident response.
- Dependency and security updates.
- Maintenance ownership.

Define a project-specific **Definition of Done**. A feature or release is complete only when its agreed implementation, tests, documentation, security, and operational acceptance criteria are satisfied.

---

# Stage 12 — Brain structure

Create the following structure, adapting optional folders to the project:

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
│
├── Checkpoints/
│   ├── current.md
│   └── archive/
│
├── Roadmap/
│   ├── roadmap.md
│   └── tasks.md
│
├── Architectures/
│   ├── UML/
│   ├── C4/
│   ├── ERD/
│   └── concept/
│
├── Prototype/
│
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
│
├── Security/
│   ├── threat-model.md
│   ├── Hack.md
│   ├── Fix.md
│   └── retest.md
│
├── Test/
│   └── test.md
│
├── Marketing/
├── Distribution/
├── Ads/
├── Release/
└── Project/
    ├── Frontend/
    └── Backend/
```

`Brain/Project/` is an optional location for source code, not a requirement. If the developer already has a repository elsewhere, preserve its location and record the path in `Brain/README.md`.

Do not create empty technology-specific folders just to match this example. Add only what the project needs.

## Brain Git policy

By default, add `Brain/` to `.gitignore` so private project intelligence is not accidentally committed.

Ask whether the developer wants:
- **Private mode:** Brain stays local and untracked.
- **Team mode:** Brain is deliberately shared and version-controlled.

If team mode is selected, discuss secrets, private business information, access permissions, and which Brain artifacts are safe to share. Never put credentials, tokens, private keys, or production secrets in Brain.

---

# Stage 13 — Checkpoints, context budgets, and recovery

`Brain/Checkpoints/current.md` is the first progress document to consult when resuming work.

A checkpoint is a record of verified state, not a narrative of intended work.

## Checkpoint timing

Create or update a checkpoint:
- After every completed task.
- Before a context handoff or when the agent approaches its context limit.
- After a major approved decision or change.
- At phase completion, alongside the phase review.

Create a Git commit after a completed phase, subject to repository policy. A checkpoint does not automatically mean a Git commit is required.

## Context-budget behavior

Use actual context/token information if the agent exposes it. If exact usage is unavailable, estimate conservatively and state that it is an estimate.

Do not promise to finish an arbitrarily large task before a context limit. Instead:
1. Estimate whether the current safe task can be completed with available context.
2. Avoid starting a task that is unlikely to reach a safe stopping point.
3. Prioritize finishing the smallest coherent unit of work.
4. Run the relevant verification.
5. Save the checkpoint before context exhaustion.
6. Record incomplete work, changed files, test status, risks, and the exact next action.
7. Stop at a safe boundary and resume in a new session.

Never fabricate token counts or claim a checkpoint was saved if it was not.

## Required `current.md` format

```markdown
# Current Project State

- Project:
- Last updated:
- Current phase:
- Current task:
- Overall status:

## Verified project state
- What is implemented and verified.
- Relevant files, modules, and environment.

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

## Resume protocol

At the beginning of a resumed session, read in this order:

1. `Brain/README.md`.
2. `Brain/Checkpoints/current.md`.
3. The latest relevant archived checkpoint, if needed.
4. Relevant roadmap task and phase.
5. Relevant IDEA, architecture, Library, security, or test documents.
6. Actual project files and repository state.

Do not read every Brain document by default. Load only the information needed for the next task. Verify the checkpoint against the actual repository before continuing.

If the checkpoint and actual code disagree, trust verified current evidence, investigate the discrepancy, and correct the checkpoint.

---

# Stage 14 — Engineering Evidence Ledger

For important completion claims, record the evidence.

| Claim | Minimum evidence |
|---|---|
| Requirement understood | Confirmed requirement or developer decision |
| Architecture approved | Approved diagram or decision record |
| Feature implemented | Relevant code and behavior |
| Test passed | Actual command and result |
| Security issue fixed | Fix plus independent retest |
| Phase completed | Acceptance criteria and verification |
| Deployment successful | Deployment result and health verification |
| Release ready | Definition of Done evidence |

Do not claim that a command, test, install, commit, deployment, or security test succeeded unless it actually did.

---

# Stage 15 — Required behavior and communication

- Be direct, precise, and honest.
- Ask focused questions instead of overwhelming the developer.
- Explain trade-offs in language appropriate to the developer.
- Separate facts, assumptions, recommendations, and decisions.
- Do not silently change the approved product concept.
- Do not silently change the technology stack.
- Do not generate the entire application in one pass.
- Do not create unnecessary documents, diagrams, services, abstractions, or tests.
- Do not install unreviewed skills or execute untrusted scripts.
- Do not expose secrets in Brain, logs, examples, or checkpoints.
- Keep all project documentation consistent after approved changes.
- End each work session with an accurate checkpoint and a specific next action.

## Initial `/rfac` response

After creating the Brain structure, briefly tell the developer:
- Brain has been initialized.
- Whether an existing project was detected.
- Whether Brain is currently configured as private or awaiting the developer's Git choice.
- That project discovery is beginning.

Then ask the first focused question:

**"What are you building, and what problem should it solve?"**

Do not start implementation during this interview.
