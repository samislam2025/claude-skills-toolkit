# Contributing

This toolkit grows when people add skills that earned their place in real work. PRs and issues welcome.

---

## The quality bar

Before opening a PR, a new skill should clear all of these:

- [ ] **Solves a real, recurring problem** for a specific user — not a toy demo.
- [ ] **Works on a real input** you have already tested against.
- [ ] **Follows the SKILL.md structure** used by every existing skill.
- [ ] **Has a clear description field** in YAML frontmatter that makes trigger criteria obvious.
- [ ] **Names the failure modes it prevents** (fabrication, sycophancy, format drift, etc.).
- [ ] **Does not invent facts, numbers, or sources** — guardrails are explicit.
- [ ] **Includes at least one reference file** (rubric, template, framework, or playbook).
- [ ] **Passes a read-aloud test:** if you read the skill's body to a non-technical friend, it makes sense.

If your idea fails one or two of these, open an issue to discuss before writing the PR.

---

## SKILL.md structure

Every skill's `SKILL.md` must follow this shape:

```markdown
---
name: skill-name
description: One-paragraph description that makes the trigger criteria crystal clear. Use when X. Do not use for Y.
---

<task>
What this skill should do. Plain language.
</task>

<context>
Who uses this. What they'll supply. What the failure modes are if done wrong.
</context>

<rules>
- Specific rules. Not general guidelines.
- Rules about what the skill refuses to do.
- Rules about which reference files to read and when.
</rules>

<examples>
Point to files in assets/ or include inline if short.
</examples>

<output_format>
The exact structure the skill produces. Markdown, headings, tables — be specific.
</output_format>

## References
- References/your-rubric.md — what it is and when the skill reads it.

## Related
- Cross-links to other skills in this toolkit that chain naturally.
```

Names:
- Folder name: kebab-case, short, descriptive. Match the `name` field in frontmatter.
- Reference files: kebab-case `.md`.
- Asset files: `example-*.md` for worked examples.

---

## Folder layout

```
skills/your-skill-name/
├── SKILL.md
├── references/
│   └── at-least-one-reference.md
└── assets/
    └── example-*.md (optional but recommended)
```

---

## Description field — the trigger discipline

The `description` field is how Claude decides when to invoke a skill. Rules:

- **Lead with the verb.** "Scores a resume..." / "Drafts a cover letter..." / "Triages a batch of emails..."
- **Name the trigger explicitly.** "Use when the user pastes X and asks for Y."
- **Name what the skill doesn't do.** "Does not invent numbers." / "Does not improve the prompt — only evaluates it."
- **Stay under 400 words.** Longer descriptions dilute attention.

A good description reads like a one-paragraph job post for the skill.

---

## Voice

- Direct, practitioner tone. Write like you're briefing a smart colleague.
- No academic hedging, no "leverage synergies" language, no corporate filler.
- Be opinionated. A skill without an opinion produces generic output.

---

## PR process

1. **Fork the repo.**
2. **Create your skill** in `skills/your-skill-name/`.
3. **Test it.** Install it as a Claude Project using the [Usage Guide](USAGE-GUIDE.md) method, run it on a real task, iterate.
4. **Open a PR** using the template below.

---

## PR template

Copy this into your PR description:

```markdown
## Skill: [name]

### What it does
One sentence.

### Problem it solves
Who has this problem, how often, and what they do today.

### Test input (example)
A real-world input you ran through the skill.

### Test output (example)
What the skill produced.

### Failure modes this skill addresses
- Fabrication: [yes/no + how]
- Sycophancy: [yes/no + how]
- Format drift: [yes/no + how]
- Other: [list]

### Reference files included
- references/...

### Related skills
- links to skills this chains with

### Quality-bar checklist
- [ ] Solves a real, recurring problem.
- [ ] Tested on a real input.
- [ ] Follows the SKILL.md structure.
- [ ] Description field makes the trigger criteria obvious.
- [ ] Names the failure modes it prevents.
- [ ] Guardrails against fabrication are explicit.
- [ ] At least one reference file included.
- [ ] Read-aloud test passed.
```

---

## What I'll push back on

- Skills that are thin wrappers on a generic prompt.
- Skills with no guardrails against fabrication.
- Skills whose description is vague enough to trigger on anything.
- Skills with five reference files and no discipline about when to use which.
- Skills that try to do everything. One skill, one job.

---

## Issues

Open an issue for:
- A skill idea you want feedback on before building.
- A failure mode you caught in an existing skill.
- A reference file that needs updating.
- A clarification on the contribution process.

---

## License

By contributing, you agree that your contributions are licensed under the repository's [MIT License](LICENSE).
