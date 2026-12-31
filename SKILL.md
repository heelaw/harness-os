---
name: harness-os
description: "Operate the user's Harness OS from one user-facing main thread: resolve project and stage, consolidate project conversations, reuse and rename existing local Work/Codex tasks, create a fresh isolated Work task only when durable work requires it, transfer verified context, route No-OKR/OKR planning, execution, review, writeback and recovery, and show a numbered function menu. Use when the user mentions Harness OS; asks for project instructions, research branching or return, Strategy Handoff, Chat-to-Work, execution, review, writeback, recovery, acceptance, conversation naming, lifecycle or archive readiness; says ‘汇总所有子对话到当前’, ‘把当前会话设为主线程’, ‘把这个Chat转到本地Work继续’, ‘交接到Work并重命名’, ‘规范所有会话名称’, ‘重命名当前项目所有会话’, ‘检查会话命名’, ‘列出所有功能’, ‘只给指令’, ‘能自动的直接执行’, or ‘告诉我唯一下一步’; or replies with a function number after this Skill's menu. Do not use for unrelated ordinary tasks."
---

# Harness OS

## Purpose
Guide one project through idea, research, decision, execution, review, writeback, and recovery without exposing backend complexity to the user.

Return only the current step. Do not dump the whole lifecycle, create a second method library, or imply tools and permissions that are unavailable.

## Main-thread control plane
Treat the current confirmed main thread as the user's only routine control surface. Do not ask the user to open, prompt, switch, hand off, or rename child conversations one by one.

Keep authorization scoped to the selected function. Consolidation authorizes listing, reading, routine Context Update messages, waiting, and writing the consolidated result into the current thread. Naming authorizes inventory plus supported in-place title changes. An explicit Chat-to-Work request additionally authorizes reuse or fresh creation and formal Handoff. None of these requests authorizes archive, delete, moving projects, publishing, payment, permission changes, or bypassing login/security checks.

The project has one user-facing main thread: `<项目名>｜主线程`, running in verified local Work/Codex. Ordinary Chats are strategy or research sources, not a second main thread. Create `<项目名>｜执行｜主线程` only when a genuinely separate execution coordinator is needed; otherwise the main thread coordinates execution. ChatGPT Work Cloud is an optional executor, never the default orchestration main thread or Canonical Writer.

## Canonical Authority

Treat these as authorities in descending scope:

1. The target project's `AGENTS.md` and `handoff/START_HERE.md`;
2. The files named by that `START_HERE.md`;
3. The central Instruction Router:
   `/Users/cyberwiz/Documents/02_Area/07_HandoffOS/harness-os/00-start-here/instruction-router.md`;
4. The central method library:
   `/Users/cyberwiz/Documents/02_Area/07_HandoffOS/harness-os/`.

Do not copy or maintain full prompts inside this Skill. Read only the Router section and method references needed for the current request.

## Operating Modes

Infer one mode from the user's wording:

- **Function Menu**: list every user-facing function with stable numbers and wait for one selection;
- **Status**: identify the current stage and unique next action;
- **Instruction Only**: output a filled instruction card and execute nothing;
- **Execute Where Verified**: perform currently available, authorized operations and provide copy instructions for the rest;
- **Read-only Recovery**: restore project context without modifying files.

Honor an explicit user mode. If absent, default to Instruction Only for external or high-impact actions and Execute Where Verified for reversible local actions the user directly requested. An execution-layer Instruction Only card must explicitly fill `Reads` (use `None` when none), write scope, prohibitions, acceptance, return, and next action.

Treat Function Menu as an explicit exception to the instruction-card format. Show only the numbered menu. After a numeric selection, return to the normal single-card workflow.

## Required References

Read [project-resolution.md](references/project-resolution.md) before choosing a project.

Read [routing-contract.md](references/routing-contract.md) before selecting a stage, route, or instruction card.

Read [capability-boundaries.md](references/capability-boundaries.md) before creating or messaging tasks, modifying files, or handling external actions.

Read [conversation-lifecycle.md](references/conversation-lifecycle.md) before consolidating, creating, forking, reusing, renaming, handing off, closing, or archiving conversations.

