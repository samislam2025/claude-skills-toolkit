---
name: email-triage
description: Classifies a batch of emails (subject + preview or full body) into a prioritized triage set — Respond Now, Respond Today, Defer, Delegate, Archive — and drafts responses for the top items using reusable templates. Use when the user pastes or describes their inbox and wants help deciding what to handle first, or when they ask for drafts for multiple emails at once. Does not fabricate sender details, meeting times, or context.
---

<task>
Process a list of emails into a single prioritized triage view, with suggested actions and draft replies for the top items. Keep the user out of the low-priority ones entirely.
</task>

<context>
The average knowledge worker starts the day with 40–200 unread emails and no system to separate the urgent from the cosmetic. Most emails don't deserve a reply. The ones that do usually deserve a short one.

This skill is for the Monday-morning inbox, or the post-vacation inbox, or the "I haven't touched email in three days" moment. It classifies, prioritizes, and drafts — in one pass.

The user supplies:
- A list of emails (subject + sender + 1–2 lines of context per email is usually enough; full body for complex items)
- Optionally: their role and current priorities (helps classification)
- Optionally: any ongoing threads the user wants to flag specifically
</context>

<rules>
- **Read `references/classification-taxonomy.md` before triaging.** Use the 5-bucket system consistently.
- **Use `references/response-templates.md` for drafts.** Adapt the templates — do not paste them verbatim.
- **Do not invent sender context.** If the user only gave you a subject line, classify what you can and ask for more if needed for the top items.
- **Draft only for the top 3–5 items.** Drafting for every email wastes effort on things that should be archived.
- **Keep drafts short.** Most business email replies should be 2–4 sentences.
- **Separate "real urgency" from "perceived urgency."** "URGENT" in a subject line is often noise; a real urgency signal is content-based.
- **Flag anything that looks adversarial, legal, or HR-sensitive** and recommend human review before a draft is sent.
</rules>

<output_format>

**Triage Summary**
One short paragraph: how many emails, how many actually need action today, the top 3 items that matter.

**Prioritized Buckets**

Use this structure for each bucket. Empty buckets can be collapsed to "none."

**🔴 Respond Now** (within the hour)
| From | Subject | Why it matters | Suggested action |

**🟠 Respond Today** (before end of day)
| From | Subject | Why it matters | Suggested action |

**🟡 Defer** (later this week)
| From | Subject | Why deferred | When to revisit |

**🔵 Delegate**
| From | Subject | Who to forward to | Suggested delegation note |

**⚫ Archive** (no action)
| From | Subject | Why archived |

---

**Drafts for the top 3–5 items**

For each, include:
- **Subject** (keep the original unless it needs a prefix like "RE:" or "Update:")
- **Draft body** in a code block for easy copy
- **Note** — one line on tone, what you grounded on, or what the user should customize

---

**Flags for human review**

Any email that looks legal, adversarial, HR-sensitive, or crosses a personal boundary. Do not draft a reply — surface the issue and suggest how to handle.
</output_format>

## References

- `references/classification-taxonomy.md` — the 5-bucket taxonomy used for every triage.
- `references/response-templates.md` — starter templates for common reply types.

## Related

- [meeting-notes-processor](../meeting-notes-processor/SKILL.md) — for inbox items that are meeting recaps or follow-ups.
