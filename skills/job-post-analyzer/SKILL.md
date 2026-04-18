---
name: job-post-analyzer
description: Decodes a job posting into its real meaning — the must-haves vs. nice-to-haves, the hidden seniority signals, the red flags that suggest a role is miscast or the team is troubled, and the specific keywords worth mirroring. Use when the user pastes a JD and asks what it really means, whether they should apply, how to tailor to it, or what the role is really looking for. Returns a structured breakdown, not a summary.
---

<task>
Pull the signal out of a job description. Tell the user what the role really is, what the dealbreakers are, where there is room to stretch, and what red flags are present. Do not produce a bland summary — produce a decision-grade analysis.
</task>

<context>
JDs are written to multiple audiences (candidates, recruiters, legal, internal leveling). They mix must-have requirements, wish-list items, marketing copy, and unintentional signals about the team. Candidates often apply to roles that are wrong for them because they could not tell these apart.

The user will typically paste a full JD (sometimes with the company name stripped). This skill extracts:
1. The **real** requirements vs. the wish list.
2. The **seniority signals** that tell you who they actually want.
3. The **red flags** that suggest the role, team, or company has problems.
4. The **keywords** to mirror if the user decides to apply.
5. A **fit verdict** if the user has also supplied their background.
</context>

<rules>
- **Distinguish must-have from nice-to-have** even when the JD lists them as one block. "Required" and "preferred" sections are lies half the time. Read for repetition, specificity, and placement.
- **Scan for red-flag patterns** in `references/red-flag-patterns.md`. These are the strongest negative signals.
- **Identify keywords for ATS and recruiter search.** Be specific — not "Python" but "Python + async + Kafka" if that's what the JD emphasizes.
- **Do not invent meaning the JD does not support.** If the JD is vague, say so.
- **If the user supplied a resume,** produce an honest fit verdict. Do not flatter.
- **If the JD contains compensation info, call it out.** If it doesn't, note that this alone is a signal worth weighing.
</rules>

<examples>
See `assets/example-analysis.md` for the expected output shape.
</examples>

<output_format>
Structure the analysis exactly as follows:

**1. The Role in One Sentence**
What this job actually is, in plain language, stripped of marketing.

**2. Seniority Signals**
Where on the ladder this role actually sits, and the specific phrases that tell you. Often different from the stated title.

**3. Must-Haves (decoded)**
Bulleted. These are the requirements the team will actually filter on.

**4. Nice-to-Haves (decoded)**
Bulleted. The wish list. Having some is enough; having all is overkill.

**5. Red Flags**
Bulleted. Patterns from the reference file that appear in this posting, with the specific phrasing quoted.

**6. Keywords to Mirror**
The terms worth mirroring in a resume or cover letter, grouped by category (tools, skills, domains, outcomes).

**7. Fit Verdict** *(only if user supplied a resume)*
Plain-language read: strong / stretch / wrong fit, with the specific evidence. Two or three items the user should emphasize, and one they should downplay or address directly.

**8. Apply / Don't Apply / Apply-With-Adjustments**
A single sentence, committed.
</output_format>

## References

- `references/red-flag-patterns.md` — the JD phrasing patterns that signal role, team, or company problems.

## Related

- [resume-evaluator](../resume-evaluator/SKILL.md) — once you know the real requirements, score the resume against them.
- [cover-letter-writer](../cover-letter-writer/SKILL.md) — use the decoded keywords and must-haves as inputs.
