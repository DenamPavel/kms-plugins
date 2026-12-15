---
name: review-triage
description: Use when a team needs to QA a document, report, dataset, or other deliverable before it goes out and cannot afford to fix every flaw - sets up a team-specific four-tier severity rubric, reviews with quoted evidence, sends findings to an independent verifier that tries to refute them, and returns a short must-fix list, a fix-if-time list, a known-and-accepted register, and recurring patterns. Also use when a review has produced hundreds of findings and the team needs to know which ones matter. Not for code review of a diff.
---

# Review triage

The team using this is behind schedule. A long list of undifferentiated findings makes that worse, because every item costs time to read and argue about. The job is to find the errors that matter, prove they are real, and keep the must-fix list as short as the facts allow.

The user may not be technical. Speak plainly, ask one or two questions at a time, and never make them choose between options they have no way to judge.

## Files

Everything lives in a `review-triage/` folder in the current working folder. Tell the user the folder path the first time you write to it.

| File | Written by | Purpose |
|---|---|---|
| `rubric.md` | set up | The team's four tiers, with examples from their own work |
| `accepted.md` | verify | Items judged not worth fixing. Review skips anything already here |
| `patterns.md` | verify | Running count of recurring error types across reviews |
| `<document-name>-<date>.md` | review, then verify | Findings and verdicts for one document |

If `rubric.md` does not exist when the user asks for a review, run set up first and say why.

## Reading the document

Read the file the user points to. PDFs, text, Markdown, and CSV can be read directly. If the file is `.docx`, `.xlsx`, or `.pptx` and you cannot read it, ask the user to save it as PDF (or CSV for a spreadsheet) and give you that instead. Do not guess at content you could not read.

## Set up

Interview the user, one or two questions at a time:

1. What does the team produce, and who receives it?
2. What does the client, auditor, or accrediting body check before accepting it? What has been rejected or sent back before, and why?
3. Which mistakes cost money, standing, or accreditation, and which are embarrassing but harmless?
4. Which house-style or template rules are required, as opposed to preferred?

Then write `rubric.md` with these four tiers, each with two or three concrete examples drawn from the answers:

- **Tier 1, blocker.** Causes rejection, a compliance or accreditation problem, a wrong number or fact someone will act on, or a missing required element.
- **Tier 2, major.** A real error a client reviewer would likely catch, or one that changes a conclusion or misleads the reader.
- **Tier 3, minor.** A real error that does not change meaning or outcome.
- **Tier 4, nit.** Style, wording preference, or correct-as-written but improvable.

Show the rubric to the user and ask whether anything is in the wrong tier before saving it. Create empty `accepted.md` and `patterns.md` alongside it.

## Review

Read `rubric.md` and `accepted.md`, then the document. For each finding record:

- **ID** (R1, R2, ...)
- **Tier** (1 to 4)
- **Location** (page, section, table, cell, or line)
- **Quote**: the exact problem text, short
- **Problem**: one sentence
- **Why this tier**: one sentence

Rules:

- A finding needs text you can quote. Suspicions without evidence go in a separate **Questions to check** list, never in the findings.
- If unsure between two tiers, choose the lower one.
- Group identical issues: "Date format inconsistent in 40 places, e.g. p.3, p.7, p.12" is one finding.
- Skip anything that matches an entry in `accepted.md`. Count how many you skipped.

Write the findings file. Start it with one line of counts per tier.

**Budget rule.** If Tier 1 and Tier 2 together exceed 15, stop here. Tell the user the document most likely has a structural problem (wrong template, wrong source data, a skipped step) and that line-by-line fixing will not be the fastest route. Name the most likely structural cause and what points to it. Ask whether to verify anyway.

## Verify

Dispatch the `review-triage:triage-verifier` agent. Give it only:

- the path to the document
- the path to `rubric.md`
- each finding's ID, tier, location, quote, and problem sentence

Do not give it the "why this tier" sentences or any of your own reasoning. Its value is that it has not been persuaded by the reviewer.

If the agent tool is unavailable, do the verification yourself in a clearly separate pass: reread each quoted location in the document and try to prove the finding wrong before accepting it. Tell the user the verification was not independent.

When verdicts come back, check that every finding ID has one. **A finding with no verdict is not dropped.** Tier 1 and 2 findings without a verdict go on the must-fix list marked "not verified"; Tier 3 and 4 go on their usual lists marked the same way. Say how many came back without a verdict.

Append to the findings file, in this order:

1. **Fix before delivery**: confirmed Tier 1 and 2, most severe first. Location, quote, problem, one line each.
2. **Fix if time allows**: Tier 3.
3. **Known and accepted**: Tier 4 and rejected findings, one line each.
4. **Recurring patterns**: any error type that appears three or more times, with a one-sentence guess at the process cause (a template problem, a step people skip, a figure computed by hand). These are worth fixing once at the source.

Then append the Known and accepted items to `accepted.md` and update the counts in `patterns.md`. When a pattern has appeared in three or more documents, say so to the user: that is the strongest signal of where a process fix would save the most time.

Give the user the Fix-before-delivery list in your reply. Point to the file for the rest.

## Fix

Only when asked. Using the document and the verified Fix-before-delivery list, draft exact edits: original text, replacement text, and the finding ID it resolves. Touch nothing else. Do not rewrite for style. If a fix needs information you do not have (a correct figure, a citation), say what is needed instead of inventing it.

Do not edit the document itself unless the user asks you to apply the edits. A person reads every edit before it goes in.
