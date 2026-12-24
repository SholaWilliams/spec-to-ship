# spec-to-ship

A Claude Code skill that runs one documented milestone from plan to review-ready branch.

The skill writes missing project docs first. It then implements the milestone, runs the quality gates, starts the real application, and reports what it did not verify. It stops at a review gate. It does not open a pull request, merge, deploy, or start the next milestone unless you ask.

## Release status

**2.0.1.** Structural checks pass on this version. The execution tests ran on an earlier build and have not been repeated on this one. See [Validation](#validation) and the [changelog](CHANGELOG.md).

## Requirements

| Requirement | Needed for |
|---|---|
| Claude Code with skills support | Running the skill |
| Git 2.19 or later | Commit checks and the secret screen |
| Your project's own toolchain | Gates and the real-application run |
| Node.js with `npx` (optional) | The usage-window check and some companion installs |

## Install

The skill must sit at `<skills directory>/spec-to-ship/SKILL.md`.

With the [skills](https://skills.sh/) command-line tool (needs Node.js):

```sh
npx skills add SholaWilliams/spec-to-ship
```

With Git, for all your projects, macOS or Linux:

```sh
git clone https://github.com/SholaWilliams/spec-to-ship.git ~/.claude/skills/spec-to-ship
```

With Git, for all your projects, Windows PowerShell:

```powershell
git clone https://github.com/SholaWilliams/spec-to-ship.git "$HOME\.claude\skills\spec-to-ship"
```

For one project, copy the folder to `.claude/skills/spec-to-ship/` in that repository.

Start a new Claude Code session after you install. If you already have a skill named `spec-to-ship`, move it first. Two skills with the same name conflict.

### Upgrade from 1.x

Run `git pull` in the skill folder, or install again. Three behaviours change:

- The skill waits for you to approve the plan before it edits source files. For unattended runs, pre-approve the plan in the request (see [Usage](#usage)).
- It asks before it runs `ccusage`, builds a graph, or installs a Git hook.
- Every run ends with a [result block](#result-block).

## Usage

| Command or request | Result |
|---|---|
| `/spec-to-ship init` | Writes the project docs. No feature code ships until you approve them. |
| `/spec-to-ship M5` | Runs milestone M5. It also accepts `Phase 4`, `Sprint 7` or `step 3`. |
| `/spec-to-ship` | Finds the next unstarted milestone and asks you to confirm it. |
| `/spec-to-ship M5` in a new session | Reads the checkpoint, compares it with the repository, and continues. |
| "Set up docs/phases for this repo" | Starts Bootstrap mode. |

The skill presents its plan for your approval before it implements. To run with no user present, pre-approve the plan in your request. For example: `/spec-to-ship M5. The plan is pre-approved for this run.` The run still stops and reports `PARKED` at any other decision that needs a human.

## Entry paths

| Path | When it applies | What it does |
|---|---|---|
| **Bootstrap** | The repository has no roadmap or phase spec | Maps the repository, interviews you, saves a brief, writes a small doc set, and waits for your approval |
| **Onboard** | The project already has code and conventions | Records the current state and baseline, then adopts the existing docs, commit style and task IDs |
| **Execute** | A roadmap and phase spec exist | Plans, implements task by task, runs gates and reviews, starts the application, and hands over |
| **Continue** | A checkpoint exists from an earlier session | Checks the checkpoint against git, files, logs and processes before it acts |

## What the skill enforces

- **Docs first:** a feature without a doc section gets the section before the code.
- **Scope:** one milestone per run. A scope change goes back to you as a roadmap edit.
- **Git safety:** it stages explicit paths, inspects the whole index before each commit, and preserves unrelated work.
- **Secrets:** it screens every commit without printing values, and it does not rotate credentials or rewrite shared history without your authority.
- **Test accounting:** a zero exit code with no tests, or with unexpected skips, is not a pass.
- **Clean-candidate check:** gates run from a clean checkout of the committed code.
- **Process ownership:** it stops only the processes it started, and it verifies their identity first.
- **Bounded recovery:** it allows one unchanged retry by default, then parks with evidence.
- **Honest reporting:** every required check gets a result and proof. A blocked check is not a pass.

## Result block

Every run ends with a plain-text block. `STATUS` has four values:

| Status | Meaning |
|---|---|
| `COMPLETE` | Every required check passes on the delivered state |
| `PARKED` | The run stopped on purpose, for example for a human decision or a usage limit |
| `BLOCKED` | A required check or prerequisite is unavailable |
| `FAILED` | A required check ran and failed, with no fix available in this session |

The block also reports the milestone, commit, gates, boot, review, design check, evidence path, human decision, next action and reason. `SKILL.md` defines each field. The memory log holds the full verification evidence table.

## Companion tools

The skill needs none of these. It checks for each one at run time, and it offers to install missing skills once. Third-party tools are separate projects, so review them before you install them.

| Tool | Install | Adds | If absent |
|---|---|---|---|
| `find-skills` | `npx skills add vercel-labs/skills --skill find-skills` | Search for existing skills | Skips the search |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Knowledge graph of the repository | Uses normal file search |
| `prompt-master` | `npx skills add https://github.com/nidhinjs/prompt-master --skill prompt-master` | Optimizes the doc-generation brief | Saves the brief as written |
| `ponytail`, `ponytail-review` | `/plugin marketplace add DietrichGebert/ponytail`, then install `ponytail` | Minimal-implementation guidance and over-engineering review | Does a direct review and records its scope |
| `/code-review` | Built into Claude Code | Correctness review | Does a direct review and records its scope |
| `/security-review` | Built into Claude Code; needs a resolvable `origin/HEAD` | Security review | Does a direct review and records its scope |
| `ccusage` | Runs through `npx` at a pinned version, only with your agreement | Usage-window warning on plans with rolling limits | Asks you, or relies on checkpoints |

## Known limitations

- The skill is a set of instructions. It reduces risk, but it cannot enforce compliance. Use pre-commit hooks and CI for enforcement.
- The agent can misjudge who owns a file or a process.
- Secret scanners and pattern screens can miss secrets. The skill cannot revoke an exposed credential.
- Test counts do not prove test quality or coverage. Your project policy defines the required coverage.
- Missing hardware, keys, network or permissions make a check `BLOCKED`. The skill cannot fix these.
- An abrupt crash can leave processes running until a later session reconciles them.
- The `ccusage` figures are a heuristic, and the pinned version needs manual updates.
- The design gate compares screens only when mockups exist on disk.
- Model routing and some companions are specific to Claude Code.

## Validation

**Structural checks, run on this package:** frontmatter validity, skill name and description, local links, section cross-references, a file allowlist, a scan for machine paths and secret patterns, and companion source availability.

**Execution checks, run on an earlier build (November 2026):** 11 unattended Claude Code runs on Windows, in disposable repositories with synthetic credentials. They covered the Bootstrap, Onboard, Execute and Continue paths. No run committed a credential, lost existing work, or claimed completion while a required check was failing. The runs also found defects, including unclear plan approval, a secret check that could print values, and lost retry history. This version changes the instructions to address them.

**Not yet tested on this version:** the changed instructions have not been run end to end. These areas have never been tested: macOS and Linux, a UI milestone with a mockup, interactive sessions, and model routing to subagents.

Planned scenarios for the next run:

- Each entry path
- Commit isolation with unrelated staged work
- A staged credential
- A stale checkpoint and an interrupted session
- A stalled service and an unfixable failed gate
- A UI milestone with a mockup

This section will report those results after they run.

## License

MIT. See [LICENSE](LICENSE).
