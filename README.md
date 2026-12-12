# Customer Feedback Summary Workflow

An n8n customer feedback summary workflow built by Suhani Jadhav for an Airtribe PM assignment. It reads feedback from Google Sheets, classifies each item by theme, sentiment and severity, groups the results and sends an email digest.

## Architecture

The included export contains **11 nodes**, including two Google Gemini model nodes and two entry points.

`Manual test or schedule trigger → Read Feedback → Strip PII → Classify Feedback → Parse Labels → Aggregate by Theme → Write Summary → Email Summary`

- **Read Feedback:** ingests rows from a Google Sheet.
- **Strip PII:** a code step before classification. Review its rules before using real customer data; it is not a guarantee of complete anonymisation.
- **Classify Feedback:** an LLM chain connected to **Gemini (Classify)** assigns theme, sentiment and severity.
- **Parse Labels** and **Aggregate by Theme:** code steps structure labels and group the feedback.
- **Write Summary:** an LLM chain connected to **Gemini (Summary)** produces the summary.
- **Email Summary:** sends the digest through Gmail.

The export uses Google Gemini models for both AI steps. Choose models available to your own Google account when importing; exported model identifiers are not a guarantee of current model access.

## Evaluation

I evaluated the classification output against **15 hand-labeled rows** for the assignment.

| Label | Correct / total |
| --- | --- |
| Theme | 13/15 |
| Sentiment | 15/15 |
| Severity | 12/15 |

This is a small assignment evaluation, not a production accuracy benchmark. Theme and severity errors remain useful areas for prompt refinement and a larger test set.

## Import into n8n

1. Download [Customer Feedback Summary Workflow.json](Customer%20Feedback%20Summary%20Workflow.json) from this repository.
2. Open n8n, create a workflow and choose **Import from File** from the workflow menu. Select the JSON export.
3. Connect your own Google Sheets, Google Gemini and Gmail credentials in the relevant nodes. Do not commit credentials.
4. In **Read Feedback**, select your own spreadsheet and sheet. Check the expected row fields against the classification prompt and code steps.
5. Review both Gemini model selections, the email recipient and the schedule/timezone before running anything. Keep scheduled execution off while testing.
6. Run the manual **Test workflow** entry point with a small, non-sensitive sample. Inspect each node's output and the digest before enabling scheduled runs.

## Execution screenshots

These are the screenshots included in this repository.

### Workflow canvas
![n8n workflow canvas](https://github.com/SuhaniJadhav14/customer-feedback-workflow/blob/main/01-workflow-canvas.png?raw=true)

### Summary group
![Grouped feedback summary](https://github.com/SuhaniJadhav14/customer-feedback-workflow/blob/main/02-summary-group.png?raw=true)

### Email output
![Email digest output](https://github.com/SuhaniJadhav14/customer-feedback-workflow/blob/main/03-email-output.png?raw=true)

## Context

Built as a learning project while completing the Airtribe Product - Core PM course (Cohort 42). Customer data, credentials and outbound email settings should be reviewed before adapting the workflow for another environment.
