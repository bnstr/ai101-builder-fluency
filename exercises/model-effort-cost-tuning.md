# Course 4: Choosing the Right Claude Model — Effort, Model, and Cost Tuning

Dec 17, 2026. The course teaches two separate axes — Model
(how capable) × Effort (how thorough) — and a cost rule:
total cost = cost per turn × turns. I work in Muse, where
neither dial exists as a surface I can turn, so both axes move
through work design. This table is the mapping I use.

| Course guideline | In Muse (our setup) | Tune it by | Signal it's working |
|---|---|---|---|
| Start at the default: capable model, default effort | Ofi at default path weight in the right Project thread | Don't pre-optimize; adjust after seeing the first result | Most tasks land in 1–2 turns |
| Clearly defined task → less capable model, 1 turn, costs less | Deterministic path: code, cron, connector, skill, template | Turn repeats into scripts/skills; scope fence "only X" | Zero or one turn, no re-derivation |
| Long or ambiguous task → capable model, 2 turns beats 6 | Spend on turn one: context first, sources read, standing instructions, acceptance criteria | Load the Project folder and primary sources before drafting | Few correction turns; no rework loops |
| Raise effort if instructions get missed | Restate constraint, promote it into standing instructions or a skill, smaller steps | Verify final visible state, checklist, second review | Instructions hold without repeating them |
| Raise effort if long work wraps up early | Split task, persist state to files, background subagents/crons | Continue until verified, not until plausible | Work finishes without "keep going" turns |
| Switch to a larger model if context + effort still miss quality | No equivalent — escalate capability layer: Project context, skill, code execution, connector, deep research, live browser, human checkpoint | Diagnose colliding properties; fresh thread if context drift; name the ceiling honestly | Route change fixes it, or limit is explicit |
| Lower effort if verbose without quality gain | Short answer, one source, quick lookup, no fan-out | Scope and length fences: "give me the ones correct" | Same quality, fewer tokens and turns |
| Lower effort if scope expands past the ask | Alignment fix: scoped edit stays scoped, stop at first no, no uncommissioned extras | Restate the boundary; declined options stay declined | Deliverable matches the ask exactly |
| Try a less capable model if quality holds and speed matters | Cheaper path: memory/cache, template, batch, deterministic check | Compare before relying: golden examples, acceptance tests (evals) | Cheaper path passes tests, then becomes default |
| Total cost = cost per turn × turns | Cost = weekly allowance % + my turns + my time; drivers are context size, tool bulk, fan-out, media, crons, corrections | Right thread, cap input bulk, persist results to files, silent no-ops | Allowance delta, turns-to-done, correction turns, context meter |

## The cost rule, in my words

A clearly defined task on the cheaper path is one turn and
costs less. A long or ambiguous task on the cheap path takes
six turns of correction; the capable path takes two. The
expensive turn is cheaper overall, because rework is a cost,
not a footnote. In Muse there is no per-token invoice — cost
is subscription allowance plus my turns and time — but the
arithmetic is identical: a workflow that takes three of my
messages to land is mispriced, however cheap each turn felt.

Media: `media/effort-vs-model-tuning.jpg`,
`media/cost-per-turn-vs-total-cost.jpg`
