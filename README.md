<p align="center">
  <img src="assets/banner.svg" alt="Claude Skills Toolkit" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skills-10-f97316?style=for-the-badge" alt="10 Skills" />
  <img src="https://img.shields.io/badge/License-MIT-ec4899?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Works%20with-Claude-8b5cf6?style=for-the-badge" alt="Works with Claude" />
  <img src="https://img.shields.io/badge/PRs-Welcome-22d3ee?style=for-the-badge" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Status-Maintained-34d399?style=for-the-badge" alt="Maintained" />
</p>

---

## Why this exists

**Claude Skills let you turn repeatable workflows into reusable capabilities.** This toolkit packages the ones I use every week into skills anyone can install.

Most AI productivity content is demo-ware — cute prompts that work once and never get used again. The skills here are the opposite. They are the patterns I reach for in actual paid work: evaluating resumes, drafting cover letters without fabrication, decoding job postings, repurposing content across platforms, processing meeting notes, triaging email, reading a restaurant P&L, improving prompts, evaluating LLM output, and pressure-testing SaaS ideas.

Each skill is **scoped**, **opinionated**, **grounded**, and **adoptable by non-developers**. Drop them into a Claude Project, copy-paste them into a new conversation, or point the [Skills feature](https://docs.anthropic.com/en/docs/skills) at this repo.

> [!TIP]
> **Fastest way to start:** pick the one skill that matches a problem you have this week (see the gallery below), open its `SKILL.md`, copy the whole file into a new Claude Project's system prompt, and use it for a real task today. The skill will earn its place in your workflow — or it won't, and you'll know in one sitting.

---

## 🗂️ Skill Gallery

### 💼 Career & Job Search

| Skill | What it does |
|---|---|
| 🎯 [**resume-evaluator**](skills/resume-evaluator/SKILL.md) | Scores a resume against a target role on a 100-point rubric; names specific failure modes and prioritized rewrites. |
| 📝 [**cover-letter-writer**](skills/cover-letter-writer/SKILL.md) | Drafts a grounded, non-sycophantic cover letter from a resume + JD, with anti-fabrication guardrails. |
| 🔎 [**job-post-analyzer**](skills/job-post-analyzer/SKILL.md) | Decodes a JD into real requirements, seniority signals, red flags, and keywords to mirror. |

### ✍️ Content & Writing

| Skill | What it does |
|---|---|
| 🔁 [**content-repurposer**](skills/content-repurposer/SKILL.md) | Turns a long-form piece into platform-native versions: LinkedIn, TikTok script, newsletter teaser, X thread. |
| 🧠 [**prompt-improver**](skills/prompt-improver/SKILL.md) | Rewrites a prompt using specific patterns from a tested library. Returns before/after with explanation. |

### 📊 Business Operations

| Skill | What it does |
|---|---|
| 📋 [**meeting-notes-processor**](skills/meeting-notes-processor/SKILL.md) | Transcript → TL;DR, decisions, action items, open questions, follow-up draft. |
| 📧 [**email-triage**](skills/email-triage/SKILL.md) | Inbox → 5-bucket priority view with drafted replies for the top items. |
| 🍽️ [**restaurant-ops-analyzer**](skills/restaurant-ops-analyzer/SKILL.md) | Operator-grade read on P&L, labor, COGS, scheduling, and menu engineering. |
| 🧪 [**saas-idea-validator**](skills/saas-idea-validator/SKILL.md) | Pressure-tests a SaaS idea on 6 dimensions before the user commits months to building. |

### 🛠️ AI Development

| Skill | What it does |
|---|---|
| ⚖️ [**llm-output-evaluator**](skills/llm-output-evaluator/SKILL.md) | Scores an LLM output against a rubric with fabrication, sycophancy, and format checks. Tags failures to a taxonomy. |

---

## 📦 Installation

There are three ways to use any skill in this repo. Pick the one that fits your setup.

### Option 1 — Claude Projects (simplest)

1. Open [claude.ai](https://claude.ai) → **Projects** → create a new project (e.g., *"Resume Review"*).
2. Open the skill's `SKILL.md` in this repo.
3. Copy the entire file into the project's **Custom instructions** (system prompt).
4. Drop any reference files from `references/` into the project's Knowledge base.
5. Start a new conversation inside the project. Paste your input. Claude will apply the skill.

### Option 2 — Claude Skills feature

If you have access to the [Skills feature](https://docs.anthropic.com/en/docs/skills) (Claude.ai Pro / Team / Enterprise), you can install skills directly:

1. Clone this repo: `git clone https://github.com/samislam2025/claude-skills-toolkit.git`
2. Point your Claude Skills directory at `skills/` — each subfolder is a complete skill.
3. Claude will auto-route to the right skill based on the `description` field in the YAML frontmatter.

### Option 3 — Inline, for one-off use

1. Copy a skill's `SKILL.md` body into the start of a new Claude conversation.
2. Paste your input immediately after.
3. Works one-shot without any setup.

> [!IMPORTANT]
> Skills are **guidelines**, not guarantees. Even the best-designed skill will occasionally miss. Always review the output for the failure modes listed in `skills/llm-output-evaluator/` before shipping the result anywhere that matters.

---

## 🧬 Anatomy of a Skill

<p align="center">
  <img src="assets/skill-anatomy.svg" alt="Skill anatomy diagram" width="100%" />
</p>

Every skill in this toolkit follows the same structure:

```
skill-name/
├── SKILL.md              ← required entry point (YAML frontmatter + XML-tagged body)
├── references/           ← loaded on demand: rubrics, templates, deeper playbooks
│   ├── scoring-rubric.md
│   └── failure-modes.md
└── assets/               ← examples and templates the skill can cite
    ├── example-input.md
    └── example-output.md
```

The `SKILL.md` body uses explicit XML tags (`<task>`, `<context>`, `<rules>`, `<examples>`, `<output_format>`) so Claude can parse the structure cleanly.

> [!NOTE]
> Want more detail on how skills work? The [Anthropic Skills documentation](https://docs.anthropic.com/en/docs/skills) is the canonical reference. The [USAGE-GUIDE.md](USAGE-GUIDE.md) in this repo is the practitioner version.

---

## 🤝 Contributing

New skills welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the format, the quality bar, and the PR template. The short version: if it solves a real problem someone has this week, and it follows the structure above, it probably belongs here.

---

## 🧩 Companion Repositories

This toolkit is part of a three-repo portfolio on AI evaluation and prompt engineering:

- 📚 [**ai-hallucination-taxonomy**](https://github.com/samislam2025/ai-hallucination-taxonomy) — a practitioner's field guide to LLM failure modes. Referenced by `llm-output-evaluator`.
- 🧪 [**llm-cover-letter-eval**](https://github.com/samislam2025/llm-cover-letter-eval) — adversarial evaluation of LLM cover letter generation. Informs `cover-letter-writer`.
- 🛠️ [**prompt-engineering-patterns**](https://github.com/samislam2025/prompt-engineering-patterns) — 20 production-tested prompt patterns. Used by `prompt-improver`.

---

## 👤 Author

|  |  |
|:---:|:---|
| <img src="https://github.com/samislam2025.png" width="150"/> | **Sayem Islam** <br> AI Evaluator & Prompt Specialist <br><br> 15 years of operations experience feeding a career in AI evaluation, prompt engineering, and building tools that make Claude actually useful for non-engineers. This repo is the practical half of that work — the skills I actually use, shaped so you can use them too. <br><br> 📧 [sayem@aisecondacts.com](mailto:sayem@aisecondacts.com) <br> 🔗 [LinkedIn](https://www.linkedin.com/in/sayemmislam) <br> 🌐 [mysecondact.io](https://mysecondact.io/) <br> 🌐 [aicareerhubs.co](https://aicareerhubs.co/) |

---

<p align="center">
  <sub>
    Built as a working toolkit, not a demo. Issues and PRs welcome.<br/>
    Licensed under <a href="LICENSE">MIT</a>.
  </sub>
</p>
