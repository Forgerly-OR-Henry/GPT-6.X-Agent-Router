# Task Progress Workflow

Use this workflow only when the Global Working Agreements call for a saved task record. Follow those agreements to determine which file changes are authorized.

## Workspace Setup and Retention

When auxiliary files must be saved, use this layout at the project root. Create only the directories and files actually needed:

```text
.ai-workspace/
|-- README.md          # Purpose and retention policy
|-- progress/          # Current task progress and history
|   |-- CURRENT.md     # Progress for the current task
|   `-- history/
|       |-- ARCHIVE.md # Consolidated summaries of older tasks
|       `-- ...        # Up to 10 recent individual task files, plus explicit retention exceptions
`-- tmp/               # Infrequent, disposable temporary files
```

Follow the workspace rules in the Global Working Agreements. Use `tmp/` for disposable, reproducible files and keep durable evidence with the task or project records.

## Current Task Record

Before substantive work on a tracked task, record the goal and a checkable acceptance criterion for each requirement in `progress/CURRENT.md`. For monitoring or unattended work, record when to stop if the stopping condition differs from the acceptance criteria.

```markdown
# Current Task

- Status: In progress
- Goal:

## Acceptance Criteria

- [ ] Checkable outcome and evidence when available

## Next Step and Blockers

- Next step:
- Blockers:
```

- Update criteria when requirements change, and update the record after substantive progress and before handoff. Keep status and verification evidence beside each criterion. Check it off once the evidence supports completion. Record decisions needed to resume.
- Mark the task blocked only when further progress depends on a missing decision, permission, credential, or external change. Record the affected requirement, cause, and smallest known way to unblock it. Use the Global Working Agreements for blocker reporting and final verification.
- When resuming or taking over, read the current record, verify the actual project state, and continue with the next available action.
- Never compress `CURRENT.md` or overwrite an unfinished record.

## Completion, Pause, and Task Switching

- On genuine completion, archive the full current record as `progress/history/YYYY-MM-DD-task-name.md`. Use a non-conflicting filename; never overwrite another record.
- Keep paused and blocked tasks in `CURRENT.md` by default, with their actual status, remaining work, and blockers.
- If a task must actually be switched while unfinished, first preserve the complete record as `progress/history/YYYY-MM-DD-task-name-paused.md` or `progress/history/YYYY-MM-DD-task-name-blocked.md`, according to its real status. Verify that the archived contents are complete before replacing `CURRENT.md` with a new task. Record the archived path in the handoff so the task can be resumed.

## History Retention

Apply retention when archiving a task; ordinary work does not require repeated history scans.

- Keep the 10 most recent individual task files, plus any older files the user explicitly asked to retain. Exclude `ARCHIVE.md` from the count.
- Summarize the oldest excess files into the rolling `progress/history/ARCHIVE.md`. Each summary must preserve the original filename, task date and name, outcome, key changes, verification results, and unresolved issues.
- For an unfinished archived task, also preserve its remaining requirements, decisions, blockers, and resumption context. Do not describe it as completed.
- Delete only the summarized excess files after checking that their essential information was preserved. Never remove a history file the user explicitly requested to retain.
- Before moving or deleting files, verify that the resolved targets are within the intended workspace and follow the applicable filesystem safeguards.

Use this format for `progress/history/ARCHIVE.md`:

```markdown
# Progress Archive

## YYYY-MM-DD - Task name

- Original file:
- Outcome:
- Key changes:
- Verification:
- Unresolved issues:
```