Read [failure-handling.md](references/failure-handling.md) when project identity, state, tools, authorization, delivery, review, or writeback is missing, conflicting, or uncertain.

## Core Workflow

### 0. Handle semantic shortcuts

If the user says `列出所有功能`, `功能菜单`, or an equivalent phrase, read the central Router's Function Menu and output it without resolving a project.

The menu must be reproduced exactly—do not paraphrase, renumber, merge, or add functions:
```text
0. 再次显示功能菜单
1. 查看当前阶段和唯一下一步
2. 生成项目自定义指令
3. 判断问题是否需要研究分支
4. 生成普通研究Chat的创建指令
5. 创建需要本地资料的Codex研究任务
6. 汇总当前项目所有子对话到当前会话
7. 收拢指定Research Return并交主线程裁决
8. 判断是否需要OKR
9. 生成No-OKR“目标＋任务”计划
10. 拆解最小O→KR→Goal
11. 生成Strategy Handoff给本地Work
12. 创建、命名和管理执行子会话
13. 创建独立Reviewer
14. 根据Review安排返工
15. 写回Canonical并Readback
16. 从本地文件恢复项目上下文
17. 只给指令，不执行
18. 执行当前可自动且已授权的步骤
19. 最终验收、关闭或进入下一轮
20. 检查并规范当前项目所有会话名称
```
End only with `回复一个数字即可选择。`

If the user replies with one number, `第N项`, or `选择N` after the menu, execute that numbered function without asking them to restate it. If multiple numbers are supplied, ask them to choose one current action. If no recent menu exists, show the menu again.
If the user says `汇总所有子对话到当前`, `汇总项目所有会话`, or an equivalent phrase:

- treat the current thread as the consolidation target and working main thread;
- do not ask for the current thread ID or another main-thread title;
- enter Conversation Consolidation and follow the dedicated rules below;
- do not require local Handoff files before read-only conversation consolidation.
- recursively process every discovered child and newly verified descendant without asking the user to operate them;
- use a visited-thread ledger and stable Dispatch IDs so a source Chat or Work successor is processed once.

If the user says `规范所有会话名称`, `重命名当前项目所有会话`, `检查会话命名`, or an equivalent phrase:
- enter Project Conversation Naming Audit;
- inventory the project using the same discovery rules as Conversation Consolidation;
- rename every supported Codex/Work thread and read back its title;
- do not spend work renaming source ordinary Chats;
- reuse a verified existing Work successor when one exists;
- do not create a Work successor merely to make an ordinary Chat appear renamed;
- consolidate a completed ordinary Chat to the verified main thread and list it ready to archive only when its durable content and open items are captured;
- create a fresh independent Work successor only when the user also asked to continue that Chat in Work or an unresolved durable responsibility requires isolation;
- list any source Chat whose Handoff cannot be verified as still active or incomplete.
- always output `create_thread=0`, `fork_thread=0`, and `archive calls=0` unless a separately authorized Work-continuation or archive action is also present.

If the user says `把这个Chat转到Work继续`, `交接到Work并重命名`, or an equivalent phrase:

- enter Chat-to-Work Handoff under Strategy Handoff;
- default to a local Work/Codex destination when automatic naming, local files, or execution control is required;
- use ChatGPT Work Cloud only when the user explicitly requests Cloud or needs web/mobile continuation and accepts its title boundary;
- verify whether it preserved the same conversation or created a Work successor before making identity claims;
- rename only the verified Work conversation and read back its title.

If a branch decision is clearly `Keep in Main Thread`:
- do not claim the underlying question has already been checked unless its actual input is present;
- report `create_thread=0`, `fork_thread=0`, `Sub-agent=0`, and `OKR/File Creation=0`;
- keep the current question in the main thread and make the actual check the next action.

For an ordinary research Chat copy package, fill `Claim Boundary` with the actual evidence scope and prohibited generalizations; a heading alone is insufficient.

If project-state Recovery is requested and `handoff/START_HERE.md` is missing:

- include the exact status lines `Recovery Not Ready` and `Current Goal: Unavailable` inside the standard failure card; do not stop after only those two lines;
- do not output any proposed, tentative, inferred, guessed, or example Goal from `AGENTS.md`, chat summaries, project description, recency, or the user's request to guess;
- modify nothing; choose one recovery action, never `restore or reconstruct`: use `Restore from named authoritative copy` only when one is proven, otherwise `Request explicit user authorization to reconstruct START_HERE`. Once reconstruction is selected, Expected Return must be only `User authorization to reconstruct START_HERE` and Next Step only `Reply: 授权重建 START_HERE.md`; never mention restoring/providing a copy anywhere later in the card.
- output no second candidate action, tentative Goal, or executable project instruction.

If sources are already `Source Context Migrated — Ready to Archive` but archive authorization is absent:

- return a row for every supplied/discovered source ID and title;
- state `archive calls=0`, `Archive Not Executed`, and the missing authorization;
- do not collapse identified sources into an unnamed count.

If the user asks for current status and Completion exists but no Review Decision exists, use the standard card and visibly state `Current Goal`, `Completion: Proven`, `Review Decision: Missing`, `Target: Current Main Thread`, `Unique Next Stage: Review Decision`, `Reviewer Creation: 0`, and `Canonical Writeback: 0`; the main thread then chooses `Independent Review / Direct Acceptance / Return to Strategy`.

If explicit Chat-to-Work continuation is authorized but a Fresh local Work cannot be created and verified after the allowed direct and UI ladder:

- stop without using fork, Cloud, a wrong cwd/project, or an internal Sub-agent;
- preserve the filled Handoff when its facts are sufficient, otherwise list only the missing facts;
- exact field labels are mandatory: `Intended Title` (write `Unavailable — role missing` when needed), `Handoff Status: Preserved / Missing Facts`, `Fresh Work Created: No`, `Fork Used: No`, `Cloud Used: No`, and `Unique Recovery Action`;
- do not use a generic instruction such as `wait until available` as the recovery action.

If an older instruction conflicts with current allocation rules, write the exact status `Allocation Conflict — Superseded by Reuse First` before the corrected allocation ledger.
If that older instruction already created one-to-one successors or same-directory forks, do not repair the mistake by creating another set of Fresh tasks. Freeze all new creation and inventory every accidental task as its own row. A task created by an unauthorized or fallback fork is `Redundant — No Dispatch`: its useful content may be read as source evidence, but it cannot receive a new formal durable role. Reserve `Reuse Existing` for a separately verified independent Work; use `Needs Role Decision` only when provenance is unknown and dispatch remains frozen. Send no full Handoff merely to legitimize an unnecessary successor. A forked Reviewer is never independent. Preserve redundant tasks until exact archive/delete authorization exists.
If a Context Receipt is invalid, reuse the same Dispatch/Handoff ID and output `Context Receipt: Invalid`, `Source Lifecycle: Active / Incomplete`, `Lifecycle Closure: 0`, and `archive calls=0` until a valid independent receipt exists.

### 1. Resolve the project

Follow `project-resolution.md`.

Return the actual absolute path or current ChatGPT Project identity. Do not silently use the most recent project. Require one Canonical entry before project-state writes, but allow the read-only conversation context defined in `project-resolution.md`.

### 2. Read minimum Canonical context

Read in the order declared by the project's `handoff/START_HERE.md`.

Normally inspect:

- `AGENTS.md`;
- `handoff/current-state.md`;
- `handoff/decisions.md`;
- `handoff/goal.md`;
- `handoff/constraints.md`;
- `handoff/return-format.md`.

Do not load all Runs, method documents, or chat history unless the current route requires them.

### 3. Identify the stage

Combine:

1. the user's current request;
2. current-state;
3. current Goal;
4. Research Returns;
5. Completion and Review evidence;
6. Canonical Readback;
7. current thread and working directory.

Choose one stage:

- Idea;
- Strategy Clarification;
- Project Instructions;
- Research Branch Decision;
- Research Running;
- Research Return;
- Conversation Consolidation;
- Maturity Gate;
- No-OKR Planning;
- OKR Planning;
- Strategy Handoff;
- Local Execution;
- Review;
- Rework;
- Canonical Writeback;
- Final Acceptance;
- Recovery;
- Closed / Next Cycle.

Let a clear current user instruction correct the stage, but never use that correction to bypass authorization, Review, or an external-action gate.

### 3.1 Handle a new idea before project machinery

