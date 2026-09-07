# Input Format

## Accepted evidence

BreachTrace accepts JSON objects and arrays, JSONL, CSV/TSV with quoted fields, key-value records, RFC-style syslog, CEF, and unstructured text. Parsing is best-effort: an unrecognized record is retained as plain evidence instead of being discarded.

Common aliases are normalized for timestamp, actor, source and destination IP, asset, action, and outcome. Source classification recognizes the known-source catalog but remains visible for analyst validation. Original imported content stays in the case evidence; the normalized representation is derived in memory.

## BreachTrace case JSON

The application accepts schema version `1`:

```json
{
  "schemaVersion": 1,
  "exportedAt": "2026-09-06T00:00:00.000Z",
  "case": {
    "caseName": "IR-001",
    "clientName": "Example Organization",
    "identityName": "Sample User",
    "identityEmail": "sample.user@example.invalid",
    "identity": "Microsoft Entra ID",
    "edge": "Fortinet FortiGate",
    "endpoint": "Windows 11",
    "edr": "Microsoft Defender for Endpoint",
    "location": "Remote",
    "corpNetwork": "CORP 10.0.0.0/8",
    "parentSubnet": "REGION 10.24.0.0/16",
    "userSubnet": "FINANCE 10.24.8.0/24",
    "exposed": ["mail", "vpn"],
    "logSources": "M365 audit\nVPN authentication",
    "resources": "FS-01 | file server | 10.24.8.20",
    "securityControls": "MFA | identity | enabled",
    "rawLogs": "one evidence event per line"
  }
}
```

Unknown object properties are ignored. Text fields have bounded lengths, and only `mail` and `vpn` are accepted as exposure identifiers.

## Suggested line conventions

These conventions are not mandatory, but they improve readability:

```text
RESOURCE-NAME | resource type | IP address or zone
CONTROL-NAME | protected scope | enabled, disabled, blocked, or review
```

Raw evidence remains unmodified in the case input. The selected-evidence panel shows the original record for line-oriented formats; JSON arrays are shown as their individual serialized records. Include timestamps and stable source identifiers when available. Redact secrets, tokens, passwords, and unrelated personal data before import.
