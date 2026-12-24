---
name: spec-to-ship
description: "Execute one documented milestone, phase, sprint, iteration, or step from planning through implementation, quality gates, real app verification, checkpointing, and review-ready handover. Bootstrap missing roadmap/spec documentation before feature code; preserve existing project conventions and support cross-session continuation. Use for /spec-to-ship with a milestone id, /spec-to-ship init, or requests such as 'implement phase X', 'work on step N', 'complete the sprint', or 'set up docs/phases for this repo'. Do not use for one-off fixes or edits outside a planned phase."
---

# /spec-to-ship — Docs-first project executor

Manage a project from documentation to handover: spec before code, gates before claims, a review gate before the next phase. Two modes:

- **Execute mode** (default): the repo has docs and a roadmap — run one milestone from kickoff to review-ready.
- **Bootstrap mode** (`/spec-to-ship init`, or auto-detected): the repo lacks the needed docs — build them first. Docs are Milestone 0; no feature code ships until they exist.

## Hard gates (these override every step below)

**Precedence.** The user's instructions and the project's rules override this skill's defaults, such as branch names and commit timing. Say which default you dropped. They never turn an unrun check into a PASS. Example: if the user says "commit only when I ask", do not commit per task; keep the checkpoint on disk and ask for a commit when the clean-checkout check needs one. Until then that row is `BLOCKED(commit not approved)`.

**Before the first source edit:**

1. **Intake.** If the request mixes unrelated topics, or has no roadmap entry or phase spec, split it into milestones and confirm the split with the user. One milestone per session.
2. **Branch.** Create or resume the milestone's branch from the agreed base. Never keep working on an unrelated branch. Handle existing uncommitted work as described in Operational safeguards.
3. **Plan approval.** Show the plan (tasks, files, new spec docs, open questions) and wait for an explicit yes, as step 3 describes. Small or "clear" requests are not an exception. Spec docs may be drafted before the yes.

**Before you say done.** Use the words COMPLETE and review-ready only when all of these hold:

- The correctness and over-engineering reviews covered the final diff, and so did the security review if step 6 requires it. A direct review counts when the tool is unavailable, with its scope recorded.
- Every required row in the evidence table says `PASS`, or `N/A` with an allowed reason. If you could not run a required check, write `BLOCKED(<reason>)`, use a non-complete status, and put that line first in the handover.
- Every fix that came from a review was rebuilt and retested.

**At kickoff,** write a task list: branch, plan approval, each task, gates, each review, the memory entry, and the handover. An open review item means the milestone is not done.

## Operational safeguards

Read [operational safeguards](references/operational-safeguards.md) before baseline commands or repository changes in either mode. Apply its change-isolation and commit checks throughout, its verification checks at the final gates, and its recovery procedure when execution stalls. Successful past sessions do not waive these checks. A skill reduces risk; it cannot guarantee compliant execution, complete tests, or a working external environment.

Preserve the workflow's three entry paths: greenfield documentation bootstrap, checkpoint continuation, and onboarding into an existing codebase. Use the repository's conventions and baseline evidence; do not demand a clean original checkout, discard existing work, or rebuild the project to fit this skill.

## Result block

End every run, in either mode, with this block after the handover. People, CI jobs and scripts can then read the same final state. Nothing else is required to consume it.

| Status | Meaning |
|---|---|
| `COMPLETE` | Every required check passes on the delivered state (step 9), or the Bootstrap doc set is validated and approved. |
| `PARKED` | The run stopped on purpose: a human decision, a usage limit, an invalid plan, or a missing approval. |
| `BLOCKED` | A required check or prerequisite is unavailable (hardware, keys, network, service), so the environment must change. |
| `FAILED` | A required check ran and failed, and no fix is available in this session. |

If more than one non-complete status applies, use the first match in this order: `FAILED`, `BLOCKED`, `PARKED`. All three follow the stop procedure in Failure and rework paths. A run-level `BLOCKED` is separate from a check-level `BLOCKED(<reason>)` row in the evidence table.