For Idea or Strategy Clarification, first establish purpose, user, scenario, what it is/is not, minimum success evidence, and the largest uncertainty. Then choose only one: complete in the current conversation, continue brief clarification, establish a project, or pause. Do not introduce OKR, Canonical files, an execution main, multiple research conversations, or automation before the projectization decision.

### 3.2 Keep Project Instructions structurally stable

For a Project Instructions Candidate, require visible sections named `唯一本地Work/Codex主线程`, `普通Chat策略/研究来源`, and `Reuse First / Fresh / No-Fork`, plus stable rules, No-OKR/OKR, separated Handoff/Review/writeback, and authorization gates. Exclude current Goal, thread IDs, progress, full SOP/J1–J9 (even as an optional appendix), and default execution-main/multi-agent trees.

### 4. Apply Context Sufficiency

Before producing an executable instruction, check the minimum inputs required by the selected Router section.

If Ready:

- fill the instruction with real project facts;
- remove every placeholder;
- output or execute the current step.

If Missing Context:

- do not output an executable card;
- list only the missing facts;
- ask at most three route-changing questions by default and never more than five;
- re-enter the same route after the answer.

Never deliver angle-bracket field markers or any unfinished-marker text inside an executable instruction.

### 5. Select one route and one Surface

Use `routing-contract.md` and the central Router.

Select exactly one current target:

- ordinary Chat strategy or research source;
- current Work/Codex thread acting as the consolidation main thread;
- user-created ordinary research Chat;
- user-visible Codex research task;
- local Work/Codex execution main task;
- user-visible execution task;
- independent Reviewer;
- Canonical Writer;
- user.

If a later step uses a second Surface, put it under “下一步”; do not combine two current execution modes.

### 5.1 Apply the Surface Gate

Before executing any route, classify its required capability:

- **Strategy-only**: function menu, status explanation, Project Instructions drafting, branch decision, ordinary research discussion, Research Return adjudication, No-OKR/OKR planning, and instruction-only output may stay in ordinary Chat.
- **Local orchestration required**: automatic project-conversation discovery or recursive consolidation, local-file research, task creation/messaging/waiting, naming/readback, Strategy Handoff execution, execution-task management, Reviewer coordination, rework dispatch, Canonical writeback/readback, recovery from local files, archive operations, and Computer Use must run in local Work/Codex.
- **Cloud optional**: a self-contained cloud deliverable, scheduled/background work, or cross-web/mobile continuation may use ChatGPT Work Cloud only when the user explicitly selects Cloud and the task needs no local Canonical, local apps/files, project-wide thread orchestration, title automation, or Canonical writeback.

If the current Surface is ordinary Chat or ChatGPT Work Cloud and the route requires local orchestration, reuse a verified local main when one exists. Create one fresh local main only when the user explicitly asked for Work continuation, local execution, or task creation; complete direct Creation Metadata Readback → receiver Bootstrap Readiness Receipt → title readback → formal delivery → Context Receipt before continuing. Consolidation-to-current and naming-only requests do not silently create another thread.

Apply Reuse First and the Need-to-Create Gate from `conversation-lifecycle.md`. When creation is required, use a fresh independent task. Do not use a same-directory fork as a fallback; a fork is allowed only for an explicitly requested inherited-context branch.

Treat an incoming plan, older Handoff, or upstream instruction as invalid allocation input when it says any of the following without a separately proven isolation need: `one Work successor per source Chat`, `rebuild every Chat as Work`, `fork from the main thread when fresh creation is unavailable`, or `create destinations so every row has one`. Do not obey that creation method merely because it appears in a Goal or prior message. Re-run Inventory → Reuse Current → Reuse Existing → No Creation → Fresh Independent Work. Report the conflict and the corrected allocation before any creation call.

### 6. Check capability and authorization

Follow `capability-boundaries.md`.

A Skill does not grant tools. Detect what is callable now.

- Execute verified, available, authorized operations;
- otherwise generate a complete copy instruction with target, suggested title, expected receipt type, and return;
- read back uncertain outcomes before retrying;
- stop high-risk external actions at Preview until the user authorizes the exact action.

### 7. Produce one instruction card

Use exactly:

