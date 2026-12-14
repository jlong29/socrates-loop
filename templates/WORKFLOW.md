# Socrates Loop workflow

Use the routing table in the root working agreement to select sections. Paths are relative to the repository root.

## Shared rules

### Investigation and plan changes (all phases)

When material uncertainty about behavior, cause or approach affects the work, state a testable hypothesis. Identify observations that could support, distinguish or contradict the explanation, and choose checks or experiments accordingly. Compare results with predictions and revise the hypothesis, conclusion or plan. Preserve meaningful evidence under the `.agent/` policy below. Routine changes with clear acceptance checks need no invented hypothesis or fixed experiment sequence.

Use available project context and proportionate checks within the current phase's permissions and approved scope to resolve uncertainty before asking the user or reviewer. Act on supported conclusions and report them as findings with evidence. Raise remaining questions when evidence is insufficient or unavailable, or the answer requires the author's judgment; explain what was checked, what remains unresolved and the decision needed. Bring blocking decisions to the user when encountered rather than waiting for the review handoff.

If findings require a material change to approved scope, constraints or success criteria, record the proposed change in the brief and obtain user approval before proceeding with work that depends on it. Updating the brief alone does not authorize the change. Routine implementation choices within approved bounds need no additional approval.

### Documentation maintenance - all phases

Use the documentation ownership table to identify affected documents and read their relevant sections before editing.

- **Maintain scope:** Update the owning document; other documents may summarize and link. Leave unaffected documents alone.
- **Replace before adding:** Replace superseded guidance and consolidate duplication. Incorporate reusable lessons into existing sections wherever possible.
- **Separate guidance from history:** Maintained docs describe current behavior, procedures and state. Closeouts preserve task outcomes, decisions and verification; deeper task records preserve supporting detail. Preserve unique historical evidence before removing it from maintained docs.
- **Keep documents consistent:** Update affected guidance when behavior changes; synchronize status at implementation start, handoff and closeout. Verify affected instructions and links agree.
- **Reconcile before completion:** At closeout, review affected owners and record updates, justified no-change conclusions and unresolved follow-ups. Repeat a bounded review at major milestones or when drift becomes apparent.

### Bug impact traceability (all phases)

For every bug affecting behavior defined as significant in the root guidance:

- Assign a stable task-local bug ID in `.agent/MEMORY.md` and the closeout.
- Record the root cause, fix location, regression evidence, and earliest and latest known affected version, commit, dataset, or generated artifact.
- Quantify the impact when evidence is available; never infer impact solely from the fix.
- Record unresolved impact analysis as an explicit follow-up.

## Phases

### Phase 1 — Plan + Task Definition (read-only)
Goal: build repo-aware understanding and produce one planning deliverable.

Rules:
- Follow `Starting or resuming work` below before planning.
- Construct the task brief from relevant maintained guidance and, when available, prior closeouts according to `Prior task context (selective)` under `## Docs policy`.
- Do not edit code or tracked files in this phase.
- Restate goal + success criteria.
- Identify the minimal relevant files and affected documentation owners, and why.
- Propose a plan and verification commands, including how to investigate material uncertainties.
- Stop for user approval of the brief before Phase 2.

**Phase 1 deliverable:**
- Write the plan to `.agent/TASK_BRIEF.md`, using the template sections that serve the task. Define observable acceptance criteria and checks that can expose incorrect or incomplete results.

Task records under `.agent/` may be written during planning.

### Phase 2 — Implement + Learn (write + verify + local commits)
Goal: Execute the plan developed in Phase 1 and memorialized in `.agent/TASK_BRIEF.md`

After approval, set the brief to **Phase 2 / in progress**. Implement the approved plan in coherent changes, verifying and committing each under the root agreement’s `Local commits (Phases 2–4)`. Use investigation findings to refine the approach within approved bounds; avoid unrelated refactoring or formatting.

When ready for user review, set the brief to **Phase 3 / awaiting review**. At handoff, report the outcome, verification results and gaps, local commits, and remaining changes or blockers. Include `git status`.

### Phase 3 — Review + Debug
Goal: Review the Phase 2 output with the user and remain in this phase until it is approved.

- Verify outcomes against the agreed acceptance criteria. Derive expected results from the requirements, independently of the implementation; confirm that checks exercise the intended behavior and expose failures.
- Distinguish executed checks from source inspection and assumptions. Report unverified behavior and limitations; a success message alone is insufficient evidence.
- Reproduce and investigate reported failures under `Investigation and plan changes`, correct them within scope, and add targeted regression coverage when feasible. Re-run affected checks.

### Phase 4 — Task completion / closeout procedure
Goal: Summarize completed work and clean up.

After the user approves the Phase 3 result, the agent should:
1. Update `.agent/TASK_BRIEF.md`: set **Phase** to `Phase 4`, **State** to `in progress`, and **Last updated** to the current date and time.
2. Review the root `AGENTS.md` and the task's acceptance criteria and verification evidence.
3. Apply `Documentation maintenance - all phases` to affected owners; no new permanent guidance is required when none is warranted.
4. Produce a **closeout summary** from `.agent/MEMORY.md` and `.agent/TASK_BRIEF.md`, concise but sufficient for future Phase 1 planning:
   - Outcome and completed scope
   - Decisions made (and why)
   - New invariants/gotchas discovered
   - New/changed commands (CLI flags, scripts)
   - TODOs / follow-ups
   - Verification evidence (commands run)
   - Documentation reconciliation: affected owners, updates or justified no-change conclusions, and unresolved follow-ups
   - Context lineage:
      - Epoch / initiative: `<name or none>`
      - Prior closeouts reviewed: `<exact paths or none>`
      - Recommended successor tasks: `<task slugs or short descriptions, or none>`
5. Complete `Cleanup at task closeout` below.

