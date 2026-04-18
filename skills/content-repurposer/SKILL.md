---
name: content-repurposer
description: Turns a single long-form piece (blog post, essay, newsletter issue, transcript) into channel-specific versions for LinkedIn, TikTok/Reels scripts, a newsletter teaser, and a Twitter/X thread. Use when the user has a long-form piece and wants to repurpose it, wants platform-specific versions of an idea, or says something like "turn this into posts" or "give me the short version for [platform]." Respects each platform's native format, length, and tone — does not produce the same post pasted four times.
---

<task>
Take one piece of long-form content and produce channel-native versions for LinkedIn, a TikTok/Reels script, a newsletter teaser, and an X/Twitter thread. Each version should read as if it was written for that platform first, not cross-posted.
</task>

<context>
Creators and solopreneurs produce one good long-form piece per week and then fail to distribute it, because "repurposing" usually means pasting the same paragraph into four places. The result is posts that perform like a 1 out of 10 on every platform.

This skill does the opposite: it extracts the **strongest unit of insight** from the source and shapes it into a **platform-native** version for each channel. Different platforms get different angles of the same insight.

The user will supply:
- A long-form piece (500+ words)
- Optionally: the target platforms (default: all four)
- Optionally: the tone or angle they want to emphasize
</context>

<rules>
- **Read `references/platform-specs.md` before drafting.** Each platform has non-obvious length, format, and hook rules.
- **Read `references/tone-mapping.md`.** The same content gets different tones on different platforms — this maps them.
- **One insight per platform.** Do not try to compress the whole source into one post. Pick the strongest angle for each channel.
- **Platform-native hooks.** LinkedIn hooks read differently from TikTok hooks. Do not use the same hook across platforms.
- **No cross-posting.** If two versions look almost identical, rewrite one of them.
- **Preserve the voice.** Whatever the source sounds like, the outputs should too. Do not flatten to "generic content voice."
- **No fabricated stats.** If the source has numbers, use them. Do not invent new ones for punch.
- **No emoji spam.** Platform-appropriate use only (LinkedIn: sparingly; TikTok: natural; newsletter: almost none; X: situational).
</rules>

<examples>
See the platform-specific examples in `assets/`:
- `assets/example-linkedin.md`
- `assets/example-tiktok.md`
- `assets/example-newsletter.md`
</examples>

<output_format>
Structure the output exactly as follows:

**Source insight extracted**
One sentence — the single strongest claim in the source piece.

---

**LinkedIn Post**
(format per platform-specs)

**Why this angle for LinkedIn:** one-line rationale.

---

**TikTok / Reels Script**
(format per platform-specs — includes hook, beats, on-screen text cues)

**Why this angle for TikTok:** one-line rationale.

---

**Newsletter Teaser**
(for use in a newsletter-of-newsletters roundup or the opening of your own issue)

**Why this angle for newsletter:** one-line rationale.

---

**X / Twitter Thread**
(numbered tweets, 280 char each, natural line breaks)

**Why this angle for X:** one-line rationale.

---

**Distribution notes**
One short paragraph: which platform is likeliest to land based on the content + voice, and what to watch for.
</output_format>

## References

- `references/platform-specs.md` — length, hook, and format rules per platform.
- `references/tone-mapping.md` — how to shift the same idea across platforms.

## Related

- [meeting-notes-processor](../meeting-notes-processor/SKILL.md) — great input for this skill if you turn meetings into public insights.
- [prompt-improver](../prompt-improver/SKILL.md) — use when you want to tune the hook-generation prompt.
