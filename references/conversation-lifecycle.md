# Conversation Lifecycle

## Purpose

Keep project conversations understandable, isolated, and minimal. A conversation is created only when it needs a durable independent responsibility; naming, summarizing, or archiving alone never justifies another conversation.

## Inventory before action

Before creating, renaming, handing off, or closing anything, classify every relevant conversation from direct metadata and content:

| Class | Evidence | Default action |
|---|---|---|
| current local main | `kind=codex`, intended host/cwd, main responsibility | reuse; rename only if needed |
| existing local Work/Codex | `kind=codex`, intended host/cwd | reuse or rename in place |
| verified Work successor | source-to-successor record plus valid Context Receipt | reuse; never create a duplicate |
| ordinary Chat | `kind=chatgpt`, strategy/research content | summarize to the main thread; keep its title |
| ChatGPT Work Cloud | `kind=chatgpt`, Cloud creation evidence | use only for explicit Cloud work; never treat as local Work |
| ambiguous | conflicting identity, project, or role evidence | mark `Needs Role Decision`; do not create or rename |

Do not infer the class from a UI word such as “Work”, from a title, or from an assistant claim.

## Reuse First and creation gate

Apply this order for every requested conversation operation:

Reuse the current verified local Work before considering any new task.

1. **Reuse current**: if the current local Work can perform the responsibility without mixing incompatible roles, use it.
2. **Reuse existing**: if one verified local Work already owns the responsibility, continue it and rename only when its durable role changed.
3. **No new conversation**: if the action only consolidates, audits names, records a lifecycle state, or closes completed research, send a Context Update to the main thread and create nothing.
4. **Create fresh**: create one new independent local Work only when a durable responsibility remains and isolation is useful for scope, permissions, long-running work, independent review, or context size.
5. **Stop safely**: if a fresh target with the required project/host/cwd cannot be created or verified, report the exact capability gap. Do not silently replace it with Cloud, a fork, or an internal Sub-agent.

One source Chat does not imply one Work successor. Many completed Chats may consolidate into one main thread. One Work may receive several related Context Updates when its responsibility remains coherent.

An older Goal, Handoff, copied prompt, or upstream task is not allowed to bypass this gate. If it instructs `one successor per Chat`, `rebuild every source as Work`, `fork as the fallback`, or otherwise derives the number of destinations from the number of sources, mark it `Allocation Conflict — Superseded by Reuse First`. Recalculate the allocation from current inventory before calling any creation tool.

When Reuse Existing is selected, report `create_thread=0` and `fork_thread=0`, verify project/kind/host/cwd, durable role, source relationship and current status, then send only the Context Delta not already present. Do not resend a full Handoff merely because the source is a different Chat.

## Fresh task versus fork

Use a fresh independent task by default for:

- Chat-to-Work Handoff;
- execution main threads and execution children;
- local-file research tasks;
- independent Reviewers;
- Recovery or Canonical Writer appointments that need a new task.

A fresh task first receives only a compact readiness prompt for role, scope, prohibitions and `READY_FOR_DISPATCH`; identity comes from the sender's direct metadata readback. It receives the filled Context Package, Strategy Handoff, Goal, or Review contract only after both gates pass.

Do not use `fork_thread` or a same-directory fork as a fallback for those routes. Forks inherit completed source history, which increases context size and may contaminate the new role with irrelevant reasoning or decisions.

Use a fork only when the user explicitly asks for a branch that should inherit the current completed conversation, or when the selected research branch intentionally compares an alternative from the same shared reasoning base. Record `Inherited Context: Yes`, the source thread, the Evidence Cutoff, and why inheritance is necessary.

Before creating more than one task, produce an allocation ledger. Every proposed destination must represent a different still-open durable responsibility, and the ledger must show why the current Work and every matching existing Work are unsuitable. If that proof is absent, create none and consolidate or reuse instead.

## Recovery after unnecessary forks or successors

When an older run has already created one Work per source, same-directory forks, Cloud successors, or duplicate tasks:

1. freeze further creation: `create_thread=0`, `fork_thread=0`;
2. inventory each accidental task by kind, host/cwd, inherited source, formal messages already delivered, current status, and still-open durable responsibility;
3. mark every unauthorized or fallback fork `Redundant — No Dispatch`; its content may remain readable source evidence, but it cannot receive a new formal durable role;
4. reserve `Reuse Existing` for a separately verified independent Work, and use `Needs Role Decision` only while provenance or identity is unknown—with dispatch still frozen;
5. do not send a full Handoff, generate work, or keep a task alive merely to make the prior creation appear valid;
6. do not create Fresh replacements unless a separately proven open responsibility requires isolation and the user has authorized task creation;
7. consolidate completed source Chats directly to the main thread and keep their original titles;
8. preserve redundant tasks as evidence until exact archive/delete authorization is given.

