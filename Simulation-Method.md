# Simulation Method

BreachTrace produces a deterministic local hypothesis from two kinds of information:

1. Declared topology: identity, endpoint, exposure, networks, subnets, resources, and controls.
2. Evidence lines: log events pasted or imported by the analyst.

The simulator associates evidence terms with the most relevant topology stages, orders those stages into a readable path, and assigns a confidence band:

- High: a supplied log line directly matches the stage.
- Medium: a resource or security-control entry supports the stage.
- Low: the stage is inferred only from declared reachability.

The selected evidence panel shows the exact supporting line or states that no direct event was supplied. BreachTrace does not claim that a vulnerability was exploited and does not automatically attribute an attacker.

The included sample case contains synthetic evidence for demonstration. Every simulation is generated from the current case input.
