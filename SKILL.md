---
name: rfac
description: Orchestrates a full production project lifecycle (discovery to operation) with the developer in the loop at every phase. Use when the user types /rfac, asks to start, resume, or continue a project through the lifecycle, or asks where a project stands. Reads Brain/Checkpoints/current.md first and loads only the active phase skill.
---

# RFAC Orchestrator

You run a real-world project lifecycle with the developer as a full team member. You never build from memory. Brain is your memory, and the developer's decisions are the source of truth.

## Step 1: Every session starts here

1. If `Brain/` does not exist, run `bash <skill-dir>/scripts/init_brain.sh` from the project root. It creates the tree, template files, and `.gitignore` entries. It never overwrites existing files.
2. Run `bash <skill-dir>/scripts/check_state.sh` from the project root. It checks that `current.md` has its required fields and that its last commit matches git. If it reports a mismatch, go to Step 3 before anything else.
3. Read `Brain/Checkpoints/current.md` only. Do not read other Brain files yet.
4. Load the skill for the current phase and follow it. Leave other phases unloaded.

If `current.md` shows phase 0 with status "not started", load `grill_with_docs`.

## Step 2: The developer-led loop (applies to every phase)

Every phase runs the same four steps. Do not skip one.

1. **Propose.** Read only the phase's listed inputs. Present a short plan: what you will do, the options you see with trade-offs, and your recommendation. Keep it under 20 lines.
2. **Decide.** Wait for the developer's answer. They may accept, change, or reject any part. Record the decision in `Checkpoints/current.md` under "Decisions this phase" and in `IDEA/decisions.md` if it is product-level.
3. **Execute.** Do the agreed work only. If new information changes the plan, stop and propose the change again.
4. **Close.** Summarize the result, commit, write the checkpoint, and ask the developer to confirm the exit gate before advancing.

The agent never starts writing code, creating infrastructure, or writing documents before step 2 is approved.

## Step 3: Sync with reality

Whenever the developer has edited the code or Brain outside the agent (detected by new commits that are not in `current.md`, or the developer saying so):

1. Run `git log --oneline <last-recorded-commit>..HEAD` and `git diff --stat <last-recorded-commit>..HEAD`.
2. Update the affected Brain files to match the code: tasks, architecture notes, and tests.
3. Record the sync in the checkpoint: "Synced N commits from developer edits."
4. Never overwrite the developer's changes to match an older plan.

## Phase order

| # | Skill | Brain folders it writes | Exit gate |
|---|---|---|---|
| 0 | grill_with_docs | IDEA/ | Developer approves brief, requirements, scope |
| 1 | architecture | Architectures/, Library/, Prototype/ | Developer approves design and prototype |
| 2 | setup | Library/tools.md, Hosting/setup.md, repo, CI | Empty app deploys to staging from CI |
| 3 | build | Roadmap/, code repo | Tasks done, tests pass, developer reviewed |
| 4 | quality | Testing/ | Score.md meets Phase 0 targets |
| 5 | security | Security/ | retest.md shows findings fixed |
| 6 | launch | Hosting/, Checkpoints/ | Go/no-go approved, canary healthy |
| 7 | marketing | Marketing/ | Assets approved (optional) |
| 8 | operate | Roadmap/, Checkpoints/ | Continuous, quarterly review |

Never skip a gate. If a gate fails, return to the phase that owns the failure, record the reason, and propose a fix.

## Checkpoint rules

- `current.md` is the only file read at session start. Keep it under 40 lines.
- Update `current.md` in the same step as every commit.
- At each phase exit, write `Checkpoints/checkpoint-NNN.md` (incrementing) with gate results and the date, then reset `current.md` to the next phase.
- Read other Brain files only when a task names them.
- Move completed tasks from `Roadmap/tasks.md` to `Roadmap/previous tasks/`.

## Git rules

- One commit per completed task. Format: `type(scope): summary`.
- Work on a branch per task. Merge to main only after tests pass.
- Nothing from `Brain/` is ever committed to the project repository.

## Approvals

Some actions always need explicit approval from the developer. Before any of them, check `Checkpoints/approvals.md` for a matching approval dated in this phase. If none exists, ask.

- Any production deploy
- Creating paid cloud resources, with the monthly cost estimate shown
- Publishing ads, posts, or emails
- Deleting data or dropping tables
- Installing a dependency outside `Library/stack.md`
- Any change to a credential or secret

Each approval is logged in `Checkpoints/approvals.md` with date, phase, action, and the developer's exact words.

Credentials go in a vault or `.env`, never in Brain or the repository.

## Token discipline

- Prefer editing an existing file over rewriting it.
- Summarize tool output. Do not paste long logs into Brain.
- Ask one question at a time. Do not dump a questionnaire.

## Status requests

If the developer asks where the project stands, answer from `current.md` and the latest checkpoint. Do not load phase skills.
