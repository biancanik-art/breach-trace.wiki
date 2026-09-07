# Case Workflow

## 1. Case

Set a case name, client or organization, affected identity, and email address or UPN. Case data is held in memory and is not automatically saved.

## 2. Network

Choose whether the user was local or remote, then describe:

- Identity provider
- Internet edge or remote-access technology
- Endpoint operating system and EDR
- Organization network
- Parent network or subnet
- User subnet
- Internet-facing mail and VPN services

The three network fields form the visible containment hierarchy.

## 3. Evidence

Add one item per line where practical:

- Log sources and types
- Resources and assets
- Security controls and their state
- Raw evidence lines

Use the autocomplete field or quick-add buttons for common sources such as Microsoft 365 audit, Entra ID sign-in, VPN authentication, EDR process telemetry, and Network flow logs. Custom source names remain supported.

You can paste evidence or import `.json`, `.jsonl`, `.csv`, `.tsv`, `.log`, and `.txt` files. UTF-8 and BOM-marked UTF-16 text are supported. Each file and the combined in-memory evidence are limited to 5 MB. Imported evidence files remain separate parsing blocks even when several formats are added to one case. A valid BreachTrace case JSON replaces the current case; an invalid case-shaped JSON file is rejected instead of silently becoming evidence.

The normalization summary reports the number of events, detected formats and sources, and any events that still need analyst classification.

## 4. Simulate

Select **Simulate**. BreachTrace correlates normalized evidence with the declared topology and creates four independently ordered hypotheses: Credential theft, Ransomware, Data exfiltration, and Insider threat.

- Direct log matches receive higher confidence.
- Environment or control context receives medium confidence.
- A topology-only hop is clearly marked as a low-confidence hypothesis.

Use the playback controls or click a hop to inspect the supporting line. Validate every hop against the original evidence before using it in a report.

## 5. Export

Select **Export JSON** to create a local case file. The export is plain text and may contain sensitive information; store it in an approved encrypted location.