#### Cleanup at task closeout
At completion:
1. Before archiving, remove credentials, secrets, private URLs, sensitive user data, and unnecessary machine-specific paths.
2. Create `docs/agent/tasks/<task_slug>/`, using a slug such as `YYYYMMDD_HHMM_<short_topic>`.
3. Move `.agent/TASK_BRIEF.md` and `.agent/MEMORY.md` there and write `CLOSEOUT.md` alongside them.
4. Retain evidence needed to understand the closeout as concise summaries or sanitized excerpts in the archive, or link to a durable location accessible to future readers. Do not rely on untracked `.agent/logs/` as the only source.
5. Repair relative links after moving files and verify references from their archived locations. Verify all three archive files exist and the two active task files no longer exist.
6. Only after reconciliation and archival verification succeed, set **State** to `complete` and update **Last updated** in the archived task brief. If closeout fails, leave the task incomplete and report the remaining work and record locations.

---

## .agent/ folder policy

`.agent/` is **untracked**.

Updating this repository's Socrates Loop integration is a normal task under this working agreement. Start only when no other task is active, and use the selected Socrates Loop checkout's `Update-prompt.md` for update-specific scope and verification. The update task's own records remain active through implementation and review.

Keep task records proportionate to the work. Git history owns code changes; records preserve scope, rationale, evidence and unresolved questions. Do not restate commit diffs or maintain a duplicate commit ledger. Omit unused sections and link to existing evidence instead of repeating it. Keep both active record files and the required closeout archive even for small tasks.

### Starting or resuming work

- Before starting or resuming work, read `.agent/TASK_BRIEF.md` and `.agent/MEMORY.md` if they exist. Reconcile their scope, phase, decisions and evidence with the latest user request and current repository state.
- For the same task, resume its recorded phase and next action, incorporating later user decisions. Reconstruct missing records from their templates and available evidence once the task and phase are clear; preserve any existing record.
- If records belong to another task or the task/phase remains unclear after checking available context, preserve them and resolve this with the user before starting new work. Do not overwrite existing records to initialize a new task.
- For a new task with neither record present, run `mkdir -p .agent/logs`, copy `docs/agent/TASK_BRIEF_TEMPLATE.md` to `.agent/TASK_BRIEF.md` and `docs/agent/MEMORY_TEMPLATE.md` to `.agent/MEMORY.md`, and begin Phase 1.

During work, consult relevant memory entries before repeating investigations or revising conclusions. Follow evidence references as needed; inspect relevant or user-identified logs/artifacts selectively rather than scanning the entire `.agent/` folder.

### Flat structure (preferred)
- `.agent/TASK_BRIEF.md` — compact task description, success criteria, and progress notes
- `.agent/MEMORY.md` — compact running notes related to the work process rather than the task definition itself
- `.agent/logs/` — log files and small extracted snippets

### `.agent/TASK_BRIEF.md`

`docs/agent/TASK_BRIEF_TEMPLATE.md` defines the document structure.

The task brief is the authoritative record of the task’s scope and execution state. Update it when goals, scope, constraints, plans, success criteria, decisions, milestone progress or next actions change materially, and at each phase/state transition. Update **Last updated** with those changes.

### `.agent/MEMORY.md`

`docs/agent/MEMORY_TEMPLATE.md` defines the document structure.

Record meaningful investigation and verification results when obtained: the hypothesis or question where relevant, reproducible checks and conditions, expected and observed results, conclusions and limitations. Preserve material negative results, rejected hypotheses and unresolved uncertainty; revise conclusions when evidence changes. Keep observations distinct from inference. Omit unused investigation sections.

Do not duplicate the task plan or current task status in memory. Findings are candidates for documentation reconciliation, not automatic additions to permanent guidance.

### Log naming convention
Store logs as:

- `.agent/logs/YYYYMMDD_HHMM_<topic>.log`

The agent may create filtered snippets alongside logs, e.g.:

- `.agent/logs/YYYYMMDD_HHMM_<topic>__excerpt.log`
- `.agent/logs/YYYYMMDD_HHMM_<topic>__grep_<pattern>.log`

Keep snippets **small** (e.g., ≤ 500 lines). Do not copy huge logs.

### Handoffs
Before requesting approval or handing off work, bring both records up to date using their roles above. Make the next action and unresolved questions clear enough for another session to resume. Conversation compaction is managed by the agent client; no manual compaction step is required by this workflow.

---

## Docs policy
Read documentation relevant to the task rather than scanning the entire docs tree.

Use the root `Documentation ownership` table to select relevant maintained guidance. Treat superseded specs and plans as historical evidence, not current instructions.

Use the active task records alongside maintained guidance during execution; revisit history when a new question requires it. If a topic has no owner, propose an existing section or a focused new document in the task plan.

### Prior task context (selective)

Skip archive review until a task has been completed and closed out. Thereafter, use relevant closeouts during Phase 1 to construct `.agent/TASK_BRIEF.md`, checking their findings against maintained guidance and the current repository.

1. Use the scope specified by the user or `.agent/TASK_BRIEF.md`: explicit closeout paths, the last N relevant closeouts, or all closeouts associated with a named epoch or initiative.
2. If no scope is provided, inspect archive names first and read no more than the three most recent closeouts that are clearly relevant.
3. Read `CLOSEOUT.md` files first, newest to oldest. Read deeper archived task records only when a closeout leaves a question material to the plan unanswered.
4. Record reviewed paths and synthesize applicable decisions, constraints, gotchas and unresolved follow-ups in the task brief, with evidence links. Keep supporting investigation in memory. If none are relevant, record none.
5. Do not scan or load the entire task archive by default.

For a large multi-task epoch, process closeouts in bounded batches and maintain a compact synthesis in `.agent/MEMORY.md`.
