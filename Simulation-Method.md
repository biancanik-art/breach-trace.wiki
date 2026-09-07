# Simulation Method

BreachTrace produces a deterministic local hypothesis from two kinds of information:

1. Declared topology: identity, endpoint, exposure, networks, subnets, resources, and controls.
2. Normalized evidence events derived from files or text pasted by the analyst, with the original record retained for review.

The simulator evaluates the case through four functional attack-pattern lenses:

- **Credential theft** prioritizes phishing, sign-in, MFA, token, session, and remote-authentication evidence.
- **Ransomware** prioritizes payload execution, east-west propagation, encryption, destructive activity, and backup impact.
- **Data exfiltration** prioritizes collection, staging, bulk access, exports, and outbound transfer.
- **Insider threat** prioritizes user baselines, removable media, privilege, authorization, and policy deviation.

Each lens selects its own path order, evidence lines, MITRE ATT&CK techniques, and confidence values. The simulator associates evidence terms with the most relevant topology stages and assigns a confidence band:

- High: a supplied log line directly matches the stage.
- Medium: a resource or security-control entry supports the stage.
- Low: the stage is inferred only from declared reachability.

The selected evidence panel shows the exact supporting line or states that no direct event was supplied. BreachTrace does not claim that a vulnerability was exploited and does not automatically attribute an attacker.

The included sample case contains synthetic evidence for demonstration. Every simulation is generated from the current case input.
