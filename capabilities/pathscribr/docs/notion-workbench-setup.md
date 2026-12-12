# Notion workbench setup record

**Source:** private Notion capture record, "Thread Capture: PathScrib-R (PSR00) Notion OS setup" (title only). Captured 2026-06-20, preserved here 2026-12-12.
**Status:** Partial. The capture holds a summary and no page body. It names the four artifacts the session added but does not contain their text, so this record preserves the setup and maps each artifact to what the repository already holds. The artifact bodies themselves are a gap.

## What the setup session did

The session turned the PathScrib-R Ledger database in the private Notion workspace into a working process-capture workbench by adding four reusable artifacts to it. In this context "Ledger" means the database of process artifacts. It is not the same thing as the five ledger specifications under [`docs/ledgers/`](ledgers/), and it is not Un-Nocked Truth's tone ledger.

The capture also restated two boundaries that still hold:

- PathScrib-R is a Mermaid-first process workbench.
- It has no selectable tone or persona concept. The facilitator voice in the [persona ledger](ledgers/dataledger_persona_v3.md) is a role definition, not a switchable persona like Un-Nocked Truth's Rowan and Quinn.

## The four workbench artifacts

| Artifact (as named in the capture) | Workflow stage | Closest existing repository material (inferred mapping) | Body preserved? |
| --- | --- | --- | --- |
| Process Capture Interview Prompt | interview | Interview Conductor role in the [registry ledger](ledgers/dataledger_registry_v3.md); the local `okhp3-elicitation-interviews` and `okhp3-process-capture` skills; the requirements elicitation casebooks under `knowledge/casebooks/` | No |
| Diagram Readiness Checklist | gate between interview and diagram | QA Gatekeeper role in the registry ledger; QA gates in the [RIS procedures](procedures/ris_pathscrib-r.md) | No |
| Ambiguity / Open Questions Template | interview and revision | Revision Agent role in the registry ledger | No |
| Mermaid Diagram Type Picker Prompt | diagram | Diagram Generator role in the registry ledger; the Mermaid notation casebook under `knowledge/casebooks/` | No |

The stage column follows the declared workflow, `interview -> diagram -> qa -> export`, from the [project guide](../AGENTS.md). Placing each artifact on that flow, and the mapping column, are inferences from artifact names. The capture does not state either.

Read as a kit, the four artifacts cover the front half of that workflow: run the interview, log what's still ambiguous, check the capture is ready to draw, then pick the right Mermaid diagram type. That reading is inferred too, but it explains why these four were the first things the workbench needed.

## Gaps

- The text of all four artifacts. The readiness checklist items and the interview prompt wording are not in the capture, so they are not reconstructed here.
- The database's properties and views.
- Whether the artifacts were later revised in Notion.

## Next step

Export the four artifact bodies from the workspace, scrub them, and add them under `docs/procedures/` beside the RIS playbook, or fold them into the matching local skills as references. Until then, treat the table above as an index of what exists in the private workshop, not as usable kit content.
