# Changelog

## review-triage 0.2.2

**Changed:**
- Set up asks where the team deliberately accepts risk to control cost, which sets the Tier 2/3 line so the rubric does not lean cautious.
- The README says who does what (standards owner, QA, schedule and budget owner) and that reviewed documents are sent to Claude, so organizational data policy applies.

## review-triage 0.2.1

**New:**
- An entry point for triaging an existing findings list: each item is tied to quoted text and tiered, unquotable items become questions, then verify runs as usual.

**Changed:**
- Re-tiered findings are routed by their new tier, and a re-tier needs the same quoted evidence as a confirmation.
- `patterns.md` has a fixed table, and existing labels are reused so counts add up across documents.
- Skill descriptions name the needs-evidence list instead of the old known-and-accepted register.

## review-triage 0.2.0

The review and the fixes now run in agents that cannot see the conversation or edit the document.

**New:**
- `triage-reviewer` agent, read-only. It gets the document, rubric, accepted list, a scope, and an ID prefix, and nothing from the conversation. It writes out its arithmetic so the verifier can recheck it.
- Long documents are split along their own sections into two to six parts reviewed in parallel, plus a consistency reviewer for figures, dates, and cross-references that disagree between sections. The skill merges duplicates and reports any part that went unreviewed.
- `triage-fixer` agent, read-only. It drafts exact edits for the must-fix list, finds every other place that depends on a changed value (knock-ons), marks facts someone must look up instead of guessing, and flags claims whose meaning changes.

**Changed:**
- `triage-verifier` also checks proposed edits: whether the original text is there, whether the replacement is right, whether it adds an error, and which dependent places the fixer missed.
- The fix step writes a separate fixes file that lists decisions needed first, then changes in meaning, then edits with verdicts, then missed knock-ons. When asked to apply edits, it applies only those the verifier marked ok.
- The standalone `SKILL.md` fix step now searches for knock-on changes, lists decisions instead of choosing between conflicting figures, and checks its own edits in a separate pass.
- The budget rule runs after verification, on confirmed findings only, and groups them by evidenced cause instead of stopping the review.
- Unverifiable Tier 1 and 2 findings, and questions that could hide one, go to a new **Needs evidence** list instead of the must-fix list.
- `accepted.md` holds only Tier 4 style choices. Rejected factual findings are no longer saved there, so a figure judged right in one document is still checked in the next.
- Tier 2 now requires a changed conclusion, a misleading statement, or a broken client rule. Merely noticeable errors are Tier 3.
- No step runs scripts or code. Hand arithmetic is labeled as such, and large Tier 1 totals get a decision item asking for a spreadsheet check.
- Reviewers report the lines or pages they covered; the skill reports anything uncovered, scanned pages it could not read, and what spreadsheet-to-CSV conversion loses.
- The verifier must quote the text it checked to confirm a finding; otherwise the verdict is `unverifiable`. The chat reply may only restate what the findings files say.
- Set up can draft rubric examples from one past deliverable for the user to correct.

## review-triage 0.1.0

First release.

**New:**
- `review-triage` skill with set up, review, verify, and fix steps, a four-tier rubric written from a set-up interview, a known-and-accepted register that later reviews skip, a recurring-patterns count, and a 15-finding budget rule for Tier 1 and 2.
- `triage-verifier` agent, read-only (`Read, Grep, Glob`), that gets each finding's quote and location but not the reviewer's reasoning, and returns a verdict per finding ID. Findings without a verdict stay on their list marked "not verified".
- `standalone/review-triage/SKILL.md`, a single-file version with no agent dependency, for environments that cannot install plugins.
