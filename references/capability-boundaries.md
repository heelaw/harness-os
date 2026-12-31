# Capability Boundaries

## Principle

A Skill supplies procedure, not permissions or tools. Check the currently callable tools and their schemas before each action; past experiments are evidence, not permanent API guarantees.

## Capability matrix

| Capability | If callable and authorized | If unavailable |
|---|---|---|
| read existing Chat | read every available page needed for the claim | record exact history limitation |
| list project conversations | inventory by direct project evidence | recover previously verified exact-project inventory, then read back each ID |
| message existing conversation | send with Dispatch ID and read back target history | synthesize from readable history for consolidation; otherwise give one copy instruction |
| create ordinary Chat | use only after direct capability proof and explicit creation intent | give title, filled prompt, expected receipt and target Project |
| create user-visible Codex task | apply allocation gate and full fresh-task handshake | report capability gap; do not substitute fork, Cloud or Sub-agent |
| rename local Work/Codex | rename in place and read back actual title | keep actual title and report exact failure |
| rename ordinary Chat | keep source title; naming alone does not authorize a successor | report lifecycle state and destination, if any |
| continue Chat in Work | reuse matching verified Work or create one fresh independent local task after explicit continuation intent | report exact gap; do not substitute Cloud or fork |
| read/write local files | use minimum reads and write only within explicit Goal scope | return Missing Context or proposed delta |
| Project Instructions UI | apply only with current UI ability and readback | return copy content and verification checklist |
| archive | execute only for exact authorized IDs with supported action and readback | return ready-to-archive list without claiming archive |
| external action | execute only after exact authorization | prepare Preview only |

## Surface map

### Ordinary Chat

Use for idea clarification, strategy, public research discussion, decisions, Project Instructions drafting, Research Return adjudication, OKR design and final strategic acceptance. Ordinary Chat is a strategy source, not the local orchestration or Canonical surface.

### Local Work/Codex

Use for project conversation tools, local files/apps, task creation and waiting, title readback, execution, review coordination, recovery, Canonical writeback and supported archive actions. A local target must read back as `kind=codex` with the intended host and cwd/project.

### ChatGPT Work Cloud

Use only after explicit Cloud intent for a self-contained cloud task with no local files, Canonical, project-wide orchestration, automatic naming, archive or writeback dependency. In observations on 2026-08-01, Cloud returned `kind=chatgpt` and did not support the local title tool. Recheck current schema and metadata; do not infer a surface from the word “Work” alone.

## Conversation allocation gate

Read `conversation-lifecycle.md`. Apply this order:

1. reuse the current verified local Work when its responsibility fits;
2. reuse an existing verified Work with the same project and durable role; use source relationship as deduplication evidence when applicable, never as a reason to force one successor per source;
3. create nothing for consolidation, naming-only, lifecycle recording or completed research;
4. create one fresh independent local task only for a remaining durable responsibility that benefits from isolation;
5. stop safely when that fresh target cannot be created or verified.

`fork_thread` inherits completed source history. Use it only when the user explicitly requests an inherited-context branch. It is not a fallback for Chat-to-Work, execution, local research, Reviewer, Recovery, naming or archive preparation.

## Fresh Codex task handshake

For a user-visible research, execution or review task:

1. define title, durable role, source identity, read/write scope, prohibitions, acceptance and Creation Dispatch ID;
2. inventory for a matching existing task using project, `kind=codex`, host/cwd and durable role; use source identity and Dispatch ID when present to prevent duplicates, but do not require a separate task merely because the source identity differs;
3. reuse a valid match; otherwise create a fresh independent task only when creation is authorized;
4. directly read thread ID, kind, host and cwd/project from task metadata; separately obtain a receiver Bootstrap Readiness Receipt containing role, scope, prohibitions and `READY_FOR_DISPATCH`;
5. after both gates pass, rename and read back the actual title;
6. dispatch the filled Context Package, Strategy Handoff, Goal or Review contract;
7. read back that formal message in target history after Creation Metadata and Bootstrap Readiness;
8. obtain independent Context Receipt when context transfer matters;
9. wait separately for Research Return, Completion or Review.

Do not use an internal Sub-agent as evidence that a user-visible task exists.

The receiver may not be able to observe its app thread ID, backing kind or host ID. Never treat receiver self-report as identity proof. If self-reported identity conflicts with direct metadata, keep the same task and Dispatch ID, record `Bootstrap Self-report Mismatch`, discard the guessed fields, and re-request only role/scope/prohibitions/readiness.

For a proposed batch, build the allocation ledger before any creation call. If an older Goal or Handoff derives one destination from every source or permits fork as a fallback, classify it `Allocation Conflict — Superseded by Reuse First` and recalculate. Every Fresh destination needs a distinct still-open durable responsibility and evidence that current/existing Work cannot safely own it.

