# Custom GPT, Agent Skills and FoundRy deploy strategy

**Source:** private Notion capture record, "Custom GPT + Agent Skills + FoundRy Deploy Strategy" (title only), and its six key-extract records: "Bidirectional AI Assistant Architect Pattern," "AI Assistant Platform Decision Matrix," "SKILL.md Progressive Disclosure Pattern," "Custom GPT Anatomy: 6 Builder Surfaces," "ai-assistant-architect: Naming Rec for custom-gpt-builder" and "70+ GPT Portfolio Migration Flywheel." The source session ran in Claude on 2026-06-15. Preserved here 2026-12-12.
**Status:** Strategy record. It explains why the per-capability skills pattern exists and which decisions are still open. The operating contract lives in [portable skills and platform packages](portable-skill-foundry.md); this document doesn't restate it.

## Where this stands now

The session predates the 2026-09-27 skills-first direction in [AGENTS.md](../AGENTS.md). Read it as the reasoning that led there. Custom GPTs were a valuable learning platform, and the ideas carry forward. Useful concepts, workflows and methods are being reworked into modular Agent Skills and, after testing, plugin packages. A concept doesn't have to become a GPT first. Existing GPT links are legacy destinations, subject to account access and OpenAI's retirement schedule for Custom GPTs, and no replacement counts as available until its tested release and access instructions are published.

## What the session produced

It was a mega-thread with roughly fifteen deliverables across method, build, deployment, evaluation and strategy.

| Deliverable | Where it lives now |
| --- | --- |
| Custom GPT methodology: anatomy, build pipeline, quality tiers, examples, taxonomy against adjacent constructs, cross-platform comparison | The builder skill's `references/` folder under [`.agents/skills/okhp3-custom-gpt-builder/`](../.agents/skills/okhp3-custom-gpt-builder/) |
| Agent Skills specification research and a ten-dimension Custom GPT versus Agent Skill comparison | Partly reflected in the builder skill's taxonomy and platform references |
| The `custom-gpt-builder` skill: `SKILL.md`, seven reference files, and an eval pack of 5 cases and 24 assertions | Now `okhp3-custom-gpt-builder`, with later references and eval revisions |
| Deployment of that skill to three FoundRy repositories (OverKill Hill, AskJamie, Glee-fully Tools), executed through Replit | Done at the time; all three repositories are now intentionally public |
| Two evaluation passes of the deployed skill, one through a browser session and one through the Notion MCP connection | The second pass added `MANIFEST.md`, a per-repository `repo-overlay.md`, a current-platform verification rule, and softer claims about Actions and Apps |
| Strategic clarifications on direction, platform scope and naming | Recorded below |

The session also reviewed eleven late-2025 research documents as secondary or tertiary context and compared Claude and ChatGPT answers to the same prompts. Neither is preserved in this repository.

## Strategic decisions

### The skill is bidirectional

The builder skill builds assistants and can also reverse-engineer them into platform-neutral PRDs that feed new Agent Skills. The pattern and its current gap are written up in the builder skill's [platform evaluation and builder flow](../.agents/skills/okhp3-custom-gpt-builder/references/platform-evaluation-and-builder-flow.md) reference.

### The skill covers three platforms, not one

Custom GPTs, Gemini Gems and Copilot declarative agents share a similar structure, payload and composition. One method serves all three.

### The name hides the skill: rename deferred

`custom-gpt-builder` is a platform-specific name for a platform-agnostic capability. Someone reverse-engineering a Gem or building a Copilot agent won't search for it, and the name says nothing about the inverse direction. The captured recommendation is `ai-assistant-architect`. "Architect" covers both directions (you design a new building from a brief and you draw blueprints of an existing one), carries no vendor name, and signals structural rigor.

Because routing happens in the `description` field, a rename would also enumerate every platform keyword there: Custom GPTs, Gemini Gems, Copilot declarative agents, GPT Builder, Gem Builder, Copilot Studio, Agent Builder, reverse-engineer, audit, migrate, blueprint, PRD, build, create, configure, knowledge files, Actions and Apps.

