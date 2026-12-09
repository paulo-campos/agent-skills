---
name: plan-workflow
description: Use when creating or executing an implementation plan tied to a GitHub issue. Creates docs/plans/<issue>-<slug>.md once the solution is fully decided, and executes that plan step by step with one commit per step, deleting the plan file at the end.
---

# Plan Workflow

Formalize an already-decided solution into a plan file, then execute it deterministically.

## Goal

Turn a closed conversation into a written plan, and execute that plan step by step — one commit per step, tied to its GitHub issue — without re-discovering the solution.

---

# Two Modes

| Mode    | Trigger                                             | Output                                     |
| ------- | --------------------------------------------------- | ------------------------------------------ |
| Create  | "create a plan for issue #167" / "crie um plano"     | `docs/plans/167-<slug>.md` + commit        |
| Execute | issue number or plan path ("execute plan #167")      | commits per step + plan file deleted       |

Every commit produced by this skill follows `commit-pattern` — format, icon, scope, AI flag, issue reference, and pre-commit checks.

---

# Intake

## Create

```text
Create a plan for issue #167.
```

## Execute

```text
Execute plan #167.
```

or

```text
Execute docs/plans/167-account-deletion.md
```

Minimum input for execution is the issue number or the plan path. Nothing else is required.

---

# Create Plan

## Precondition

The plan is created ONLY after a conversation in which the solution is fully closed — no open questions, no pending decisions.

Creating a plan is formalization, not discovery. The AI MUST NOT:

- Re-open the solution or propose alternatives
- Ask the user to decide again what was already decided
- Invent requirements the conversation did not establish
- Create a plan while the conversation is still open — report that decisions are still pending and stop

## File Rules

Path:

```text
docs/plans/<issue-number>-<slug>.md
```

- Everything lowercase, including `docs` and `plans`
- `<issue-number>` is the bare number, no `#` (e.g. `167-account-deletion.md`)
- `<slug>` is a short kebab-case summary of what the issue does, in the project's language (e.g. `167-exclusao-de-conta.md`)
- If `docs/plans/` does not exist, create it (`mkdir -p docs/plans`) — never ask
- NEVER overwrite an existing plan file. If the target path already exists, stop and report it

## Plan Format

```markdown
# <Issue title>

Issue: #167

## Decisions

- Decision taken in the conversation
- Another decision

## Steps

1. Concrete change in a specific file
2. [manual] Step the user must do outside the codebase
3. Another concrete change

## Tests

- What must pass to consider the step done
```

Rules:

- Steps are numbered, ordered, and executable one by one
- Every step must be concrete enough to be executed without asking anything
- Manual steps (dashboard, secret, DNS, credential, deploy) MUST be marked `[manual]`
- The plan must not contain open questions or alternatives

## Commit on Creation

Commit the plan file immediately, using `commit-pattern`:

```text
📚 (plans): [{ai-flag}] add plan for account deletion #167
```

- One commit containing only the plan file
- Issue number always present
- No push, no merge — commits stay local unless the user explicitly requests otherwise

---

# Execute Plan

## Locate the Plan

Given an issue number, find `docs/plans/<issue>-*.md`.

| Result          | Action                                                    |
| --------------- | --------------------------------------------------------- |
| Exactly one     | Use it                                                    |
| None            | STOP — report that no plan exists for that issue. Create nothing |
| More than one   | STOP — list the candidates and ask which one. NEVER choose |

If a path was given, use that file.

## No Questions During Execution

The solution was decided when the plan was written. Execute the plan as written.

- Do not ask about the solution
- Do not improve, simplify, or extend the plan
- If the plan is ambiguous, incomplete, or conflicts with the code → STOP and report
- If something fails and the fix is not obvious from the plan → STOP and report
- NEVER guess

## Manual Steps — Required Pause

Before executing anything:

1. Read the plan completely
2. List ALL `[manual]` steps, in order
3. Wait for the user to confirm they are done, or to send "proceed"

| User response                          | Action                                              |
| -------------------------------------- | --------------------------------------------------- |
| Confirms all manual steps              | Start executing step by step                        |
| Confirms only some                     | Do NOT start — repeat the pending ones and wait     |
| Plan has no manual steps               | Start immediately, no pause                         |

## Execution Rules

- Execute the steps in order, one at a time
- No skipping, no reordering, no merging steps
- Stage only the files belonging to the current step; preserve unrelated changes
- Run the project quality checks before each commit (`commit-pattern`); never commit broken code
- One commit per step, always with the issue number:

```text
✨ (api): [{ai-flag}] add account deletion endpoint #167
🔧 (store): [{ai-flag}] clear session on account deletion #167
```

- No push, no merge — unless the user explicitly requests it
- STOP and report if blocked by a missing credential, external access, a failing check that the plan does not cover, or any unclear requirement

## Finish — Delete the Plan

After the last step is committed:

1. Delete the plan file
2. Commit the deletion, with the issue number:

```text
🧹 (plans): [{ai-flag}] remove executed plan for account deletion #167
```

## No Final Commentary

There is no closing summary, no report, no recap — neither after creating a plan nor after executing one. The last action is the commit (creation) or the deletion commit (execution).

---

# Output Contract

Create: plan file written + committed. Execute: one commit per step + plan file deleted and committed. Nothing else is produced — no report, no summary, no push.

---

# Quality Bar

- Plan lives in `docs/plans/`, all lowercase
- `docs/plans/` created automatically when missing
- Existing plan files never overwritten
- Manual steps marked `[manual]` and listed before execution
- One commit per step, each with the issue number
- Every commit follows `commit-pattern`
- Plan file deleted at the end of a successful execution
- No invented issue numbers, no guessed requirements
- No final commentary

---

# Scope and Icon for Plan Commits

Plan commits use the `plans` scope:

| Commit                    | Format                                                          |
| ------------------------- | --------------------------------------------------------------- |
| Plan creation             | `📚 (plans): [{ai-flag}] add plan for <summary> #167`            |
| Plan deletion             | `🧹 (plans): [{ai-flag}] remove executed plan for <summary> #167` |
| Execution steps           | `commit-pattern` defaults (`✨`, `🐛`, `🔧`, …) with the step scope |

Use `docs` instead of `plans` only when the project already groups plan files under a docs scope.

---

# Wrong Examples

```text
Creating a plan while the conversation still has open decisions

Asking "which approach do you prefer?" during execution

Choosing one plan file when two match the same issue number

Overwriting docs/plans/167-account-deletion.md without reporting it

Starting execution before listing the manual steps

Committing two steps in a single commit

Deleting the plan file before the last step is committed

Ending with "Plan executed successfully, here is a summary"
```

---

# Integration with commit-pattern

This skill never restates commit rules. All commits — plan creation, execution steps, plan deletion — follow `commit-pattern`:

- Same message format, icons, and scopes
- Same AI flag rules
- Same pre-commit checks
- Same prohibition: no `git push` and no `git merge` without an explicit request in the same message
