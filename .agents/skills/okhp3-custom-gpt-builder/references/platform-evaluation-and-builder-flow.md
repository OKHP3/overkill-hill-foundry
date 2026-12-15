# Platform Evaluation and Builder Flow

This reference extends `platform-comparison.md`. That file compares the three deployment platforms (Custom GPT, Gemini Gem, Copilot declarative agent). This one covers what it leaves out: where Claude fits as a builder, where an Agent Skill fits as a fourth target, the recommended build flow across tools, and the bidirectional build-and-reverse-engineer pattern.

**Provenance:** distilled from two Claude sessions held 2026-06-14 and 2026-06-15 and preserved in private capture records. Platform statements describe that date. Apply the current-platform verification rule in `MANIFEST.md` before repeating any of them as current.

---

## Workspace organizers are not shareable agents

The first finding was a correction. Claude Projects looked like Claude's answer to Custom GPTs and Gems. They aren't, and the difference matters when you're choosing where to build.

| Construct | Examples | What it is |
|---|---|---|
| Workspace organizer | ChatGPT Projects, Claude Projects, Perplexity Spaces, Copilot Notebooks | A personal place to group conversations, files and instructions |
| Shareable agent | Custom GPTs, Gemini Gems, Copilot declarative agents | A configured assistant you can publish and hand to someone else |

As of the session date, Claude had no consumer-facing equivalent to the shareable agent layer. A developer could approximate one through the API, but that is a developer tool, not a polished product feature. The finding was stated plainly at the time rather than papered over, and it is the kind of claim that ages fastest, so verify it before using it.

---

## Where Claude earns its place

Claude's advantage sits upstream of deployment.

| Upstream strength | What it covers |
|---|---|
| Instruction architecture | System prompt structure, behavioral logic, constraint layers |
| Persona construction | Voice, role and boundary design that holds under pressure |
| Knowledge engineering | Knowledge file creation and RAG-friendly document structure |
| Research | Competitive and platform analysis |
| Stress testing | Iterative critique of prompt failure modes |
| Explanation | Why a prompt works, not just a prompt that works |

The friction is downstream. Testing and publishing still happen on the native platform, and ChatGPT's tight build-and-test loop inside one tool is a real advantage Claude doesn't replicate.

---

## Fourth target: the Agent Skill

`platform-comparison.md` mentions Agent Skills as a lock-in hedge. The captured decision matrix treats them as a full target with their own row.

| Platform | Mental model | Knowledge | Governance |
|---|---|---|---|
| Custom GPT | Configured assistant product (monolithic) | Upload and retrieve; personal store; no live sync | Platform-controlled versioning |
| Gemini Gem | Saved expert prompt (lightest) | Upload plus live Drive sync | Platform-controlled |
| Copilot declarative agent | Enterprise Copilot extension | Microsoft Graph, org-wide, no uploads | Admin-governed at tenant level |
| Agent Skill (`SKILL.md`) | Portable capability module | `references/` loaded on demand; no built-in vector store, so the host provides retrieval | Git-native, open format |

Knowledge architecture is the most consequential difference across all four, and the Agent Skill is the only one where retrieval is the host's job rather than the platform's.

The captured matrix routes one situation to the Agent Skill that the existing decision framework doesn't name: you need the same capability on several agent hosts. The capture said "30+ agent platforms." Treat that count as unverified, and record compatibility per host and version rather than assuming it.

---

## Recommended builder flow

The captured workflow splits the job by tool strength.

1. **Think and build in Claude.** Draft the brief, the instruction architecture, the persona and the knowledge files.
2. **Persist outside the chat.** With MCP connections to a notes workspace and to GitHub, Claude reads the brief and existing templates from the workspace and writes drafts back in a standard format, then pushes knowledge files and skill sources to GitHub as versioned documents. The workspace becomes external memory across sessions, so client notes, templates and delivery standards don't need re-explaining each time.
3. **Test and publish on the native platform.** The deployment host is still where behavior gets proven.

Two cautions came with it. The quality of the workflow tracks the organization of the workspace and the repository, so a messy structure produces a messy pipeline. And the pipeline should be proven end to end in a test session (pull a mock brief, draft a system prompt, push to GitHub) before it carries client work.

Since the session, the FoundRy direction has shifted to skills first: the portable skill is the source of truth, and each native platform is a host adapter with its own install and behavior tests. Step 3 still holds, but "publish" now means a tested host package, not a hand-built GPT.

---

## Bidirectional pattern

A framework that defines what an ideal assistant looks like works in both directions.

- **Forward (build):** construct an assistant from a brief, in its ideal state.
- **Inverse (reverse-engineer):** take any existing assistant, whatever its quality, and produce a structured PRD covering what it is, what it does, how and why it does it, and in what tone and depth.

```text
Existing assistant (any quality, any platform)
  -> reverse-engineer through the framework
  -> PRD (what / how / why / depth / flavor)
  -> author a new Agent Skill from the PRD
  -> portable capability across compatible hosts
```

The PRD is platform-neutral. It describes a capability, not a platform configuration, which makes it the exact input an Agent Skill author needs. If you know how to build the house, you can walk through any house and draw the blueprint, whether it was built of straw, brick or steel. The pattern applies equally to Custom GPTs, Gemini Gems and Copilot declarative agents, since all three share a similar structure.

**Current gap:** this skill implements the forward direction. Its Audit Mode is the seed of the inverse, but it returns a scored checklist, not a PRD. The captured next iteration is a PRD template covering what, how, why, depth and flavor that maps directly onto `SKILL.md` authoring inputs.