| Option | When to choose it |
| --- | --- |
| One bidirectional skill, `ai-assistant-architect` | Default. The framework is identical in both directions. |
| Two skills, `ai-assistant-architect` (forward) and `ai-assistant-reverse-engineer` (inverse) | Only if description-optimization data shows one direction triggers unreliably |

**Decision status:** not implemented. The skill has since taken the `okhp3-` prefix, but the capture explicitly authorized no rename. Run the description-optimization loop after any rename to confirm triggering.

## The portfolio migration flywheel

If the bidirectional pattern works for one GPT, it works for the whole portfolio of 70-plus. Each GPT is consumed by the inverse function, documented as a PRD, and reborn as a portable Agent Skill. The source of truth moves to the repository and the capability becomes portable.

```text
Existing Custom GPT (any quality)
  -> GPT audit against the quality-tier rubric
  -> product brief (extraction)
  -> instruction architecture (8-layer normalization)
  -> knowledge manifest (references/ inventory)
  -> eval pack (assertion-graded cases)
  -> Agent Skill (SKILL.md + references + evals)
  -> rebuilt GPT, Gem, Copilot agent or local agent
```

This stops treating assistants as disposable chat configurations and starts treating them as versioned, reusable, portable infrastructure. The repository's [conversion dossier and migration contract](portable-skill-foundry.md) and the local `okhp3-gpt-skill-conversion-plan` skill are where that thinking became working process.

The captured pilot plan, kept as historical context:

1. Pilot on one real Custom GPT from the portfolio.
2. Produce a full reverse-engineering report.
3. Convert the report into a repository-backed Agent Skill.
4. Rebuild the assistant from the new source of truth to test round-trip fidelity.
5. Record it as the first GPT-to-skill migration case study.
6. If it holds, apply the method across the portfolio.

## Skill architecture rules

### Progressive disclosure

Agent Skills load in three stages so a large library stays cheap until a skill is needed. The figures below are the session's reading of the specification at the time; verify them against the current specification before treating them as limits.

| Stage | What loads | Captured budget |
| --- | --- | --- |
| Discovery | Only `name` and `description` from frontmatter, for every installed skill | About 100 tokens per skill |
| Activation | The full `SKILL.md` body, when a task matches the description | Under 5,000 tokens or 500 lines |
| Execution | `scripts/`, `references/` and `assets/`, only as the task needs them | On demand |

Design rules that follow:

- Keep `SKILL.md` under 500 lines.
- Write the `description` as an imperative trigger ("Use this skill when...") and make it assertive.
- Put bulk reference material in `references/`, executable helpers in `scripts/` (zero dependencies preferred), and static data or fixtures in `assets/`.

### Under-triggering is the main failure mode

Users pick a Custom GPT. Agents pick a skill from its description. That means the most common failure is an agent deciding it can handle the task itself and never loading the skill. The mitigation is an empirical description-optimization loop: about twenty trigger and no-trigger test queries, run before the skill is distributed.

### Custom GPT anatomy, as captured

The six builder surfaces define what the inverse function has to read from any existing GPT. The builder skill's references hold the detailed, maintained version.

| Surface | Role |
| --- | --- |
| Name, description, profile image | The storefront and the user-facing promise |
| Instructions | The core: persona, rules, formatting, workflow, guardrails and knowledge routing |
| Conversation starters | Workflow launch buttons, not slogans |
| Knowledge files | Retrieval corpus shared with every user, and a data-leakage vector |
| Capability toggles | Web search, canvas, image generation, code interpreter |
| Actions or Apps | External calls; a GPT used one or the other, not both |

## Open items

- [ ] Rename decision: keep `okhp3-custom-gpt-builder` or move to an `ai-assistant-architect` name.
- [ ] Convert Audit Mode into the PRD template that drives the inverse direction.
- [ ] Run the single-GPT round-trip pilot and record its fidelity.
- [ ] Re-verify the platform and specification figures captured in June 2026 before reuse.
