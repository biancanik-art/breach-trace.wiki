# Input Format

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

Raw evidence remains unmodified in the case view. Include timestamps and stable source identifiers when available. Redact secrets, tokens, passwords, and unrelated personal data before import.
