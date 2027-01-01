# Renovation Estimate to Bid

**In action**

The contractor I worked with doesn’t use a computer. He prepared estimates and wrote customer bids entirely on paper.

We reviewed how he took notes during a walk-through and what he needed to include in each bid. I built a paper estimate template he could fill out on site. The workflow automatically turns the completed estimate into a customer bid for him to review.

[Compare the field notes with the resulting draft](field-trial.md) · [Review the design choices](decisions.md)

## Designing for whole-job pricing

My first validation rules required a price beside every task. Two existing bids revealed that the contractor quotes one price for the entire job. Under my original rules, every correctly prepared bid in that format would have failed review.

That discovery changed what counts as missing information. A task can be complete without its own price. An unclear room reference still needs a question. A future automated check should reconcile the cost breakdown and payment schedule independently against the whole-job total.

[Walk through a review](review.md)

## How the owner works today

```mermaid
flowchart TD
  A[Number rooms during the walk-through] --> B[Record work and site conditions on paper]
  B --> C[Translate circled numbers to room names]
  C --> D{Any unclear entries?}
  D -->|Yes| E[Ask the owner and record corrections]
  E --> C
  D -->|No| F[Automatically generate the bid from the estimate]
  F --> G[Owner reviews scope and whole-job price]
```

The checklist covers 16 stages of work in construction order, site conditions and 12 costs that are easy to overlook. Repeated terms such as hidden damage and change orders belong in the bid template, leaving room on the form for job-specific observations.

## What has been demonstrated

| Area | Evidence and limits |
|---|---|
| Field intake | The contractor completes a four-page paper estimate template on site. |
| Bid documents | The workflow automatically generates a bid for the contractor to review before sharing it with the customer. |
| Email setup | Sending alias configured. Test headers passed SPF, DKIM and DMARC checks. |
| Early validation | Four deliberately introduced errors caught in a fictional exercise. The rules still need revision for whole-job pricing. |
| Voice automation | Design documented. No end-to-end implementation or test. |

I used Claude as an AI collaborator during design and iteration. This public case study excludes business documents, customer information and account configuration. It contains no live integrations or customer delivery mechanism.

## Measuring the results

The next step is to track preparation time, clarification questions and corrections across jobs. Time savings and accuracy have yet to be measured.

## More of my work

Part of [Ethan Maynor's portfolio](https://github.com/emaynor-hub) in AI workflow automation and business process improvement.

[Sales Intelligence](https://github.com/emaynor-hub/sales-intelligence) · [AI-Assisted Software Delivery](https://github.com/emaynor-hub/ai-assisted-software-delivery) · [Career & Résumé Studio](https://github.com/emaynor-hub/career-resume-studio)
