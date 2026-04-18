# Before / After Examples

## Example 1 — Generic output → specific output

### Before

```
Write me a LinkedIn post about breaking into AI.
```

**Typical output:** 400 words of "Breaking into AI can feel overwhelming, but with the right mindset..." — interchangeable with every other AI-generated LinkedIn post.

### After

```
<task>
Write a LinkedIn post about breaking into AI as a career pivoter from a
non-technical background.
</task>

<context>
Audience: mid-career professionals on LinkedIn (30–45, currently in operations,
marketing, or consulting roles), scrolling between job updates.
Voice: direct, specific, evidence-first. Not inspirational.
</context>

<rules>
- Open with a specific claim, not a feeling.
- One concrete example from a real pivoter (use a placeholder like
  [PIVOTER_NAME] if you don't have one).
- No "passionate about," "excited to," or "dreams do come true" language.
- 150–200 words. LinkedIn fold cuts after ~220.
</rules>

<examples>
A good opening: "The most underrated skill for breaking into AI is not
prompt engineering. It's reading an eval output and knowing whether to
believe it."

A bad opening: "Have you ever wondered how to break into AI?"
</examples>

<output_format>
Just the post. No preamble, no hashtags unless genuinely useful.
</output_format>
```

### Patterns applied

- **Role priming + audience specification** (2, 12) — replaced "about breaking into AI" with a specific reader.
- **Voice anchoring** (11) — stated voice as direct/evidence-first.
- **Negative examples** (6) — banned specific failure phrasings.
- **Few-shot examples** (4) — one good-opening and one bad-opening.
- **Output format specification** (3) — no preamble.

---

## Example 2 — Fabricating stats → grounded output

### Before

```
Write three bullet points for a sales one-pager about why our AI QA platform
cuts evaluation costs.
```

**Typical output:** "Teams report cutting evaluation time by up to 62%..." with a number the model invented.

### After

```
<task>
Write three bullet points for a sales one-pager about why our AI QA platform
cuts evaluation costs.
</task>

<rules>
- Do not include any specific percentages, multipliers, or time-savings
  numbers unless I provide them in this conversation.
- Where a number would strengthen the claim, write it as a placeholder like
  [X%] for me to fill in from the customer case study.
- Use qualitative phrasing otherwise: "dramatically," "consistently,"
  "meaningfully."
- Do not attribute claims to unnamed "customer reports" or "industry studies."
</rules>
```

### Patterns applied

- **Refusal-friendly framing** (8) — allowed qualitative phrasing as the default.
- **Citation-or-placeholder** (9) — `[X%]` placeholders instead of invented numbers.
- **Explicit scope boundaries** (14) — banned attribution to nonexistent sources.

---

## Example 3 — Review that inflates everything → honest review

### Before

```
Here's my draft LinkedIn post. What do you think?

[post text]
```

**Typical output:** "This is a strong post! It communicates your experience clearly..."

### After

```
<task>
Review this LinkedIn post draft.
</task>

<rules>
- Do not open with praise.
- Assume the target audience is senior hiring managers at top AI companies.
- Name every specific weakness: hook, specificity, voice, length.
- For each weakness, suggest a concrete rewrite.
- If a line is generic or interchangeable with any other LinkedIn post,
  say so plainly.
- End with a single overall verdict: ship / revise / rewrite.
</rules>

<output_format>
- Bullet list of weaknesses, most important first.
- A rewritten version addressing the top 3 weaknesses.
- One-line verdict.
</output_format>

[post text]
```

### Patterns applied

- **Anti-sycophancy framing** (15) — explicit ban on opening praise.
- **Audience specification** (12) — real quality bar.
- **Output format specification** (3) — structured critique with a verdict.

---

## Takeaway

Each of these rewrites adds 3–5 patterns targeted at the specific failure mode. Adding all 20 patterns to every prompt is worse than picking the right 3.
