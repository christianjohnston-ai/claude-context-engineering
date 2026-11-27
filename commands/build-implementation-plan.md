---
description: Terminal 2 (after release). Write a spec-driven, self-tracking implementation plan a fresh agent can execute.
---

Generates a comprehensive, self-tracking implementation plan that serves as both the blueprint AND the progress tracker. Designed to be handed to an executing agent in a fresh session.

All files in this workflow live in the `handoffs/` folder at the root of the project you're working in. Create it if it doesn't exist.

---

## What Makes This Different

This is NOT just a plan document. It is:
1. A **spec-driven plan**: every phase opens with a SPEC (the testable statements that must be TRUE when the phase is done) and closes with a TEST that proves that spec. The spec comes first, the tasks exist only to satisfy it, the test exists only to prove it.
2. A **living checklist**: the executing agent checks off items as it completes them
3. A **verification-first plan**: every phase has autonomous, runnable verification steps baked in
4. A **context-complete handoff**: a fresh agent can execute it with zero prior conversation

The plan itself IS the to-do list. Progress is tracked inside the document.

### Spec-Driven Development Is Mandatory At Every Phase

This is the non-negotiable shape of every phase in the plan you generate:

1. **SPEC**: Before any tasks, state what must be TRUE when this phase is complete. Each is a single, observable, pass/fail statement (a behavior, a row that exists, a response shape, a status code). NOT a description of work: a description of the world after the work. Derive these from the conversation; you already have the context.
2. **TASKS**: The implementation steps. They exist ONLY to make the spec statements true. Every task must trace to at least one spec statement.
3. **TEST**: A command, query, or call the executing agent RUNS to prove each spec statement is now true. A spec statement with no runnable test is a defect. "Check that it works" is not a test; the actual command and its expected output is.

A phase without a spec, or with a spec statement no test proves, is invalid. Do not write such a phase.

---

## Phase 1: Extract Context From Conversation

Before generating the plan, analyze the current conversation deeply. You have been discussing implementation details with the user: you ARE the context-rich agent.

**THINK EXTREMELY DEEPLY. You are the architect. The executing agent is the builder. Everything the builder needs must be in this document.**

### 1.1 Gather From Conversation (DO NOT ASK, EXTRACT)

Extract these from the conversation history:
- What is being built (feature, system, integration, refactor)
- Why it's being built (problem statement, user pain)
- Key architectural decisions already made
- Technical constraints discussed
- Data models, table schemas, API shapes mentioned
- Edge cases or gotchas identified
- Which existing code is being modified vs created fresh

### 1.2 Ask User Only What's Missing

Ask (use AskUserQuestion if you have it) for ONLY these if not obvious from the conversation:

```
1. Target project/repo: which folder?
2. External services involved (database, hosted functions, third-party APIs), and which project or account for each
3. Any files the user wants you to read before planning?
4. Anything from the conversation you should IGNORE or that changed?
```

### 1.3 Read Critical Files

Before writing the plan, READ the actual files that will be modified. The plan must reference real line numbers, real function names, real file structures, not guesses.

Use subagents for large exploration. Read directly for targeted files.

---

## Phase 2: Generate The Implementation Plan

Write to `handoffs/` with sequential numbering (check existing files first for the next number):

```sh
ls handoffs/ 2>/dev/null | grep -E '^[0-9]+-' | sort -t- -k1n | tail -3
```

Filename: `{N}-implementation_plan_{descriptive_name}.md`

### Document Structure

