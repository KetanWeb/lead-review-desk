# Lead Review Desk

A browser-based portfolio prototype for reviewing hiring and property-leasing opportunities. It demonstrates decision rules, structured research outputs, and evidence-based résumé matching using fictional scenarios.

![Lead Review Desk review queue](lead-review-desk.jpg)

## Run
Open `index.html` in a modern browser. No server, API key or account is needed.

## Workflows
- **Job search:** evaluate four sample roles or a hypothetical lead, inspect eligibility and evidence, and match a pasted job description to verified experience.
- **Land leasing:** evaluate four fictional scenarios or a hypothetical lead, distinguish credible contacts from risky requests, and prepare a next step. Résumé matching is not part of this workflow.
- **Review and export:** filter queues by decision, inspect individual results, download text reports and CSV summaries.

## Validation
Run `node test.cjs`. The tests exercise eight sample decisions, custom inputs, both queues and filters, text and CSV exports, and three résumé-matching cases.

## Scope
This is a demonstration, not a live job-submission, contact-finding or property-registration service. No accounts are connected; no applications or enquiries are sent. Sample data is fictional. The résumé matcher uses fixed, verified experience rather than inventing qualifications.
