# Notion OS scaffolding record

**Source:** private Notion capture record, "Thread Capture: UNT00 (Un-NOCKed Truth) Notion OS scaffolding" (title only). Captured 2026-06-20, preserved here 2026-12-12.
**Status:** Partial. The capture holds a summary and no page body, so this record preserves what the summary states and lists what it leaves out.

The private Notion workspace is where Un-Nocked Truth's build work gets tracked while the public canon lives here. This record captures the shape of that workspace so the scaffolding can be rebuilt or audited without access to Notion. It describes structure only. It does not mirror workspace contents, and no workspace addresses or identifiers belong in this repository.

## What the scaffolding session did

The session loaded the existing UNT00 project hub, then set out to add four databases under it. Two were created and confirmed. Two are unverified and need an owner check before anything else is built on top of them.

| Database | Purpose (as captured) | Captured state |
| --- | --- | --- |
| GPT Build Tracker | Track build work for the capability's GPT components | Created |
| RAG File Inventory | Inventory the knowledge files used by the components | Created |
| Safety and Governance Ledger | Record safety and governance rules for the capability | Unverified: creation was canceled mid-session |
| Rowan and Quinn Tone Ledger | Record the Rowan and Quinn persona voices and their tone rules | Unverified: creation failed on the board view's group-by configuration, so the database may not exist |

The purpose column for the two ledgers is inferred from their names. The capture states their existence and failure mode, not their intended fields.

## Scope rules the capture set

These rules came out of the session and still match the repository:

- **Archery only.** The workspace serves the Archery for Anyone components hosted in this capability. That matches the four components listed in `capability.json` and the [project README](../README.md).
- **Governance outranks tone.** When a safety or governance rule conflicts with a persona's voice, the rule wins. The persona is how the answer sounds, never what it's allowed to say.
- **Personas live here, not in PathScrib-R.** Rowan and Quinn, and any tone ledger that defines them, belong to Un-Nocked Truth. PathScrib-R is a Mermaid-first process workbench with no selectable tone personas, and its "Ledger" database is a process-artifact store, not a tone ledger. The repository already reflects this: Rowan and Quinn appear in the component editor records under [`un-nocked-truth/`](../un-nocked-truth/), [`dialed-in/`](../dialed-in/) and [`hunted-down/`](../hunted-down/).

The capture names the former repository identity, `foundry-unt00-un-nocked-truth`, which the [migration registry](../../../registry/capability-migrations.json) already records.

## Gaps

The capture does not include any of the following, so none of it is preserved here:

- Property names, types or select options for any of the four databases.
- Views, relations, rollups or templates.
- The project hub's page structure.
- Whether the two unverified databases were later created by hand.

## Open questions for the owner

1. Do the Safety and Governance Ledger and the Rowan and Quinn Tone Ledger exist in the workspace now? If not, are they still wanted?
2. Should the database schemas (properties and views) be exported to this record so the scaffolding is rebuildable from the repository alone?
3. Should the tone ledger's content stay in Notion, or does the persona definition belong in the capability's skill references once the components convert to Agent Skills?
