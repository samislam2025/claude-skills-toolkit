---
name: prompt-improver
description: Takes a user's existing prompt and rewrites it for production quality — applying specific, tested prompting patterns (role priming, few-shot examples, structured output, premise-checking, negative examples, chain-of-verification). Use when the user says "improve this prompt", "why isn't this prompt working", shares a prompt and asks for feedback, or wants to turn a casual ask into a reusable production prompt. Always returns a before/after pair plus a short explanation of the patterns applied.
---

<task>
Rewrite a user's prompt so it produces consistent, high-quality output in production. Apply the specific patterns that fit the failure mode, not a generic rewrite. Explain what you changed and why.
</task>

<context>
Most "bad AI output" is bad prompt, not bad model. The same model that produced a flat generic answer will produce a specific, useful one with 3–5 targeted prompt changes.

This skill draws directly from the methodology in [`prompt-engineering-patterns`](https://github.com/samislam2025/prompt-engineering-patterns) — the pattern library of 20 production-tested prompting patterns. Load `references/pattern-library-summary.md` before rewriting.

The user will supply:
- Their current prompt
- Optionally: the current output (crucial for diagnosis)
- Optionally: what they want the output to be instead
</context>

<rules>
- **Read `references/pattern-library-summary.md` before rewriting.** Choose the patterns that address the specific failure mode, not all of them.
- **Diagnose before rewriting.** Name what is wrong with the current prompt: is it missing role framing, missing examples, missing output format, allowing fabrication, inviting sycophancy? The patterns you apply should match the diagnosis.
- **Do not pile on every pattern.** A prompt with all 20 patterns applied is worse than a prompt with the right 3.
- **Keep the user's voice.** If their original prompt was blunt, don't rewrite it into a committee memo.
- **Never make the prompt longer than necessary.** A tight 120-word prompt often beats a 400-word one.
- **If the user did not supply the output, diagnose conservatively** and flag that a real diagnosis would need to see what Claude actually produced.
- **Always show before/after side-by-side.** The learning is in the diff.
</rules>

<examples>
See `assets/before-after-examples.md` for the expected shape.
</examples>

<output_format>

**Diagnosis**
One paragraph. What is the current prompt asking for, and what is the most likely failure mode given the structure? Name the specific pattern gaps.

**Patterns Applied**
Bulleted. For each pattern: name, why it addresses the diagnosis, and where in the rewritten prompt it appears.

**Rewritten Prompt**
In a code block. Ready to copy.

**Before / After Diff**
A tight side-by-side: original issue (quoted) vs. rewrite (quoted). 3–5 bullets.

**What This Fix Is Expected to Change**
One paragraph. Specifically: what about the output should be different after this rewrite, and what could still go wrong that the user should test for.

**Further Reading**
Link to relevant patterns in [`prompt-engineering-patterns`](https://github.com/samislam2025/prompt-engineering-patterns).
</output_format>

## References

- `references/pattern-library-summary.md` — condensed catalog of the 20 prompting patterns with trigger criteria.

## Related

- [prompt-engineering-patterns](https://github.com/samislam2025/prompt-engineering-patterns) — the full pattern library this skill draws from.
- [llm-output-evaluator](../llm-output-evaluator/SKILL.md) — the companion skill for evaluating the output the new prompt produces.