## Receipt and claim state

Keep these proofs and states separate:

```text
Created
→ Bootstrap Verified
→ Formal Message Delivered
→ Context Accepted / Not Ready
→ Running
→ Completion Submitted
→ Review Approved
→ Canonical Readback
→ Final Accepted
```

- **Creation Metadata Readback + Bootstrap Readiness Receipt** prove target identity and readiness only; receiver prose is not identity metadata.
- **Delivery Readback** proves the actual formal message exists in target history.
- **Context Receipt** is produced after that message and independently returns the Dispatch/Handoff ID, three extracted core points, constraints understood, missing/conflicting information, open-question count, unique next action and `Context Integrity: PASS/FAIL`.
- **Completion** proves the executor submitted work and evidence.
- **Review** independently judges the Completion and artifacts.
- **Canonical Readback** proves persisted state after authorized writeback.
- **Final Acceptance** is the strategy/user decision; it does not prove real-world effect.

The sender may specify a receipt format but must not prefill acceptance, extracted conclusions, counts, next action or `PASS` for the receiver to echo. A receipt is invalid if the formal message is absent, occurs after the receipt, belongs to another Dispatch ID, or only repeats sender-supplied answers.

## Identity safety

Task identity is unsafe when:

- returned thread ID cannot be matched;
- kind, host or cwd/project fails the intended Surface Gate;
- title, role, source identity or Dispatch ID contradicts another target;
- a Receipt belongs to another action;
- two tasks remain plausible after readback.

Send no formal task while identity is unsafe. Preserve intended and actual values and enter Recovery.

## Idempotency

Attach Dispatch ID, target, expected receipt type and Evidence Cutoff. When creation or delivery is uncertain:

1. keep the same Dispatch ID;
2. inventory the project and match role, source, kind, host/cwd and Creation Dispatch ID;
3. read the intended target history;
4. treat a matching creation or message as delivered;
5. retry only when absent.

Never create a second task merely because a response timed out. A Reviewer system error with no report is retried in the same Reviewer.

## Conversation consolidation

Freeze the Source Set and Evidence Cutoff. Exclude unrelated projects, the current target, and every task created during this run from the source set.

Read every available history page as primary evidence. A child-generated Context Update is supplementary current-status evidence, not proof of complete coverage. Do not interrupt a running Codex task solely for a summary.

`汇总所有子对话到当前` authorizes listing, reading, optional routine Context Update messages, waiting and consolidation into the current thread. It does not authorize one successor per source. If the current surface cannot be the local main, explicit promotion/Chat-to-Work intent is required before creating one new main thread.

Use completeness labels:

- `Complete for discovered project inventory`;
- `Partial — Discovery Limited`;
- `Partial — History Limited`;
- `Partial — Newer Discovery Not Proven`.

Never translate Partial into “all conversations were fully consolidated”.

## Conversation naming and lifecycle

A naming request authorizes inventory and reversible in-place renaming of verified local Work/Codex. It does not authorize successor creation, Handoff, lifecycle closure or archive.

Keep ordinary Chat titles unchanged. Record whether each is consolidated to main, linked to an existing successor, active with open responsibility, or incomplete. Create or switch only after explicit Work-continuation intent or an already-authorized execution plan requires a durable independent task.

`Source Context Migrated — Ready to Archive` means context migration is complete; it does not claim the source task, research conclusion, Review, project or real-world outcome is complete. Record original task status separately.

`Ready to Archive` is not archive authorization. Archive only after a current explicit user instruction, or a directly readable still-valid Canonical rule that names the applicable scope, and perform per-ID readback.

## Current tool semantics

Always inspect current schemas. In the tools observed on 2026-08-01:

- `create_thread` creates a new user-visible task and requires explicit creation intent;
- `fork_thread` inherits completed source history;
- `handoff_thread` moves an existing Codex task between checkout/worktree or hosts and does not convert ordinary Chat;
- `set_thread_title` proves only title metadata change;
- `set_thread_archived` applies only where the current tool accepts the target and still requires archive authorization.

## Authorization boundary

| User intent | Authorized conversation actions |
|---|---|
| consolidate to current | list, read, optional message/wait, consolidate; no creation |
| inspect or normalize names | inventory and in-place rename supported Work; no creation |
| continue this Chat in Work | reuse or create one fresh Work, Handoff and rename |
| create tasks for approved Goal | create only the tasks justified by the execution split |
| archive named closed conversations | archive those exact IDs when supported and read back |

External authorization must identify action, target, scope and irreversible effect. Without it, stop at Preview.

## Claim boundary

Tool availability in one Codex environment does not prove availability in ChatGPT mobile, ordinary Chat, another account, another client or another executor.