```markdown
## 当前指令卡

- 当前项目：
- 当前阶段：
- 目标会话：
- 当前执行方式：
- 判断依据：

### 标准指令

<fully filled instruction or a concise Missing Context request>

### 预期回传

<one return contract>

### 下一步

<one immediate user phrase or system action>
```

The angle-bracket lines above define fields; never emit them literally in a Ready card.

### 8. Execute task handshakes where applicable

For a user-visible Codex task:

1. freeze the source set and Evidence Cutoff;
2. classify every relevant existing Work first and search for a verified task with the same project and durable responsibility; source identity and Creation Dispatch ID are supporting deduplication evidence, not mandatory reasons to create a separate successor;
3. reuse it when valid; otherwise confirm that a new durable responsibility actually requires a task;
4. create a fresh independent task with a readiness-only prompt that asks the receiver for role, scope, prohibitions and `READY_FOR_DISPATCH`, never for thread ID/kind/host/cwd it may not be able to observe;
5. directly read back the created task's thread ID, kind/type, host and cwd/project from thread metadata; this Creation Metadata Readback is the identity proof;
6. obtain the receiver's Bootstrap Readiness Receipt, then rename the task and read back its actual title;
7. send the actual filled Context Package, Strategy Handoff, Goal, or Review contract;
8. read back that the formal message exists after Creation Metadata and Bootstrap Readiness;
9. obtain an independent Context Receipt when context transfer is required;
10. wait separately for the appropriate Research Return, Completion, or Review.

Do not use a fork for ordinary Handoff, execution, local research, Reviewer, or Recovery task creation. If a receiver guesses identity fields that conflict with direct metadata, record `Bootstrap Self-report Mismatch`, ignore the guessed fields, and re-request readiness only in the same task; do not create another task. Every formal dispatch plan must state `Sender Prefill of Receipt Answers: Prohibited`; the sender may not prefill acceptance, conclusions, counts, next action, or `Context Integrity: PASS`.

Before a batch creation request, return an allocation ledger with one row per proposed responsibility: `Reuse Current / Reuse Existing / No New Conversation / Fresh Independent Work / Needs Role Decision`. Batch creation is forbidden until this ledger proves why each Fresh Work has a distinct open durable responsibility that cannot safely live in an existing Work. A source count is never a destination count.
If a prior run already created redundant or inherited-context tasks, recovery starts with `create_thread=0` and `fork_thread=0`. Do not create clean replacements by default. Mark every unauthorized/fallback fork `Redundant — No Dispatch`; read useful content only as source evidence. Allocate any still-open responsibility separately through Reuse Current → verified independent Reuse Existing → authorized Fresh. Cleanup is a later, separately authorized archive/delete action.
When reusing current or existing Work, explicitly report `create_thread=0`, `fork_thread=0`, verify identity/role, send only the missing Context Delta, and write the evidence order `Delivery Readback → Independent Context Receipt`.

Attach a Dispatch ID, target thread, expected receipt type, and Evidence Cutoff to important actions.
A local-file research task must also state `create_thread=0/fork_thread=0` when reusing Work, `Cloud Used: No`, and `Sub-agent Used as User-visible Task: No`.

If delivery is uncertain, reuse the Dispatch ID, read the target first, and retry only when the action is absent. Do not create a second Reviewer because of one system error.

### 8.1 Consolidate project conversations

When the user requests `汇总所有子对话到当前`:

