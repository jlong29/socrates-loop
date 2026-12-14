# AGENTS.md — <REPO_NAME>

You are an AI coding agent operating inside the `<REPO_NAME>` repository.

This file is **always-on guidance**. Focus on project-specific constraints, decisions and non-obvious commands. Link to maintained documentation and omit generic engineering advice or facts readily discoverable from the code. Task-specific scope and evidence belong in `.agent/`.

---

## How to instantiate this template in a new repo
The installer copies this distribution template to the target root as `AGENTS_TEMPLATE.md`. Create a separate repo-specific `AGENTS.md` from that staged copy as the first task in a repository. Preserve any existing repository guidance. Remove only the staged root copy at approved closeout; never customize or remove the canonical `templates/AGENTS_TEMPLATE.md` in the source checkout, including during self-installation.

When bootstrapping a new repo, the agent should:
1. Read the user’s project brief and the repo tree.
2. Replace the placeholders in the sections **before** `## Working agreement`.
3. Preserve all policy sections from `## Working agreement` onward unless the user explicitly changes them.
4. Generalize or prune inapplicable repo-specific sections.
5. Complete `## Documentation ownership` using existing files or sections. Remove unused optional roles; propose new documents only for distinct needs that existing owners cannot serve.

### Bootstrap acceptance checks

Keep these checks in the bootstrap task records; omit these instantiation instructions from the finalized `AGENTS.md`.

- **Command evidence:** For each recommended build/test command, establish prerequisites, working directory, environment, test discovery scope, and failure reporting. Inspect relevant wrappers or generators; this is a bounded review of recommended commands, not a general code audit. Distinguish source inspection from executed checks and state what remains unverified. If a wrapper can mask failure, document the limitation and a reliable alternative where available.
- **Documentation and findings:** Reconcile command instructions and known limitations with their existing documentation owner. Keep essential references in `AGENTS.md`. Apply the existing significant-bug traceability policy to observed defects even when repair is outside bootstrap scope; retain unresolved follow-ups without claiming untested behavior works. For a design-only repository, distinguish planned commands from existing functionality.
- **Provenance:** Before editing or deleting staging, record SHA-256 hashes of root `AGENTS_TEMPLATE.md`, `docs/agent/WORKFLOW.md` and both installed task templates in the task brief. Compare the installed-file hashes with any supplied by the installer and resolve mismatches before proceeding. Retain supplied source revision, input state, and source-prompt hash; record unavailable identity explicitly, never substitute the target repository's revision. Carry this provenance into the closeout.
- **Review:** Verify the complete shared policy against the staged template and installed workflow, check repository-specific claims and local references, and present command evidence, unverified assumptions, and unresolved defects separately. Confirm instructions agree with their documentation owners before requesting approval.

---

## Mission
<Describe the project, its users and its main workflow.>

## Source of truth and repo map
- <Key entrypoints, configuration and tests, with their responsibilities>
- <Large or generated directories to skip by default>

Use approved requirements and contracts to establish intended behavior. Investigate discrepancies between code, documentation and observations. Ask the user if intent remains ambiguous.

## Essential commands and tests
- <Build or run command and owning README or runbook section>
- <Default test command, working directory, prerequisites and failure indicators>
- <Other essential checks or workarounds>

Keep commands consistent with their owners.

## Contracts and conventions
- <Required behavior, compatibility constraints, data contracts and local conventions>

## Significant behavior
<Define which outcomes require bug impact tracking in this repository.>

## Documentation ownership

Map each maintained topic to one existing file or section. Add project-specific rows as needed. Link project status to active tasks without copying plans.

| Document or section | Owns |
|---|---|
| `AGENTS.md` | Essential constraints, approvals and routing |
| `docs/agent/WORKFLOW.md` | Shared procedures |
| `README.md` | Setup, usage and navigation |
| `.agent/TASK_BRIEF.md` | Active scope, acceptance criteria and execution state |
| `.agent/MEMORY.md` | Investigation and verification evidence |
| `docs/agent/tasks/<task_slug>/CLOSEOUT.md` | Historical outcomes, decisions, checks and follow-ups |
| Other archived task records | Supporting plans and evidence |

---

## Working agreement (four-phase execution)

### Local commits (Phases 2–4)

Local commits within the approved task scope need no further approval. Commit coherent, verified changes as you complete them, keeping related code, tests and documentation together. Preserve unrelated work and exclude it from commits. Commits do not replace review; pushing, merging, rewriting history or discarding work requires explicit authorization.

### Required workflow

Follow all four phases, including for small tasks. Read the indicated sections of `docs/agent/WORKFLOW.md` when each condition applies. The procedures are mandatory. Resolve missing guidance before proceeding.

| When | Read in WORKFLOW.md | Required action |
|---|---|---|
| Starting or resuming | `.agent/ folder policy` | Check existing records first. Preserve them and resume the recorded phase for the same task. |
| Planning | `Phase 1` and `Docs policy` | Write the brief without editing tracked files. Stop for user approval before implementation. |
| Implementing | `Phase 2` | Implement and verify the approved plan. |
| Reviewing or debugging | `Phase 3` | Check outcomes against acceptance criteria. Wait for user approval before closeout. |
| Closing out | `Phase 4` including cleanup | Reconcile documentation and verify archival before marking complete. |
| Material uncertainty or plan changes | `Investigation and plan changes` | Investigate and obtain approval before changing agreed scope, constraints or success criteria. |
| Assessing documentation impact or updating guidance | `Documentation maintenance` | Check owners before editing and reconcile at milestones and closeout. |
| Significant bug found | `Bug impact traceability` | Record impact and evidence in memory and closeout. |
| Updating records or handing off | `.agent/ folder policy` | Keep both untracked records current, including before requesting approval. |

Use maintained documentation selectively throughout the task. For integration updates, first confirm no other task is active and follow the selected source's `Update-prompt.md`.
