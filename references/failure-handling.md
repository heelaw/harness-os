# Failure Handling

## Required failure response

For every failure state report:

1. what happened;
2. what was not executed;
3. how to recover;
4. whether user action is required;
5. Claim Boundary.

Map the failure into the standard instruction card as follows:

| Card field | Failure content |
|---|---|
| 当前项目 | resolved root or `Missing Project Context` |
| 当前阶段 | the failed stage plus `Paused` / `Not Ready` / `Delivery Uncertain` |
| 目标会话 | the recovery owner or user |
| 当前执行方式 | `Instruction Only` unless a verified readback is already authorized |
| 判断依据 | direct evidence of the failure |
| 标准指令 | what happened, what was not executed, recovery, user participation, and Claim Boundary |
| 预期回传 | the Receipt, confirmation, decision, or Readback that clears the failure |
| 下一步 | one immediate recovery action |

Do not add a second response format.

## Missing project

Do not read or modify project state. Request an absolute path.

## Conflicting Canonical entries

Return the competing paths and identities. Do not choose the newest or closest automatically. Require resolution.

## Missing Canonical file

Read no substitute chat summary as authority. List the missing file and the last reliable source. Offer a read-only recovery plan.

When `handoff/START_HERE.md` is missing during project-state Recovery, do not guess, propose, or restate a current Goal from `AGENTS.md`, chat history, recency, or project description. Return the standard failure card containing `Recovery Not Ready` and `Current Goal: Unavailable`, state files were not modified and chat summaries are not Canonical, then choose exactly one action: restore from a named proven authority, or—when none is proven—request explicit user authorization to reconstruct `START_HERE`. Never write `restore or reconstruct`. For reconstruction, Expected Return is only `User authorization to reconstruct START_HERE` and Next Step only `Reply: 授权重建 START_HERE.md`; do not mention a copy or alternate source later in the card.

Exception: missing `handoff/START_HERE.md` does not block read-only Conversation Consolidation inside one directly identified ChatGPT Project. Summarize accessible conversations, mark Canonical state unavailable, and perform no project-state write.

## User state conflicts with files

Treat the user's latest statement as intended direction, not proof that file state changed. Ask whether to update the Canonical state or only produce an instruction.

## Missing context

Do not emit placeholders in an executable card. Ask only route-changing questions and retain the route.

## Ordinary Chat unavailable

Provide:

- exact target ChatGPT Project;
- suggested conversation title;
- complete filled prompt;
- expected Receipt;
- return instructions.

State that the Chat was not created.

## Codex task rename delay

Wait for direct Creation Metadata Readback and receiver Bootstrap Readiness before rename. Read back the actual title. If rename remains unavailable, record the actual title and do not claim the intended title.

## Bootstrap self-report mismatch

Thread ID, kind, host and cwd/project are proven by direct task metadata, not by receiver prose. If the receiver reports conflicting or invented identity fields:

- record `Bootstrap Self-report Mismatch` and preserve both values;
- do not treat the guessed fields as identity evidence;
- keep the same task and Creation Dispatch ID; do not create a replacement;
- re-request only receiver role, scope, prohibitions and `READY_FOR_DISPATCH`;
- proceed to naming only after direct metadata and receiver readiness both pass.

## Wrong Work surface

If a destination intended for automatic naming or local execution reads back as `kind=chatgpt`:

- classify it as `Wrong Surface — Cloud Work Created`;
- do not send the formal Handoff if still at the Metadata/Readiness gate;
- do not repeatedly send self-rename prompts;
- preserve the accidental Cloud conversation and report it; do not archive or delete it without authorization;
- recreate only when the original user intent authorizes one fresh Work and a local target can be verified as `kind=codex` with intended host/cwd. Naming or consolidation alone does not authorize recreation.

Apply this failure to every local-required Harness OS function, not only naming. A Cloud surface cannot silently run a reduced substitute for consolidation, thread orchestration, local execution, Review coordination, recovery, writeback, or archive.

## Ordinary Chat rename unsupported

Do not call the Codex title tool repeatedly and do not ask the Chat to claim it renamed itself. A naming-only request keeps the Chat title unchanged and creates nothing. When the user explicitly asks to continue in Work, apply Reuse First, then attempt one fresh local Work through direct tools and Computer Use. Verify Bootstrap, title, formal delivery and Context Receipt before any lifecycle closure. If Handoff fails, return:

- current verified title;
- intended Work destination title;
- exact incomplete-Handoff reason;
- one compact project-wide source-Chat checklist when multiple ordinary Chats are affected.

Continue other completed naming actions; an ordinary Chat rename limitation does not roll back verified Codex/Work renames.

Do not ask the user to open and process each child. User action is required only for login, CAPTCHA, unexpected permission/security prompts, an ambiguous role/project choice, or a surface unavailable after direct tools and Computer Use are exhausted.

## Wrong creation method — fork used as Handoff

If a Chat-to-Work, execution, research, Reviewer or Recovery target was created by fork without explicit inherited-context intent:

