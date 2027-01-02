# Quarantined — purpose

Quarantine **candidates** from heuristic flags only. No skill body has
been moved, disabled, or deleted by the catalog build.

- Review-High priority rows (candidates): **319**
  of 6,114 owned skills (heuristic scan covered Phase-1 5,879).
- Rule: obfuscation markers in SKILL.md, or credential keywords +
  network patterns + at least one script file together
  (see `../CLASSIFIER.md`).

Filter `../SKILLS-CATALOG.csv` where Priority = `Review-High`.
Flags are triage, not proof of malice — review before any action,
and never execute a flagged skill's scripts to 'test' it.
