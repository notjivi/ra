# Manifest-only vulnerability demo

This folder is an intentionally vulnerable, non-production dependency fixture for AION / VERITAS. It demonstrates repository manifest inventory, exact pinned package matching against OSV, and how advisories connect to dependency occurrences in the knowledge graph.

The `cookie@0.4.1` and `requests@2.25.1` pins were selected because OSV currently returns advisory records for them. Advisory matches and severity labels are resolved live at scan time and may change. This fixture does not establish exploitability, deployment, service behavior, or real-world risk.

## Manifest folders

- `services/session-edge/package.json`
- `services/partner-fetcher/requirements.txt`
- `services/audit-worker/requirements.txt`
- `services/webhook-relay/requirements.txt`
- `services/inventory-sync/requirements.txt`
- `services/notification-router/requirements.txt`
- `services/report-exporter/requirements.txt`

These directory names are organizational labels for the graph demo. The added Python folders intentionally reuse `requests==2.25.1` so the graph can show one pinned package version occurring in several manifests; that repetition is grouped visually and is not counted as separate CVE/package/version risk.

`aion_scenario.json` intentionally declares no services or connections. The repository has no application source or infrastructure evidence from which service-to-service flows could be established. AION should show only relationships supported by the manifests and OSV responses.

In the dashboard, scan `https://github.com/notjivi/ra` and set **Manifest folder** to `vulnerable/`. The graph shows repository and manifest-folder grouping, declared package versions, OSV advisory matches, and evidence sources. No exploit code or credentials are included. Do not install these pinned dependencies in a production environment.
