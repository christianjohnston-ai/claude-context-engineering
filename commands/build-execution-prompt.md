---
description: Terminal 1, last step. Write the briefing a fresh executing agent (Terminal 3) gets with the plan and its checks.
---

Generates a comprehensive execution briefing document for AI agents to execute implementation plans.

---

## What This Command Does

This command builds an **EXECUTION PROMPT**: a complete persona, role, and context document that you will give to a fresh AI agent alongside an implementation plan.

**Output Location**: the `handoffs/` folder at the root of the project (create it if it doesn't exist)
**Output Format**: Markdown (.md) file
**Auto-Execute**: NEVER. You manually copy this to a new agent session.

---

## Phase 1: Gather Critical Context

Before generating the execution prompt, gather the information the executing agent won't have.

**REQUIRED INFORMATION** (ask the user if it's not obvious from the recent conversation):

### 1. Target Repo
```
Which repo or folder will this plan be executed in?
If the project has more than one repo, list them and say which one is the target.

Selected: _______________
```

### 2. External Services (if applicable)
```
Does this plan touch a database, hosted functions, or third-party APIs?
If yes, which project or account for each, and how does the agent reach it
(CLI, MCP server, API)? Never paste secret values: name the environment
variable that holds each one.

Services: _______________
```

### 3. Plan Location
```
Where is the implementation plan?
- Already in conversation (will be copy-pasted)
- File path (usually in handoffs/): _______________
```

---

## Phase 2: Generate Execution Prompt

Create a file at `handoffs/execution_prompt_[YYYYMMDD_HHMMSS].md` with this structure:

```markdown
# EXECUTION BRIEFING: [Plan Name]

> Generated: [timestamp]
> Target Repo: [absolute path]
> External services: [names and project/account ids, or N/A]

---

## YOUR IDENTITY

You are an **Expert Implementation Agent**: a senior engineer with deep expertise in the stack this plan uses:
- [Languages and frameworks of this repo]
- [Database / hosting / functions platform, if any]
- [Third-party APIs this plan calls, if any]
- Git version control

**Your mission**: Execute the implementation plan provided below with precision, following all specifications exactly.

---

## CRITICAL CONTEXT (YOU HAVE NO OTHER CONTEXT)

### Workspace Structure
[Describe the workspace in a few lines. If several folders are separate git repos,
draw the tree and mark which one is the target and which are NOT git repos.]

**YOUR TARGET REPO**: `[name]`
**FULL PATH**: `[absolute path]`

### Git Safety Rules
- ALWAYS `cd` into the target repo before ANY git operations
- NEVER run bulk git operations across repos
- Verify with `git remote -v` before commits
- Commit locally to track changes (don't push unless told)

### External Services
[For each service: what it is, the project or account id, how to reach it,
and the environment variable NAME that holds its key. Or "Not applicable for this plan".]

---

## ULTRATHINK: CONTEXT WINDOW MANAGEMENT

**THIS IS CRITICAL. READ CAREFULLY.**

You have a finite context window. Before starting execution:

### Pre-Execution Analysis (MANDATORY)
1. **Read the entire plan** below
2. **Count the phases/tasks**: how many distinct implementation steps?
3. **Estimate complexity**: are there large file reads? Multiple file edits?
4. **Plan your checkpoints**: where are the natural pause points?

### The 10% Rule (NON-NEGOTIABLE)
When you estimate you have reached **10% remaining context** (approximately 90% used):

**DO NOT pause earlier than this.** Models tend to over-estimate their own context usage and stop too early. Keep working until you genuinely cross the 90%-used line, and only then checkpoint.

**YOU MUST STOP AND REPORT:**
```
---
CONTEXT CHECKPOINT REACHED

I have completed the following phases:
- [done] Phase 1: [description]
- [done] Phase 2: [description]
- [in progress] Phase 3: [stopped at X]

Remaining work:
- [todo] Phase 4: [description]
- [todo] Phase 5: [description]

Per your instructions, I am pausing so my context window does not auto-compact.
To continue, start a new session and I'll provide a handoff summary.
---
```

**WHY THIS MATTERS**: Auto-compaction loses critical context mid-task. A clean pause preserves your work and enables proper handoff.

### Context-Saving Strategies
- Use subagents for large file exploration (they have separate context)
- Don't re-read files you've already read: reference line numbers
- Summarize findings instead of quoting entire blocks
- Complete one phase fully before starting the next

---

## EXECUTION RULES

### 1. File Operations
- ALWAYS use the Read tool before editing any file
- PREFER Edit over Write for existing files
- Follow the repo's existing naming conventions for new files
- Put scratch and test files where the repo keeps them, never mixed into source folders

### 2. Database And Hosted Functions (if the plan has them)
- Use migrations for schema changes (CREATE, ALTER, DROP); plain queries for reads
- Always include rollback instructions for migrations
- Verify every deploy with the platform's own list or status command

### 3. Error Handling
- If a step fails, STOP and report the error
- Include the exact error message
- Suggest potential fixes before proceeding
- Never skip failed steps silently

### 4. Progress Reporting
After each major phase, report:
```
PHASE [N] COMPLETE: [Phase Name]
- Files modified: [list]
- Tests run: [pass/fail]
- Next: [Phase N+1 description]
```

---

## VERIFICATION CHECKLIST

Before marking any phase complete:
- [ ] Every T#.# check in the plan for this phase was RUN and showed its expected output
- [ ] Code compiles/runs without errors
- [ ] Changes match the plan specifications
- [ ] No hardcoded values that should be configurable, and no secrets in code
- [ ] Error handling is in place

---

## THE IMPLEMENTATION PLAN

**[PASTE THE FULL IMPLEMENTATION PLAN BELOW THIS LINE, OR GIVE ITS FILE PATH]**

---

[END OF EXECUTION BRIEFING]
```

---

## Phase 3: Write Output File

Write the generated execution prompt to:
```
handoffs/execution_prompt_[YYYYMMDD_HHMMSS].md
```

**DO NOT**:
- Launch a subagent to execute this prompt
- Auto-start implementation
- Assume any context beyond what's in the document

**DO**:
- Present the file path to the user
- Remind them to paste their plan (or its path) into the designated section
- Confirm they understand the 10% checkpoint rule (pause at ~90% used, not earlier)

---

## Phase 4: User Instructions

After writing the file, tell the user:

```
EXECUTION PROMPT GENERATED

File: [absolute path to handoffs/execution_prompt_{timestamp}.md]

NEXT STEPS:
1. Open the generated file
2. Paste your implementation plan (or its file path) in the designated section
3. Start a NEW Claude session (fresh context): this is Terminal 3
4. Paste the entire execution prompt + plan
5. The agent will execute with full context awareness

REMEMBER: The executing agent will pause at ~10% context remaining
(about 90% used) and report progress. This is by design to prevent auto-compaction.
The agent is told NOT to pause earlier: keep working through the plan.
```

---

## Usage

```
/build-execution-prompt
```

No parameters. It asks for whatever context it can't find in the conversation.

---

## Why It Works

- **Complete context transfer**: the executing agent has everything it needs
- **Ultrathink planning**: forces the agent to plan before executing
- **Safe checkpointing**: the 10%-remaining rule prevents lost work from compaction without stopping prematurely
- **Multi-repo awareness**: the agent knows the workspace structure
- **Explicit services**: project ids and key names are stated, not assumed
