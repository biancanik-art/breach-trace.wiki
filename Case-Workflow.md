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

You can paste evidence or import `.json`, `.jsonl`, `.csv`, `.log`, and `.txt` files. Each file is limited to 5 MB. Plain files are appended to the evidence area. A valid BreachTrace case JSON replaces the current case.

## 4. Simulate

Select **Simulate**. BreachTrace correlates supplied evidence with the declared topology and creates an ordered hypothesis.

- Direct log matches receive higher confidence.
- Environment or control context receives medium confidence.
- A topology-only hop is clearly marked as a low-confidence hypothesis.

Use the playback controls or click a hop to inspect the supporting line. Validate every hop against the original evidence before using it in a report.

## 5. Export

Select **Export JSON** to create a local case file. The export is plain text and may contain sensitive information; store it in an approved encrypted location.