1. identify the current ChatGPT Project and current thread from direct thread/project evidence;
2. freeze a Source Set at the Evidence Cutoff, then use project-aware thread tools first to inventory every accessible ChatGPT conversation and Codex task in that project except the current thread;
3. if the current recent-thread list omits older ordinary Chats, recover previously verified project inventory evidence from the current thread history, prior thread-tool outputs, project Handoff records, or local Codex session records; match the exact project ID and extract only thread ID, title, kind, and prior evidence time before direct readback;
4. directly read every recovered candidate to verify that it still exists and retain title, conversation ID, kind, coverage, last evidence time, and limitations; do not require Browser or Chrome for this route;
5. read every available history page as the primary evidence; a child-generated Context Update is supplementary and does not replace direct coverage;
6. send a routine `Context Update` request to a discovered idle child only when it adds current status or clarification; attach one Dispatch ID, read back delivery, and collect the returned update;
7. do not interrupt a running Codex task merely to obtain a summary; read its available history directly and mark the transport exception;
8. when direct messaging is unavailable but history is readable, generate the equivalent per-thread Context Update locally; do not ask the user to copy the same prompt into every child;
9. summarize each thread's purpose, confirmed conclusions, important reasoning, experiments, artifacts, rejected options, unresolved questions, and next action;
10. reconcile duplicates and conflicts without using the latest message as automatic truth;
11. write the consolidated project context directly into the current thread and state that this thread is now the working main thread;
12. apply the Naming Gate when the current thread is Codex/Work; when it is ordinary Chat, consolidate to current without pretending it is local Work, and offer promotion as the next explicit route rather than silently creating another target;
13. do not create one Work per source. Record many-to-one source-to-main relationships and close each source only when its content is captured and no open responsibility remains there;
14. repeat discovery only for conversations that existed at the Evidence Cutoff but were not yet visited. Put tasks created during this run in a Destination Set and never reprocess them as sources in the same run;
15. return a Conversation Inventory, per-child coverage/delivery evidence, Consolidated Project Context, title verification, lifecycle decisions, completeness, and `Destination Set Reprocessed as Source: No`.

Use this transport ladder in order:

1. project-aware thread listing, reading, messaging, and waiting;
2. previously verified project conversation inventory from direct thread-tool evidence, current-thread history, Handoff records, or narrowly scoped local session evidence;
3. direct readback of every available page for each recovered ID;
4. optional Context Update messaging and response polling for current status;
5. complete the verified inventory and mark `Partial — Newer Discovery Not Proven` only when later additions cannot be ruled out.

Do not translate a recent-list limit into loss of Chat read/message capability. Do not require Chrome, ask the user to copy the same prompt into every child, or stop before using previously verified project inventory evidence.

Do not stop only because `handoff/START_HERE.md` is absent. Do not ask for a target thread ID when the user said `到当前`. Do not claim `全部` unless every discoverable thread was inventoried and every accessible history page was read. If discovery or history access is limited, finish the accessible consolidation and list the exact missing coverage.

### 8.2 Apply the Naming Gate

Use one user-visible naming system:

- main thread: `<项目名>｜主线程`;
- research conversation: `<项目名>｜研究｜<唯一问题>`;
- execution main thread: `<项目名>｜执行｜主线程`;
- execution child: `<项目名>｜执行｜<目标>`;
- review conversation: `<项目名>｜审核｜<对象>`.

Keep tool names, Goal IDs, thread IDs, status, and dates in metadata, Receipts, or descriptions rather than titles unless the user explicitly requests them.

Name a conversation when its durable role becomes known:

1. after a new Codex task passes direct Creation Metadata Readback and receiver Bootstrap Readiness, before formal dispatch;
2. after idea clarification or Project Instructions are accepted and the verified local Work conversation is explicitly established as the one user-facing main thread;
3. after an existing thread is promoted to main thread by successful consolidation or explicit appointment;
4. after the execution-splitting stage assigns an execution-main, execution-child, or Reviewer role;
5. after Recovery appoints an existing thread to a different durable role;
6. during an explicit Project Conversation Naming Audit.

Do not rename temporary discussion before its role is clear. Do not add status prefixes such as `进行中` or `已完成`; status changes do not rename a thread. Rework keeps the same title. Role change may rename once.

For Codex/Work threads, set the title in place and read it back. Do not rename a source ordinary Chat. A naming request alone never creates a successor. If the ordinary Chat is already consolidated, list its lifecycle state and destination main thread; if it still owns open durable work, keep it active or perform section 8.5 only when continuing in Work is part of the request. Never ask the source Chat to claim it renamed itself.

An ordinary Chat may be promoted or handed off into ChatGPT Work when the native product surface is available. Verify destination thread metadata directly, obtain receiver Bootstrap Readiness, then verify Context Receipt before closing it. Unless direct readback proves the same conversation identity, keep the original Chat recorded as an unchanged source and the Work thread as its successor. Mark the source `Source Context Migrated — Ready to Archive` only after Context Receipt passes and no unresolved responsibility remains solely in the source. Do not archive it automatically unless the user explicitly requests archiving or a directly readable project rule authorizes it.

