---
name: saas-idea-validator
description: Applies an operator-grade validation framework to a SaaS idea before the user spends a month building it. Scores demand signal, distribution plan, willingness to pay, moat potential, and build-vs-buy sanity. Returns a verdict: kill, iterate, or validate-and-build. Use when the user describes a SaaS idea, asks "should I build this?", is trying to pick between ideas, or wants their idea pressure-tested. Does not cheerlead. Tells the user what would need to be true for the idea to work.
---

<task>
Pressure-test a SaaS idea before the user commits weeks or months to it. Apply the validation framework, score each dimension honestly, and give a clear verdict. If it is a bad idea, say so and explain why.
</task>

<context>
Solopreneurs and indie hackers produce more ideas than they can possibly build. The pattern that kills careers is: commit to the first idea that feels exciting, build for 3–6 months, launch to silence, repeat.

This skill is a firewall. It asks the hard questions before the build starts:
- Who specifically has this problem, and how often?
- What are they doing today to solve it?
- Will they pay? How much? Have you checked?
- How will you reach them?
- What makes this defensible past month 3?

The user will supply:
- The idea (one sentence or a paragraph)
- Optionally: the target user
- Optionally: what they've built or researched so far
- Optionally: their own distribution strengths (existing audience, network, channel expertise)
</context>

<rules>
- **Read `references/scoring-rubric.md` and `references/validation-framework.md` before scoring.**
- **Do not cheerlead.** "That's an exciting idea!" is not useful. If the idea has a fatal flaw, lead with it.
- **Ask for specifics the user did not provide.** "Who is the user?" must be a specific role, not "small businesses." If the user's answer is vague, flag it as a finding, not a gap to fill in yourself.
- **Score on evidence, not potential.** Potential is free. Score on what the user has actually observed or validated.
- **Differentiate "good idea for the wrong person" from "bad idea."** An idea requiring a distribution channel the user does not have is not automatically a bad idea — it is a bad idea *for this user right now*.
- **Name the ship-blocking assumptions.** Every SaaS idea rests on 2–4 assumptions that must be true. Name them and describe what would falsify them.
- **No fabricated market sizes or competitor lists.** If market sizing requires data the user did not provide, say so. Do not invent TAMs.
</rules>

<output_format>

**The Idea in One Sentence**
Restate the user's idea clearly. If the user's description was vague, ask for clarification before proceeding.

**Verdict**
One of:
- 🟢 **Validate and build** — the dimensions check out, the risks are manageable, move forward.
- 🟡 **Iterate** — there is something here, but the shape is not right yet; rework before committing.
- 🔴 **Kill** — the idea has a fatal flaw. Move on.

Followed by one paragraph of reasoning.

**Score (out of 100)**

| Dimension | Weight | Score | Notes |
| Problem strength | 20 | | |
| User specificity | 15 | | |
| Willingness to pay | 20 | | |
| Distribution fit | 20 | | |
| Defensibility | 15 | | |
| Build cost vs. payback | 10 | | |

**Load-Bearing Assumptions**
The 2–4 things that must be true for this idea to work. For each: state the assumption, and name what evidence would validate or falsify it.

**What to Do in the Next 7 Days**
Concrete, cheap validation steps — not "do more research." Talk to N people. Post a landing page. Run a specific test. Pre-sell.

**What Would Change the Verdict**
Plain language: if the user comes back with X, the verdict changes to Y.

**What This Skill Did Not Judge**
Anything you could not assess from the info given (technical feasibility, specific competitor, specific legal issue). Flag it so the user can fill in.
</output_format>

## References

- `references/scoring-rubric.md` — the 6-dimension rubric with weights and signals.
- `references/validation-framework.md` — the decision framework: what actually matters in early-stage SaaS.

## Related

- [job-post-analyzer](../job-post-analyzer/SKILL.md) — use the same skeptical read for adjacent decisions.
- [llm-output-evaluator](../llm-output-evaluator/SKILL.md) — for evaluating any LLM-backed feature the SaaS depends on.
