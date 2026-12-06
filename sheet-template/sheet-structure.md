# Google Sheet structure

Create one spreadsheet named **Invoice Tracker** with these four tabs. The tab names and the column headers in row 1 must match exactly, because the workflows match columns by name.

## Tab 1: `Invoices`

Every invoice that passed the checks. One row per invoice.

```
id | received_at | vendor | invoice_no | invoice_date | due_date | currency | subtotal | tax | total | confidence | dedupe_key | status | approver | approved_at | drive_link | email_message_id
```

| Column | Filled by | Example |
|---|---|---|
| id | Workflow | `INV-1796199833187` |
| status | Workflow | `Pending approval`, then `Approved` or `Rejected` |
| approver | Looked up from the `Vendors` tab | `approver@example.com` |
| approved_at | Left empty until a decision is made | `2026-12-03T11:20:00.000+05:00` |
| dedupe_key | Workflow | `northwind supplies\|inv-1001\|743.89` |
| drive_link | Workflow | link to the PDF in Google Drive |

## Tab 2: `Vendors`

The list of known vendors. An invoice from a vendor that is not on this list is flagged.

```
vendor_name | aliases | contact_email | default_approver
```

Sample rows (made-up vendors that match the sample invoices):

| vendor_name | aliases | contact_email | default_approver |
|---|---|---|---|
| Northwind Supplies | Northwind | billing@northwind.test | approver@example.com |
| Acme Office Co | Acme | ar@acme.test | approver@example.com |
| Bluepeak Logistics | Bluepeak | accounts@bluepeak.test | approver@example.com |

`aliases` can hold other spellings of the vendor name, separated by commas. Names are matched without regard to capital letters or punctuation. `default_approver` is the address that receives the approval email.

Leave out **Zenith Cleaning Services** on purpose. It is the unknown-vendor test.

## Tab 3: `Exceptions`

Invoices that were flagged, with the reason.

```
timestamp | invoice_ref | reason | drive_link | resolved
```

## Tab 4: `Audit_log`

One line per invoice processed.

```
timestamp | invoice_id | event | actor
```

`event` is `PASS`, `EXCEPTION` or `DUPLICATE`. `actor` is `system`.
