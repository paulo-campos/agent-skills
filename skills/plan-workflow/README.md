# Plan Workflow — Detailed Documentation

Turn a closed conversation into a written plan, then execute that plan step by step with one commit per step.

## 📑 Table of Contents

- [Overview](#overview)
- [Goal](#goal)
- [Intake](#intake)
- [Output Contract](#output-contract)
- [Quality Bar](#quality-bar)
- [Modes](#modes)
- [Creating a Plan](#creating-a-plan)
- [Plan Format](#plan-format)
- [Executing a Plan](#executing-a-plan)
- [Manual Steps](#manual-steps)
- [Commits](#commits)
- [Wrong Behavior](#wrong-behavior)
- [Integration with commit-pattern](#integration-with-commit-pattern)

---

## 📋 Overview

Two problems this skill solves:

1. A long conversation ends with a decided solution, but nothing written down — the plan lives only in chat history.
2. The same agent (or another one) later reopens decided questions and re-plans instead of executing.

The plan file fixes both: it is the written record of the decision, and the only input for execution.

---

## 🎯 Goal

Formalize an already-decided solution into `docs/plans/<issue>-<slug>.md`, and execute that plan in order, without re-discovering the solution.

---

## 📥 Intake

### Create

```text
Create a plan for issue #167.
```

### Execute

```text
Execute plan #167.
```

or

```text
Execute docs/plans/167-account-deletion.md
```

Minimum input for execution: the issue number or the plan path.

---

## 📤 Output Contract

- **Create** — plan file written and committed
- **Execute** — one commit per step, then the plan file deleted and committed

Nothing else: no summary, no report, no recap, no push.

---

## ✅ Quality Bar

- Plan always under `docs/plans/`, all lowercase
- `docs/plans/` created automatically when missing
- Existing plan file never overwritten
- Manual steps marked `[manual]` and listed before any execution
- One commit per step, every commit carrying the issue number
- Every commit follows `commit-pattern`
- Plan file deleted after a successful execution
- No invented issue numbers, no guessed requirements, no clarifying questions during execution
- No final commentary

---

## 🔀 Modes

| Mode    | Trigger                                          | Output                               |
| ------- | ------------------------------------------------ | ------------------------------------ |
| Create  | "create a plan for issue #167"                   | `docs/plans/167-<slug>.md` + commit  |
| Execute | issue number or plan path                        | commits per step + plan deletion     |

---

## 📝 Creating a Plan

### Precondition

The conversation must be fully closed: the solution is decided, no open questions, no pending decisions.

Creating a plan is formalization, not discovery. The AI MUST NOT:

- Re-open the solution or propose alternatives
- Ask the user to decide again what was already decided
- Invent requirements
- Create a plan while decisions are still pending — report and stop

### File Naming

```text
docs/plans/<issue-number>-<slug>.md
```

| Part            | Rule                                                                  | Example                     |
| --------------- | --------------------------------------------------------------------- | --------------------------- |
| Issue number    | Bare number, no `#`, no zero padding                                  | `167`                       |
| Slug            | Short kebab-case summary of what the issue does, project language     | `exclusao-de-conta`         |
| Folder          | `docs/plans/`, all lowercase; created with `mkdir -p` if missing      | `docs/plans/`               |

Full example:

```text
docs/plans/167-exclusao-de-conta.md
```

If the file already exists, stop and report it — never overwrite.

### Commit on Creation

```bash
git add docs/plans/167-exclusao-de-conta.md
git commit -m "📚 (plans): [codebuff] add plan for account deletion #167"
```

One commit, only the plan file, issue number always present.

---

## 📄 Plan Format

```markdown
# Account deletion

Issue: #167

## Decisions

- Deletion is soft: `deleted_at` is set, data is kept for 30 days
- Session is invalidated immediately

## Steps

1. Add `deleted_at` column and migration
2. Add delete endpoint that sets `deleted_at`
3. [manual] Create the purge cron job in the hosting dashboard
4. Clear the session on deletion
5. Add tests for the endpoint

## Tests

- Existing auth suite passes
- New test covers deletion and session invalidation
```

Rules:

- Steps are numbered, ordered, and executable one by one
- Each step is concrete enough to execute without asking anything
- Every step outside the codebase is marked `[manual]`
- No open questions, no alternatives in the plan body

---

## ⚙️ Executing a Plan

### Locating the Plan

Given an issue number, look for `docs/plans/<issue>-*.md`.

| Result        | Action                                                              |
| ------------- | ------------------------------------------------------------------- |
| Exactly one   | Execute it                                                          |
| None          | STOP — report that no plan exists. Create nothing                   |
| More than one | STOP — list the candidates and ask which one. Never choose          |

### Rules

- Steps run in order, one at a time
- No skipping, no reordering, no merging steps
- Stage only the files of the current step; preserve unrelated changes
- Run project checks before each commit
- No clarifying questions: the decision was made when the plan was written
- If the plan is ambiguous, incomplete, or conflicts with the code → STOP and report
- If something fails and the fix is not obvious from the plan → STOP and report
- Never guess

---

## ✋ Manual Steps

Before executing anything:

1. Read the plan
2. List ALL `[manual]` steps, in order
3. Wait for confirmation, or for "proceed"

| User response             | Action                                          |
| ------------------------- | ----------------------------------------------- |
| Confirms all manual steps | Start executing step by step                    |
| Confirms only some        | Do NOT start — repeat the pending ones and wait |
| Plan has no manual steps  | Start immediately, no pause                     |

---

## 💾 Commits

| Action          | Format                                                              |
| --------------- | ------------------------------------------------------------------- |
| Plan creation   | `📚 (plans): [{ai-flag}] add plan for <summary> #167`                |
| Execution step  | `✨ (api): [{ai-flag}] add account deletion endpoint #167`           |
| Plan deletion   | `🧹 (plans): [{ai-flag}] remove executed plan for <summary> #167`    |

Every commit includes the issue number and follows `commit-pattern`. No push, no merge, unless explicitly requested in the same message.

---

## ❌ Wrong Behavior

```text
Creating a plan while the conversation still has open decisions

Asking "which approach do you prefer?" during execution

Choosing one plan file when two match the same issue number

Overwriting an existing plan file without reporting it

Starting execution before listing the manual steps

Committing two steps in a single commit

Deleting the plan file before the last step is committed

Ending with "Plan executed successfully, here is a summary"
```

---

## 🔗 Integration with commit-pattern

This skill never restates commit rules. Plan creation, execution steps, and plan deletion all follow `commit-pattern`:

- Same message format, icons, and scopes
- Same AI flag rules
- Same pre-commit checks
- Same prohibition: no `git push` and no `git merge` without an explicit request in the same message
