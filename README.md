# ReFactor (RFAC)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**RFAC** turns an AI coding agent into a disciplined project team. Type `/rfac` in a project and the agent creates a private planning folder called **Brain**, then walks the project through every phase of a real production lifecycle: discovery, architecture, setup, build, quality, security, launch, marketing, and operation.

The developer stays in control. Every phase starts with a proposal, nothing is built until the developer approves it, and risky actions always require explicit approval.

## Table of contents

- [Why](#why)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How a phase works](#how-a-phase-works)
- [Phases](#phases)
- [The Brain folder](#the-brain-folder)
- [Approvals](#approvals)
- [Helper scripts](#helper-scripts)
- [Token efficiency](#token-efficiency)
- [Safety](#safety)
- [Status](#status)
- [Contributing](#contributing)
- [License](#license)

## Why

AI coding sessions often fail for predictable reasons. The agent forgets earlier decisions, starts coding before understanding the problem, skips testing or security, and re-reads everything each session, which wastes tokens and time.

RFAC addresses this with:

- **A persistent memory folder (Brain)** that holds requirements, decisions, diagrams, test results, and the current state.
- **A checkpoint file** (`Brain/Checkpoints/current.md`) that the agent reads first, so it resumes exactly where it stopped.
- **Phase gates.** A phase ends only when its exit criteria are met and the developer confirms.
- **The developer in the loop.** Propose, decide, execute, close, at every phase.
- **Git discipline.** One commit per task, with Brain kept out of the project repository.

## Requirements

- An AI coding agent that supports the Agent Skills format (`SKILL.md` folders) and custom slash commands
- Git
- Bash (on Windows, use Git Bash or WSL)

Check your agent's documentation for where it loads skills and commands from. The steps below use placeholders for those folders.

## Installation

First, clone the repository:

```bash
git clone https://github.com/Reda3400/ReFactor.git
```

Then copy the files into your agent's folders. Replace `<agent-skills-dir>` and `<agent-commands-dir>` with the paths your agent uses.

Install for every project:

```bash
cp -r ReFactor/skills/* <agent-skills-dir>/
cp ReFactor/commands/rfac.md <agent-commands-dir>/
```

Install for one project only, by using that project's own skills and commands folders:

```bash
cp -r ReFactor/skills/* <your-project>/<agent-skills-dir>/
cp ReFactor/commands/rfac.md <your-project>/<agent-commands-dir>/
```

## Usage

In your project folder, start your agent and run:

```
/rfac
```

**First run:** Brain is created with its folder tree and template files, `.gitignore` is updated, and discovery begins. The agent asks one question at a time about the problem, users, scope, and requirements.

**Later runs:** The agent reads `Brain/Checkpoints/current.md`, checks it against git history, and continues the current phase.

**Status only:** Ask "where does the project stand?" and the agent answers from the checkpoint without loading phase skills.

## How a phase works

Every phase follows the same four steps:

1. **Propose.** The agent reads only the phase inputs and presents a plan with options, trade-offs, and a recommendation.
2. **Decide.** You accept, change, or reject any part. Your decisions are recorded in the checkpoint.
3. **Execute.** The agent does only what was approved. New information triggers a new proposal.
4. **Close.** The agent summarizes, commits, writes a checkpoint, and asks you to confirm the exit gate.

## Phases

| # | Skill | Writes to Brain | Exit gate |
|---|---|---|---|
| 0 | `grill_with_docs` | `IDEA/` | Brief, requirements, and scope approved |
| 1 | `architecture` | `Architectures/`, `Library/`, `Prototype/` | Design, stack, and prototype approved |
| 2 | `setup` | `Library/tools.md`, `Hosting/setup.md`, repo, CI | Empty app deploys to staging from CI |
| 3 | `build` | `Roadmap/`, code | Tasks done, tests pass, developer reviewed |
| 4 | `quality` | `Testing/` | Score meets Phase 0 targets |
| 5 | `security` | `Security/` | Findings fixed and retested |
| 6 | `launch` | `Hosting/`, `Checkpoints/` | Go/no-go approved, canary healthy |
| 7 | `marketing` | `Marketing/` | Assets approved (optional, drafts only) |
| 8 | `operate` | `Roadmap/`, `Checkpoints/` | Continuous, quarterly review |

### Build phase details

Before coding, the agent proposes a task list. Each task is marked **core** or **routine**.

- **Core tasks** (data model changes, auth or payments, shared APIs, rewriting existing behavior, or more than about 10 files / 400 lines) pause for your review before the next task starts.
- **Routine tasks** run without stopping.
- After all tasks finish, you review the full result, edit anything you like, and the agent updates Brain to match your final code.

## The Brain folder

```
Brain/
├── IDEA/            problem, requirements, vision, glossary, scope, decisions
├── Architectures/   concept, C4 diagrams, ERD, UML flows
├── Prototype/       clickable prototype
├── Library/         stack, tools, API contracts
├── Brand/           colors, fonts, references, inspiration images
├── Checkpoints/     current.md (entry point), checkpoint-NNN.md, approvals.md
├── Roadmap/         tasks.md, previous tasks/
├── Testing/         functional, load, stress, performance, security, Score.md
├── Security/        findings (Hack.md), fixes, retests
├── Marketing/       plan, target audience, ads and video versions
└── Hosting/         host.md, setup.md (deploy and rollback)
```

Brain is created inside each user project and excluded from git by `.gitignore`. Its contents stay private.

## Approvals

These actions always require your explicit approval. The agent checks `Checkpoints/approvals.md` first and asks if no matching approval exists.

- Production deploys
- Creating paid cloud resources (the agent shows the monthly estimate first)
- Publishing ads, posts, or emails
- Deleting data or dropping tables
- Installing dependencies outside the approved stack
- Changing any credential or secret

Each approval is logged with the date, phase, action, and your exact words.

## Helper scripts

| Script | Purpose |
|---|---|
| `skills/rfac/scripts/init_brain.sh [path]` | Creates the Brain tree and `.gitignore` entries. Safe to run repeatedly; never overwrites files. |
| `skills/rfac/scripts/check_state.sh [path]` | Verifies that `current.md` has its required fields, that the recorded commit matches git history, and that the approvals log exists. Exit code 0 means consistent. |

Run `check_state.sh` any time to see whether Brain and the code agree.

## Token efficiency

- The agent reads `current.md` (under 40 lines) at the start of each session, not the whole Brain.
- Each phase loads only its own skill and only the Brain files it lists as inputs.
- Long tool output is summarized, not pasted into Brain.

## Safety

- Secrets never go in Brain or the repository. Use a vault or `.env`, which `.gitignore` already excludes.
- Brain must never be committed to a project repository.
- Security testing runs against staging only, and only on systems you own or have written permission to test.

## Status

This is an early release. The helper scripts are tested. The full lifecycle has been designed carefully but still needs real-world testing on projects of different sizes. Contributions and bug reports from that testing are welcome.

## Contributing

1. Fork the repository and create a branch.
2. Keep each phase skill focused on its own phase. Shared rules belong in `skills/rfac/SKILL.md`.
3. Test scripts with a throwaway git repository before submitting.
4. Open a pull request describing what changed and what you tested.

By contributing, you agree that your contributions are licensed under the MIT License.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Reda3400.
