# Changelog

## review-triage 0.1.0

First release.

**New:**
- `review-triage` skill with set up, review, verify, and fix steps, a four-tier rubric written from a set-up interview, a known-and-accepted register that later reviews skip, a recurring-patterns count, and a 15-finding budget rule for Tier 1 and 2.
- `triage-verifier` agent, read-only (`Read, Grep, Glob`), that gets each finding's quote and location but not the reviewer's reasoning, and returns a verdict per finding ID. Findings without a verdict stay on their list marked "not verified".
- `standalone/review-triage/SKILL.md`, a single-file version with no agent dependency, for environments that cannot install plugins.
