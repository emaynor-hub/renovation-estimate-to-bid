# Renovation Estimate to Bid

**Work in progress · January 1, 2027**

I thought the hardest part would be transcribing a contractor’s field notes. Then I read two of his bids and realized my design would reject both.

The owner wanted to estimate on site without learning new software. After several rounds of feedback, he chose a four-page paper checklist. We produced a first bid for the business to use.

[Compare the field notes with the resulting draft](field-trial.md) · [Review the design choices](decisions.md)

## The pricing assumption that changed the design

My first validation rules required a price beside every task. Two existing bids revealed that the contractor quotes one price for the entire job. Under my original rules, every correctly prepared bid in that format would have failed review.

That discovery changed what counts as missing information. A task can be complete without its own price. An unclear room reference still needs a question. A future automated check should reconcile the cost breakdown and payment schedule independently against the whole-job total.

[Read the design decisions](decisions.md) · [Walk through a review](review.md)

## How the owner works today

```mermaid
flowchart TD
  A[Number rooms during the walk-through] --> B[Record work and site conditions on paper]
  B --> C[Translate circled numbers to room names]
  C --> D{Any unclear entries?}
  D -->|Yes| E[Ask the owner and record corrections]
  E --> C
  D -->|No| F[Prepare draft with template wording]
  F --> G[Owner reviews scope and whole-job price]
```

The checklist covers 16 stages of work in construction order, site conditions and 12 costs that are easy to overlook. Repeated terms such as hidden damage and change orders belong in the bid template, leaving room on the form for job-specific observations.

## What has been demonstrated

| Area | Evidence and limits |
|---|---|
| Field intake | Owner selected the general checklist. A first bid was produced for intended use. |
| Bid documents | Template and standard terms drafted. Owner review remains open. |
| Email setup | Sending alias configured. Test headers passed SPF, DKIM and DMARC checks. |
| Early validation | Four deliberately introduced errors caught in a fictional exercise. The rules still need revision for whole-job pricing. |
| Voice automation | Design documented. No end-to-end implementation or test. |

I used Claude as an AI collaborator during design and iteration. This public case study excludes business documents, customer information and account configuration. It contains no live integrations or customer delivery mechanism.

## Next field trial

Use the checklist on additional jobs. Record preparation time, clarification questions and corrections before approval. Review recurring omissions with the owner before choosing which steps to automate. Time savings and accuracy have yet to be measured.

## More of my work

Part of [Ethan Maynor's portfolio](https://github.com/emaynor-hub) in AI workflow automation and business process improvement.

[Sales Intelligence](https://github.com/emaynor-hub/sales-intelligence) · [AI-Assisted Software Delivery](https://github.com/emaynor-hub/ai-assisted-software-delivery) · [Career & Résumé Studio](https://github.com/emaynor-hub/career-resume-studio)
