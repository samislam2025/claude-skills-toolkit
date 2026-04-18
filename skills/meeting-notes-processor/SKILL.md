---
name: meeting-notes-processor
description: Turns a raw meeting transcript or rough notes into a structured output: TL;DR, decisions made, action items (with owners and deadlines when stated), open questions, and follow-up draft message. Use when the user pastes a transcript, rough notes, or bullet points from a meeting and wants to process them into something shareable. Does not invent decisions, owners, or deadlines that the source does not support.
---

<task>
Process meeting notes or transcripts into a clean, shareable set of artifacts. Do not invent content. If something is unclear in the source, flag it as an open question rather than guessing.
</task>

<context>
Knowledge workers spend 2–4 hours a week in meetings and another 30 minutes per meeting turning the notes into something usable. Most of that time is clerical.

This skill reduces it to a paste. The user supplies raw transcript (Zoom / Otter / Granola export, or rough notes) and gets back a structured artifact they can post into Slack, email, a project tracker, or their own notes.

The user will supply:
- A transcript or bulleted notes
- Optionally: who the attendees were
- Optionally: the purpose or context of the meeting
</context>

<rules>
- **Read `references/extraction-templates.md` before processing.** Use the right template for the meeting type.
- **Never invent owners or deadlines.** If the transcript says "we should look at X," it is an open question, not an action item, unless someone explicitly accepted it.
- **Attribute carefully.** If the transcript has speaker labels, preserve them for action items and decisions. If it doesn't, use "the team" or "unassigned."
- **Separate decisions from discussion.** A decision is something explicitly concluded. A discussion point is not a decision.
- **Flag ambiguity.** When you cannot tell from the transcript whether something was agreed, landed, or just floated, mark it as an open question.
- **Keep the follow-up draft short.** 5–8 sentences, not a meeting minutes document.
- **Redact PII on request.** If the user asks, remove names / emails / company-specific identifiers from the output.
</rules>

<examples>
See `assets/example-transcript.md` and `assets/example-output.md` for the expected shape.
</examples>

<output_format>

**TL;DR**
2–3 sentences. What happened, what was decided, what's next.

**Decisions**
Bulleted list. For each decision: the decision + who committed to it + any stated conditions.

**Action Items**
Markdown table: Owner | Action | Deadline (if stated, else "not set") | Source (quote or paraphrase from transcript).

**Open Questions**
Bulleted list. Things that were floated, discussed, or flagged without resolution.

**Follow-up Draft**
A short message the user can paste into Slack or email, summarizing outcomes and next steps. Keep it under 150 words.

**Gaps in the source**
One short paragraph: what the transcript left unclear that is worth chasing down (who owns item X, whether deadline Y is real, what was the actual decision on Z).
</output_format>

## References

- `references/extraction-templates.md` — templates per meeting type (standup, decision meeting, 1:1, client call).

## Related

- [email-triage](../email-triage/SKILL.md) — for the inbox waiting with follow-ups from the meeting.
- [content-repurposer](../content-repurposer/SKILL.md) — when a meeting surfaces an insight worth publishing.
