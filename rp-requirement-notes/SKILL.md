---
name: rp-requirement-notes
description: Analyze Axure RP files, Axure exports, PDFs, and prototype screenshots; determine page order from the RP page tree or screenshot upload order; and write page-by-page, element-level Chinese requirement notes covering interactions, validation, states, permissions, exceptions, and pending confirmations. Use when a user uploads .rp files or prototype images and asks for 需求备注、需求说明、开发备注、交互说明、PRD 补充、验收说明，或按原型页面顺序整理需求。
---

# RP Requirement Notes

Turn prototype evidence into ordered, implementation-ready requirement notes. Keep observed facts, explicit user decisions, and inferred requirements distinguishable.

## Required References

- Read [references/analysis-rules.md](references/analysis-rules.md) before inspecting the artifacts. Follow its evidence, ordering, control, state, and uncertainty rules.
- Read [references/output-template.md](references/output-template.md) before drafting the final notes. Use the template unless the user requests another format.

## Workflow

### 1. Inventory the evidence

- List every supplied `.rp` file, Axure HTML/PDF export, and screenshot without changing the originals.
- Preserve the user's stated or attachment upload order. Do not treat filesystem enumeration or modification time as upload order.
- Inspect every screenshot, including alternate states, dialogs, long-page continuations, and repeated pages.
- Record unreadable, missing, duplicate, or ambiguous artifacts before analysis.

### 2. Establish the page order

Use exactly this priority:

1. Readable RP page-tree order.
2. Explicit screenshot upload order.
3. Clearly labeled filename or page numbering when upload order is unavailable.
4. Inferred business-flow order only as a last resort.

State the selected basis in the output. Mark business-flow ordering as inferred. Never claim to have read an RP page tree when the available tools could not expose it.

### 3. Reconcile RP data and screenshots

- Use readable RP data for page hierarchy, component names, and interaction definitions.
- Use screenshots for visible layout, labels, tables, dialogs, and captured states.
- Map screenshots to pages before writing detailed notes.
- Treat a conflict as unresolved evidence: describe it under `【待确认】` instead of silently choosing one source.
- If the `.rp` file is not readable, continue from screenshots or exports and disclose the limitation. Request an Axure HTML/PDF export or missing screenshots only when the remaining evidence cannot support a useful result.

### 4. Analyze each page in visual order

Traverse one page at a time. Default to top-to-bottom and left-to-right; for sidebar layouts, inspect navigation, header/actions, main content, then footer/actions. Analyze tables column by column and dialogs from title through footer buttons.

Create one note for each meaningful element. Do not collapse distinct fields, buttons, columns, cards, filters, or dialog controls into a vague module summary.

### 5. Write evidence-grounded notes

For each element, cover only the applicable dimensions:

- purpose and displayed data;
- trigger, precondition, and resulting behavior;
- input rules and validation;
- loading, empty, success, and error feedback;
- state and permission effects;
- observable acceptance result.

Write confirmed behavior as requirements. Prefix unsupported but necessary decisions with `【待确认】`. Do not invent character limits, file sizes, default values, calculations, permissions, status transitions, or error text.

### 6. Add page and cross-page logic

- Describe normal and exceptional flows that connect the annotated elements.
- Add status-transition or state-operation matrices when the prototype exposes meaningful states.
- Consolidate genuinely shared rules once; reference them from affected pages instead of duplicating contradictory variants.
- End with a deduplicated list of all `【待确认】` items.

### 7. Verify before delivery

Check that every supplied page and visible interactive element is covered, page order is explicit, table columns follow left-to-right order, screenshot states are not mistaken for separate pages, and every inferred statement is labeled. Preserve the user's requested language and output medium; default to Chinese Markdown.

For long prototypes, deliver complete page groups in order and maintain continuous numbering. Do not omit later pages merely to shorten the response.