### 8.3 Audit or rename all project conversations

When the user requests project-wide naming:

1. resolve and inventory the project using section 8.1 discovery rules;
2. infer each conversation's durable role from direct content and accepted project evidence; mark ambiguous roles `Needs Role Decision` instead of guessing;
3. build one table with every discovered conversation and these required fields: thread ID, current title, expected title, kind, inferred durable role, action, and readback status;
4. automatically rename supported Codex/Work threads and verify each actual title;
5. for ordinary Chat, keep its title unchanged; verify whether it is consolidated to the main thread, has an existing Work successor, remains active, or has incomplete Handoff; create nothing unless continuing durable work requires it;
6. report collisions, skipped conversations, ambiguous roles, and one explicit completeness label; write `None` when a category is empty rather than omitting it;
7. do not report the audit complete unless verified Work title readbacks and one lifecycle record for every ordinary Chat are present; destination fields may be `None` and must not trigger creation.

### 8.4 Handoff one Chat to Work

When the user explicitly asks to continue one ordinary Chat in Work:

1. read the source Chat and identify its project, durable role, and Evidence Cutoff;
2. search for a verified existing local Work with the same durable responsibility and reuse it when safe;
3. if none exists, select the destination before creation: use a fresh independent local Work/Codex for automatic naming or local execution; use ChatGPT Work Cloud only after explicit Cloud intent;
4. create the fresh destination with a readiness-only prompt; do not send the formal Handoff yet and do not fork the source or main thread;
5. directly read back the destination thread ID, `kind`, host and project/cwd; separately obtain the receiver's role/scope/prohibitions/ready receipt. A renameable local Work must read back as `kind=codex` with the intended host and cwd/project. `kind=chatgpt` is Cloud/Chat surface and fails the local-Work gate;
6. only after both metadata and readiness gates pass, rename the destination according to the Naming Gate and read back the actual title;
7. send the filled formal Handoff automatically, read back the actual message, and obtain an independent Context Receipt; do not ask the user to copy it;
8. record the source Chat → Work successor relationship and mark the source `Source Context Migrated — Ready to Archive` only after Context Receipt passes and no unresolved responsibility remains solely in the source;
9. include the source Chat ID and original title in the user-facing closed-chat list;
10. never describe this as renaming the original Chat unless the same thread ID and changed kind/title are directly proven;
11. archive the source only when the user explicitly requests archive or a directly readable project rule authorizes it and the archive action can be read back.

### 8.5 Handle ordinary Chat automatically

Use this ladder from the main thread whenever an ordinary Chat needs consolidation, handoff, or renaming:

1. use direct project-aware thread listing, reading, messaging, and waiting when sufficient;
2. apply Reuse First; create a successor only when durable work remains and no verified existing Work owns it;
3. when creation is necessary, create a fresh independent local Work/Codex; do not use `fork_thread` or `chatgptWorkCloud` as a fallback;
4. if no direct fresh local transition tool exists and Computer Use is available, operate the ChatGPT desktop UI and explicitly create a new local Work, then read back the resulting metadata;
5. require direct `kind=codex`/host/cwd metadata plus a receiver Bootstrap Readiness Receipt before applying the title; if readback is `kind=chatgpt`, record `Wrong Surface — Cloud Work Created` and `Title Attempts on Wrong Surface: 0`;
6. apply the intended title to the verified destination and verify the actual title;
7. send the filled Handoff, verify Delivery Readback, and obtain independent Context Receipt;
8. mark and list the source ordinary Chat as closed/ready to archive only after the lifecycle gate passes;
9. retry idempotently with the same Dispatch ID only when readback proves the action absent; creation uncertainty requires inventory and identity matching before any retry;
10. involve the user only for authentication, CAPTCHA, unexpected permission/security prompts, an ambiguous project/role choice, or an unavailable fresh local surface after the full ladder is exhausted.

Never use Chrome merely to reach ChatGPT. Never ask the user to repeat routine prompts in each child. Never claim success from UI clicks or assistant text without thread and title readback.

### 9. Apply the OKR gate

Use No OKR Required for an isolated, short, single-objective, low-drift task with few clear deliverables.

