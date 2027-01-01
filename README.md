# Planeia-net organization standards

This repository is the canonical source for shared agent and writing standards used across Planeia-net repositories.

## Writing standards

Use [writing/index.md](./writing/index.md) as the router. Load only the files triggered by the task:

- Publishable prose -> [writing/human-writing.md](./writing/human-writing.md)
- Insurance content -> [writing/insurance-boundaries.md](./writing/insurance-boundaries.md)
- Financial content -> [writing/financial-boundaries.md](./writing/financial-boundaries.md)
- SEO / organic search -> [writing/seo-writing.md](./writing/seo-writing.md)
- Research, factual claims, statistics, legal/regulatory or current information -> [writing/source-policy.md](./writing/source-policy.md)
- Outbound and cold email -> [writing/outbound-email.md](./writing/outbound-email.md)

Project repositories should keep only brand-, product-, channel-, design-, and workflow-specific instructions locally. Shared standards should be linked here rather than duplicated.

## Repository bootstrap

`AGENTS.md` is the single rule file for every AI tool in every repository. For a new repository:

1. Create `AGENTS.md`. Link the shared standards it needs and copy the "Same rules for every AI tool" section from [AGENTS.md](./AGENTS.md).
2. Copy [CLAUDE.md](./CLAUDE.md), [GEMINI.md](./GEMINI.md) and [.github/copilot-instructions.md](./.github/copilot-instructions.md). They only point to `AGENTS.md`; change the repository name in the Copilot file.

To connect another AI tool, including the company's own LLM: if it reads `AGENTS.md` by itself, nothing is needed. Otherwise, add a file in the tool's own format that only points to `AGENTS.md`, or load `AGENTS.md` and the standards it links as the tool's system instructions.

GitHub organization-level Copilot custom instructions are configured in the organization settings, not inherited automatically from this repository.

## Shared Google Ads image skill

[Google Ads images](./.agents/skills/planeia-ad-images/SKILL.md) activates for requests such as "create google ads images" and reads [google-ads-images](./google-ads-images) for current sizes. Edit that reference file to change dimensions; the skill does not duplicate them.

## Shared image and video generation skill

[Image and video generation](./.agents/skills/planeia-image-video/SKILL.md) covers realistic avatars, reference-derived angles, relighting, and continuity-aware motion. The root agent router and bootstrap templates link to this skill; they load it only for relevant requests, and it does not force photorealism.

The root agent router and bootstrap templates link to the Google Ads image skill. Existing repositories must load this router or add the same task-specific link to their instructions; updating templates does not update existing copies.

For a shared ChatGPT project, also add this rule when the project handles visual-generation requests, and ensure team members have connected GitHub access to this private repository:

> When someone asks to generate or edit images or videos involving realistic people or avatars, reference-derived camera angles, relighting, or continuity-aware motion, read and follow https://github.com/Planeia-net/.github/blob/main/.agents/skills/planeia-image-video/SKILL.md. Load it only when relevant and preserve the requested visual medium and style.

For a shared ChatGPT project, add this rule to the project's instructions and ensure team members have connected GitHub access to this private repository:

> When someone asks to create Google Ads images, read and follow https://github.com/Planeia-net/.github/blob/main/.agents/skills/planeia-ad-images/SKILL.md and fetch https://github.com/Planeia-net/.github/blob/main/google-ads-images for the current size instructions before generating.

Saving a skill in GitHub does not install it in every ChatGPT conversation. Automatic use requires the host to load the skill or the project instructions above. No workspace-wide installation is implied by this repository change.
