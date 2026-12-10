# ReFactore

ReFactore makes an AI coding agent work like a disciplined software-engineering team rather than a code generator.

It adds a structured workflow for understanding a product, recording decisions, designing before implementation, working in verifiable increments, preserving context, testing, security review, and release planning.

## What ReFactore Provides

- **Project discovery** — clarifies the product vision, users, requirements, constraints, risks, and success criteria.
- **A persistent project Brain** — keeps requirements, architecture, technology decisions, checkpoints, tests, and release plans under `Brain/`.
- **Behavioral design** — uses the diagrams and lightweight prototypes needed to validate how the system should work.
- **Change management** — classifies changes and identifies their impact before implementation.
- **Technology decisions** — presents stack options and trade-offs, then records the developer’s approval.
- **Skill discovery** — evaluates relevant engineering and stack-specific skills before integrating them.
- **Incremental delivery** — divides work into small, testable tasks with acceptance criteria.
- **Evidence-based completion** — does not claim success without code, command results, test evidence, or operational verification.
- **Secure resumption** — uses checkpoints so future sessions continue from verified project state.

## When to Use It

Invoke ReFactore with:

```text
/rfac
```

Use it for substantial software projects that involve architecture, multiple components, persistent data, integrations, security, deployment, or work spanning several sessions.

ReFactore scales down for simpler tasks and should not create a full project Brain or extensive documents for a trivial script or one-off edit.

## How It Works

ReFactore follows a staged workflow:

1. Inspect the existing project and initialize the project Brain.
2. Interview the developer and assess project complexity.
3. Record the product vision and requirements.
4. Evaluate the impact of proposed changes.
5. Design the architecture and useful behavioral prototype.
6. Choose and approve the technology stack.
7. Discover and evaluate relevant specialist skills.
8. Create a roadmap of small, verifiable tasks.
9. Implement, test, document, and verify each task.
10. Apply security and operational reviews when relevant.
11. Save an accurate checkpoint for the next session.

The developer remains in control of product scope and final technology decisions. Coding does not begin until discovery, design, setup, and implementation planning have reached the appropriate approval gates.

## Project Brain

ReFactore maintains project knowledge in a `Brain/` directory. A typical structure includes:

```text
Brain/
├── README.md
├── IDEA/
├── Checkpoints/
├── Roadmap/
├── Architectures/
├── Prototype/
├── Library/
├── Security/
├── Test/
├── Marketing/
├── Distribution/
├── Ads/
├── Release/
└── Project/
```

Only artifacts needed by the project are created. By default, `Brain/` is private and excluded with `.gitignore`. Developers can choose team mode when project knowledge should be shared through version control.

## Core Principles

- Understand the problem before changing the code.
- Distinguish confirmed facts, assumptions, recommendations, and decisions.
- Design before implementation.
- Validate behavior as well as appearance.
- Make changes in small, controlled increments.
- Use real verification as evidence of completion.
- Preserve context instead of rediscovering it in every session.
- Protect existing repository work and shared history.
- Use relevant skills without adding unnecessary dependencies.
- Test and secure authorized systems within clearly defined scope.

## Installation

Place `SKILL.md` in the skill directory supported by your AI coding agent.

No credentials or external services are required by the skill itself. Optional integrations, tools, or specialist skills must be evaluated separately before installation.

## Example Workflow

```text
User: /rfac

ReFactore:
- initializes the project Brain;
- identifies whether the directory is new or existing;
- asks for the product vision and problem;
- assesses complexity;
- records requirements and decisions;
- proposes architecture and a compatible stack;
- creates a focused implementation roadmap.
```

For resumed sessions, ReFactore begins with `Brain/README.md` and `Brain/Checkpoints/current.md`, verifies their state against the repository, and continues with the next approved task.

## Security and Privacy

ReFactore does not expose credentials or private project information in Brain files, logs, examples, or checkpoints.

Red-team testing is limited to systems and environments explicitly authorized by the developer. Scope, excluded systems, test data, rate limits, and stop conditions must be established before testing.

## Repository Files

- `SKILL.md` — complete activation rules and workflow instructions.
- `README.md` — overview and usage guidance.
- `LICENSE` — repository license terms.

## Contributing

Contributions should improve clarity, safety, evidence-based engineering, and practical workflow behavior. Preserve ReFactore’s core distinctions between facts, assumptions, recommendations, decisions, and verified completion.

## License

See [`LICENSE`](LICENSE) for license terms.
