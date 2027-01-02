# Renovation Estimate to Bid

**In action**

The contractor I worked with prefers to keep electronic devices off the job site. He prepared estimates on paper and wrote each customer bid by hand in paragraphs.

I reviewed how he recorded the scope of work, priced jobs and described the work to customers. Then I built a paper checklist that follows the order of construction. On site, he checks boxes, enters dollar amounts and adds short notes for anything unusual. The goal was to limit how much handwriting the workflow has to interpret and reduce the risk of transcription errors.

Once the checklist is scanned, the workflow automatically turns it into a bid for him to review and approve before sharing it with the customer.

[See a fictional example of field notes and a draft bid.](field-trial.md) · [Review the design choices](decisions.md)

## Designing for whole-job pricing

My first validation rules required a price beside every task. Two existing bids revealed that the contractor quotes one price for the entire job. Under my original rules, every correctly prepared bid in that format would have failed review.

That discovery changed what counts as missing information. A task can be complete without its own price. An unclear room reference still needs a question. A future automated check should reconcile the cost breakdown and payment schedule independently against the whole-job total.

[Walk through a review](review.md)

## How the workflow runs

1. **Estimate on site.** The contractor marks the rooms, work items and site conditions on the paper checklist and records the pricing.
2. **Scan the estimate.** The completed checklist is scanned for processing.
3. **Generate the bid.** The workflow automatically turns the selections, amounts and notes into a formatted bid.
4. **Review and approve.** The contractor checks the scope and whole-job price and resolves any unclear entries before sharing the bid.

The checklist covers 16 stages of work in construction order, site conditions and 12 costs that are easy to overlook. Repeated terms such as hidden damage and change orders belong in the bid template, leaving room on the form for job-specific observations.

## What has been demonstrated

| Area | Evidence and limits |
|---|---|
| Field intake | The contractor completes a four-page paper estimate template on site. |
| Bid documents | The workflow automatically generates a bid for the contractor to review before sharing it with the customer. |
| Email setup | Sending alias configured. Test headers passed SPF, DKIM and DMARC checks. |
| Early validation | Four deliberately introduced errors caught in a fictional exercise. The rules still need revision for whole-job pricing. |

I used Claude as an AI collaborator during design and iteration. This public case study excludes business documents, customer information and account configuration. It contains no live integrations or customer delivery mechanism.

## Measuring the results

The workflow is in use. Time savings and accuracy improvements have not been measured. Future evaluation will focus on preparation time, clarification requests and corrections before approval.

## More of my work

Part of [Ethan Maynor's portfolio](https://github.com/emaynor-hub) in AI workflow automation and business process improvement.

[Sales Intelligence](https://github.com/emaynor-hub/sales-intelligence) · [AI-Assisted Software Delivery](https://github.com/emaynor-hub/ai-assisted-software-delivery) · [Career & Résumé Studio](https://github.com/emaynor-hub/career-resume-studio)
