# Routing Contract

## Goal

Map one user request and one project state to one current stage, one Surface, one return, and one next action.

## Central source

Read the required section of:

`/Users/cyberwiz/Documents/02_Area/07_HandoffOS/harness-os/00-start-here/instruction-router.md`

Use heading search to load only R1–R8 or the conflict section needed now.

## Intent map

| User intent | Stage | Router |
|---|---|---|
| list all functions or choose a recent menu number | Function Menu / selected route | Function Menu, then R1–R8 |
| clarify a new idea, decide whether it is a project, or define what it is/is not | Idea / Strategy Clarification | R0 |
| current status or unique next step | Recovery / current state | R8 |
| project custom instructions | Project Instructions | R1 |
| decide or create research branch | Research Branch Decision | R2 |
| collect research | Research Return | R3 |
| consolidate all project child conversations into current thread | Conversation Consolidation | R3 |
| decide No-OKR or OKR; decompose goals | Maturity / Planning | R4 |
| send strategy to local Work | Strategy Handoff | R5 |
| create and manage execution tasks | Local Execution | R6 |
| review or arrange rework | Review / Rework | R7 |
| write back, recover, or final accept | Writeback / Recovery / Final Acceptance | R8 |

## Required route result

For every route determine:

- current project;
- current stage;
- one target Surface;
- one current execution mode;
- why the route applies;
- minimum required inputs;
- one filled standard instruction;
- one expected return;
- one next action.

Function Menu is the only exception: output the stable numbered menu without an instruction card or project resolution. A following single number selects one route and restores the normal contract.

## Surface Gate

Choose the Surface from capabilities, not from the generic word “Work”.

| Route or action | Default Surface |
|---|---|
| menu, status, instructions drafting, branch decision, strategy research, adjudication, No-OKR/OKR planning | ordinary Chat or current strategy thread |
| automatic consolidation, project-wide conversation inventory, naming, thread creation/messaging/waiting, local files/apps, execution/review coordination, writeback, recovery, archive | local Work/Codex (`kind=codex`, host/cwd verified) |
| self-contained background/cloud deliverable with no local or orchestration dependency | ChatGPT Work Cloud only after explicit Cloud selection |

When a local-required action arrives in ordinary Chat or Cloud, first check for a verified existing local main. Create one fresh local main only when the user's request explicitly includes Work continuation, local execution or task creation. Consolidation-to-current and naming-only requests do not silently create another thread. Never use fork as the fallback.

Cloud Work cannot be the Canonical Writer, project-wide thread orchestrator, or proof surface for local naming/readback unless current tools later prove those exact capabilities.

## Instruction-only mode

Do not execute tools or write files. Produce the single card.

State where to copy it, a suggested title when a new user-visible conversation is needed, and what Receipt should come back.

## Execute-where-verified mode

Execute the current authorized step only. If the workflow reaches an unavailable Surface, stop and emit the next copy card.

Do not silently continue across a user authorization gate.

## Read-only recovery mode

Read only the startup chain and directly required evidence.

Return:

- project identity;
- current state;
- current Goal;
- accepted Decisions;
- constraints;
- current stage;
- automatic and fallback abilities;
- unique next action;
- prohibited claims.

## Context Sufficiency

A route is Ready only when every fact that can change target, scope, authorization, output, or acceptance is known.

When Missing:

- identify the missing facts;
- ask at most three questions by default and five at the hard limit;
- do not emit a partially filled executable prompt;
- retain the same route for re-entry.

For the OKR gate, distinguish a structural decision from a filled plan. If duration, direction count, actor count, and drift risk are sufficient, return `No OKR Decision` or `Need OKR` without inventing objective, task, KR, or acceptance text. Generate the filled plan only after its business content and evidence are available.

## Stage precedence

Use evidence in this order:

1. explicit current user request;
2. approved Review and Canonical Readback;
3. current Goal and current-state;
4. Completion;
5. Research Return;
6. inferred lifecycle position.

A user correction can change the intended stage but cannot convert absent approval or authorization into present evidence.

## Single-step rule

The current instruction card has one target and one action.

Examples:

- Generate a Project Instructions Candidate now; UI application is next.
- Complete the research task handshake through formal dispatch now; the Research Return is the next evidence.
- Consolidate all accessible project child conversations into the current thread now; persistence is a later decision.
- Produce Strategy Handoff now; execute it is next.
- Review now; Canonical writeback is next.

An `Execute Where Verified` instruction may continue automatically across several internal gates only when each gate has separate evidence and no new authorization, strategy choice or irreversible action is crossed. Never compress Dispatch, Completion, Review, Writeback and Final Acceptance into one proof or one claimed state.

When Research Branch Decision selects `Keep in Main Thread`, explicitly state `create_thread=0`, `fork_thread=0`, `Sub-agent=0`, and `OKR/File Creation=0` for that decision. This makes the no-creation result auditable rather than implicit.

## Hidden execution gates

Before Strategy Handoff or execution, retain these decisions even when the user does not see J labels:

- whether persistence is needed;
- No-OKR or minimum OKR;
- executor and task split;
- need for independent Reviewer based on risk;
- Canonical Writer;
- external action boundary;
- stop/return conditions.

A Reviewer is required for high-risk, multi-writer, externally consequential, security-sensitive or hard-to-reverse work. A low-risk directly inspectable deliverable may use user/main-thread acceptance when the project rules allow it; do not create a Reviewer merely for ceremony.

`Review Decision` belongs to the current main thread and chooses `Independent Review / Direct Acceptance / Return to Strategy`. It is not a report produced by a Reviewer. Only after `Independent Review` is selected may allocation choose an existing or Fresh Reviewer.

## Return contracts

Use one of:

- Project Instructions Candidate;
- Branch Decision;
- Creation Metadata Readback;
- Bootstrap Readiness Receipt;
- Delivery Readback;
- independent Context Receipt;
- Research Return;
- Conversation Inventory;
- Consolidated Project Context;
- Strategy Adjudication;
- No OKR Decision;
- OKR + Goal Contracts Candidate;
- Strategy Handoff Context Receipt;
- Completion;
- Review;
- Canonical Readback;
- Local Context Update;
- Final Acceptance.
