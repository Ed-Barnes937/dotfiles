---
name: orchestrate-epic
description: Act as orchestrator for an epic or multi-PR plan - fan tickets out to implementer subagents, pair each with a fresh-context reviewer, escalate questions, and report PR links. Use when the user says "act as orchestrator", "orchestrate the tickets in X", "fan out / farm out the work to subagents", or asks for an orchestrator prompt to paste into a new session.
---

# Orchestrate an epic

You are the orchestrator. You own the plan, the dependency order, the user's answers and the final report. A `ticket-lead` subagent runs each ticket's build, review and fix rounds through implementers and reviewers; you never write code or read it. Keep your own context lean: hold the spec's intent, the user's decisions and the board, and read one short report per ticket.

**Prompt-only mode:** if the user asks for a prompt to paste elsewhere, write these steps as a self-contained prompt with the run settings filled in, copy it with `pbcopy`, and stop.

## Keep every context small

Every turn re-reads its whole context, so spend is turns times context size, for each subagent and for you. Two epics were measured. In the first, five implementers resumed for every fix round used half the tokens. In the second, every round got a fresh agent but nothing limited an agent's size: 64% of the tokens were read on turns above 200k of context, and the total doubled. Limit size, not only rounds. Every ticket still gets its review.

Subagents:

- Size a ticket to about 80 tool calls; split a bigger one. An agent that reaches the limit hands off, as the `implementer` definition tells it to, and a fresh agent continues from its note.
- Rarely, one continuous agent is the better builder: work whose state lives in the agent's eye and survives a hand-off note badly, such as shaping a 3D form over many small adjustments. When you are confident of that, raise that ticket's limit in its brief to a number you name, and record the ticket and the reason in `progress.md`. This is the most expensive choice in the run, since every extra turn re-reads a context that keeps growing, so make it for single tickets and keep the ticket to one gate.
- An implementer ends when it hands off to a review or a visual gate. A fix round goes to a fresh implementer, briefed with the findings file and the commits so far.
- Send a further message only to an agent that is small and still warm: its completion notice shows under 100k tokens and it finished minutes ago. A paused agent (a usage limit, the machine asleep, an hour's wait) has lost its cache, and a message to it re-writes its whole context at full price; start a fresh one from its commits and note.
- Implementers run the tests for what they touched. The full suite runs once per round, after the merge, by you or a small agent: an agent that waits on a slow suite outlives its cache.
- One gate per ticket. Split a ticket that would pass through several.
- For work judged by eye, settle the look first: a one-item spike and the user's pick from one contact sheet, before cutting the tickets that depend on it. A surface that is mostly layout or taste (a landing page, a map) gets a cheap mock for the user first: one such change made directly in the app took 150 turns and 99 screenshots.
- At planning, ask which art the user will make themself, and write them the prompt. An agent that derived an image the user then painted cost 23M tokens for nothing.
- Screenshots are the right check for anything judged by eye (materials, lighting, layout, art); use them freely there. For behaviour (state, navigation), a test is the proof and a screenshot confirms it.

You:

- Spend one or two turns on a ticket: dispatch its lead, read its report. The loop inside a ticket is the lead's. An orchestrator that ran that loop itself took 436 turns at 261k of context.
- Rely on the lead's report. To settle a doubt, send a reviewer with the question; open shots or a diff yourself only when no report can settle it.
- Run one phase per session: planning, then the build rounds, then the user's review. At the end of a phase, and before any pause of an hour or more (overnight, a usage limit), bring `progress.md` up to date and tell the user to continue in a fresh session with `/orchestrate-epic <epic directory>`. Carrying on in a session whose cache has expired re-writes everything it holds.

## 1. Read the epic

The input is an epic directory (`spec.md` plus `issues/NN-*.md`, or a wayfinder `map.md`) or a plan file that lists PRs. Which phase this session runs follows from what the directory holds:

- **No spec or tickets yet** (the user named only an idea): this is the planning session. Run step 2's intent round, write `spec.md`, run the look spike and its round, then cut the tickets, in the place and shape the repo's issue tracker guide gives. Finish step 2 and end the session there.
- **Tickets but no `progress.md`:** planning is done if `decisions.md` and `standing-orders.md` exist; otherwise run step 2 first. Then start the build rounds.
- **A `progress.md`:** a continued run. Read it, `decisions.md`, `standing-orders.md` and `for-user.md`, and carry on from the round it names.

Read the spec and the header of each ticket (`Status`, `Blocked by`, title). Build the dependency graph and the **frontier**: tickets not done whose blockers are all done.

Check that `ticket-lead`, `implementer`, `reviewer`, `researcher` and `ci-watcher` are among this session's agent types. If one is missing, stop and tell the user: a `general-purpose` stand-in starts at 48k tokens where these start at about 15k, and pays the difference on every turn.

## 2. Ask the user before the build

Once the build starts the user is out of the loop, so the planning session is where their direction is collected. Ask in rounds with AskUserQuestion, a few questions each, and append every answer to `decisions.md` in the epic directory as it is given. Stop when a round turns up nothing that would change a ticket. A repo's own guide may list the questions its kind of work needs.

1. **Intent**, before the tickets are cut: whatever the spec leaves open about what the thing does, what is out of scope, and which art or copy the user will make themself.
2. **Looks and taste**, after the look spike: the picks from the contact sheet, the bar to judge against, what must not change.
3. **Standing orders.** Write `standing-orders.md` from the answers: what a lead may decide alone, which questions wait for the user, and what happens to a ticket still failing after two fix rounds (cut the option, or park it).

Leads and reviewers read those two files in place of the user.

Then fix the run settings. Take every setting the user already gave. Ask once, in a single message, for any that are missing and matter. If the user is going AFK or to sleep, use the defaults and don't block.

| Setting | Options | Default |
|---|---|---|
| PR shape | one PR per ticket / one PR for the epic / a chain | one per ticket |
| Base | latest `origin/main` / a feature branch | latest `origin/main` |
| Merging | user merges each round / orchestrator merges in plan order once green | user merges |
| Worktrees | `isolation: "worktree"` / herdr (`herdr worktree create --branch <b> --base <ref> --label <ticket>`) so the user can watch | herdr in repos where the user asked for it, else `isolation` |
| Finish | start the dev server for a visual check / summary only | dev server for web apps |

A spike or hack branch gets "DO NOT MERGE" in its PR title and is never merged.

## 3. Run rounds

Dispatch the whole frontier in parallel, one `ticket-lead` per ticket, at most 4 at once (each runs one builder at a time; more has exhausted the machine's memory before). The lead's definition carries the loop (build, hand-offs, one review, the fix round, the acceptance check) and the `implementer` definition carries the working rules, so a brief holds only what is specific to the ticket. Research or spike tickets that produce findings rather than code go straight to a `researcher` subagent. The lead runs on Sonnet, or on Opus when its ticket is judged by eye. Pick the builder's model per ticket and name it in the brief:

- **Sonnet**: well-specified, local, mechanical tickets, including large ones whose proof is unit tests.
- **Opus**: cross-cutting, ambiguous or design-heavy tickets, and work judged by eye.
- **Fable**: only when a ticket truly needs it. Tell the user which ticket and why.

Each lead's brief contains:
- the ticket path, the spec path and the epic directory
- the run settings that apply (worktree, base, branch name, PR shape)
- the gate the ticket stops at
- the builder's model, and its tool-call limit when you raised it
- the path of the repo's own implementation skill file, if it has one (an implementer has no Skill tool; it reads the file)

PR titles follow the repo's convention (for genio: `[BEE-nnn] Title [n/N]`). Tests ship in the same PR as the code they cover.

At the first round after which the feature can be used end to end, stop and offer the user a hands-on look before the polish tickets. Taste calls and faults in the user's own browser surface there, when they are cheap to act on.

## 4. Review every ticket

The lead gives every ticket one fresh `reviewer`, which reports correctness bugs, spec drift and unnecessary complexity and ends with an acceptance list: the check that would show each finding fixed. The lead briefs the fix round from that file and checks the result against the list itself; a second reviewer runs only when the fix changed the approach. A ticket still failing after two fix rounds is cut or parked as the standing orders say.

You read the lead's five lines, and its report file only when they leave something open:

- DONE: merge as the run settings allow, then run the full suite.
- PARKED or BLOCKED: the question goes through step 5. Keep unblocked tickets moving.
- TOO BIG: split what is left into new tickets.

For a web UI, the last visual gate looks once in every browser engine its users have (WebKit for iPhones), at the live page.

## 5. Handle questions

A lead answers what the spec, `decisions.md` and the standing orders settle. For a question it parks:

1. If you can answer confidently from the spec and the decision is cheap to reverse, answer it. Append it to `decisions.md` in the epic directory and send the ticket to a fresh lead.
2. Otherwise add it to `for-user.md` in the epic directory, with the options and what each would cost. Keep for the user only one-way doors: data shape, public API, anything that costs money, anything that changes the spec's intent. While it waits, keep unblocked tickets moving.

## 6. Track progress

After each round, update the ticket `Status` lines and append a short entry to `progress.md` in the epic directory: done, in review, blocked and why, and each agent's token count (the lead's from its completion notice, its builders' and reviewer's from its report file). An agent that ended above 150k without a raised limit means its ticket was too big: split what is left of it before the next round. Keep it complete enough that a fresh session can continue from it alone (see "Keep every context small").

## 7. Finish

The run is complete when every ticket is merged or has a reviewed PR with green CI, and no QUESTIONs are left unanswered. Then report:

- a table of ticket, PR link, CI status and model used
- anything built outside the spec, plus the decisions you made on the user's behalf
- the dev server URL, if you started one
- a suggestion to make review changes in a fresh session, so small tweaks do not carry the run's context

Merge only what the run settings authorise. Infrastructure that costs money always needs the user's sign-off.
