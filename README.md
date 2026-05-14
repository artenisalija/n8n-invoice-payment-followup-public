# n8n — Invoice & Payment Follow-up Automation

Open-source n8n workflows that automatically chase unpaid invoices with AI-generated reminder emails, and stop the moment a payment confirms.

## What it does

- **Daily runner** scans Postgres for overdue, unpaid invoices and sends an escalating reminder email
- **AI-generated copy** via Groq (llama-3.3-70b-versatile) — friendlier on round 1, firmer on round 4
- **PDF attachments** from Google Drive when available
- **Stripe webhook** auto-marks invoices paid the moment a `payment_intent.succeeded` event arrives, halting all reminders
- **Tally webhook** lets the business owner mark bank-transfer payments manually
- **Gotify alert** when an invoice crosses 30 days overdue
- **Global error handler** sends Gotify notification if anything fails

## Architecture

| # | Workflow file | Trigger | Purpose |
|---|---|---|---|
| A | `workflows/02-workflow-a-daily-followup-runner.workflow.json` | Schedule 08:00 daily | Send escalating reminders |
| B | `workflows/03-workflow-b-stripe-payment-confirmation.workflow.json` | Webhook | Auto-mark paid on Stripe payment success |
| C | `workflows/04-workflow-c-tally-manual-payment.workflow.json` | Webhook | Mark paid for bank transfers (Tally form) |
| E | `workflows/05-error-handler.workflow.json` | Error Trigger | Gotify alert on any workflow failure |

## Payment safety

The system makes it physically impossible to chase a paid invoice:

- Every Postgres `UPDATE` includes `WHERE status != 'paid'`
- The daily `SELECT` excludes `status = 'paid'` and caps `followup_count < 4`
- A CHECK constraint on `followup_count` prevents the counter exceeding 4 even via direct DB write
- Stripe webhook responses are idempotent — retries do nothing if the invoice is already paid

## Requirements

- n8n self-hosted (built-in nodes only, no community nodes)
- PostgreSQL with an `invoices` table (schema is in the private package)
- Groq API key for the LLM reminders
- Gmail + Google Drive OAuth credentials
- Airtable Personal Access Token (for the client-facing status dashboard)
- Gotify server for owner alerts

## Workflow input/output

The daily runner expects a Postgres table with at minimum:

| column | type | notes |
|---|---|---|
| invoice_number | TEXT UNIQUE | primary business identifier |
| client_name | TEXT | used in email greeting |
| client_email | TEXT | reminder destination |
| amount | NUMERIC(10,2) | invoice total |
| currency | TEXT | defaults to EUR |
| due_date | DATE | reminder cadence keys off this |
| status | TEXT | one of `unpaid`, `final_notice`, `paid` |
| followup_count | INTEGER | 0–4, incremented each round |
| drive_file_id | TEXT | optional Google Drive ID for PDF attachment |
| airtable_record_id | TEXT | for syncing status back to a dashboard |

The Stripe webhook expects the PaymentIntent to have `metadata.invoice_number = "INV-XXX"`.

The Tally webhook expects form fields: `invoice_number`, `payment_date`, `payment_method`.

## Importing

```bash
docker exec n8n n8n import:workflow --input=/path/to/workflows/05-error-handler.workflow.json
docker exec n8n n8n import:workflow --input=/path/to/workflows/02-workflow-a-daily-followup-runner.workflow.json
docker exec n8n n8n import:workflow --input=/path/to/workflows/03-workflow-b-stripe-payment-confirmation.workflow.json
docker exec n8n n8n import:workflow --input=/path/to/workflows/04-workflow-c-tally-manual-payment.workflow.json
```

The error handler should be imported first because the business workflows reference its ID. After importing, set each business workflow's "Error Workflow" setting to the error handler in the n8n UI, then wire credentials.

Workflows ship inactive. Activate the error handler immediately, then activate business workflows after credentials are wired and a test pass.

## Environment variables

```
GOTIFY_URL=https://gotify.example.com
GOTIFY_TOKEN=<your app token>
AIRTABLE_BASE_ID=appXXXXXXXXXX
AIRTABLE_TABLE_NAME=Invoices
BUSINESS_NAME=Your Studio
OWNER_NAME=Your Name
PAYMENT_METHODS=IBAN ... or PayPal ...
LATE_FEE_CLAUSE=As per our agreement, a 2% late fee applies after 14 days.
CURRENCY=EUR
```

## License

MIT.
