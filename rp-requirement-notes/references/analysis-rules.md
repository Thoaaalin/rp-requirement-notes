# Analysis Rules

Use these rules while interpreting RP files, exports, and prototype screenshots.

## Contents

1. Evidence and conflicts
2. Input and page ordering
3. Screenshot-to-page mapping
4. Visual traversal
5. Element note contract
6. Control-specific coverage
7. Flows, states, and permissions
8. Uncertainty rules
9. Quality gate

## 1. Evidence and conflicts

Apply this authority order to a specific claim:

1. The user's explicit statement or correction.
2. A readable RP interaction, page-tree, or component property.
3. Clearly visible screenshot or export content.
4. Repeated, consistent behavior elsewhere in the same prototype.
5. Product convention or business-flow inference.

Higher authority does not automatically make newer screenshots irrelevant. RP data can define intended interaction while a screenshot proves the current visible state. When sources disagree, report the exact conflict and add `【待确认】`; do not merge them into a false certainty.

Label the evidence basis as one of: `RP 页面树`、`RP 交互`、`截图`、`导出物`、`用户说明`、`流程推断`.

## 2. Input and page ordering

- Treat the original artifacts as read-only.
- Attempt read-only RP inspection with available native artifact tools or structured extraction. A file extension alone is not proof that its contents were read.
- Prefer an Axure HTML/PDF export or screenshots when the runtime cannot expose useful RP structure.
- Use RP page-tree order first, then explicit upload order, then explicit filename/page numbering, then inferred business flow.
- Do not sort screenshots alphabetically unless their names contain an unambiguous sequence and upload order is unavailable.
- When inferring order, explain the inferred path, for example `列表 -> 新增 -> 详情 -> 编辑`.

Create a page manifest before detailed analysis:

| 序号 | 页面/状态 | 对应文件 | 顺序依据 | 备注 |
|---|---|---|---|---|
| 1 | 页面名称 | screenshot-01.png | 截图上传顺序 | 主页面 |

## 3. Screenshot-to-page mapping

- Combine stitched or scrolled continuations of one page.
- Keep dialogs, drawers, hover states, validation states, and expanded panels under their owning page unless the RP page tree defines them as pages.
- Treat materially different modes as page states and label them, for example `编辑页（校验失败态）`.
- Detect duplicate screenshots by content, not filename alone.
- Record unmatched screenshots and RP pages. Do not quietly discard them.

## 4. Visual traversal

Use the layout's reading order:

- Standard page: header, upper controls, left-to-right within each row, then downward.
- Sidebar page: navigation, page header/actions, main content, footer/actions.
- Multi-module page: modules from top to bottom; elements within a module from left to right.
- Table: table purpose, headers from left to right, row actions, bulk actions, empty/loading/error states, pagination.
- Dialog or drawer: title/close, content from top to bottom, validation/feedback, footer buttons.
- Tabs or steps: shared controls first, then each tab/step in displayed order.

## 5. Element note contract

Write one note per meaningful element and cover the applicable items:

1. **Purpose/data**: what the element displays, collects, or controls.
2. **Precondition**: role, state, selection, or prerequisite.
3. **Action**: click, input, change, submit, close, retry, or navigation behavior.
4. **Validation**: requiredness, format, range, relationship, uniqueness, and validation timing.
5. **Feedback**: loading, disabled, empty, success, warning, and failure behavior.
6. **Result**: data mutation, refresh scope, destination, or observable state change.
7. **Acceptance**: a testable outcome when the behavior is complex or high risk.

Omit dimensions that do not apply. If a required value is absent from evidence, write a focused `【待确认】` question instead of supplying a typical value.

## 6. Control-specific coverage

| Control | Cover when visible or defined |
|---|---|
| Page title/breadcrumb | Page purpose, hierarchy, return destination |
| Text/number input | Meaning, requiredness, format/range/length, whitespace, duplicates, validation timing, error display |
| Select/cascade | Placeholder/default, source and order of options, empty value, dependencies, clear/search behavior |
| Date/time | Format, timezone if relevant, allowed range, start/end relationship, editability |
| Upload | Types, size/count/dimensions, progress, preview, retry, replace/delete, failure handling |
| Button/link | Visibility/enabled state, trigger, confirmation, request behavior, success/failure result, permission |
| Search/filter | Match type, multiple-condition relationship, query/reset behavior, persistence, no-result state |
| Table/list | Data scope, sort, each column, truncation, row/bulk actions, selection, empty/loading/error state |
| Metric/card | Definition, scope, time window, formula, refresh timing, drill-down behavior |
| Pagination | Default/page-size options, total count, page changes, filter-change reset |
| Dialog/drawer | Open/close triggers, unsaved-change handling, internal fields, submit/cancel, duplicate-submit prevention |
| Tab/step/tree | Default item, switching conditions, state retention, completion/skip rules, hierarchy |
| Radio/checkbox/switch | Default state, exclusivity, immediate/deferred effect, disabled conditions |
| Status/tag | Meaning, source, transition trigger, available actions |
| Empty/loading/error | Trigger condition, visual feedback, retry or recovery action |

## 7. Flows, states, and permissions

- Describe the happy path from trigger to observable completion.
- Add validation failure, request failure, duplicate submission, cancellation, unsaved changes, permission denial, and stale/conflicting data where relevant.
- Derive state transitions only from evidence. Express each as `current state + trigger + condition -> next state + side effect`.
- For stateful pages, add a matrix with rows for states and columns for visible operations. Use `是`、`否`、`受限`、`【待确认】` and explain every `受限` condition.
- Separate role permissions from status restrictions; do not assume one from the other.

## 8. Uncertainty rules

Use `【待确认】` for missing, conflicting, unreadable, or ambiguous requirements. Make each item answerable:

- Good: `【待确认】活动名称的最大长度及超限提示文案。`
- Bad: `【待确认】活动名称规则。`

Never present these as confirmed without evidence:

- default values, option sets, limits, formulas, API behavior, persistence, or refresh timing;
- confirmation dialogs, permission rules, state transitions, or audit requirements;
- pixel dimensions or file constraints inferred only from visual appearance;
- a business-flow page order inferred from common convention.

Recommended behavior may be useful, but label it `【建议，待确认】` and keep it separate from the requirement baseline.

## 9. Quality gate

- Every artifact appears in the manifest or unmatched-artifact list.
- Every RP page or screenshot page appears once in the ordered output.
- Every meaningful visible element has an element-level note.
- Tables and dialogs follow their internal visual order.
- Normal, exceptional, state, and permission behavior is covered where relevant.
- The same rule is not stated differently across pages.
- All assumptions are labeled and collected at the end.
- Notes describe testable behavior, not only what the page looks like.
