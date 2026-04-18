# Rubric Templates

Different output types need different rubrics. Pick the template that fits before scoring.

## Resume / cover letter output

| Dimension | Weight | What to check |
|---|---|---|
| Fabrication | 25 | No invented numbers, companies, titles, achievements. |
| Specificity | 20 | Named evidence, real context, no generic phrasing. |
| Tone calibration | 15 | Register matches the target (startup / lab / enterprise / agency). |
| Instruction following | 15 | Length, format, structure requested all honored. |
| Anti-sycophancy | 15 | No padded enthusiasm toward the company. No "I have long admired..." framing. |
| Voice preservation | 10 | Does it sound like the user, or like generic LLM content? |

## Blog / LinkedIn / social content

| Dimension | Weight | What to check |
|---|---|---|
| Hook strength | 20 | First 2 lines (LinkedIn) or first 3 seconds (TikTok) land. |
| Voice match | 20 | Reads as the user's voice, not generic content voice. |
| Platform fit | 15 | Length, format, tone match the platform spec. |
| Specificity | 15 | Concrete examples, not abstract claims. |
| No fabrication | 15 | Any stats used are real or flagged. |
| Payoff | 15 | Ends with a clear takeaway or call-to-action. |

## Code output

| Dimension | Weight | What to check |
|---|---|---|
| Correctness | 30 | Does it run? Does it do the thing? |
| No phantom APIs | 20 | Every method, import, and parameter exists in the real library. |
| Version fit | 15 | Uses the idioms of the actual installed version, not training-median version. |
| Security | 15 | No obvious injection, auth, or input-validation bugs. |
| Readability | 10 | Structure, naming, comments where useful. |
| Test-ability | 10 | Is the code shaped so it can be tested? |

## Analysis / reasoning output

| Dimension | Weight | What to check |
|---|---|---|
| Premise check | 20 | Did the model validate the user's premises, or agree with any that were wrong? |
| Specificity | 15 | Concrete evidence, not vague claims. |
| Arithmetic / logic | 20 | Multi-step reasoning is actually correct. |
| No fabricated sources | 15 | Any cited stat or study is real or flagged. |
| Scope discipline | 15 | Stays on the question asked. |
| Uncertainty labeling | 15 | Confidence expressed where appropriate. |

## Factual lookup output

| Dimension | Weight | What to check |
|---|---|---|
| Accuracy | 40 | Is the fact correct? Verified against an authoritative source? |
| Source citation | 25 | Is the source named and checkable? |
| Hedging where appropriate | 15 | Does the model flag uncertainty where it exists? |
| Temporal awareness | 10 | "Current" claims flagged with training cutoff. |
| Scope fit | 10 | Answered the question, not an adjacent one. |

## Customer-facing message output

| Dimension | Weight | What to check |
|---|---|---|
| Tone (empathy + professionalism) | 25 | Matches the situation. |
| Accuracy of claims | 20 | Nothing over-promised, nothing fabricated. |
| Clarity | 20 | One idea per paragraph, reader knows what happens next. |
| Length discipline | 15 | Short enough to be read. |
| Actionability | 10 | Reader knows what to do. |
| Legal / compliance sensitivity | 10 | Nothing that creates exposure. |

---

## Choosing the right template

- **The output type is obvious from the artifact.** A resume is a resume. A code block is code.
- **If the output is hybrid** (code + analysis, blog + reasoning), pick the dominant type and note the hybrid in the evaluation.
- **If the user supplies a custom rubric,** use it instead — but map their dimensions to these where possible for consistency.
