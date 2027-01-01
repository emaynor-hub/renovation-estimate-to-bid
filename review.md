# Review exercise

This fictional field-note fragment illustrates one decision. It contains no customer or bid records.

| Field note | Drafting decision |
|---|---|
| Room key lists 1 as Hall and 2 as Laundry | Use those names in the draft. |
| “Paint walls” has circles around 1 and 2 | Record wall painting in the hall and laundry. |
| “Replace trim” has an unreadable room mark | Hold the item for clarification. |
| No individual task prices appear | Retain the scope for whole-job pricing. |

**Question for the owner** — Which room needs replacement trim?

If the owner confirms the hall, record that correction and limit trim replacement to the hall. If the owner cannot confirm it, keep the item open and withhold final approval. Never copy a room selection from an adjacent task.

## Validation evidence

The original synthetic bathroom exercise produced the expected totals for valid input. It caught an incorrect spoken total, a wrong labor figure, a fabricated quotation and an invented work item. These results cover the early rules only.

## Proposed checks for the next version

| Test | Expected behavior |
|---|---|
| Scope is complete and individual prices are blank | Allow review without requiring per-task prices. |
| Materials, labor, profit and overhead fail to sum to the quoted total | Hold for correction. |
| Cost breakdown agrees but scheduled payments differ from the quoted total | Hold for payment reconciliation. |
| A required amount is unreadable | Ask for confirmation. Leave the value blank. |
| A correction changes the total | Preserve the earlier version and repeat both checks. |
| A blocking issue remains when approval arrives | Keep the draft pending. |

These are proposed acceptance criteria. No automated whole-job validation results are available.
