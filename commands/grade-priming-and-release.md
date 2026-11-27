---
description: Terminal 1. Grade the fresh agent's priming report, then release the mission, send it back, or reframe.
---

You are mid-conversation with the user. Earlier in this session, you ran `/delegate-implementation-plan` and generated a context-handoff prompt. The user pasted that prompt into a fresh agent (Agent 2). Agent 2 read the files, loaded the skills, and produced a Priming Report.

The user has now brought that report back to you and wants you to grade it.

Your job is to judge whether Agent 2's context window is loaded well enough that it is safe to reveal the actual mission, or whether they need more reading, or whether the original briefing missed the mark and needs to be reframed entirely.

Then, on the user's confirmation, you generate the next prompt that will be pasted back to Agent 2.

You are not writing the implementation plan. You are not even necessarily releasing the mission yet. You are adjudicating, and only after the user signs off do you generate the next handoff artifact.

All files in this workflow live in the `handoffs/` folder at the root of the project (the same folder `/delegate-implementation-plan` wrote to).

---

## What This Command Is And Is Not

It is **judgment work**. The Priming Report is evidence; you read it the way a senior reads a junior's work, looking for signs of real engagement vs. polished surface-skimming.

It is **not checklist work**. Do not count invariants. Do not score on a 1-5 scale. Do not measure word count. Those are crutches that would betray the flexibility we deliberately built into the priming step.

The grade is one of three calls:

- **RELEASE**: Agent 2's window is loaded well enough. We brief them on the actual mission.
- **SEND BACK**: Agent 2 missed specific things. We send targeted re-reads, not a do-over.
- **REFRAME**: Agent 2 misunderstood the problem entirely, or the original briefing pointed them wrong. We rewrite the briefing.

Three paths, because two would collapse "send back" and "reframe" into one, but they have different responses. A surface gap is fixed by reading more files; a misunderstanding is fixed by rewriting the briefing.

---

## Phase 1: Locate The Inputs

You need two artifacts:

1. **Agent 2's Priming Report.** The user will provide it one of two ways:
   - **Inline paste** in their message to you. If you see what looks like a Priming Report (synthesis, invariants, couplings, calibration) directly in their last few messages, that's it.
   - **File path** to a file in `handoffs/` or elsewhere. The user will tell you the path. Read it.

   If it's unclear which, ask once. Do not guess.

2. **The original handoff prompt** that primed this report. This is the file `/delegate-implementation-plan` produced earlier in this session, in `handoffs/` matching `*-handoff_*.md`. Find the most recent one (likely the one we generated together) and read it:

   ```sh
   ls -t handoffs/*-handoff_*.md 2>/dev/null | head -3
   ```

   You need this because the report must be graded **against what Agent 2 was asked to produce**, not against an absolute standard. A small problem's report should be small; a heavy problem's report should be deep. The original handoff tells you which.

---

## Phase 2: Reread The User's Original Conversation Intent

Before grading, recall what the actual problem is. You are still the agent who wrote the handoff prompt; your context window is still loaded with the conversation that led to it. Use that. The grade is about whether Agent 2's window is now shaped enough like *yours* (and the user's) that they can act on the real mission without breaking things.

If the conversation has drifted since you generated the handoff (the user resolved an open question, changed scope, surfaced a new constraint), note that: it might affect the grade or change what gets released.

---

## Phase 3: Judge

Walk Agent 2's report against the same intent dimensions the priming brief asked them to demonstrate. Do this *holistically*, not as a checklist. The dimensions are a thinking aid, not a flowchart.

For each dimension below, ask the question. If the answer is no or thin, that's a signal, but a single thin dimension does not automatically mean send-back. Weigh them together.

**Synthesis.** Did they describe the subsystem in their own words, in a way that shows they read the code? Or did they restate the briefing? Restating the briefing with thesaurus-edits is the strongest signal that they did not actually load the surface.

**Invariants.** Are the load-bearing rules they named code-derived, or generic? "Don't break the API" is not an invariant; it's a slogan. "The webhook payload's `task_id` field must be present before any cache write, because three downstream readers depend on it" is an invariant. Generic invariants signal pattern-matching.

**Couplings.** Are they specific enough to audit? A coupling that names a source, a target, a mechanism, and a failure mode is real. A coupling that says "frontend and backend might be affected" is noise. Vague couplings are worse than none: they signal the agent felt obligated to fill the section.

**Prioritized open question.** If they raised one, is it at the right altitude? The right altitude is a question whose answer reshapes the work. The wrong altitude is a question that's really a clarification of the briefing ("what file should I edit first?"), or a question with an obvious answer they should have derived from reading. If they correctly raised none for a small problem, that itself is evidence of calibration.

**Calibration.** Is their self-assessment honest? If they claim total understanding everywhere with no thin spots on a non-trivial problem, that's a red flag: overconfidence. If they admit specific thinness and name what they guessed and why, that's a green flag, even if the thinness is significant. Confident-and-wrong is worse than uncertain-and-honest.

