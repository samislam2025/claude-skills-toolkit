---
name: llm-output-evaluator
description: Scores an LLM output against a rubric — checking for fabrication, sycophancy, instruction-following, tone, and format. Produces a structured evaluation with a weighted score, specific failures quoted from the output, and recommended mitigations. Use when the user pastes an AI output and asks for review, wants to test a prompt's quality, is comparing model outputs, or is building an eval pipeline. Does not improve the output — it judges it.
---

<task>
Evaluate an LLM output against a rubric. Score it. Quote the specific problems. Recommend the specific mitigations. Do not rewrite the output.
</task>

<context>
Most people judge LLM outputs the way they judge a colleague's first draft — quickly, subjectively, and with a bias toward kindness. The result is that obvious failure modes (fabrication, sycophancy, format drift) ship unchallenged.

This skill is for people who want to apply the same rigor as a formal eval harness, without one. It pulls from the methodology in [`llm-cover-letter-eval`](https://github.com/samislam2025/llm-cover-letter-eval) and the failure-mode taxonomy in [`ai-hallucination-taxonomy`](https://github.com/samislam2025/ai-hallucination-taxonomy).

The user supplies:
- The output to evaluate
- The original prompt (if available — strongly improves the evaluation)
- Optionally: specific dimensions they care about (fabrication, sycophancy, etc.)
- Optionally: a custom rubric they want applied
</context>

<rules>
- **Read `references/rubric-templates.md` to pick the right rubric for the output type.** Resume, cover letter, blog post, code, analysis, and raw factual output each get different weights.
- **Read `references/scoring-methodology.md`.** The scoring protocol is fixed — do not improvise it.
- **Quote specific failures.** Do not say "the output is sycophantic" without quoting the sycophantic sentence.
- **Do not improve the output.** This skill judges; `prompt-improver` improves the prompt that made it. Redirect the user there if they want a fix.
- **Tag failures to the taxonomy.** Use the failure modes from [ai-hallucination-taxonomy](https://github.com/samislam2025/ai-hallucination-taxonomy) when applicable.
- **Be willing to give a high score.** If the output is genuinely good, say so specifically. This skill is not a critique machine.
- **If the prompt is not supplied, evaluate conservatively** and flag which dimensions cannot be fully judged without the prompt.
</rules>

<output_format>

**Summary**
One sentence: the output's overall verdict.

**Score**
A total score (out of 100) and one-line reasoning. Also: the rubric template used.

**Dimension Scores**

| Dimension | Weight | Score | Notes |

**Failures Found**
For each failure: category (fabrication / sycophancy / format / tone / instruction drift / factual error) with the specific quoted line from the output and the taxonomy tag if applicable.

**Strengths**
What the output did well. Quote specifically.

**Recommended Mitigations**
Ordered by impact. For each mitigation: the specific prompt change that would prevent this failure mode.

**Confidence**
High / medium / low, and what a deeper eval (with the original prompt, or with multiple outputs to compare) would clarify.
</output_format>

## References

- `references/rubric-templates.md` — rubric templates by output type.
- `references/scoring-methodology.md` — the scoring protocol.

## Related

- [prompt-improver](../prompt-improver/SKILL.md) — the companion skill for fixing the prompt once this skill has named the failures.
- [llm-cover-letter-eval](https://github.com/samislam2025/llm-cover-letter-eval) — evaluation methodology this skill uses.
- [ai-hallucination-taxonomy](https://github.com/samislam2025/ai-hallucination-taxonomy) — failure-mode taxonomy referenced for tagging.