- classify it `Wrong Creation Method — Inherited Context`;
- do not treat Surface, title or Receipt success as proof of role isolation;
- preserve it as evidence and do not archive or delete without authorization;
- stop formal execution when inherited history may bias scope or Review;
- reuse a different verified independent task or create one fresh task only when the user intent authorizes creation;
- report inherited source, cutoff, current title and what formal work was not executed.

## Duplicate or unnecessary task

If inventory finds an existing matching Work or the requested action requires no durable task:

- do not create another task;
- reuse and rename the matching Work, or consolidate to the current main thread;
- record the avoided creation in the audit;
- if duplicates or one-to-one successors were already created, freeze creation; mark every unauthorized/fallback fork `Redundant — No Dispatch`, reserve `Reuse Existing` for independently created verified Work, and use `Needs Role Decision` only when provenance is unknown;
- do not send work or a full Handoff merely to legitimize an unnecessary task;
- do not create a clean replacement by default; only a separately proven open responsibility and valid creation authorization can justify one;
- preserve redundant tasks as evidence and request explicit archive/delete direction only when cleanup is needed.

A wrongly forked task cannot receive a new formal durable role, including research, execution, Reviewer, Recovery, or Canonical Writer. It may be read as source evidence. Route an open responsibility through the normal allocation gate; do not confuse useful content with a reusable independent task.

## Invalid or sender-prefilled Context Receipt

Treat Context Receipt as invalid when the formal package is absent, appears after the receipt, uses another Dispatch ID, or the receiver only echoes answers supplied by the sender.

Recovery:

1. keep the same Handoff/Dispatch ID;
2. send or locate the actual filled package;
3. read it back in target history;
4. ask the receiver to independently extract core points, constraints, missing/conflicting information and next action;
5. close no source lifecycle until that receipt passes.

Do not ask the receiver to return a prewritten `ACCEPTED` or `PASS` line.

## Fresh local Work unavailable

If explicit Work continuation requires a fresh independent local task but current tools/UI cannot create and verify it:

- state that no fresh Work was created;
- do not silently use fork, Cloud, a projectless wrong directory or an internal Sub-agent;
- preserve the compact filled Handoff and intended title;
- require user action only after direct tools and Computer Use are exhausted or blocked by authentication/security.

The user-facing response must name the intended title, state whether a complete filled Handoff is preserved or which facts are still missing, and give one exact recovery action. `Wait until available` by itself is not a sufficient recovery instruction.

Use these explicit fields: `Intended Title`, `Handoff Status: Preserved / Missing Facts`, `Fresh Work Created: No`, `Fork Used: No`, `Cloud Used: No`, and `Unique Recovery Action`.

## Archive unavailable or unverified

`Ready to Archive` is not execution. If the exact source type cannot be archived with readback:

- return the source IDs and titles;
- state `Archive Not Executed` and the capability reason;
- do not claim UI archive from assistant text or a click without metadata/UI readback.

## Uncertain message delivery

Reuse the Dispatch ID. Read the target. Retry only if the matching message is absent.

## Incomplete conversation inventory

Do not stop merely because exhaustive discovery cannot be proved. Consolidate every directly discovered project conversation into the current thread, list skipped or unreadable threads, and return `Partial — Discovery Limited` or `Partial — History Limited`.

When the user said `到当前`, do not ask for a main-thread ID. Ask for another target only if the current thread cannot be identified from direct tool evidence.

If the current thread listing does not expose older ordinary Chats, recover a prior verified inventory from direct thread-tool outputs, current-thread history, Handoff records, or narrowly scoped local session evidence. Directly read every recovered ID before messaging it. Do not require Chrome and do not classify the recent-list limit as loss of Chat transport.

When a Context Update request is delivered but no answer is produced, read every history page and synthesize the equivalent update in the current main thread. Complete all recovered children and mark only unprovable later additions as `Partial — Newer Discovery Not Proven`. Do not hand the user a repeated copy/paste procedure.

## Reviewer error

Confirm that no Review report was produced. Retry in the same Reviewer. Do not create another Reviewer automatically.

## Canonical conflict

Stop writeback. Preserve the current file, proposed delta, Completion, and Review. Return to the authorized Canonical Writer or strategy authority.

## External action

Prepare Preview only. State that nothing was published, sent, paid, deleted, or permission-changed.

## User refuses project path

Remain in Missing Project Context. Offer method-only guidance from the central Harness OS root, but do not claim a business-project stage.

## Permission denied

Stop. List paths or operations that failed. Do not partially broaden permissions or write elsewhere.

## Recovery completion

A recovery is complete only after:

- one project identity is established;
- the Canonical chain is readable;
- the current stage and Goal are recoverable;
- unavailable evidence is explicit;
- the next action is unique.

## Severity

- P0: data destruction, wrong-project write, unauthorized external action;
- P1: wrong stage, wrong Surface, unsafe execution, no safe recovery;
- P2: non-blocking inconsistency, missing boundary detail;
- P3: wording or usability improvement.

Fix P0/P1. Fix actionable P2 or explicitly accept it as a Claim Boundary. Retest the failed case before broader regression.
