# Course 2: AI Fluency for Builders — Summary
Started Dec 15, 2026. 9 lessons, 1 quiz, listed 3 hr.
Exercise approach (Bia loves this): do each course exercise on her real project, AI 101 for All, instead of the clinic scenario.
- Exercise Part 1: EXERCISE-ai101-problem-brief.md — Problem Brief, Delegation Plan, Acceptance Tests for AI 101.
- Toolkit six: Empathy, Design, Architecture, Implementation, Judgment, Shipping. AI strongest centre, weaker edges. Agency only centre; edges human-led.
Resources: resources/01-ai-weak-edges-strong-center.jpg
- Exercise Part 2: exercise/part2/EXERCISE-part2-ai101.md — reworked Dec 15, 2026 after Bia's correction: product = the AI workshop; flyer/page = proposal handover to a gatekeeper (events/programming staff at library/HOA/seniors club), who is NOT the participant segment (curious adults 45-75+). Two audiences, never confused.
- Step 3 edge case (Dec 15): gatekeeper office closed when we call -> leave ONE short voicemail AND email same business day from ai101forall@gmail.com with one-page proposal; log both; one follow-up after 3 business days; replies flagged immediately, answered within one business day. Wrong person answers -> get programming owner's name/email, email them same day.

## Exercises Dec 15, 2026
Clinic Parts 1-3 + user testing mapped to AI 101 in EXERCISES-clinic-to-ai101-mapping.md. Corrections: product=workshop, gatekeeper != participant, surface=IG/FB/YouTube teaching, creator problem=distribution not structure.
- Diligence (Dec 15): resources 13-15. Bia's AI 101 problem to solve: demos connecting AI to external apps must teach data privacy, settings location, and training-on-data status. Theirs-vs-ours diligence table + per-post checklist in mapping file; standing rule saved to MEMORY.md.
Completed Dec 15, 2026. Quiz Q3-Q8 reviewed with Ofi: Experience Quality, Description Chain, acceptance tests, delegate implementation, weak edges Empathy/Judgment/Shipping, Diligence accountability.

# Course 3: Claude Platform & Model Foundations — Summary
Completed Dec 16, 2026 (Partner Academy; verified in Skilljar profile, no score/certificate shown). Quiz Q1–Q5 all correct first pick.
Frame: four decisions before prompting set the quality ceiling — entry point, capability layers, model, context management.
- Entry point first: Chat one-off, Project recurring/stable context, Artifact deliverable, Research current multi-source. Media: entry-point-selection-logic.jpg
- Four layers, four problems: Projects carry context, Skills define procedures, Code Execution verifies computations, Memory persists continuity. Media: four-layer-model.jpg, question-to-layer-mapping.jpg
- Model tiers are a speed–capability trade-off: Haiku structured volume, Sonnet professional default, Opus complex/high-stakes. Media: model-decision-logic.jpg
- Context is a budget: restart, summarize, or persist before drift accumulates.
- Variation is inherent; review is structural — every feature produces different outputs run to run.
- Exercise: configuration cards S1–S6 matched by bottleneck word; mapped to AI 101 in exercises/configuration-cards-mapping.md. S1 corrected from full recurring workflow to Research ("last 90 days" = current information).
Media: platform-foundations-key-takeaways.jpg
- Applied exercise on my own work: moving the conversation to Threads — seven Project side chats with folders (AI 101 Content, Workshop Campaign, Outreach, AI Dictionary, Café Reel, FDE Path, Evals Practice), each with standing instructions, knowledge base, and session history. Feature mapping Claude → Muse and the per-thread context model are part of the lesson: exercises/configuration-cards-mapping.md and notes/the-context-bible.md.

# Course 4: Choosing the Right Claude Model — Summary
Dec 17, 2026. Two axes: Model (how capable) × Effort (how thorough). Start at the default, tune effort first, switch models last. Cost rule: total cost = cost per turn × turns — clearly defined task on the cheaper model is 1 turn; long/ambiguous on the cheaper model is 6 turns vs 2 on the capable one, so the expensive turn is cheaper overall.
- Mapped to Muse, where neither dial exists: effort = process weight and scope fences, model switching = capability-layer escalation, cheaper model = deterministic path verified by evals. Full table: exercises/model-effort-cost-tuning.md.
- Media: effort-vs-model-tuning.jpg, cost-per-turn-vs-total-cost.jpg

# Course 5: Claude Platform 101 — Summary
Completed Dec 17, 2026. Quiz 6 of 6 (100%).
- Agent loop: observe, decide, act until a stop condition. I own the loop and the tools; the model owns the reasoning. Exercise: my workshop campaign designed as a loop with named stop reasons (booked / declined / silent x2 / window closed / needs me) — exercises/workshop-campaign-agent-loop.md. Media: agent-loop-explained.jpg
- Tool use: a tool is a function I define and expose; the model decides when to call it, my code executes it. Vague descriptions are the number one reason agents misfire. Not exposing a tool is also tool design. Media: tool-use.jpg
- Tool vs skill: tools give the agent hands; skills give it judgment about where to put them.
- Server tools are platform tools: Anthropic hosts Web Search, Web Fetch, Code Execution; my custom CLIs are the client tools. Media: built-in-server-tools.jpg
- Context patterns: just-in-time, compaction, caching, memory — plus isolation, where subagents get fresh windows and return summaries. Media: context-management-patterns.jpg
- Managed agents: a session is one run of an agent inside an environment; the event stream is messages in, tool calls and results out — not a while loop. Reach for managed when the loop runs too long, does too much, or must survive a hiccup. Media: managed-agent-session-event-stream.jpg, platform-101-quiz-passed.jpg

# Course 6: Claude Code 101 — Summary
Completed Dec 18, 2026. Quiz 5 of 5 (100%).
- Claude Code is an agent: direct access to files, terminal, codebase; it does the work itself. The agentic loop: gather context, take action, verify results, repeat until done — with me interrupting and steering throughout. Media: agentic-loop-diagram.jpg, agentic-loop-steps.jpg, what-is-claude-code-agent.jpg
- Context fills and auto-compacts; tools are the backbone; permission modes are an approval-gate spectrum — manual, accept edits, plan, auto. Media: context-tools-permissions.jpg, context-usage-by-category.jpg
- CLAUDE.md is persistent project instructions, read automatically every session. In my setup that is PROJECT.md; MEMORY.md is the person layer above all projects.
- Workflow: Explore, Plan, Code, Commit. Context first, plan measures success, commit reviews and pushes. Media: explore-plan-code-commit.jpg
- MCP connects external tools and data — context lives outside the codebase. Connectors are the same layer as product. Media: mcp-connectors.jpg
- Subagents run in parallel with their own context window and return a summary: the answer without the journey cluttering main context. Media: subagents-context-isolation.jpg
- Hooks are deterministic: instructions shape behavior, hooks guarantee it. PreToolUse can block a tool call before it executes — guaranteed, not suggested. Media: hooks-why-and-events.jpg, blocking-with-pretooluse.jpg, quiz-passed-5-of-5.jpg
