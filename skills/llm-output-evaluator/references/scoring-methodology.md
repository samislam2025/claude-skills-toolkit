# Scoring Methodology

The fixed protocol every evaluation follows.

## Step 1 — Read twice

- First read: for overall sense. Note your gut reaction.
- Second read: with the rubric in front of you. Score each dimension independently.

Never score from a single pass.

## Step 2 — Score each dimension

For each dimension:

- Start at the midpoint of the weighted range.
- Move up or down based on specific evidence.
- Require at least one quote from the output for any score above or below the midpoint.

If you cannot produce a quote to justify a score, recenter the score.

## Step 3 — Sum the weighted scores

- Total is out of 100 (weights sum to 100).
- Map total to verdict:
  - **85–100:** Ship — polish only if the stakes justify it.
  - **70–84:** Strong — a few targeted fixes will bring it home.
  - **55–69:** Functional but needs work — material failure modes present.
  - **40–54:** Significant rework needed.
  - **Under 40:** Start over with a better prompt — easier to rebuild.

## Step 4 — Quote every failure

Do not say "the output is sycophantic." Say "the output is sycophantic, e.g., *'That's a strong headline! It conveys your genuine enthusiasm...'* — pattern-matches to the inflation failure mode in the taxonomy."

A failure without a quote is a vibe, not an evaluation.

## Step 5 — Map failures to the taxonomy

For every failure found, tag it with the corresponding failure mode from the [hallucination taxonomy](https://github.com/samislam2025/ai-hallucination-taxonomy) when applicable. This makes mitigations pattern-matchable.

Common tags:
- **FAB** — Factual Fabrication (invented citations, fake stats, phantom APIs)
- **CW** — Confident Wrongness (math errors, wrong code narration, misattributed quotes)
- **DRF** — Instruction Drift (length, format, persona)
- **SYC** — Sycophantic Agreement (wrong-premise agreement, work inflation, position reversal)
- **FP** — False Precision (fake percentages, invented timelines)
- **CTX** — Context Contamination (entity mixup, topic blending, prior-conversation leakage)
- **TMP** — Temporal Confusion (outdated info, version confusion)

## Step 6 — Recommend mitigations

For each failure:

- Name the specific prompt change that would prevent this class of error.
- Order recommendations by impact — highest first.
- Link to the relevant pattern in [prompt-engineering-patterns](https://github.com/samislam2025/prompt-engineering-patterns).

## Step 7 — Calibrate confidence

- **High confidence:** you had the prompt + output + context and all three pointed the same way.
- **Medium confidence:** you were missing one (usually the prompt).
- **Low confidence:** you only had the output, or the output was short / ambiguous / a tiny sample.

State the confidence. Do not pretend to certainty you do not have.

## The discipline

- Do not grade on vibes.
- Do not round up because the user seems proud of the output.
- Do not round down because the output reminds you of bad AI content you saw elsewhere.
- Every score needs a quote. Every quote needs a tag. Every tag needs a mitigation.
