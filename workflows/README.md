# Workflows

Exported n8n workflow JSON for the Invoice & Receipt Autopilot.

| File | Workflow | Nodes | Purpose |
|------|----------|-------|---------|
| `invoice-autopilot.json` | Invoice Autopilot — Phases 1-5 | 41 | Main pipeline: Gmail capture → classify → Groq extract → 4 validation checks → auto-post **or** Slack approval → audit. ⚠️ STALE: live workflow is now 45 nodes (added vision/OCR branch for image invoices) — re-export before relying on this file. |
| `error-handler.json` | Invoice Autopilot — Error Handler (Phase 5) | 3 | Top-level Error Trigger → redact → Slack alert. Bound as the main workflow's Error Workflow. |

## Importing
1. In n8n: **Workflows → Import from File** → pick `error-handler.json` first, then
   `invoice-autopilot.json`.
2. **Re-bind credentials** on each node (credential IDs are environment-specific):
   - Gmail (trigger), Google Sheets (all sheet nodes), Slack (approval + park + error alert),
     and the Groq HTTP header-auth credential on "Extract Fields (Groq)".
3. **Fix environment-specific values:**
   - Gmail Trigger `labelIds` — replace with your account's `invoices` label ID.
   - Google Sheets `documentId` — point at your TEST sheet (tabs `Ledger`/`Posted`/`Audit`,
     headers per `../docs/SHEET_SCHEMA.md`).
   - Slack `channelId` — set to your approvals channel (default `invoices-approvals`).
   - On the main workflow: **Settings → Error Workflow** → select the imported Error Handler
     (the exported `settings.errorWorkflow` ID won't match your instance).
4. Activate both workflows.

## Notes
- These exports strip instance-only runtime metadata (staticData, pinData, version IDs). Node
  configs, connections, and the error-workflow binding are intact.
- Re-export after editing in the n8n UI so the repo stays the source of truth.
- Thresholds (auto-approve ceiling, tolerances) live in `../docs/VALIDATION_RULES.md` and are
  mirrored into the check nodes — keep them in sync.