For Execute, required checks include the runtime gates below. For Bootstrap, `GATES` refers to documentation validation (required roles, consistent scope/contracts, recorded setup gaps, and user approval); seed its evidence table in the memory log. Use `BOOT: NOT_RUN` and `DESIGN_CHECK: N/A(documentation only)` when no app/UI exists, and state that runtime was not validated in `REASON`. These are not required runtime gates for this documentation milestone and do not alone prevent `COMPLETE` after approval. `REVIEW` reflects document approval in Bootstrap. Never use this exception for an implementation milestone with an unavailable app.

```text
STATUS:
COMPLETE | PARKED | BLOCKED | FAILED

MILESTONE:
<id>

COMMIT:
<hash or NONE>

GATES:
PASS | FAIL | PARTIAL

BOOT:
PASS | FAIL | NOT_RUN

REVIEW:
PASS | FAIL | NOT_RUN

DESIGN_CHECK:
PASS | FAIL | N/A(<reason>)

EVIDENCE:
<path of the memory-log entry holding the Verification evidence table>

HUMAN_DECISION:
YES | NO

NEXT_ACTION:
<exact next action>

REASON:
<concise explanation>
```

## Companion skills (use if installed, skip gracefully if not)

This skill orchestrates; these sharpen specific steps. Before each use, check the skill exists in the available-skills list — never guess.

**How companions are referenced:** always by **name against the available-skills list** at runtime — never by install path, and plugin-namespaced variants count as present (`ponytail:ponytail` satisfies `ponytail`). The Source column is only for installing what's missing.

**Preflight install (during orientation, after recording repository state):** compare this table against the available-skills list. If any are missing, offer to install them once, in a single batch, using each row's Source — then continue. If the user declines or install isn't possible, do the step yourself and move on. Never vendor copies of these skills into this one: they update independently, and a bundled copy is a stale fork by next month.

