# Invoice & Receipt Autopilot — Document-AI with a Validation Layer

> An n8n + AI pipeline that reads invoices and receipts the moment they hit an inbox,
> extracts every field as structured data, validates it (math, duplicates, PO match,
> budget), routes only the genuine exceptions to a human, and pushes clean records
> straight into accounting — Sheets, QuickBooks, or Airtable.

**The metric that sells it:** "Manual invoice entry of ~5–10 minutes each drops to
seconds, with a validation layer that catches duplicates, math errors, and over-budget
charges before they're booked. Touchless for the clean ones, human review only for the
edge cases."

---

## 1. The problem (lead with the pain)

Someone in finance manually types invoices into accounting software. It's slow, it's
boring, and it's error-prone — wrong totals, duplicate payments, charges that don't match
the purchase order. Errors here cost real money and fail audits.

## 2. The solution

A document-AI pipeline with a real validation gate (not just "extract and dump"):

1. **Capture** — invoice/receipt arrives by email (PDF or image attachment).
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

## 3. Architecture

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

## 4. Stack (as built)

| Layer          | Choice                                                                       |
|----------------|------------------------------------------------------------------------------|
| Orchestrator   | n8n (hosted on Railway)                                                       |
| Capture        | Gmail trigger (label `invoices`) + Read PDF text layer                        |
| Extraction     | Groq `llama-3.3-70b-versatile` via HTTP Request (JSON-object mode), schema-validated; OCR fallback path stubbed for image-only scans |
| Validation     | n8n Code nodes — 4 named checks (math, duplicate, PO, budget) + a Ledger tab  |
| Accounting sink| Google Sheets, TEST sheet (`Ledger` / `Posted` / `Audit` tabs)               |
| Approvals      | Slack native Send-and-Wait (Approve & Post / Reject buttons)                  |
| Storage/audit  | Google Sheets `Audit` tab (one row per doc, sensitive numbers masked)         |
| Reliability    | Per-node retries → shared Park & Notify; separate Error Trigger workflow      |

See `workflows/` for the exported, importable JSON of both workflows.

## 5. What makes it stand out (the "wow")

- **A real validation layer** — math, duplicates, PO match, budget. This is what turns a
  toy OCR demo into something a finance team would actually trust.
- **Human-in-the-loop only for exceptions** — clean invoices are touchless; humans see
  just the flagged edge cases, each with the *reason* attached.
- **Touches money + compliance** — none of the typical content-bot portfolios go here,
  which is exactly why it stands out. It's the kind of automation companies pay for.
- **Full audit trail** — every extraction and decision logged. Speaks the language of
  finance and ops hiring managers.
- **Structured output, validated** — extraction is forced into a schema and checked, not
  trusted blindly.

## 6. Build phases

1. ✅ **Phase 0 — Schema + sample docs.** Ledger/audit tables; sample invoices (clean,
   duplicate, math-error, over-budget) in `docs/samples/`.
2. ✅ **Phase 1 — Capture + classify.** Gmail trigger; is-this-an-invoice check. *(verified live)*
3. ✅ **Phase 2 — Extract.** Structured fields into a strict schema; JSON validated. *(verified live)*
4. ✅ **Phase 3 — Validation checks.** Math, duplicate, PO match, budget — each a clear check
   returning pass/fail + reason. *(built; route-verification pending)*
5. ✅ **Phase 4 — Routing.** All-pass → post to accounting. Any-fail → Slack approval with
   flags. *(built; route-verification pending)*
6. ✅ **Phase 5 — Reliability + audit log.** Retries, Park & Notify, top-level error workflow,
   per-doc audit with redaction. *(built; verification pending)*
7. ✅ **Phase 6 — Polish + Loom.** Workflows exported to `workflows/`; demo script in
   `docs/DEMO.md`; docs aligned with the built stack.

Status detail lives in `docs/PROGRESS.md` (see the HANDOFF block). Definition of done lives in
`CLAUDE.md`. Remaining: end-to-end **live verification** of the four routes + error path, then
record the Loom.

Definition of done lives in `CLAUDE.md`.

## 7. Demo script (60-second Loom)

1. Email a clean invoice → extracted, all checks pass, auto-posted. Touchless.
2. Email a duplicate → flagged "duplicate invoice number," routed to approval.
3. Email one where the math doesn't add up → flagged "total mismatch."
4. Email an over-budget one → flagged "exceeds threshold," needs sign-off.
5. Show the audit log: every doc, every decision.

## 8. Safety / handling notes

This pipeline reads financial documents and writes to accounting systems. For the demo,
point the accounting sink at a TEST sheet/sandbox, keep approval ON for any flagged item,
and never auto-post to a production accounting system. Don't store full card/bank numbers
in logs — redact. Showing this restraint is itself a selling point to recruiters.

## 9. Quick start

```bash
cp .env.example .env   # fill in keys
# Open n8n, build/import workflows from ./workflows
# Put sample invoices in docs/samples/ for testing the four validation paths
```

See `docs/SETUP.md` and `docs/VALIDATION_RULES.md`.
