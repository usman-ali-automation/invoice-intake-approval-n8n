# Invoice Intake and Approval Workflow (n8n + Google Gemini)

An n8n automation that reads supplier invoices from an email inbox, checks them, and routes them for one-click approval. Invoices that look wrong are flagged with the reason written out in plain language.

![Flagged invoices with reasons](screenshots/exceptions-tab.png)

## What it is for

Businesses that receive invoices by email from many vendors and have no full-time accounts team. Someone ends up opening each invoice, typing in the details, checking them and chasing the approval. This workflow does that in the background.

It suits contractors and construction firms, property managers, restaurants and hospitality businesses, clinics and dental practices, agencies, and small businesses where the owner or office manager approves bills.

## What it does

- Reads each invoice (PDF or photo) from a Gmail inbox and extracts vendor, invoice number, dates, currency, totals and line items with Google Gemini
- Checks the data before anything reaches an approver (see the table below)
- Logs passing invoices to Google Sheets and emails the approver the invoice details with **Approve** and **Reject** buttons
- Updates the sheet and moves the PDF to the `approved` or `Rejected` Drive folder when the approver clicks
- Sends flagged invoices to a `Need Reviews` folder and an `Exceptions` sheet with the reason, and emails an alert
- Sends a summary email after every batch and a daily reminder about invoices still waiting
- Emails an alert if a run fails

![Workflow canvas](screenshots/workflow-canvas.png)

## The checks

| Check | What it catches |
|---|---|
| Required fields | Missing vendor, invoice number, dates, currency or total |
| Math | Subtotal plus tax does not equal the total |
| Line items | Line amounts do not add up to the subtotal |
| Dates | Unreadable dates, future invoice dates, due date before invoice date |
| Known vendor | A vendor that is not in the `Vendors` sheet |
| Duplicate | Same vendor, invoice number and total already logged |
| Confidence | Gemini is unsure about the document |

If Gemini returns malformed JSON, the workflow recovers the main fields instead of dropping the invoice.

## How it works

1. A Gmail label (`invoices`) starts the workflow when an invoice email arrives.
2. Each attachment is split into its own item. Only PDFs and images are kept.
3. Google Gemini reads each file and returns the data as JSON.
4. A code step cleans the data and builds a duplicate key.
5. The checks run, then a loop processes invoices one at a time, so each is compared with everything already logged.
6. Each PDF is saved to Google Drive.
7. Each invoice ends in one of three outcomes: pass, exception or duplicate.
8. Passing invoices are logged and sent for approval. Exceptions and duplicates are logged with the reason, moved to `Need Reviews`, and alerted.
9. Every invoice gets a line in `Audit_log`, and one summary email is sent at the end of the batch.

## The four workflows

| File | Purpose |
|---|---|
| `workflows/01-invoice-intake.json` | Reads, checks, logs and routes every invoice |
| `workflows/02-invoice-approval-decision.json` | Receives the Approve or Reject click and updates the records |
| `workflows/03-invoice-chaser.json` | Sends a daily reminder about waiting and due invoices |
| `workflows/04-invoice-error-handler.json` | Emails an alert when a run fails |

## Results on sample invoices

The sample set in `sample-invoices/` contains 9 invoices I created, with made-up vendors. It includes clean invoices in three layouts, a multi-page invoice, a scanned photo, and deliberate problems. `ANSWER_KEY.json` lists the expected values.

| Outcome | Count | Which |
|---|---|---|
| Read correctly | 9 of 9 | All files |
| Sent for approval | 4 | The clean invoices |
| Flagged | 5 | One wrong total, one unknown vendor, one missing invoice number, two duplicates (one of them a photo) |

One of the nine AI responses came back as malformed JSON, and the recovery step still logged the invoice. These are results on test files, not on real business data.

![Approval email](screenshots/approval-email.png)

## Setup

You will need n8n, a Google account, and a Gemini API key from Google AI Studio.

1. **Google credentials.** In Google Cloud Console, enable the Gmail, Drive and Sheets APIs, configure the OAuth consent screen, and create an OAuth client ID. Add the matching credentials in n8n (Gmail OAuth2, Google Drive OAuth2, Google Sheets OAuth2). Add a Google Gemini credential with your API key.
2. **Gmail.** Create a label called `invoices` and a filter that applies it to incoming invoice emails.
3. **Drive.** Create a main folder with four subfolders: `Inbox`, `approved`, `Rejected` and `Need Reviews`.
4. **Sheet.** Create the spreadsheet described in `sheet-template/sheet-structure.md`.
5. **Import.** In n8n, import the four files in `workflows/`.
6. **Replace the placeholders.** Search the workflows for these and replace them with your own values, usually by reselecting from the dropdown in each node:
   - `YOUR_SHEET_ID`
   - `YOUR_INBOX_FOLDER_ID`, `YOUR_NEED_REVIEWS_FOLDER_ID`, `YOUR_APPROVED_FOLDER_ID`, `YOUR_REJECTED_FOLDER_ID`
   - `YOUR_INVOICES_LABEL_ID` (the Gmail label in the trigger)
   - `you@example.com` (alert, summary, reminder and error emails)
   - Credentials on every Google and Gemini node
7. **Error workflow.** In the intake workflow's settings, choose `Invoice error handler` as the error workflow.
8. **Publish the decision workflow.** The Approve and Reject links call its webhook, so it must be published.
9. **Check the link address.** The approval links in the emails use `http://localhost:5678`. If n8n runs on a server or behind a public address, change that address in the `Request approval` email node and the daily reminder code.
10. **Check your Gemini quota.** Each invoice uses one request.

To test, email the files from `sample-invoices/` to the inbox with the word "invoice" in the subject, and run the intake workflow. Because the workflow compares each invoice with everything already logged, clear the `Invoices`, `Exceptions` and `Audit_log` tabs (below row 1) before running the same batch again. Which of two duplicate invoices is logged and which is flagged depends on the order they arrive.

## Built with

n8n, Google Gemini, Gmail, Google Sheets, Google Drive, and JavaScript code steps.
Demo video: https://lnkd.in/p/eaU_p5pQ

## License

MIT
