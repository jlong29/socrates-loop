# Zero prompt for repo setup

## Existing Repo

Read the staged root `AGENTS_TEMPLATE.md` and follow its four-phase working agreement:

1. **Plan:** Use the staged routing table to read the applicable sections of `docs/agent/WORKFLOW.md` at each step. Inspect the repository and existing documentation without editing tracked files. Initialize `.agent/` as directed by Phase 1. Write a task brief for creating a repo-specific root `AGENTS.md`, mapping documentation ownership to existing files or sections. Include the template's `Bootstrap acceptance checks` and record source provenance as directed there; stop for approval.
2. **Implement:** Create or reconcile root `AGENTS.md` from the staged template, preserving existing repository guidance. Follow the template's instantiation instructions: customize repository guidance and ownership, prune unused roles, and preserve all policy from `## Working agreement` onward unless the user explicitly changes it.
3. **Review:** Present evidence for the bootstrap acceptance checks, report verification gaps, and correct problems found during review. Wait for approval.
4. **Close out:** Remove only the staged root `AGENTS_TEMPLATE.md`, retain `docs/agent/WORKFLOW.md`, the finalized root `AGENTS.md` and all canonical source files under `templates/` if present, and complete Phase 4 reconciliation and archival.

## New Repo with design specification

Read the staged root `AGENTS_TEMPLATE.md` and `MY_DESIGN.md`, then follow the template's four-phase working agreement:

1. **Plan:** Use the staged routing table to read the applicable sections of `docs/agent/WORKFLOW.md` at each step. Inspect the design and existing repository files without editing tracked files. Initialize `.agent/` as directed by Phase 1. Write a task brief for creating a repo-specific root `AGENTS.md`, identifying applicable documentation owners and unmet needs. Include the template's `Bootstrap acceptance checks` and record source provenance as directed there; stop for approval.
2. **Implement:** Create or reconcile root `AGENTS.md` from the staged template, preserving existing repository guidance. Follow the template's instantiation instructions: customize repository guidance and ownership, prune unused roles, and preserve all policy from `## Working agreement` onward unless the user explicitly changes it. Base guidance on the design without presenting unimplemented files or commands as existing functionality.
3. **Review:** Present evidence for the bootstrap acceptance checks, report verification gaps, and correct problems found during review. Wait for approval.
4. **Close out:** Remove only the staged root `AGENTS_TEMPLATE.md`, retain `docs/agent/WORKFLOW.md`, the finalized root `AGENTS.md` and all canonical source files under `templates/` if present, and complete Phase 4 reconciliation and archival.
