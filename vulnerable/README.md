# Low and medium interaction demo

This folder is an intentionally vulnerable, non-production graph fixture for AION / VERITAS. Its purpose is to show how findings from pinned dependencies can appear across multiple service folders and how declared component flows look in the graph.

The original `cookie@0.4.1` and `requests@2.25.1` pins were selected because OSV currently returns advisory records for them. Advisory matches and severities are resolved live at scan time and may change; the fixture does not prove exploitability, deployment, or low real-world risk.

## Components

- `services/session-edge/package.json` ? cookie serialization at a session boundary.
- `services/partner-fetcher/requirements.txt` ? outbound partner requests.
- `services/audit-worker/requirements.txt` ? consumes partner fetch results.
- `services/webhook-relay/requirements.txt` ? forwards webhook delivery results.
- `services/inventory-sync/requirements.txt` ? fetches partner inventory.
- `services/notification-router/requirements.txt` ? fetches routing data.
- `services/report-exporter/requirements.txt` ? fetches report metadata.
- `aion_scenario.json` ? synthetic, explicitly unverified demo flows between these components.

The added Python services intentionally reuse the same pinned `requests` version to make shared package exposure easy to see. The dashboard groups repeated CVE nodes, labels dependency relationships, and groups duplicate remediation actions while listing all affected manifests.

In the dashboard, scan `https://github.com/notjivi/ra` and set **Manifest folder** to `vulnerable/`. The graph shows repository ? service ? manifest ? dependency occurrence ? package ? advisory ? evidence. Scenario links are dashed and labeled as declared demo flows; they do not mean verified network reachability. The scanner reads manifests and this bounded JSON file; it never executes repository code.

No exploit code or credentials are included. Do not install these pinned dependencies in a production environment.