| Skill | Source | Where in the flow | What it adds |
|---|---|---|---|
| `find-skills` | `npx skills add vercel-labs/skills --skill find-skills` ([skills.sh](https://skills.sh/)) | Bootstrap step 1; Execute step 3 (Plan) | Search the skills ecosystem before hand-rolling a capability a battle-tested skill already covers |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Bootstrap step 1; Resilience §3 | Semantic knowledge graph of the repo/docs — cheap orientation queries instead of file reads |
| `prompt-master` | `npx skills add https://github.com/nidhinjs/prompt-master --skill prompt-master` | Bootstrap step 3 | Turn interview answers into an optimized doc-generation brief |
| `ponytail` | plugin: `/plugin marketplace add DietrichGebert/ponytail`, then install `ponytail` | Execute step 5 (Implement) | Enforce the simplest implementation that works — YAGNI, stdlib-first, no speculative abstraction |
| `ponytail-review` | same ponytail plugin (bundled) | Execute step 6 (Gates) | Over-engineering review of the milestone diff: what to delete or simplify |
| `/security-review` | built into Claude Code — no install; needs a resolvable `origin/HEAD` | Execute step 6 (Gates), conditionally | Security review — ponytail does **not** do security; this does |
| `/code-review` | built into Claude Code — no install | Execute step 6 (Gates) | Correctness-bug review of the branch diff |

## Inputs

- **Milestone id** from the argument (`M5`, `Phase 4`, `Sprint 7`, `step 3`). If missing, find the next unstarted one in the roadmap and confirm it with the user before writing code.
- **The docs — roles, not filenames.** Locate whatever fills each role, in this order: the **briefing** (`AGENTS.md` / `CLAUDE.md` / `CONTRIBUTING.md`), the **memory log** (`docs/ai/MEMORY.md`, `NOTES.md`, a changelog-style log — newest entry is current state), the **roadmap** (root `ROADMAP.md`, `docs/*roadmap*`, `DEVELOPMENT_PLAN.md`, `docs/00-*map*`), then the **phase spec** for this milestone — which may be a separate doc *or* a sufficiently detailed section inline in the roadmap (goal + tasks + definition of done is enough). ADRs count as the technology-decisions doc. Adopt the conventions you find; never restructure existing docs into this skill's default layout. If `graphify-out/` exists, `/graphify query` is allowed for orientation, but the phase spec itself must be read raw — it is the contract.
- **Missing docs?** Only a missing **roadmap or phase spec** forces Bootstrap mode — do NOT improvise a plan from the code; tell the user why and return to Execute once docs exist and are approved. A missing *briefing* alone is a gap, not a mode switch: note it, continue Execute, and offer to write one at the handover.

## Bootstrap mode — build the docs first

Goal: produce just enough documentation that a fresh session (or a cheaper model) can run Execute mode without guessing. Not a wiki — a working contract.

**Perspective rule (applies to every doc written):** capture the **what** (the feature/behavior), the **why** (the decision and its rationale), and the **how** (approach, contracts, constraints). Never line-by-line implementation detail — code documents itself; docs document intent.

1. **Understand the repo before asking anything.**
   - If `graphify-out/` exists: query the graph first (`/graphify query`, `graphify-out/wiki/index.md`) to map architecture, entry points, subsystems, and existing conventions. Verify anything load-bearing against real files.
   - If not: offer `/graphify .` for large repos; otherwise map it with Glob/Grep/targeted Reads.
   - Record the repository/branch/HEAD and existing changes first (Operational safeguards). Run the real build/test commands once to learn the baseline: inspect test discovery, skips, exit codes, and environment requirements as well as failures. If the project defines none, run the closest smoke check (build it, invoke it once) — and defining gates becomes part of the doc set in step 4. Label unavailable checks as blocked; bootstrap can still document the gap without claiming the app passes.
   - If `find-skills` is installed: note the project's domain (e.g. PDF handling, Excel, 3D, payments) and search for existing skills covering it — a found skill becomes a technology decision in step 4, not custom code in some future milestone.
2. **Interview the user — the great questions.** Ask only what the code can't answer, in one batch (AskUserQuestion or a compact list); one follow-up round is allowed where an answer was thin. E.g.:
   - What is this project *for*, and who uses it? What does "done" look like?
   - What's in scope for the next 1–3 milestones vs. explicitly out of scope?
   - Which decisions are already made and binding (stack, libraries, providers, formats)? Which libraries were *rejected*, and why?
   - What are the contracts that must not silently change (persisted files, schemas, APIs, CLI flags)?
   - What are the quality gates ("done" = which tests, lint, boot check)? Any live/paid tests to never run?
   - Any known landmines, ⚠️ perishable facts (model IDs, endpoints), hardware/keys constraints?
3. **Compose the doc-generation brief.** Distill the repo map (step 1) + interview answers (step 2) into a single brief that will drive the doc writing: project purpose, audience, scope, binding decisions, contracts, gates, landmines, and the perspective rule. If `prompt-master` is installed, invoke it to optimize this brief as a prompt; either way, save the result to `docs/ai/BOOTSTRAP_BRIEF.md` so the doc set is reproducible and auditable, then write the docs *from the brief*.
4. **Write the doc set** (small, numbered, each with a one-line purpose header). **Conventions rule:** if the repo already has doc conventions — a different docs layout, ADRs, a differently-named memory/changelog file, its own task-ID scheme — adopt those and map the roles below onto them; never restructure existing docs to match this list. The layout below is the *default for greenfield repos only*:
   - `AGENTS.md` — briefing: reading order, unbreakable rules, verification commands. (`CLAUDE.md` points to it.)
   - `docs/00-roadmap.md` — milestones M1…Mn, each with goal, task IDs (T-numbers), definition of done, and **dependencies on other milestones** (so independent ones can run in parallel later). **Size rule:** a milestone must fit one session — one subsystem, roughly 3–6 tasks; if it won't fit, split it in the roadmap now.
   - `docs/NN-<area>.md` phase/spec docs — what/why/how per feature area; binding decisions get D/TD numbers; verify-at-implementation facts get ⚠️.
   - `docs/04-technology-decisions.md` (or equivalent) — accepted and **rejected** dependencies with reasons (skills found in step 1 count as accepted technology).
   - `docs/ai/MEMORY.md` — memory log seeded with a "Current state" entry.
   - For an existing codebase, docs describe reality first (as-built), then the plan; flag any place code contradicts stated intent.
5. **Review gate.** Present the doc set; the user approves or edits. Do not start M1 until approved. Docs are commit-worthy (project conventions; default `docs/<area>-<short>` branch, Conventional Commits) when the user says so. Record document validation and known runtime/setup gaps; an empty greenfield repo does not need a fabricated app/test run to complete its approved documentation milestone. Once approved and committed, if graphify is installed, offer to run `/graphify .` on the repo so the doc set is semantically searchable before M1 starts (Resilience §3).

## Token discipline (this skill must be cheap to run)

A milestone must NOT burn a whole context window on reading. Rules:

- **Read sections, not documents.** Use the doc map / table of contents to pull only the sections the phase doc cites. Never read a full spec "for background".
- **Memory log: newest entries only.** Read the "Current state" section and the decision entries touching this milestone's subsystem; skip the rest.
- **Targeted tests while iterating** — run only the area you're touching, with the project's own runner (`pytest tests/unit/<area> -x`, `npm test -- <pattern>`, `cargo test <module>`, `go test ./<pkg>`); run the **full required suite against the final code/configuration state**. Reuse that result only while its inputs remain unchanged; fixes from reviews or boot checks require affected checks again, including the full suite when shared behavior/configuration or the project rules require it. Never paste full passing-test output — report counts and log paths; paste only sanitized failures.
- **Don't re-read files already in context.** Quote only the lines that matter.
- **One milestone per session** (Bootstrap counts as a milestone). The memory-log entry (step 8) is the handoff — it must let a fresh session (or `/clear`) resume without re-reading history.
- **Companion skills are surgical, not ambient.** Invoke each at its designated step; repeat a review only when subsequent changes invalidate its findings, focusing on the changed scope.
- **Model routing:** follow the Model selection section below — cheap models for high-volume mechanical work (via subagents), the strongest model where decisions are made, and a suggested main-model switch at the plan/build boundary.

## Model selection — right model for the right task

Two levers exist, and they differ in who controls them:

- **The main session model is the user's choice — never switch it silently.** Suggest a switch at most twice, at the natural boundaries: after plan approval ("Sonnet-class is enough from here; the plan, docs, and gates carry the quality") and at the next milestone's kickoff ("planning benefits from the strongest model"). One suggestion each, then drop it; skip silently when headless (Failure and rework paths, "No user available").
- **Subagent models are this skill's choice.** When stepping down from an expensive session model, set `model` explicitly per the routing table using a choice supported by the current harness. When the main model is already small, inherit per the guardrails below. If a suitable route is unavailable, do the work inline rather than guessing a model name.

**Spawn only when a spawn pays for itself.** A subagent starts cold and re-derives context, so route work to one only when *input volume* is the problem: fan-out reading across many files, a broad search, or triaging long logs. A small task is cheaper done inline on the session model than spawned on a cheap one.

| Work | Where in the flow | Route to | Why |
|---|---|---|---|
| Repo mapping, doc inventory, broad code/convention search | Bootstrap 1; Execute 1 on large repos | Explore subagent, `model: haiku` | High read volume, zero decisions — the conclusion travels back, the file dumps don't |
| ⚠️ perishable-fact checks (model IDs, package viability, endpoints) | Execute 2 | Subagent `model: sonnet`, or inline | Retrieval plus a viability judgment — haiku misjudges, opus is wasted on a lookup |
| Long test/log output triage (extract failures only) | Execute 6 | Subagent `model: haiku` | Mechanical extraction, and the gates themselves re-verify the result |
| Planning, drift resolution, doc/brief writing, interview synthesis, roadmap edits | Bootstrap 2–4; Execute 1–3, 8 | Main session, strongest available | These outputs are the contract everything downstream runs on — never delegate down |
| Implementation + targeted tests | Execute 4–7 | Main session; Sonnet-class sufficient | Plan + docs + gates carry the quality; this is the suggested-switch boundary |
| Reviews (`ponytail-review`, `/code-review`, `/security-review`) | Execute 6 | However the review skill runs them | Don't override a review skill's own model/effort choices |

Guardrails:

- **Haiku only where output is mechanical or independently re-verified** — a gate re-checks it, or it returns pointers (file:line) you read yourself. Anything that becomes a doc statement, a plan step, or code goes through Sonnet-class or better.
- **Route down, never up.** Routing exists to step *down* from an expensive session for cheap work. If the session is already on a small model (headless/CI on Sonnet or Haiku), subagents inherit — spawning a stronger model than the user chose is spend they didn't agree to; note the constraint in the handover instead.
- **Subagent prompts are self-contained and conclusions-only.** State the question, the exact paths to look at, and the return shape ("file:line + one-line finding per item; no file contents"). Model choice cuts the per-token price; the return-shape rule cuts the token count — both are required for the routing to actually save anything.
- **Use the current harness's supported stable model aliases** (e.g. `haiku`, `sonnet`, `opus` where available), never guessed or dated model IDs — dated IDs are ⚠️ perishable facts, and this skill's own rule applies to itself.

## Resilience — checkpoints, limit awareness, live graph

Sessions can die without warning (the 5-hour usage window, a crash, a closed laptop). The rule: **the on-disk state must always be resumable by a fresh session — or a different agent/provider entirely.** All artifacts (docs, memory log, git) are plain markdown + commits; nothing here is Claude-specific.

1. **Checkpoint after every task, not just at milestone end.** Seed a single `## Checkpoint` block at kickoff, then update it after each task commit and before a long wait or interruption: milestone id, branch/HEAD, tasks done, task in progress, exact next action, and anything not yet verified. Include uncommitted work, evidence/log paths, environment blockers, owned running processes, and retry history (Operational safeguards). Overwrite this scratch block; the full step-8 entry replaces it at milestone end. Keep it durable on disk even when a commit cannot safely be made; never commit unsafe content just to checkpoint. On continuation, reconcile it with current git state, files, logs, and process identity before acting; a checkpoint is a lead, not proof that work or gates are still valid.
2. **Usage-window check** (only applies on plans with a rolling usage window, e.g. Claude Code Pro/Max 5-hour blocks — skip silently on API/pay-per-token setups). The model cannot see the limit directly (`/usage` is a terminal dialog). The check below downloads and runs a third-party npm package, so offer it once at kickoff and run it only if the user agrees or project instructions already allow it. Then, at milestone kickoff and again every 2–3 tasks, run `npx -y ccusage@20.0.37 blocks --active --json` — it reads the local Claude Code transcripts (no key), may download the pinned package and write to the npm cache, and reports the active block's `endTime`. ⚠️ The pinned version is perishable; update it deliberately. If less than ~30 minutes remain, stop implementing and run the PARKED path *now*, while there's budget to write it. Treat the numbers as a heuristic (ccusage infers blocks from timestamps); if the user declines, or the command is unavailable or errors, fall back to asking the user at kickoff how much window remains; if the user isn't available either, skip the check entirely — the checkpoint discipline in §1 is what actually makes a cutoff cheap, and it applies on every setup, window or not. Honor "park it" at any moment.
3. **Optional live graph.** If the `graphify` skill is installed: when `graphify-out/` doesn't exist yet, offer once to build it at the earliest useful moment — right after Bootstrap doc approval (graph the doc set) or at Execute step 1 on an existing repo. If a graph exists, also offer graphify's post-commit auto-rebuild hook (graphify `references/hooks.md`) at step 4 (branch), because the hook changes the repository's configuration; never install it without consent. If the hook is declined or can't be installed, run `/graphify <root> --update` after every 2–3 task commits instead. If graphify isn't installed, skip silently — it's an accelerator, not a gate.

## Steps (Execute mode)

1. **Orient.** Record repository root, branch/HEAD, staged/unstaged/untracked changes, and applicable repository instructions before modifying anything. Run the companion-skill preflight and the kickoff usage-window check (Resilience §2); if a `## Checkpoint` block sits atop the memory log, reconcile and resume it (Resilience §1) instead of re-planning. Then read briefing → memory log (per token discipline) → roadmap entry for this milestone → phase doc sections it cites. Extract: task list (T-numbers / action items), definition of done, binding decisions (D-numbers, TD-numbers), contracts that must not change, and any ⚠️ verify-at-implementation items. Establish the relevant legacy build/test baseline before implementation; reuse documented evidence only after checking its inputs still match. If the roadmap or this milestone's phase spec is missing → Bootstrap mode (per Inputs; a missing briefing alone is not). **Drift check:** if the phase doc contradicts the actual code, stop and surface it — the doc gets corrected (with the user) before code follows it. **Size check:** if the milestone clearly won't fit one session, propose a split in the roadmap before starting.
2. **Verify ⚠️ items first.** Model IDs, package viability, external endpoints — check them for real (web search / trial install) before building on them; update the doc with findings.
3. **Plan.** Produce a task-ordered plan mapping each task to files. **Buy-before-build:** if a task is a common capability (document generation, spreadsheet work, scraping, charts…), and `find-skills` is installed, search for an existing skill first — installing a vetted skill beats hand-rolling, but it goes through the technology-decisions doc like any dependency. Anything touching a persisted format or documented contract = versioning + migration, never edit-in-place. A task with no doc section = write the doc section first, same branch. **UI tasks name their mockup:** for every task that builds or changes a screen, write the mockup file next to it in the plan (e.g. `T2.4 Login <- docs/ai/design/screens/login.png`). If the design source has no mockup for that screen, write `no mockup on disk` — never leave it blank. **Plan approval:** present the plan and get user approval before step 4. Skip this only when the current request or the project's rules explicitly pre-approve execution of this milestone, and record which one applied. A plain milestone id is not pre-approval. With no user and no pre-approval, follow "No user available".
4. **Branch.** Use the project's branch and commit conventions; default to `<type>/<milestone>-<short>` (e.g. `feat/m5-memory`) and Conventional Commits, one coherent commit per task or task-group. Continue an existing milestone branch on resume. Create the branch before the first edit, including spec docs drafted in step 3. Preserve unrelated work and isolate overlapping changes as described in Operational safeguards. If the user agreed to graphify's post-commit auto-rebuild hook, set it up here (Resilience §3) without replacing existing hooks or bypassing project checks.
5. **Implement task-by-task.** After each task: inspect and stage only its intended changes, apply the pre-commit checks in Operational safeguards, commit when safe, update the `## Checkpoint` block, and every 2–3 tasks re-run the usage check (Resilience §1–2). If `ponytail` is installed, activate it for the implementation work — simplest solution that passes the gates, stdlib before dependencies, no speculative abstraction; the phase doc defines *what*, ponytail keeps the *how* minimal. Tests alongside code. New dependency? Check the project's technology-decisions doc first — rejected libraries stay rejected; otherwise ask.
6. **Run every quality gate** the project defines (look in AGENTS.md/CLAUDE.md/CI workflow), using the verification procedure in Operational safeguards: confirm expected test discovery/skips and validate build/test reproducibility from the committed deliverable in a clean isolated checkout. If it defines none, run the closest smoke check (build + boot) and record "no gates" as a doc gap in the memory log. All green or say exactly what's red or blocked; an exit code alone is insufficient. If a gate itself is broken, report it. Change its runner, configuration or pass criteria only when the approved plan covers that or the user agrees. Never run live/network-key test markers unless the user asks; record their exclusion. Review the milestone diff for correctness with **`/code-review`**, for over-engineering with **`ponytail-review`** (apply deletions that don't change behavior), and for security with **`/security-review`** *if* the milestone touched input parsing, auth, secrets, file/network I/O, or anything user-facing. These are distinct reviews. The staged-content and secret checks apply to every commit even when the conditional security review does not apply. Unavailable companion tools, including `/security-review` in a repository with no resolvable `origin/HEAD`, fall back to direct reviews with their scope recorded. Changes from reviews or step 7 invalidate affected earlier checks; re-verify before recording final evidence and handover.
7. **Boot the real thing, then run the design gate.** Run the actual app (offscreen/screenshot for GUI, real invocation for CLI/API) and exercise the milestone's feature, identifying the tested revision/artifact. Tests passing is not verification. Track task-owned processes and clean them up after verification, failure, or parking (Operational safeguards); record any intentionally retained session and how to stop it.
   **Design gate (hard, project-independent):** this skill owns this gate; a project's own definition of done may add checks but can never remove it. For every screen this milestone built or changed:
   1. Look for its mockup in the design source on disk (`docs/ai/design/screens/` by default, or wherever the repo keeps it).
   2. Take a real device/emulator/offscreen screenshot and OPEN both images side by side. Do not skip this because the screen is a placeholder, fonts are missing, or the spec is more important than the mockup. Those are deltas to list, not reasons to skip.
   3. List every visible delta (layout, proportions, typography, spacing, colour, imagery/logo, components, copy) under **"Design deltas"** in the memory entry, each tagged FIXED, SPEC-WINS (the spec or a decision record overrides the mockup, name it), or FOLLOW-UP.
   4. Fix every delta that the design system, tokens or phase doc already specifies (fonts, radius, colour, spacing, type scale) before handover. Only genuine unknowns become FOLLOW-UP.
   5. Result line `DESIGN_CHECK`: `PASS` (compared, no unfixed specified deltas), `FAIL` (compared, specified deltas remain), or `N/A(<reason>)`. N/A is valid only for: no UI built/changed, no mockup for the screen (`N/A(no mockup on disk)`), or an unreachable design source with nothing on disk (`N/A(no design source)`). Say which applies and do not claim an unperformed comparison matches. "Placeholder", "not styled yet" and "fonts not bundled" are not valid reasons.
   A screen with a mockup and no side-by-side comparison means the milestone is NOT review-ready: park or finish the comparison.
8. **Record.** Append to the memory log: what changed, decisions made **with why**, gotchas, a **Verification evidence** table, the retry history for any failed or repeated check, and — critically — an explicit **"Not verified"** list (no hardware, no keys, never heard/seen it live). Preserve useful historical decisions; consolidate superseded status without erasing unresolved blockers or evidence. If implementation diverged from the phase doc, update the doc too (what/why level) — docs and code must not drift apart. Replace the `## Checkpoint` block with this full entry only when it carries the exact continuation state for any unfinished work. Commit the intended final documentation after the same staging/secret checks, inspect resulting HEAD/status, and identify the verified code revision plus any documentation-only follow-up commit; unrelated dirty files are not part of the deliverable.
   **Verification evidence table (mandatory in every milestone/checkpoint-replacement entry and in the handover).** One row per check, each `PASS`, `FAIL`, `BLOCKED(<reason>)`, or `N/A(<reason>)`, with the tested revision, command, exit status, test counts/skips, and sanitized log/artifact paths as relevant. A blank row is a failure to complete, not a pass; BLOCKED or N/A cannot waive a mandatory check. Keep rolling checkpoints compact by linking existing evidence.

   | Check | Result | Proof |
   |---|---|---|
   | Project gates (lint/analyze, tests, build) | | |
   | Test discovery / skip accounting | | |
   | Clean-checkout reproducibility | | |
   | Change scope / staged content / secrets / commit convention | | |
   | Boot / real run of the feature | | |
   | Task-owned process cleanup | | |
   | Design gate (step 7) | | |
   | Over-engineering review (`ponytail-review` or direct) | | |
   | security-review (required if auth, secrets, parsing, file/network I/O, user-facing) | | |
   | code-review | | |

   **Project docs add checks; they never remove these.** Treat the done criteria as: the project's definition of done PLUS every mandatory step in this skill. If the project's list omits one of them, run it anyway and note the doc gap in the memory log.
9. **Stop at the review gate — the handover.** Confirm the reviews and evidence cover the delivered diff. If any final change requires another fix/review/check, complete it and refresh step 8 before handing over. Present: tasks done, gates status, review findings handled, design deltas vs. the mockups (or "no mockup on disk"), what was verified vs. not, the branch/final HEAD, and anything the dev must do that the agent can't (deploy, rotate keys, hardware tests). Claim review-ready/COMPLETE only when the "Before you say done" gate holds, all required checks pass on the delivered state, required reviews have no unresolved blocking findings, and allowed N/A checks have specific reasons. Baseline failures remain visible and cannot silently waive a required gate. In the result block, any blocked/unrun required gate makes `GATES: PARTIAL` (or `FAIL` for an observed failure) and prevents `STATUS: COMPLETE`; an unavailable required boot/review stays `NOT_RUN`. Do **not** open the PR, merge, deploy, or start the next milestone unless asked. Deployment is the dev's; the skill's job ends at a review-ready branch.

## Failure and rework paths

- **Parked, blocked or failed milestone.** If a gate is red and unfixable in-session, discovery invalidates the plan, or context is running out: stop implementing, commit only coherent safe changes, clean up task-owned processes, and write a memory-log entry marked with its result status (**PARKED**, **BLOCKED** or **FAILED**) — done tasks, remaining tasks, the blocker, evidence and retry history, and the exact next action. Preserve unsafe/uncommitted work without staging it and describe it without exposing secrets. Present it honestly; never pad a partial milestone to look review-ready. Environmental delays follow the bounded recovery procedure in Operational safeguards rather than repeated blind restarts.
- **Rework after review.** Review feedback returns to step 5 on the **same branch** (project conventions, default `fix:`/`refactor:` commits), then re-run invalidated checks per Token discipline and append a short rework entry to the memory log. Feedback that changes *scope* is not rework — it's a roadmap edit, agreed with the user first.
- **No user available** (headless, CI, subagent run): anything that is merely an *offer* — companion installs, the usage-window check, `/graphify .`, the graphify hook, model-switch suggestions — is skipped silently and the run continues. Anything that requires a *decision* — interview answers, plan approval, drift resolution, scope or dependency sign-off — is never invented: record the questions and take the PARKED path.
- **Recurring feedback is a process bug.** If the same correction shows up in two milestones, encode it — into a gate, a doc rule, or this skill — instead of repeating it in chat.

## Scaling to a team

The same doc set onboards a human: AGENTS.md + roadmap + memory log is the reading order. Additionally, once more than one person (or agent) works the repo:

- Keep a short **setup section** (clone → install → run → gates) in the README or CONTRIBUTING.md — AGENTS.md is written for agents, humans need the two-minute version.
- **Parallel work follows the roadmap's dependency lines**: two milestones may run concurrently only if neither touches the other's contracts; memory-log entries are keyed by milestone id to merge cleanly.
- **Move the gates into CI.** A gate report from an agent (or a teammate) is a claim; a CI run is a fact. The review gate should show CI green, not just a local transcript.

## Output

- **Bootstrap mode:** an approved doc set (briefing, roadmap, phase docs, tech decisions, seeded memory log) plus the saved bootstrap brief — enough that Execute mode runs without guessing.
- **Execute mode:** a review-ready branch only after milestone tasks, required gates/reviews, feature exercise, and memory log meet step 9. Otherwise return a clearly partial/parked handover with failed or blocked checks and the exact continuation action; honest reporting alone does not make it review-ready.
