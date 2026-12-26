# Order & Invoice Automation — portfolio demo

**Portfolio demonstration.** Independent, synthetic demonstration inspired by an order consolidation and invoice checking workflow used in production. This is not a production export or a backup.

## How it works
- Orders: manual trigger → fictional paginated order data → remove cancelled and duplicate orders → expand kits → sum components → isolate exceptions → return a preview. An order with an unresolved item is withheld rather than partially reported.
- Invoice reconciliation: manual trigger → fictional expected and received items → consolidate repeated lines → compare quantities → flag shortage or unexpected items.

## Run in a test n8n instance
Import any JSON file into a disposable/test n8n workspace, local or hosted on a VPS. The original operational implementation has run on a VPS for several months, as reported by the project owner. Inspect the three nodes; all three workflows are inactive and manually triggered. Run the workflow and inspect the final node output. No external services, HTTP calls, mail, credentials, databases or schedules are used.

Expected order result: PART-A × 2, PART-B × 6; ORDER-03 flagged for unknown composition; duplicate and cancelled orders excluded. Expected invoice result: PART-B short by 1, PART-C unexpected (1).

## Verification
The JavaScript logic of all three workflows was tested independently with a minimal n8n input adapter; expected outputs passed. Import/execution in n8n itself has not yet been tested. No real customer, store, ERP, supplier, endpoint, order, stock, SKU, invoice or configuration data has been copied.

## Publication gate
Keep the original workflow exports private, including historical versions, credential references, execution and pin data, IDs, endpoints and configuration. This demo uses new code and fictional examples only. A separate clean repository contains only these demonstration files. Do not copy production Git history, environment files or backup archives.
## Third workflow and multi-store architecture
The production deployment has three workflow types instantiated for two stores (six operational workflows, as reported by the project owner). This third sample simulates expiry, renewal and failure reporting; it does not implement real authentication or encode any token. Its clock, aliases and expiry values are fictional. Expected outcomes: simulated renewal, not due, renewal failed. The production authentication method is intentionally not documented here. Each store can be configured independently in a real deployment; never embed secrets in workflow exports.
