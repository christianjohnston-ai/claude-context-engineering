# claude-context-engineering

Context engineering for Claude Code: three terminals, five commands.

Context is everything the agent has read before it does the work. Most people give it one long conversation for the
thinking, the planning and the building. For big changes, I use three terminals, not one. These are the five slash
commands that run the whole thing.

## Install

Paste this line into Claude Code:

```text
Clone https://github.com/christianjohnston-ai/claude-context-engineering into ~/claude-context-engineering (git pull if it is already there), read its README.md, and copy the five files in its commands/ folder into ~/.claude/commands without overwriting any command I already have. Tell me which ones you copied and which you skipped.
```

Or do it by hand:

```sh
git clone https://github.com/christianjohnston-ai/claude-context-engineering.git ~/claude-context-engineering
mkdir -p ~/.claude/commands
for f in ~/claude-context-engineering/commands/*.md; do
  test ! -e ~/.claude/commands/"$(basename "$f")" && cp "$f" ~/.claude/commands/
done
```

If the commands don't show up when you type `/`, restart Claude Code. If one was skipped, you already have a command
with that name: see "Update" below.

Some versions of Claude Code ship their own `/simplify`. If typing `/simplify` doesn't give you an HTML decision page,
install this one under another name and use that instead:

```sh
cp ~/claude-context-engineering/commands/simplify.md ~/.claude/commands/decision-page.md
```

## The method

**Terminal 1 is where I think out loud.** We debate tradeoffs, reject a few approaches, find the gotchas. By the end,
that window is rich, but unfocused. Great for thinking. Bad for execution.

So I don't let it build. And I don't hand its whole conversation to a new agent either. If I wanted that, I'd just hit
resume. I have it write a handoff: which files to read, in what order, and what the conversation found that the code
alone wouldn't show. And that handoff leaves one thing out. It doesn't say what we're building. That's the whole trick.

**Terminal 2 is a fresh agent.** It reads the handoff and writes a priming report: proof that it understood the parts
most likely to bite us. I take that report back to Terminal 1, and it grades it. Did this agent understand, or did it
skim? Only if it understood do I reveal the mission. Then it writes the plan.

**Terminal 3 is a third fresh agent.** It gets the plan and the checks it has to pass at each phase. It doesn't know
why the decisions were made, so it doesn't re-argue them. It just builds.

## Why hide the mission

Because the second an agent knows it's writing a plan, it stops reading to understand and starts skimming for plan
inputs. Hide the mission, ask for proof of understanding, and the agent reads with intent. The priming report does two
jobs: it proves the agent understood the nuance before it plans, and it makes the agent spend its attention on that
nuance.

The first time I ran this against my normal workflow, it caught a bug that would have shipped fifty times too many API
calls. The normal way missed it, because by the time I asked for a plan, its context was a hundred and fifty turns of
soup.

## The five commands, in order

| # | Type it in | Command | What it does |
|---|---|---|---|
| 1 | Terminal 1 | `/delegate-implementation-plan` | At the end of your thinking conversation. Writes the handoff (what to read, in what order, what the conversation found) without the mission, and reserves the path for the priming report. You paste the handoff into a fresh Terminal 2. |
| 2 | Terminal 1 | `/grade-priming-and-release` | When Terminal 2's priming report is written. Grades it and makes one of three calls: RELEASE (reveal the mission), SEND BACK (targeted re-reads) or REFRAME (a new briefing). You confirm the call, and it writes the next prompt for Terminal 2. |
| 3 | Terminal 2 | `/build-implementation-plan` | After you paste the release prompt. Writes the plan: every phase opens with a spec (what must be true when it's done), lists the tasks that make it true, and ends with tests that prove it. The plan is also the to-do list. |
| 4 | Terminal 2 | `/build-execution-prompt` | Once the plan is right. Writes the briefing for the agent that builds: the repo, the rules, the checks per phase, and when to stop and hand off before its context fills up. You paste it, with the plan, into a fresh Terminal 3. |
| 5 | Any | `/simplify` | Whenever you want to review a plan or a decision. Turns it into a one-page HTML and opens it. HTML beats markdown if you plan to review a plan. |

Every command writes its file to a `handoffs/` folder in your project, numbered in order, and stops. Nothing runs on
its own: you carry each file to the next terminal. Add `handoffs/` to your `.gitignore` if you don't want these files
committed. Start all three terminals in the same project folder.

## When to use it

For big changes: a non-trivial edit to a large codebase you already have, where a wrong plan is expensive. It lets me
run several of these at once, each on a different feature, without the mental load piling up.

Not for a one-file fix. For a small change, just describe it to a fresh agent. `/delegate-implementation-plan` will
tell you when the handoff isn't worth it.

## Update

The install never overwrites a command you already have. To update on purpose:

```sh
git -C ~/claude-context-engineering pull
cp ~/claude-context-engineering/commands/*.md ~/.claude/commands/
```

That replaces any command with the same name, including one you changed yourself.

## What is in this repository

- `commands/`: the five slash commands, plain markdown. Read them and change them to fit how you work.
- `LICENSE`: MIT.
