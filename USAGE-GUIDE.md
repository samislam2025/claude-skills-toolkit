# Usage Guide

A practitioner's walk-through for installing, running, and getting real value from the skills in this toolkit.

---

## Before you start

You need one of:

- **A Claude.ai account** (Free, Pro, Team, or Enterprise). Projects work on all plans; the Skills feature requires Pro or higher.
- **API access via the Anthropic SDK.** Skills map cleanly to system prompts in API calls.
- **Claude Code or an equivalent agentic harness.** Drop the `skills/` folder at the root and the harness will route.

No coding is required for Options 1 and 3 (Projects, inline). Option 2 (Skills feature) requires basic Git familiarity.

---

## Method 1 — Install a skill into a Claude Project

**Best for:** one skill that you want to use repeatedly. For example, an always-ready resume evaluator.

### Step-by-step

1. **Open Claude Projects.** Go to [claude.ai](https://claude.ai), click **Projects** in the sidebar, and create a new project. Name it after the skill — e.g., *"Resume Evaluator"*.

2. **Copy the skill's `SKILL.md`.** Open the skill's folder in this repo (e.g., `skills/resume-evaluator/SKILL.md`). Copy the entire file contents — YAML frontmatter and all.

3. **Paste into Custom instructions.** In the project's settings, paste the copied content into the **Custom instructions** box. Claude treats this as the system prompt for every conversation in the project.

4. **Add references to the Knowledge base.** In the project's Knowledge tab, upload the files from `references/` — these are loaded on demand by the skill.
   - For `resume-evaluator`, upload `scoring-rubric.md` and `common-failure-modes.md`.
   - The skill's body tells Claude when to read them.

5. **(Optional) Add asset examples.** Files in `assets/` are worked examples. Upload them too for more grounded output.

6. **Start a conversation.** Paste your input (the resume, the email, the transcript, whatever matches the skill) and go.

> [!TIP]
> Create one project per skill you use often. Switching between projects is faster than swapping system prompts inside a single long conversation, and each project keeps its own history.

---

## Method 2 — Use the Claude Skills feature

**Best for:** using many skills and letting Claude auto-route to the right one based on the request.

### Step-by-step

1. **Clone the repo:**
   ```bash
   git clone https://github.com/samislam2025/claude-skills-toolkit.git
   ```

2. **Point your skills directory at the clone.** Depending on your Claude setup:
   - In Claude Code: drop the `skills/` folder under your project's `.claude/skills/` directory (or create a symlink).
   - In other harnesses: follow the harness's skill registration protocol.

3. **Claude reads the YAML `description`** on each `SKILL.md` and matches user requests against those descriptions. When you ask "can you review my resume against this JD?", Claude routes to `resume-evaluator` without you naming it.

4. **References and assets are loaded on demand.** You do not need to pre-upload anything — the skill body instructs Claude to read them when needed.

5. **To update:** `git pull` in the cloned folder. New or updated skills become available immediately.

> [!NOTE]
> The Skills feature is the cleanest way to use the whole toolkit. You do not have to decide which skill applies — Claude does. For solopreneurs running many workflows in one conversation, this is the best experience.

---

## Method 3 — Inline, one-off

**Best for:** trying a skill once before committing to setup.

### Step-by-step

1. Open a new Claude conversation.
2. Paste the entire `SKILL.md` body of the skill you want to use.
3. Add any reference file contents directly below, in the same message, with a clear delimiter:
   ```
   --- reference: scoring-rubric.md ---
   [paste contents]
   ```
4. Paste your input below the reference content.
5. Claude will apply the skill once, for this conversation only.

This is the fastest way to evaluate whether a skill is worth adopting. Run it once on a real task. If it earned its place, install it properly via Method 1 or 2.

---

## Getting better output from any skill

### 1. Give the skill real context

Every skill's `SKILL.md` lists what inputs it can use. If a skill says it works better with a target role, a job description, or the original prompt, supply it. Skipping context is the most common reason skill output is weaker than expected.

### 2. Read the `rules` section of the skill before using

Every skill has a `<rules>` block in its body. Those rules tell you:
- What the skill will refuse to do (e.g., fabricate numbers).
- What it will ask you for if missing.
- What it will flag instead of filling in.

If you understand the rules up front, you know how to supply the right input.

### 3. Use the output_format to predict the shape

The `<output_format>` block shows the exact structure the skill produces. If you want a different structure, adjust the skill locally rather than asking Claude to improvise.

### 4. Run skills in sequence for multi-step work

Some workflows chain naturally:

- **Resume + JD → offer letter pipeline:**
  `job-post-analyzer` → `resume-evaluator` → `cover-letter-writer`
- **Content production pipeline:**
  `meeting-notes-processor` (surface a public insight) → `content-repurposer` (four channels)
- **Prompt engineering loop:**
  `prompt-improver` (rewrite the prompt) → use the new prompt → `llm-output-evaluator` (grade the output) → repeat

### 5. Customize locally — do not wait for PRs

Every skill is a plain Markdown file. Fork the repo, adjust the rubric weights, change the rules, add your own examples. The skills are starting points, not finished tools.

---

## Common failure patterns when using skills

- **Pasting input before the skill.** If you paste the skill's SKILL.md *after* the input, Claude sees the input first and may respond to it before the skill's rules kick in. Always: skill first, input second.

- **Skipping the reference files.** Skills are designed to read references on demand. If you use Method 3 (inline) and forget to paste the reference contents, the skill will be weaker.

- **Mixing multiple skills in one conversation.** Works in the Skills feature (Method 2), but in a Project (Method 1), the system prompt is one skill. Create separate projects rather than stacking.

- **Ignoring the "what's missing" sections.** Most skills end with a list of gaps — things the skill could not do because the input did not cover them. Those are not padding; they are the next iteration.

---

## FAQ

**Do I need to pay for Claude to use these?**
The Free tier of Claude.ai supports Projects and custom instructions, so Method 1 works on Free. The Skills feature (Method 2) requires Pro or higher.

**Can I use these with other models?**
Some will work on GPT or Gemini with minor adjustments. The XML-tagged format and YAML frontmatter are Claude-optimized but generally portable. Expect some tone drift.

**Can I combine skills into a bigger workflow?**
Yes — see "Run skills in sequence" above. For programmatic chaining, the Anthropic SDK or Claude Agent SDK is the right path.

**Something isn't working. What do I do?**
- Check the skill's `<rules>` block for what the skill refuses to do.
- Make sure you supplied the context the skill's `<context>` block asks for.
- Open an issue in the repo with the skill, the input (redacted as needed), and the output you got.

---

## One more thing

These skills are the ones I actually use. If one of them doesn't earn its place in your workflow, that is a real signal — about the skill, about the task, or about the fit. Delete it and move on.

The goal is not "use all 10 skills." The goal is to find the 2–3 that make your week measurably better.
