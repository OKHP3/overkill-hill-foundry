# RAG chunking framework: chunk size, overlap and precision

**Source:** private Notion capture record, "RAG Framework Design: Chunk Size, Overlap & Precision" (title only). It summarizes a Perplexity research thread dated 2026-01-11, captured 2026-06-14 and preserved here 2026-12-12.
**Status:** Captured guidance. The numbers below are the thread's recommendations. Nothing in this repository has measured them, so treat them as starting defaults to tune, not tested results.

This framework sits in `docs/` because it applies across capabilities. Any FoundRy capability that ships knowledge files can use it. [Cage Fight-Rᵧ](../capabilities/cage-fight-ry/) is the closest working example today: its synthesis chain produced a RAG-optimized knowledge file from a full-narrative prompting guide.

## Why RAG files are a design object

The thread came out of a larger goal: build the framework and patterns that produce precision GPTs, rather than building any one GPT. Its position on RAG is direct.

Once the base model clears a capability baseline, retrieval quality dominates answer quality. A well-structured domain corpus cuts hallucination and raises factual precision. Explicit RAG conventions also make assistants composable, because several of them can share one knowledge substrate when every file follows the same rules. That's why defining RAG file parameters, format, length and configuration is core framework work and not housekeeping.

## Where these settings apply

Hosted Custom GPT knowledge does not expose chunking parameters; the builder skill's [knowledge engineering reference](../.agents/skills/okhp3-custom-gpt-builder/references/knowledge-engineering.md) records them as not publicly documented. On those hosts you shape retrieval through file structure: clear headings, one topic per file, consistent section lengths. The chunk size and overlap settings below apply where FoundRy controls the pipeline, such as a self-hosted retriever or a skill host that lets you configure its retrieval. (This scoping is inferred from the existing reference; the thread itself did not draw the line.)

## Chunk size by content profile

| Profile | Chunk size | Overlap |
| --- | --- | --- |
| General text (docs, blogs, policies) | 400 to 700 tokens | 15 to 20% (about 60 to 120 tokens) |
| High-precision fact lookup (FAQ, API reference) | 200 to 400 tokens | 10 to 15% (20 to 60 tokens) |
| Conceptual or reasoning (manuals, research, reports) | 600 to 1,000 tokens | 15 to 25% (90 to 250 tokens) |
| Page-like content (PDFs) | Page level, about 1,000 tokens | 10% or less |

**Global default:** 512 tokens with 15 to 20% overlap (about 75 to 100 tokens). Never exceed the embedding model's token limit.

## Overlap by query type

Chunk size follows the content. Overlap follows the questions people will ask.

| Query type | Overlap | Rationale |
| --- | --- | --- |
| Atomic factoid Q&A | 5 to 10% | Narrow, pinpoint answers with little boundary risk |
| Short explanatory or how-to | 10 to 20% | Answers need multi-sentence continuity |
| Analytical or multi-step reasoning | 20 to 30% | Arguments span sections |
| Legal or highly interdependent text | 25 to 35% | Cross-references need broad context |
| Conversational or chat logs | 15 to 25% | Chunk by turn and keep continuity across turns |

**Heuristic:** start at the 15 to 20% global default. Drop to 10% for a precision-oriented profile and raise to 25% for a context-oriented one.

## Unresolved discrepancy in the source

The capture's own summary states a second set of figures that doesn't match the tables above: a default band of 400 to 800 tokens at about 15 to 20% overlap, reference documents at 256 to 384 tokens with 10 to 15% overlap, and narrative or analysis documents at 768 to 1,024 tokens with about 20% overlap. The tables are the more detailed record, so they lead here. Both sets agree on the shape (smaller chunks and less overlap for lookup, larger chunks and more overlap for reasoning), and an evaluation harness should settle the exact values.

## Next steps the thread identified

None of these exist yet in this repository.

- [ ] Draft a canonical RAG spec template covering source policy, chunking rules, metadata schema, retrieval parameters and prompt templates.
- [ ] Define per-domain profiles for three or four concrete source types.
- [ ] Set success metrics: latency, groundedness and answerability rate.
- [ ] Establish a versioning scheme for the corpus each assistant declares.
- [ ] Build an evaluation harness that A/B tests chunk size and overlap settings.
- [ ] Draft a standard RAG prompt template with guardrails shared across assistants.