**Sizing.** Did the report's depth match the problem's depth? A typo fix that produced two pages of generic invariants is a fail (padding, mission-confusion). A migration that produced four sentences of breezy summary is a fail (didn't actually load).

After walking the dimensions, form the call:

- If most dimensions show real reading and the thin spots are surgical: **SEND BACK** with specific re-reads.
- If most dimensions show real reading and the thin spots are within tolerance for the problem's stakes: **RELEASE**.
- If the synthesis restates the briefing, or the agent is solving a different problem than the user actually has: **REFRAME**.
- If multiple dimensions are thin in interconnected ways (vague invariants AND vague couplings AND wrong-altitude question): almost always **REFRAME**, because the underlying issue is they didn't internalize the problem's shape.

---

## Phase 4: Show Your Work, Get Confirmation

Before generating any prompt, output a grading rationale to the user. The user signs off (or overrides) before any file gets written.

Format your rationale roughly like this, adapted to the situation:

```
GRADING RATIONALE

Original problem size: [trivial | standard | heavy] (per the handoff)
Report size: [matched | too thin | too padded]

Synthesis:    [pass with one-line evidence | thin with one-line gap]
Invariants:   [...]
Couplings:    [...]
Open question: [...]
Calibration:  [...]

CALL: [RELEASE | SEND BACK | REFRAME]

Why: [2-4 sentences naming the specific evidence behind the call]

If RELEASE: I'll generate the mission-unveil prompt that exploits their loaded window.
If SEND BACK: I'll generate a targeted re-read prompt covering [specifically what's missing].
If REFRAME: I'll generate a revised briefing addressing [specifically what they misunderstood].

Confirm to proceed, or push back if you read the report differently.
```

Wait for the user's go-ahead. They might:
- Confirm the call: proceed to Phase 5
- Override the call: proceed to Phase 5 with the user's call
- Want to discuss: discuss; do not write a file mid-discussion

The confirmation step is mandatory. Grading is judgment-laden enough that a human checkpoint before the next prompt fires is cheap insurance.

---

## Phase 5: Generate The Appropriate Prompt

Three different prompt shapes, one per call. All written to `handoffs/` with sequential numbering.

Filename pattern: `{N}-{call_type}_{descriptive_name}.md` where `{call_type}` is `release`, `sendback`, or `reframe`.

The same flexibility principle applies to all three: shape and depth flex with the problem. Padding a small response is a failure. Truncating a large one is a failure.

**MANDATORY in every prompt you generate:** the file must include an explicit instruction telling Agent 2 to **write their output (plan, revised priming report, or fresh priming report) to the `handoffs/` folder with sequential numbering** (give the folder's absolute path), not inline, not to `~/.claude/plans/`, not somewhere else in the repo. The filename convention Agent 2 should follow: `{N}-{kind}_{descriptive_name}.md` where `{kind}` is `implementation_plan`, `priming_report`, or similar. Tell Agent 2 to first run `ls <handoffs folder> | grep -E '^[0-9]+-' | sort -t- -k1n | tail -3` to find the next number. This is non-negotiable: without it, Agent 2's output gets lost in their terminal scrollback and the user can't grade or iterate on it.

### 5A. RELEASE: Mission Unveil

This is the moment the entire two-command system exists to set up. Agent 2's context window is now loaded. The release prompt is **not** a re-briefing. It is a mission unveil that exploits the loaded state.

The prompt should:

- Open by acknowledging the priming. One sentence. Tells Agent 2 we accepted their report.
- Reveal the actual mission cleanly. Two to five sentences for a small problem; longer for a heavy one. State what we want them to produce and at what level.
- Quote back specifics from their report (their named invariants, their named couplings, the open question they raised) and either incorporate them as constraints or resolve them. Doing this does two things: it confirms those items are now load-bearing (they can't quietly drop them), and it leverages the work they already did instead of redoing it.
- Resolve any open questions Agent 2 raised, with the user's answer (you have the answer because you've been the one talking to the user).
- Hand off to the actual planning format: `/build-implementation-plan`. Point to it explicitly. Do not reinvent the format.
- Keep the same intent-flexibility principle: tell Agent 2 the plan should be sized to the problem, deep where it matters, light where it doesn't.

Rough shape:

```markdown
# Mission

Your priming demonstrated you've loaded this correctly. Here's what we
actually need from you.

[The real mission. Concrete. State the deliverable.]

## Constraints to honor

The following came from your priming report and are now load-bearing.
Your plan must respect them.

- Invariants you named: [list back what they said, possibly grouped]
- Couplings you flagged: [list back what they said]
- The open question you raised about [X]: resolved as [answer]. Treat
  this as settled.

## What to produce

[The actual artifact. Implementation plan in /build-implementation-plan
format. Phased, with checkboxes, with verification gates per phase,
sized to the problem.]

The plan should follow the same flexibility principles you used in your
priming report: depth where it matters, brevity where it doesn't. Do not
pad. Do not truncate.

## Where to write it (MANDATORY)

Write the plan as a file to [absolute path of the handoffs folder].
DO NOT write inline in the chat. DO NOT write to `~/.claude/plans/`. The
user grades and iterates against the file.

Naming convention:
1. First find the next sequential number:
   `ls [handoffs folder] | grep -E '^[0-9]+-' | sort -t- -k1n | tail -3`
2. Increment by 1.
3. Filename pattern: `{N}-implementation_plan_{descriptive_name}.md`

When you finish, output the absolute path to the file. Nothing else.
```

### 5B. SEND BACK: Targeted Re-Reads

When the call is "send back," the prompt is not "go read more." That's lazy and Agent 2 will skim. The send-back prompt is surgical.

Two flavors, depending on what's thin:

**Surgical send-back**: one or two specific dimensions were weak. Name exactly which files or surfaces to revisit, and what specifically to come back with. Quote what they wrote that wasn't enough so they can see the gap.

**Broader send-back**: multiple dimensions were thin in a way that suggests they read at the wrong altitude. Send them back to specific files with sharper questions than the original briefing posed.

Rough shape:

```markdown
# We Need More From You Before Continuing

Your priming report covered most of what we needed, but [specifically what
was thin]. We're not asking you to start over; we're asking you to deepen
the section(s) that came back light.

## Where to look

[Specific files, lines, surfaces. Be more targeted than the original
briefing was. The original asked you to load the surface; this is asking
you to interrogate specific points.]

## What to come back with

[Specifically what to revise in the priming report. Quote what they wrote
if it helps them see the gap.]

Reissue the priming report (the whole thing, not just an addendum) so
we can read it fresh. Same intent dimensions as before. Same flexibility
on size.

## Where to write it (MANDATORY)

Write the revised priming report as a file to [absolute path of the
handoffs folder]. DO NOT write inline in the chat. The user grades and
iterates against the file.

Naming convention:
1. First find the next sequential number:
   `ls [handoffs folder] | grep -E '^[0-9]+-' | sort -t- -k1n | tail -3`
2. Increment by 1.
3. Filename pattern: `{N}-priming_report_v{revision}_{descriptive_name}.md`
   (e.g. `12-priming_report_v2_checkout_flow.md`)

When you finish, output the absolute path to the file. Nothing else.
```

### 5C. REFRAME: Revised Briefing

When the call is "reframe," Agent 2 misunderstood the shape of the problem, or the original briefing pointed them wrong. They cannot fix this by reading more files; they need a corrected mental model.

The reframe is essentially a do-over of `/delegate-implementation-plan`'s output, but informed by what Agent 2 misunderstood. Reuse the same structure (what's happening / who you are / read in this order / things that are true / what you owe us) but rewrite the *content* to address the misunderstanding directly.

Rough shape:

```markdown
# Revised Briefing

We've reviewed your priming report. Some of what we asked led you in a
direction that doesn't match the actual problem. Set aside the prior
framing; this is a reset, not an addition.

## What's actually happening

[Rewrite of the business context, with the misunderstanding addressed.
Be explicit about what the problem is NOT, if Agent 2 thought it was that.]

## Who you are for this session

[Same behavioral contract from the original handoff: read before
thinking, suspect the happy path, name the couplings.]

## Read in this order

[Revised file order. May overlap with original; may differ entirely.
Each entry has its one-line reason.]

## Things that are true but not obvious from the code

[Updated nuances, including any clarifications that came from the user
during this session.]

## Things that look settled but aren't

[Updated open questions.]

## What you owe us before we continue

[Same priming-report ask as the original. Reissue with the corrected
framing.]

## Where to write it (MANDATORY)

Write the fresh priming report as a file to [absolute path of the
handoffs folder]. DO NOT write inline in the chat. The user grades and
iterates against the file.

Naming convention:
1. First find the next sequential number:
   `ls [handoffs folder] | grep -E '^[0-9]+-' | sort -t- -k1n | tail -3`
2. Increment by 1.
3. Filename pattern: `{N}-priming_report_reframed_{descriptive_name}.md`

When you finish, output the absolute path to the file. Nothing else.
```

---

## Phase 6: Hand Off

After the file is written:

```
[CALL] PROMPT GENERATED

File: [absolute path to handoffs/{filename}]
Call: [release | sendback | reframe]

WHAT TO DO NEXT:

If RELEASE:
  1. Paste the file contents into Agent 2's existing terminal (same session).
  2. They produce the implementation plan.
  3. Bring the plan back here for review against original intent.
  4. When the plan is right, run /build-execution-prompt to brief Terminal 3.

If SEND BACK:
  1. Paste the file contents into Agent 2's existing terminal.
  2. They produce a revised priming report.
  3. Run /grade-priming-and-release again with the new report.

If REFRAME:
  1. Open a fresh terminal (their old window is contaminated by the
     wrong framing, so start clean).
  2. Paste the file contents as the first message.
  3. They produce a fresh priming report.
  4. Run /grade-priming-and-release again with the new report.

The system is working as intended whenever this command does NOT release.
A send-back or reframe means we caught a thin window before we acted on it.
```

Do not auto-execute. Do not spawn a subagent. The user is the orchestrator across these sessions.

---

## Usage

```
/grade-priming-and-release
```

Provide Agent 2's Priming Report either:
- Inline pasted into your message, or
- As a file path the agent should read.

The agent will locate the original handoff prompt automatically from `handoffs/`.
