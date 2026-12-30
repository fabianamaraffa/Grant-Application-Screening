# Green Cities 2027: application screening

Prototype built in n8n. The foundation, the grant call and all data are fictional.

![Workflow](green-cities-workflow.png)

## Problem
A foundation receives about 150 micro-grant applications (5,000 to 25,000 EUR). Staff must check formal requirements, ask for what is missing and share projects with 5 external reviewers while protecting personal data.

## What the workflow does
- Checks formal requirements and explains what is missing
- Assigns a progressive code and flags possible duplicates (same tax code)
- Prepares reviewer sheets with the main identifying data removed
- Publishes to reviewers only the sheets a person has approved

## Design choices
- Explicit rules, no AI. Every outcome records its reasons and criteria.
- No automatic judgement on merit.
- Text cleaning can miss things, so human approval is required.
- Workflow settings are set not to store execution data.

## Tests
Manual runs with invented data: 10 flawed applications, a later duplicate, and checks on the approval step and on website removal.

## Limits
- Emails and chat alerts are simulated (stored in tables).
- A real authenticated call, the error branch and production behaviour are untested.
- Cleaning can miss addresses, other people's names, differently spelled names and single-letter domains.
- This is not a GDPR compliance check.

## Setup
1. Import `workflow.json` in n8n.
2. Create a Header Auth credential for the Webhook node with your own key.
3. Create these data tables (text columns unless noted):

| Table | Columns |
|---|---|
| candidature | organization_name, legal_rep_name, legal_rep_email, tax_code, country, entity_type, requested_amount (number), has_statute_attached (boolean), project_title, project_summary, stato, codice, motivi, criteri, scadenza, possibile_doppione, messaggio |
| bozze_schede | codice, country, requested_amount (number), project_title, project_summary, possibile_doppione, approvata (boolean) |
| schede_revisori | codice, country, requested_amount (number), project_title, project_summary |
| email_prova | codice, destinatario, oggetto, testo |
| avvisi_chat | testo |
| errori | flusso, nodo, esecuzione, quando |

4. Send a POST request to the `candidature` webhook with a body like `sample-application.json`.

## My role
I defined the case, requirements and constraints and built the first version. I completed the prototype with help from Claude.
