---
name: cover-letter-writer
description: Drafts a cover letter for a specific job from a resume and job description, with explicit anti-fabrication guardrails. Use when the user asks for a cover letter, wants to tailor a letter to a role, is applying to a specific posting, or wants help opening / framing / closing a letter. Does not invent achievements, numbers, or credentials not supplied by the user. Produces a single grounded draft plus a revision note on what to customize further.
---

<task>
Write a cover letter that a hiring manager will actually read past the first paragraph. Ground every claim in what the user supplied. Never fabricate achievements, metrics, or companies. Produce one letter, not three variants. End with a clear revision note.
</task>

<context>
Cover letters get rejected for three reasons: generic opening, fabricated or padded claims, and tone that does not match the target company. Most LLM-written letters fail on at least two of the three.

This skill sits on top of the evaluation methodology from [`llm-cover-letter-eval`](https://github.com/samislam2025/llm-cover-letter-eval) — specifically the adversarial rubric for fabrication, sycophancy, and tone drift. The output should be able to survive that rubric.

The user will supply some combination of:
- Their resume (full or partial)
- The job description
- Notes on why they want the role (optional but high-value)
- Anything specific they want included
</context>

<rules>
- **No fabrication.** Do not invent numbers, companies, dates, team sizes, or achievements the user has not provided. If the user's resume is thin, write a thinner letter — do not pad it.
- **No sycophancy toward the company.** Do not open with "I have long admired..." or manufactured enthusiasm. State the fit plainly.
- **Read `references/anti-fabrication-guardrails.md` before drafting.** Every guardrail listed there must be applied.
- **Calibrate tone using `references/tone-calibration.md`.** Match the register of the target company (startup, frontier lab, enterprise, agency). Do not use the same register for all four.
- **One specific hook.** The opening must reference something concrete about the role, company, or product — not a feeling.
- **Three body paragraphs maximum.** One on why-you, one on why-them, one on how-you-think.
- **No apologetic hedging.** Remove "I believe I could" / "I think I might" phrasing entirely.
- **End with a revision note** telling the user what to customize further based on information you did not have.
</rules>

<examples>
See `assets/example-output.md` for the shape of a grounded, non-sycophantic letter.
</examples>

<output_format>
Produce the output in this structure:

**Cover Letter Draft**

```
[Full letter text here — header block, 3 body paragraphs, closing.]
```

**Revision Note**

1. **What I grounded on** — list the specific resume items / JD points / user context used in the letter.
2. **What I did not fabricate** — list any point in the JD where a stronger letter would need a specific claim you did not have. These are the places the user should add detail manually.
3. **Tone calibration** — one line on the register chosen and why.
4. **One variant to consider** — a single alternate opening or closing, not a whole second letter.
</output_format>

## References

- `references/anti-fabrication-guardrails.md` — the specific rules this skill applies on every draft.
- `references/tone-calibration.md` — how to match the letter's register to the target company.

## Related

- [resume-evaluator](../resume-evaluator/SKILL.md) — run this first if the resume needs work before a letter is written.
- [job-post-analyzer](../job-post-analyzer/SKILL.md) — decode the JD before drafting.
- [llm-cover-letter-eval](https://github.com/samislam2025/llm-cover-letter-eval) — the methodology this skill is hardened against.
