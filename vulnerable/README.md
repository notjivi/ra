# Low and medium interaction demo

This folder is an intentionally vulnerable, non-production graph fixture for AION / VERITAS. It is meant to show how several findings that are individually rated LOW or MODERATE can be reviewed together when the components are connected.

The package versions are pinned so OSV can resolve the advisories. Current GitHub Advisory Database records classify `cookie@0.4.1` as LOW for CVE-2024-47764 and the selected `requests@2.25.1` findings as MODERATE. Advisory feeds and severities can change; AION displays the live OSV response at scan time. These labels do not prove low real-world risk, exploitability, or applicability.

## Components

- `services/session-edge/package.json` — cookie serialization at an untrusted session boundary.
- `services/partner-fetcher/requirements.txt` — outbound partner requests.
- `services/audit-worker/requirements.txt` — a second consumer of the same outbound client package.
- `aion_scenario.json` — a demo-only declared path between components. It is context for graph exploration, not verified deployment topology.

In the dashboard, scan `https://github.com/notjivi/ra` and set **Manifest folder** to `vulnerable/`. The graph will show component → manifest → dependency → advisory → evidence. The initial score is computed before Gemini. Gemini may suggest quarantined CVE links with a scenario impact estimate; only those candidate links affect the separate preview score. A reviewer must validate every proposed relationship.

No exploit code or credentials are included. The scanner inventories manifests and this bounded JSON scenario file; it does not execute repository code.

Advisory references:

- https://github.com/advisories/GHSA-pxg6-pf52-xh8x
- https://github.com/advisories/GHSA-9hjg-9r4m-mvj7
- https://github.com/advisories/GHSA-9wx4-h78v-vm56
- https://github.com/advisories/GHSA-gc5v-m9x4-r6x2
- https://github.com/advisories/GHSA-j8r2-6x86-q33q