```markdown
# IMPLEMENTATION PLAN: [Descriptive Title]

> Generated: [timestamp]
> Source: Conversation with planning agent on [date]
> Target Repo: [absolute path to the repo]
> External services: [names and project/account ids, or N/A]
> Estimated Phases: [N]

---

## HOW TO USE THIS PLAN

**You are an executing agent. This document is your complete brief.**

### Progress Tracking
- This plan IS your to-do list
- Check off items as you complete them: `- [ ]` becomes `- [x]`
- Update the plan file itself using the Edit tool after each phase
- If you deviate from the plan, add a `> DEVIATION:` note explaining why

### Spec-And-Test Protocol
- Every phase OPENS with a `### Spec` section: the pass/fail statements (S#.#) that must be TRUE when the phase is done
- Every phase CLOSES with a `### Test` section: one runnable check (T#.#) per spec statement, proving it
- You MUST execute ALL T#.# checks and see the expected output before marking a phase complete
- A test means RUNNING something, not reading code, not asserting "should work"
- If any test fails, STOP. Add a `> BLOCKED:` note and report to the user. Do NOT mark the spec satisfied.

### Test Types
Each T#.# check will be one of:
- **API Call**: Hit an endpoint, check the response shape/status against the spec
- **SQL Query**: Run a SELECT to confirm the row/data the spec requires exists with the right shape
- **Build Check**: Run the build/compile and confirm zero errors (use the project's REAL build command, e.g. `next build` not `next dev`, `tsc -p tsconfig.app.json` not bare `tsc` in Vite repos)
- **Runtime Check**: Start the dev server, confirm no console errors
- **UI Visual**: (Frontend only) Requires manual user verification. Describe exactly what to look for; pair it with a non-visual check where possible so the spec isn't proven by eyeball alone
- **Unit Test**: Write and run a focused test asserting the spec statement

### Context Window Management
- When you estimate ~25% context remaining, STOP
- Report completed phases, remaining phases, and any state the next session needs
- Do NOT let auto-compaction eat your progress

---

## WHAT WE ARE BUILDING

### Problem
[Clear statement of what's wrong / what's missing today]

### Solution
[What we're building and how it solves the problem]

### Architecture Decisions (Already Made)
[List every architectural decision from the planning conversation. These are NOT open questions; they are settled.]

1. [Decision 1]: [Rationale]
2. [Decision 2]: [Rationale]
...

---

## PREREQUISITES

Before starting Phase 1, confirm:
- [ ] You are in the correct repo: `cd [repo path] && git remote -v`
- [ ] Branch is correct: `git branch --show-current`
- [ ] No uncommitted changes that could conflict: `git status`
- [ ] Required services are accessible (database, external APIs, etc.)

---

## PHASE 1: [Phase Name]

**Goal**: [One sentence: what does this phase accomplish?]
**Files touched**: [List every file, full absolute paths]
**Depends on**: Nothing (first phase) | Phase N

### Spec: What Must Be TRUE When This Phase Is Done

[The testable statements this phase must satisfy. Each is observable and pass/fail. Each gets an ID so its test can cite it. Describe the world AFTER the work, not the work.]

- **S1.1** [e.g., "POST /api/x with a valid body returns 200 and a JSON object containing `id` (string) and `status: 'created'`."]
- **S1.2** [e.g., "A new row exists in `applications` with `email` matching the submitted address and `created_at` within the last minute."]
- **S1.3** [e.g., "Submitting the same idempotency key twice produces exactly ONE row, not two."]

### Tasks

[Each task exists only to make one or more spec statements true. Tag which.]

- [ ] **1.1** [Specific task with exact file and function references] _(Satisfies: S1.1)_
  - Details: [Implementation specifics, exact, not vague]
  - Code location: [/full/path/to/file.ts:LINE_NUMBER]

- [ ] **1.2** [Next task] _(Satisfies: S1.2)_
  - Details: ...

- [ ] **1.3** [Next task] _(Satisfies: S1.3)_
  - Details: ...

### Test Phase 1: Prove Each Spec Statement

[One runnable check per spec statement. The check RUNS something (command / SQL / curl / build). "Check that it works" is forbidden: write the actual command and the exact expected output.]

- [ ] **T1.1** Proves **S1.1**
  ```bash
  # Exact command to run, or SQL to execute, or API to call
  [command]
  ```
  **Expected output**: [What success looks like: exact response shape, status code, row count, etc. This is what makes S1.1 TRUE.]

- [ ] **T1.2** Proves **S1.2**
  ```bash
  [command]
  ```
  **Expected output**: [description]

- [ ] **T1.3** Proves **S1.3**
  ```bash
  [command]
  ```
  **Expected output**: [description]

> Every S#.# above must have a matching T#.# that proves it. A spec statement with no test is a defect.
> After all T1.x checks pass, update this file: mark all Phase 1 items as [x]
> Commit: `git add -A && git commit -m "Phase 1: [phase name]"`

---

## PHASE 2: [Phase Name]
...
[Same structure repeats for each phase]

---

## PHASE N (FINAL): Integration Verification

**Goal**: Confirm everything works together end-to-end

### Tasks

- [ ] **N.1** Run full build
  ```bash
  [build command]
  ```

- [ ] **N.2** Run end-to-end test
  [Describe the full user flow to test, and the command/checks that prove the top-level spec statements hold together, not just in isolation]

- [ ] **N.3** Commit all work
  ```bash
  git add -A && git commit -m "[descriptive commit message]"
  ```

### Test Final Phase

- [ ] All phases marked [x] above
- [ ] Every S#.# across every phase has a T#.# that passed (no spec statement left unproven)
- [ ] Build passes with zero errors (real build command, not dev server)
- [ ] No TypeScript/lint warnings introduced
- [ ] All tests passed on first or second attempt

---

## ROLLBACK INSTRUCTIONS

If something goes catastrophically wrong:

```bash
# Revert to state before this plan was executed
git log --oneline -10  # Find the commit before Phase 1
git reset --hard [commit_hash]
```

For database changes:
```sql
-- Rollback migration for Phase X
[SQL to undo schema changes]
```

---

## REFERENCE: Key Constants & IDs

[Table of every ID, UUID, field name, environment variable NAME (never a secret value), URL, etc. that the executing agent will need. Pull these from the conversation and codebase.]

| Name | Value | Used In |
|------|-------|---------|
| ... | ... | Phase N |

---

## REFERENCE: Files Map

[Every file that will be created or modified, with its purpose]

| File | Action | Purpose |
|------|--------|---------|
| /full/path/to/file.ts | MODIFY | [what changes] |
| /full/path/to/new_file.ts | CREATE | [what it does] |

---

[END OF IMPLEMENTATION PLAN]
```

---

## Phase 3: Quality Checks Before Writing

Before writing the plan file, self-audit:

### Spec-Driven Checks (gate: fix before writing)
- [ ] Every phase has a `### Spec` section with at least one pass/fail statement (S#.#)
- [ ] Every spec statement describes the world AFTER the work (a true/false outcome), NOT the work itself
- [ ] Every task is tagged with the spec statement(s) it satisfies: no orphan tasks that satisfy nothing
- [ ] Every spec statement (S#.#) has a matching runnable test (T#.#) that proves it: no unproven spec
- [ ] Every test RUNS something with a stated expected output: no "check it works", no bare assertions
- [ ] Spec statements were derived from the conversation, not invented; anything the conversation never settled is written as an `OPEN-#` flag for the executor, not silently guessed

### Completeness Checks
- [ ] Every phase has at least one executable test step (not "visually check" unless frontend-only)
- [ ] Every task references exact file paths (not "the config file": the ACTUAL path)
- [ ] All architectural decisions from the conversation are captured (not left as open questions)
- [ ] Constants, IDs, and field names are in the reference table (the executing agent can't look these up from conversation context)
- [ ] No secret values anywhere in the plan (name the environment variable instead)
- [ ] Rollback instructions exist for destructive operations
- [ ] Phase dependencies are explicit (executing agent knows what order is required vs optional)

### Anti-Pattern Checks
- [ ] No vague tasks like "set up the component": every task says exactly what to create/modify
- [ ] No "research how to..." tasks: research is done NOW in the planning phase
- [ ] No tasks that require asking the user a question: all decisions are made
- [ ] Verification steps are not just "run the app and check": they specify WHAT to check and WHAT the expected output is
- [ ] No phase has more than 5-7 tasks (split large phases)

---

## Phase 4: Write and Present

1. Check sequential numbering in `handoffs/`
2. Write the plan file
3. Present to user:

```
IMPLEMENTATION PLAN GENERATED

File: [absolute path to handoffs/{filename}]

PLAN SUMMARY:
- Phases: [N]
- Files to modify: [N]
- Files to create: [N]
- Estimated complexity: [Low/Medium/High]

VERIFICATION COVERAGE:
- Phases with API/SQL verification: [N/total]
- Phases with build verification: [N/total]
- Phases requiring manual UI check: [N/total]

TO EXECUTE:
1. Review the plan (it's comprehensive: skim the phase goals, deep-read tasks for Phase 1)
2. Run /build-execution-prompt in this same terminal to write the executing agent's briefing
3. Start a fresh Claude session (Terminal 3)
4. Paste the execution prompt with this plan
5. The agent will execute phase by phase, verifying and checking off as it goes
6. Progress is saved IN the plan file itself

NOTE: The executing agent will update the plan file with checkmarks
as it completes each item. You can check progress at any time by
reading the file.
```

**DO NOT auto-execute. DO NOT launch a subagent. This is a planning-only command.**

---

## Usage

```
/build-implementation-plan
```

No parameters. Context is extracted from the current conversation.
