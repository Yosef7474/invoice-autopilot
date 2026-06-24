# Invoice & Receipt Autopilot

An n8n + AI pipeline that reads invoices and receipts the moment they hit an inbox,
extracts every field as structured data, validates it (math, duplicates, PO match,
budget), routes only genuine exceptions to a human, and posts clean records straight
into accounting.

Manual invoice entry of ~5–10 minutes each drops to seconds — with a validation layer
that catches duplicates, math errors, and over-budget charges *before* they're booked.
Touchless for the clean ones, human review only for the edge cases.

## The problem

Finance teams manually type invoices into accounting software. It's slow and error-prone:
wrong totals, duplicate payments, charges that don't match the purchase order. Mistakes
here cost real money and fail audits.

## How it works

A document-AI pipeline with a real validation gate — not just "extract and dump":

1. **Capture** — an invoice/receipt arrives by email (PDF or image attachment).
2. **Extract** — structured fields: vendor, invoice number, dates, line items, subtotal,
   tax, total, currency.
3. **Validate** — the part that matters:
   - line items sum to subtotal; subtotal + tax = total (math check)
   - not a duplicate (same vendor + invoice number already seen)
   - matches a purchase order if one exists (3-way match logic)
   - within budget / under approval threshold
4. **Route** — clean & valid → auto-post to accounting. Anything that fails a check →
   human approval with the specific reason flagged.
5. **Log** — every document, every decision, full audit trail.

## Architecture

```
TRIGGER: New email with attachment (or watched Drive folder)
   -> Is it an invoice/receipt? (classify; ignore the rest)
   -> EXTRACT structured fields (vision/LLM or OCR + LLM)
        { vendor, invoice_no, dates, line_items[], subtotal, tax, total, currency }
   -> VALIDATE:
        [a] math: sum(line_items) == subtotal ; subtotal + tax == total
        [b] duplicate: (vendor, invoice_no) already in ledger?
        [c] PO match: matches an open PO (amount/vendor/items)?
        [d] budget: total <= threshold / category budget?
   -> BRANCH:
        ALL PASS  -> post clean record to Sheets / QuickBooks / Airtable -> mark booked
        ANY FAIL  -> human approval (Slack/email) WITH the specific flag(s)
                     -> on approve: post ; on reject: archive with reason
   -> LOG every doc + extracted fields + validation result -> audit table
ERROR PATH: retry external calls; on failure park doc in "needs manual review" + notify
```

## Stack

| Layer           | Choice                                                                       |
|-----------------|------------------------------------------------------------------------------|
| Orchestrator    | n8n (self-hosted on Railway)                                                  |
| Capture         | Gmail trigger (label `invoices`) + Read PDF text layer                        |
| Extraction      | Groq `llama-3.3-70b-versatile` via HTTP Request (JSON-object mode), schema-validated; OCR fallback path for image-only scans |
| Validation      | n8n Code nodes — 4 named checks (math, duplicate, PO, budget) + a Ledger tab  |
| Accounting sink | Google Sheets (`Ledger` / `Posted` / `Audit` tabs)                           |
| Approvals       | Slack native Send-and-Wait (Approve & Post / Reject buttons)                  |
| Storage / audit | Google Sheets `Audit` tab (one row per doc, sensitive numbers masked)         |
| Reliability     | Per-node retries → shared Park & Notify; separate Error Trigger workflow      |

See [`workflows/`](workflows/) for the exported, importable JSON of both workflows.

## Highlights

- **A real validation layer** — math, duplicates, PO match, budget. This is what turns a
  toy OCR demo into something a finance team would actually trust.
- **Human-in-the-loop only for exceptions** — clean invoices are touchless; humans see
  just the flagged edge cases, each with the *reason* attached.
- **Structured output, validated** — extraction is forced into a schema and checked, not
  trusted blindly. Missing required fields route to review rather than being invented.
- **Full audit trail** — every extraction and decision is logged, with sensitive numbers
  redacted.

## Safety notes

This pipeline reads financial documents and writes to accounting systems. Point the
accounting sink at a TEST sheet/sandbox, keep approval **on** for any flagged item, and
never auto-post to a production accounting system. Full card/bank/account numbers are
never stored in logs — they're masked.

## Quick start

```bash
cp .env.example .env   # fill in keys
# Open n8n and import the workflows from ./workflows
```

The workflows are exported as importable JSON in [`workflows/`](workflows/). Fill in the
credentials referenced in `.env.example`, import both workflows into your n8n instance,
and point the Google Sheets sink at a test spreadsheet.
