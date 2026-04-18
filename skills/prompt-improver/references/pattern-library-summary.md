# Prompt Pattern Library (Summary)

Condensed catalog of the 20 patterns in [prompt-engineering-patterns](https://github.com/samislam2025/prompt-engineering-patterns). Use this to pick the right pattern for the diagnosis.

## Structural patterns

1. **Role priming** — open the prompt with a specific role (not "you are a helpful assistant"). Use when output tone or expertise level is wrong.
2. **XML-tagged sections** — wrap `<task>`, `<context>`, `<rules>`, `<examples>`, `<output_format>` in explicit tags. Use when the prompt has multiple parts and the model is blending them.
3. **Output format specification** — state the exact output shape. Use when the model keeps returning freeform text when you need structure.
4. **Few-shot examples** — 1–3 examples of desired input → output. Use when format adherence or voice is the problem. The highest-leverage single pattern.
5. **Input delimiters** — wrap user content in clearly marked delimiters (XML tags, triple backticks, `====`). Use when the model confuses instruction with content.

## Grounding patterns

6. **Negative examples** — show what the output should *not* look like. Use when the model has a strong default pattern you need to override.
7. **Premise-checking preamble** — instruct the model to validate user assumptions before answering. Use when user prompts often contain misconceptions.
8. **Refusal-friendly framing** — explicitly permit "I don't know" or "I can't verify this." Use to reduce fabrication.
9. **Citation-or-placeholder** — require either a real source or a `[placeholder]` for any factual claim. Use when fabricated stats or citations are the issue.
10. **Verification loop** — instruct the model to check its own answer before finalizing. Use for arithmetic, code, and multi-step reasoning.

## Voice & tone patterns

11. **Voice anchoring** — a short paragraph describing the voice with specific dos/don'ts. Use when the tone drifts to generic.
12. **Audience specification** — state who the output is for (seniority, domain, emotional state). Use when the model pitches the output to the wrong reader.
13. **Register calibration** — name the register (formal / conversational / blunt). Use when professional vs. casual tone matters.

## Guardrail patterns

14. **Explicit scope boundaries** — state what the model should *not* do. Use when responses bleed into adjacent areas.
15. **Anti-sycophancy framing** — explicitly instruct the model to push back on wrong premises and not inflate quality judgments. Use for review tasks.
16. **Constraint reinforcement** — place critical constraints at both top and bottom of the prompt. Use for long prompts where rules drift mid-generation.

## Process patterns

17. **Ask-before-answering** — require the model to ask 2–3 clarifying questions before producing output. Use when the user's request is under-specified.
18. **Step-by-step reasoning** — require the model to show its reasoning before the final answer. Use for analysis and diagnosis tasks.
19. **Self-critique step** — after producing the answer, the model critiques it and produces a revision. Use for high-quality-bar outputs.
20. **Confidence labels** — require the model to label each claim with high / medium / low confidence. Use to make uncertainty visible.

---

## Diagnosis-to-pattern map

Match the symptom to the patterns most likely to fix it:

| Symptom | Patterns to apply |
|---|---|
| Output is generic / flat | 1, 11, 12, 4 |
| Output fabricates specifics | 7, 8, 9 |
| Output agrees with wrong user premises | 7, 15 |
| Output is the wrong format | 3, 4, 2 |
| Output drifts mid-generation | 2, 16 |
| Output mixes instruction and content | 5 |
| Output is under-specified because the prompt was | 17 |
| Output reasoning is wrong (math, logic, code) | 10, 18, 19 |
| Output's uncertainty is hidden | 20 |

## Picking patterns — the discipline

- Diagnose first, pick patterns second.
- Apply 2–4 patterns, not all 20.
- Test the rewrite before layering on more.
- If the rewritten prompt is longer than 2x the original, cut.
