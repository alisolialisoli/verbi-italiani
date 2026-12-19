# Project operating instructions

## Owner policy — GitHub and external backups (2026-12-15)

Applies to all contributors, ChatGPT, Claude, and automation.

- GitHub is the owner's version-controlled project archive and organization system: preserve source code, meaningful results, documentation, provenance, decisions and reproducibility instructions in Git. Do not create redundant backups of a GitHub repository inside GitHub itself (Actions artifacts, Releases, Packages, LFS, or committed repository-wide ZIPs/bundles).
- If an independent backup is genuinely necessary, prepare it outside GitHub (on the owner's computer or authorized compute/storage infrastructure) for the owner to download and keep offline, or upload it directly to the owner's approved private Google Drive location if access and data-sharing rules permit. Use the existing authorized destination if known; otherwise ask before transferring restricted data or selecting a new destination. Do not use GitHub Actions as a backup staging area.
- For a full Git backup, prefer a verified mirror/bundle covering all accessible refs and history; include separately any needed Git LFS objects, submodule content, or other non-Git data, and document what is and is not included (e.g. issues, PR discussions, release assets and settings). Record date, repository, commit/ref inventory, SHA-256 checksum, verification/restore instructions and external storage location in a small Markdown manifest in GitHub; never commit credentials or expiring download tokens. Verify the archive and external copy before deleting any temporary source.
- Do not schedule recurring repository backups, upload duplicate outputs, or create paid usage without the owner's explicit approval. Keep necessary automated validation lightweight and temporary artifacts minimal, normally with one-day retention; preserve unique scientific evidence durably before any cleanup.
- This policy concerns redundant repository backups, not original scientific data, unique reproducibility evidence, or version-controlled research results. Preserve these in accordance with existing project-specific policies and institutional restrictions; do not delete, relocate or weaken them to save storage. Where a previous instruction requires a duplicate GitHub-hosted backup, this policy supersedes that instruction only.

## AI Context and Usage Optimization — Mandatory

The project owner has limited short-term and weekly AI usage. All AI assistants must minimize unnecessary context processing and repeated work. Save usage by reducing redundant reading, analysis, and execution, not by weakening scientific reasoning, validation, or documentation. These rules supplement the repository's existing instructions and do not authorize actions that those instructions restrict.

### 1. Start every new project conversation with the repository instructions

- Read the applicable `AGENTS.md` and `collaboration/CURRENT.md` at the start of every new project conversation. If the repository uses a different handoff file, read that file instead. If no handoff exists, report that rather than guessing the current state.
- Confirm the repository, branch, relevant commit, current objective, and any active jobs or unresolved checks before making changes.
- Use the handoff as an index, not as proof. Verify consequential claims against the linked code, receipts, data, or reports. If sources disagree, inspect the relevant material and explain the discrepancy.

### 2. Continue here until there is both real progress and a reason to switch

- Treat a continuation prompt as an instruction to resume the work in this chat, not as a request to prepare another handoff. After reading the required repository files, take the next authorized action here.
- Before proactively recommending another chat, complete and verify a meaningful step in the current chat, such as a scientific check with a recorded finding, a task-specific implementation with validation, or a decision grounded in newly verified evidence. Reading the handoff, restating the plan, summarizing earlier work, or writing a continuation prompt does not count as progress. Never invent work, weaken validation, or bypass approvals to satisfy this rule.
- After that progress, recommend a new chat only if there is a separate reason to switch: a completed milestone with a genuinely distinct next task, or conversation history that is now burdensome and no longer needed for the next step. A new review number, a long conversation by itself, or the end of a reply is not a reason to switch. Keep a connected investigation in the same chat.
- If blocked, explain the specific blocker and the next required input or approval in the current chat. Do not send the owner to a new chat to deal with the same blocker. If the owner explicitly requests a switch, honor it and preserve the current state without claiming progress that did not occur.

### 3. Preserve the work before handing it off

Before recommending a new chat:

- Preserve completed code, inputs, results, diagnostics, and evidence needed to reproduce the work. Commit completed, reviewable changes when authorized under the repository's existing rules. Do not push, merge, delete, upload, or commit raw data merely to make a handoff portable.
- Update `collaboration/CURRENT.md` or the repository's designated status file. Record what was completed, what remains, which results were verified and how, scientific assumptions and limitations, and the next concrete step.
- Record exact branch and commit references, evidence paths, relevant checksums, and active job IDs with the time and source of their last verified status. Distinguish planned, submitted, running, completed, and scientifically validated work.
- Give the owner a short, ready-to-copy continuation prompt: objective, starting commit or evidence, next step, validation required, and anything that must not be changed or repeated.

### 4. Avoid unnecessary context processing and repeated execution

- Read only the files needed for the task. Start with manifests, diffs, summaries, and targeted log ranges. Read the full source, log, or data when the shorter evidence is insufficient, contradictory, or relevant to a consequential conclusion.
- Reuse verified results when the relevant code, input, configuration, numerical settings, and runtime still match. If any relevant dependency changed, or if the previous evidence does not answer the current question, rerun the affected checks.
- Before submitting or retrying cluster work, check existing run directories, job IDs, scheduler state, and receipts to avoid duplicate simulations. If only post-processing failed and the simulation outputs are intact, repair or rerun the analysis rather than the simulation.
- Prefer concise progress reports and targeted diagnostics. Avoid repasting unchanged logs or repeating earlier explanations. Keep complete logs and evidence at their documented locations so they remain available for audit.

### 5. Never trade scientific rigor for lower usage

- Do not silently reduce resolution, sample size, scan coverage, numerical precision, or test coverage. Do not weaken acceptance criteria or skip convergence, uncertainty, or reproducibility checks where they are needed.
- Match the depth of work to the stakes. Use lightweight checks for routine status and formatting; use deeper reasoning and independent checks when a physics interpretation, numerical change, novel result, or hard-to-reverse decision warrants them.
- Use cheap pilots or analytical screening before expensive runs when appropriate. Label those results as preliminary; they do not replace full validation. If resources are insufficient for a necessary check, state what remains unverified instead of presenting it as complete.

### 6. Recommend a clean restart only when it is ready

- Apply the progress and boundary requirements in section 2 and complete the handoff in section 3 before proactively recommending a restart. Explain what was completed in this chat and why the next task no longer needs it, then provide one short continuation prompt.
- Do not automatically create a new chat, ask the owner to copy the same handoff again, or repeat a restart recommendation as a routine end-of-reply action. If the owner chooses to stay, continue here unless they say otherwise.

### 7. Make only verified claims about AI usage

- Do not claim access to exact remaining usage unless it is available and verified for the current account and usage window. Distinguish measured usage from an estimate.
- A new chat can reduce the amount of old context processed, but it does not reset or increase any allowance. Do not promise a specific savings, cost, or task count without evidence.
