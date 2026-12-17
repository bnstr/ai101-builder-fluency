# Course 3 Exercise: Configuration Cards, Feature Mapping, and Moving to Threads

Claude Platform & Model Foundations, completed Dec 16, 2026.

## The configuration-card exercise

Match six work scenarios to six configurations (entry point +
capability layers + model). The lesson I keep: find the
bottleneck word first, the configuration follows it.

| Scenario | Bottleneck | Configuration |
|---|---|---|
| Competitor launches, last 90 days | current information | Research · Sonnet |
| Weekly meeting notes, fixed format | recurring, stable context | Project + Skill · Sonnet |
| 15-page board analysis, uploaded reports | judgment over given material | Project (knowledge base) + Artifact · Opus |
| 800 survey responses, rates by department | calculation must be accurate | Code Execution · Haiku/Sonnet |
| Monthly variance analysis, standard template | recurring + verified numbers | Project + Code Execution + Skill · Sonnet |
| Quick one-off vendor reply | one-off drafting | Chat + Artifact · Sonnet |

My first pick on the competitor scenario was the full recurring
workflow; the correction is the point. No dataset, no
calculation, no fixed format, nothing recurring was stated —
"last 90 days" made it a Research task. Over-configuring is
its own failure mode.

## The exercise I actually did on my own work: moving to Threads

The applied exercise for AI 101 and my other workstreams was
not hypothetical. It was moving the conversation out of one
long main chat into dedicated **Threads** — in Muse, a side
chat paired with a Project folder per workstream:

- AI 101 Content, Workshop Campaign, Outreach, AI Dictionary
- Café Reel, FDE Path, Evals Practice

Each Thread carries its own standing instructions, its own
knowledge base, and its own session history in its Project
folder. Recurring work with stable context stops paying the
re-setup tax: no re-pasting background, no re-explaining the
voice, the audience, or the rules every session. And because
each thread has its own context window, one workstream's
context never pollutes or crowds out another's. The full
context model is in [The Context Bible](../notes/the-context-bible.md).

This is the course's Project logic, implemented in the tool I
actually use: the entry-point decision made once, structurally,
instead of re-made (badly) at the start of every session.

## Feature mapping: Claude → Muse

The course teaches Claude's surfaces. I work in Muse, so the
lesson only sticks if every feature maps to where it lives in
my setup:

| Claude | Muse | Shape difference |
|---|---|---|
| Chat | Main chat | One-off questions, quick drafts, exploratory prompting |
| Projects | Side chat (Thread) + Project folder | Muse splits what Claude bundles: standing instructions, knowledge base, and session history live in files the thread loads |
| Artifacts | Spaces and documents | Deliverables built in chat, opened and read by the recipient |
| Research | Deep research agent | No toggle to select: I ask, and an isolated research agent runs the investigation and returns a sourced report. Quick lookups stay in chat |
| Skills | Skills (SKILL.md playbooks) | Same job — consistent procedures. Mine are files: inspectable, editable, versioned, and they can carry scripts |
| Code Execution | The agent's own computer | A persistent VM with terminal, filesystem, and browser: run code, verify numbers instead of estimating, scheduled jobs between sessions |
| Memory | Memory files + search | Continuity lives in files I can open, correct, and back up, plus Project folders for workstream-level continuity |
| Model tiers (Haiku / Sonnet / Opus) | No per-task model ladder | The decision moves from *which model* to *how the work is designed*: routine volume → code and batch processing; professional work → the agent with skills and sources loaded; complex/high-stakes → more verification around the same model |

One mapping needed care: complex, high-stakes work is not
automatically Research. When the complexity is deep multi-source
investigation of current external information, that slice maps
to the deep research agent. When it is judgment over my own
context, data, or decisions, it stays with my agent plus
verification weight — the researcher is isolated, with no
memory, files, or accounts. Entry point and model tier are
separate axes.

## Model tiers, translated

Haiku for routine structured work at volume, Sonnet for most
professional drafting and analysis, Opus when quality outranks
speed on ambiguous, high-stakes material. My one-sentence
justification from the exercise: I choose Opus because it buys
the deepest nuanced interpretation of ambiguous signals for a
high-stakes deliverable, and it costs more time and usage than
Sonnet — a trade worth making when judgment quality, not
speed, is the bottleneck.

## Context is a budget

Long conversations degrade as context fills. Restart, summarize,
or persist. The quiz version: two hours into a session, the
framework defined at the start stops steering responses — the
fix is a new conversation with a summary of decisions, not a
bigger model and not more context poured into a full window.
In Muse this is per-thread: each Thread has its own window
and meter, files are the bridge between threads, and every
worker (subagent, researcher, browser task, scheduled run)
gets its own desk. Details: [The Context Bible](../notes/the-context-bible.md).