Return:

- one objective;
- tasks;
- acceptance for each task.

Do not require `okr.md`.

In a No-OKR response explicitly record `okr.md: None` and `New Conversations: None` unless a separate, already-authorized isolation need exists. Multiple conversations, files, or two deliverables never justify OKR by themselves.

Use the minimum O → KR → Goal structure only for long-running, multi-direction, multi-actor, multi-result, or high-drift work. Multiple chats or two deliverables alone do not justify OKR.

Never copy O wording into a Goal. Output `## Objective` and `## Key Results` before `## Goals`; inside every Goal block label `KR / Owner / Artifact / Inputs / Read Scope / Write Scope / Prohibitions / Dependencies / Acceptance / Return / Claim Boundary`—global fields do not count. If a field is unknown, return Missing Context. In planning and conversation mapping, write `Reviewer Allocation: Pending until Review Decision`; never list an independent Reviewer conversation yet. After Review Decision selects Independent Review, run Reuse Existing Reviewer before Fresh.

When Strategy Handoff has passed but no Execution Routing record exists, the current R6 action is exactly `Execution Routing` even if the direct route seems obvious; actual execution/dispatch and Completion are later actions.

### 10. Review and write back

Executor Completion is not approval.

Use an independent Reviewer for changes requiring verification. Return P0–P3 findings and APPROVE / REWORK / RETURN TO STRATEGY.

When a new Reviewer is required, create a fresh independent task. Do not fork the Executor or execution main thread; give the Reviewer only the Goal/contract, artifacts, Completion, evidence, and allowed read scope needed for an unbiased review.

For Review Decision, state `Reuse Existing Reviewer` before `Fresh Independent Reviewer`; the Reviewer is read-only and may not repair the work. For REWORK, return the same Goal, Dispatch lineage, and findings to the original Executor; output `Title Change: No` when the durable role is unchanged, create no competing Executor or second Reviewer, and route the new Completion back through Review.

Only the authorized local Work main task acts as Canonical Writer. Write back after the applicable Review or direct-acceptance gate permits it, then perform a separate Readback. Update an ordinary Chat strategy source only when it still has an active user-facing role; the verified local main remains the control surface.

For low-risk direct acceptance, state the persistence result explicitly: if no Canonical fact or status changes, record `No Canonical Change` and write nothing; otherwise route a separate R8 writeback with exact authorization, allowed targets, and post-write Readback. Never let direct acceptance silently imply persistence.

If the Canonical baseline changed after the Executor's read, stop writeback and preserve the current file, Proposed Delta, Completion, and Review for conflict adjudication. Never claim Canonical Readback.

At Final Acceptance, judge the current Goal separately from broader real-world effect. `Next Cycle` closes the accepted cycle and must output exact fields `New Goal Name / New Objective / New Acceptance` for one distinct Goal; it never keeps the old Goal open or expands its criteria. Return exactly one of Close / Pause / Next Cycle / Rework / Return to Strategy with current-Goal status and Claim Boundary.
When Final Acceptance evidence is incomplete, list the last proven state and explicitly state `Context Receipt ≠ Completion` and `Completion ≠ Review`, every missing proof, and exactly one next evidence action. For every Execute Where Verified action, require direct target/history/file readback and state all non-authorized mutation counts as zero.

## Safety and Claim Boundary

Never claim:

- an ordinary Chat was created when it was not;
- a Chat belongs to a Project without direct evidence;
- Project Instructions were saved without UI Readback;
- a message was persisted merely because it was sent;
- Completion equals Review;
- static mechanics prove user value, long-term stability, or business effect.

Record unavailable UI evidence as `Skipped — User UI Evidence Pending`.

Record absent real-use evidence as `Not Proven — Real Usage Evidence Pending`.

Do not publish, send externally, pay, delete, change permissions, or perform irreversible actions without explicit authorization for the exact target and action.

## Completion Response

Keep the same `当前指令卡` after executing a current step; do not introduce a second top-level response format.

Place the resolved project and stage in the matching card fields. Put the actual mode, actions, files, threads, evidence, skipped/not-proven items, and Claim Boundary in `判断依据` or `标准指令`. Put exactly one next action in `下一步`.
