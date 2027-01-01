# Planeia-net organization agent router

## Same rules for every AI tool (permanent rule)

This file holds the repository-wide rules for every AI tool: Claude, Codex, ChatGPT, Copilot, Cursor, Grok, Gemini, the company's own LLM and any other tool connected to GitHub.

- Change rules here, or in the shared standards this file links to, never in a tool's own file. `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` only point here.
- Before a task, open and read each linked standard that applies to it. If one cannot be opened, say so and do not write the content it covers.
- A tool that does not read `AGENTS.md` by itself gets a small file that points here, or has this file loaded as its system instructions. Check that it follows the rules before using it for real work.

## Writing tasks

For writing tasks, load only the canonical standards that apply:

- Publishable prose -> `writing/human-writing.md`
- Insurance content -> `writing/insurance-boundaries.md`
- Financial content (savings, investment, retirement, credit, money management) -> `writing/financial-boundaries.md`
- SEO / organic search -> `writing/seo-writing.md`
- Research, factual claims, statistics, legal/regulatory or current information -> `writing/source-policy.md`
- Outbound and cold email (lemlist sequences, follow-ups, prospecting) -> `writing/outbound-email.md`

Repository-specific instructions may add stricter brand, channel, product, or workflow rules. They must not weaken factual accuracy, compliance, or source discipline.

Do not duplicate canonical standards locally.


## Image and video generation

When a user asks to generate or edit images or video involving realistic people or avatars, reference-derived camera angles, relighting, or continuity-aware motion, load https://github.com/Planeia-net/.github/blob/main/.agents/skills/planeia-image-video/SKILL.md and follow it. Load only for relevant visual-generation tasks; it does not require a photorealistic style when the brief calls for another medium.

## Google Ads images

When a user asks to "create google ads images", create Google Ads image ads, Performance Max/PMax images, or an equivalent request in another language, load https://github.com/Planeia-net/.github/blob/main/.agents/skills/planeia-ad-images/SKILL.md and follow it. Read the current https://github.com/Planeia-net/.github/blob/main/google-ads-images for size instructions before generation. Load these files only for relevant image tasks.
