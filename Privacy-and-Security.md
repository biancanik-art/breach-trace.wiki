# Privacy and Security

BreachTrace is intended for local use with sensitive incident-response context.

## Data handling

- Imported and pasted data is processed in browser memory.
- The application does not automatically persist cases.
- The desktop application blocks remote HTTP, HTTPS, and WebSocket requests.
- The local development server binds to `127.0.0.1`.
- No analytics or application telemetry is included.
- Clearing the case or closing the application removes the in-memory working copy.

## Analyst responsibilities

- Minimize and redact evidence before import.
- Never import credentials, private keys, access tokens, or password material.
- Store exported JSON only in approved encrypted storage.
- Do not attach case data to public GitHub issues.
- Treat generated paths as hypotheses until each hop is validated.

## Reporting a vulnerability

Use the repository's private GitHub Security Advisories rather than a public issue. Do not include client evidence in the report unless an approved private process exists.
