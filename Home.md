# BreachTrace Wiki

BreachTrace is a local-only 3D attack-path investigator. It helps an analyst organize client context and simulate an evidence-linked breach hypothesis without sending case data to an online service.

## What the workflow does

1. Create a named case.
2. Describe the affected identity and whether the user was local or remote.
3. Map the organization network, parent network, user subnet, and internet-facing services.
4. Add log-source types, assets, security controls, and evidence lines.
5. Select **Simulate** to generate a local breach-path hypothesis.
6. Review each hop, its evidence reference, and its confidence.
7. Export the case to JSON only when you need an explicit local copy.

The simulation is an analyst aid. It does not prove exploitation, attribution, or root cause.

Start with [Getting Started](Getting-Started), then read the [Case Workflow](Case-Workflow) and [Privacy and Security](Privacy-and-Security) pages.
