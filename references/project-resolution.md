# Project Resolution

## Goal

Establish exactly one target project or one current ChatGPT Project context before reading conversations or project state.

## Resolution order

For Conversation Consolidation, first use the current thread's direct project membership, project ID, mirror cwd, and `AGENTS.md`. Treat `到当前` as direct evidence that the current thread is the target main thread.

For Canonical state work, use the normal order:

1. Inspect the current working directory for `handoff/START_HERE.md`.
2. Inspect the same directory for `AGENTS.md`.
3. Check whether the user supplied an absolute project path.
4. Use the default Harness OS root only for Harness OS itself or method-only routing:
   `/Users/cyberwiz/Documents/02_Area/07_HandoffOS`.
5. Return the resolved absolute path.
6. Scan the selected root for conflicting current Canonical entries.
7. Continue only when exactly one entry is authoritative.

An explicit user path does not silently lose to the current directory. If both identify different projects, report the conflict and ask which project is intended.

## ChatGPT Project conversation context

For read-only Conversation Consolidation, a valid context requires:

- the current thread belongs to one identifiable ChatGPT Project, or its mirror cwd and `AGENTS.md` identify one project;
- the current thread is the consolidation target;
- no project-state file write is attempted.

In this mode, `AGENTS.md` without `handoff/START_HERE.md` is sufficient to inventory and summarize accessible conversations. Record that Canonical state is unavailable; do not block conversation reading and do not invent current-state, Goal, or Decisions.

Require the normal Canonical target below before writing project state or claiming persisted handoff.

## Valid target

A normal target project should have:

```text
<root>/
├── AGENTS.md
└── handoff/
    └── START_HERE.md
```

Read the sequence declared by `START_HERE.md`; do not invent a fixed project schema when the project defines its own.

## Default root boundary

The default root is the Harness OS method and Canonical project. Use it when the request is about:

- Harness OS itself;
- generating a generic stage instruction;
- inspecting or updating the central method library.

Do not treat the default root as the user's business project when the user asks for that business project's current status.

## Missing project

Return:

```text
Status: Missing Project Context
Action: No project files read or modified
Need: Confirm the target project's absolute path
```

Do not guess from recency, sidebar order, or a similar folder name.

For project-state Recovery, an `AGENTS.md` without `handoff/START_HERE.md` is not a recoverable Canonical chain. Even if the user asks for a guess, output `Current Goal: Unavailable`; never create a tentative Goal. The only exception remains read-only Conversation Consolidation, which does not claim project state.

## Conflicting Canonical entries

A conflict exists when:

- the selected root contains two current startup files with different identities;
- `AGENTS.md` and `handoff/START_HERE.md` point to different current projects;
- the user path and cwd both appear valid but refer to different projects;
- a Legacy snapshot is presented as current.

Return both paths and identities. Read no project state beyond the minimum needed to prove the conflict. Modify nothing until the user or current Canonical authority resolves it.

## Resolution receipt

Before routing, retain:

- absolute project root;
- startup file;
- project identity;
- current state file;
- method Router path;
- unavailable inputs.

Expose the absolute root in the instruction card.
