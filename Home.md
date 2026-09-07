# BreachTrace Wiki

BreachTrace is a local-only 3D attack-path investigator. It helps an analyst organize client context and simulate an evidence-linked breach hypothesis without sending case data to an online service.

## What the workflow does

1. Create a named case.
2. Describe the affected identity and whether the user was local or remote.
3. Map the organization network, parent network, user subnet, and internet-facing services.
4. Add known sources with autocomplete or quick-add, then add assets, security controls, and evidence.
5. Let BreachTrace normalize JSON, JSONL, CSV/TSV, key-value, syslog, CEF, and plain-text records locally.
6. Select **Simulate** and compare the four attack-pattern hypotheses.
7. Review each hop, its original evidence, source, MITRE technique, and confidence.
8. Export the case to JSON only when you need an explicit local copy.

The simulation is an analyst aid. It does not prove exploitation, attribution, or root cause.

Start with [Getting Started](Getting-Started), then read the [Case Workflow](Case-Workflow) and [Privacy and Security](Privacy-and-Security) pages.