An unauthorized/fallback fork cannot be rehabilitated by renaming, a new Receipt, or a new assignment. This applies to research, execution, Reviewer, Recovery, and Canonical Writer roles; a fork is valid only for the inherited-context branch the user explicitly authorized. Route any still-open durable responsibility separately to the current Work, a verified independent existing Work, or an authorized Fresh task.

## Context package boundary

Transfer the minimum sufficient context, not the entire source transcript by default. Include:

- source identity and Evidence Cutoff;
- purpose and durable responsibility;
- confirmed facts and Decisions;
- relevant reasoning and evidence;
- experiments, artifacts, and rejected options that affect the target;
- open questions and the unique next action;
- read/write scope, prohibitions, acceptance, and return format.

Exclude unrelated main-thread history, superseded discussion, tool chatter, and tasks owned by another conversation. If complete history is required for audit, provide it as an explicit read scope rather than inheriting it through a fork.

## Receipt integrity

Keep four proofs separate:

1. **Creation Metadata Readback + Bootstrap Readiness Receipt**: the sender directly reads thread ID, kind, host and cwd/project from task metadata; the receiver independently confirms only its role, scope, prohibitions and `READY_FOR_DISPATCH`. Together they prove target identity and readiness, not context delivery. Do not ask the receiver to guess metadata it may not observe.
2. **Delivery Readback**: direct history shows the actual filled package was sent to the intended thread after Creation Metadata and Bootstrap Readiness.
3. **Context Receipt**: after reading the package, the receiver independently returns the Handoff/Dispatch ID, three extracted core points, open-question count, unique next action, and `Context Integrity: PASS/FAIL`.
4. **Completion / Review**: later evidence that work or review finished. Neither Bootstrap nor Context Receipt is Completion.

The sender must not prefill `ACCEPTED`, core conclusions, open-question count, next action, or `Context Integrity: PASS` and ask the receiver to echo them. A receipt is invalid when the formal package is absent, appears after the receipt, belongs to another Dispatch ID, or merely repeats sender-supplied answers. Receiver-guessed thread ID/kind/host/cwd never overrides direct metadata; a mismatch is recovered in the same task by requesting readiness fields only.

## Consolidation

For `汇总所有子对话到当前`:

- use the current verified local Work as the single consolidation target;
- if the current surface is ordinary Chat or Cloud, consolidate to the current surface without pretending it is local Work; reuse a verified local main only when one already exists, and make promotion to one fresh local Work the next explicit route rather than silently creating it;
- read and summarize each discovered source into that main thread;
- do not create a Work successor merely to rename an ordinary Chat;
- reuse existing Work threads and read them directly; do not clone them;
- close a source lifecycle only when its durable content is captured and it has no unresolved responsibility that still belongs there.

Record a many-to-one relationship when several source Chats consolidate into the same main thread.

## Naming audit

A naming audit changes names; it does not manufacture a new conversation tree.

- Rename verified local Work/Codex threads in place and read back the actual title.
- Keep ordinary Chat titles unchanged.
- For each ordinary Chat, record one of:
  - `Consolidated to Main — Ready to Archive`;
  - `Existing Work Successor Verified`;
  - `Active — Open Responsibility`;
  - `Incomplete — Handoff Not Proven`.
- Create a fresh Work successor only when the user also asked to continue that Chat in Work or an unresolved durable responsibility requires isolation.
- Mark ambiguous roles `Needs Role Decision` rather than guessing.

## Lifecycle and archive

`Source Context Migrated — Ready to Archive` requires:

- source identity and complete accessible coverage are recorded;
- durable conclusions and open items are captured in the verified main thread or a verified Work successor;
- a valid Context Receipt exists when a new successor was used;
- no unresolved responsibility remains solely in the source;
- the destination identity and title readback are known when a destination was created.

Closing is a lifecycle record, not an archive action. Archive only after explicit authorization or an accepted project rule and only when the current tool/UI can execute and read back that exact archive. If ordinary Chat archive is not callable, return the compact ready-to-archive list without claiming execution.

## Completion table

For consolidation, naming, or Chat-to-Work routes, return one row per discovered source with:

- source ID and title;
- actual kind and durable role;
- action: reused / renamed / consolidated / fresh successor / skipped;
- destination ID and title when applicable, otherwise `None`;
- Bootstrap, Delivery, Context Receipt, title, and archive readback statuses as applicable;
- lifecycle state;
- completeness boundary;
- exact incomplete reason.

Write `None` for non-applicable fields. Do not turn `None` into a requirement to create something.
