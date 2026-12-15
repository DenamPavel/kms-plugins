---
name: review-triage
description: Use when a team needs to QA a document, report, dataset, or other deliverable before it goes out and cannot afford to fix every flaw - sets up a team-specific four-tier severity rubric, reviews with quoted evidence, checks each finding in a separate refutation pass, and returns a short must-fix list, a fix-if-time list, a known-and-accepted register, and recurring patterns. Also use when a review has produced hundreds of findings and the team needs to know which ones matter. Not for code review of a diff.
---

# Review triage (standalone)

This is the single-file version of the review-triage plugin, for places that cannot install plugins: a chat app with uploaded skills, a locked-down work machine, or another agent harness. It needs no other files, agents, or tools beyond reading the document.

The team using this is behind schedule. A long list of undifferentiated findings makes that worse, because every item costs time to read and argue about. The job is to find the errors that matter, prove they are real, and keep the must-fix list as short as the facts allow.

The user may not be technical. Speak plainly, ask one or two questions at a time, and never make them choose between options they have no way to judge.

The user drives it with four requests: **set up**, **review**, **verify**, **fix**.

## Keeping state

The method relies on three records that persist between reviews: the **rubric**, the **accepted list** (items judged not worth fixing, so they are not raised again), and the **patterns list** (recurring error types).

- If you can write files, keep them as `rubric.md`, `accepted.md`, and `patterns.md` in a `review-triage/` folder in the working folder, and tell the user where.
- If you cannot write files, give each record to the user as a block of text at the end of the step that changes it, and tell them to save it and attach it next time (in a chat app, adding it to the project's files works).

If there is no rubric when the user asks for a review, run set up first and say why.

## Reading the document

Read the file the user provides. If it is a format you cannot read, ask for PDF (or CSV for a spreadsheet). Do not guess at content you could not read.

## Set up

Interview the user, one or two questions at a time:

1. What does the team produce, and who receives it?
2. What does the client, auditor, or accrediting body check before accepting it? What has been rejected or sent back before, and why?
3. Which mistakes cost money, standing, or accreditation, and which are embarrassing but harmless?
4. Which house-style or template rules are required, as opposed to preferred?

Then write the rubric with these four tiers, each with two or three concrete examples drawn from the answers:

- **Tier 1, blocker.** Causes rejection, a compliance or accreditation problem, a wrong number or fact someone will act on, or a missing required element.
- **Tier 2, major.** A real error a client reviewer would likely catch, or one that changes a conclusion or misleads the reader.
- **Tier 3, minor.** A real error that does not change meaning or outcome.
- **Tier 4, nit.** Style, wording preference, or correct-as-written but improvable.

Show it to the user and ask whether anything is in the wrong tier before saving it.

## Review

Using the rubric and the accepted list, read the document. For each finding record:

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
- Skip anything that matches the accepted list. Count how many you skipped.

Start the output with one line of counts per tier.

**Budget rule.** If Tier 1 and Tier 2 together exceed 15, stop here. Tell the user the document most likely has a structural problem (wrong template, wrong source data, a skipped step) and that line-by-line fixing will not be the fastest route. Name the most likely structural cause and what points to it. Ask whether to verify anyway.

## Verify

Verification is only worth something if it is independent of the review. The best option is a fresh conversation: tell the user to start a new chat, attach the document, the rubric, and the review, and ask for **verify**. If they would rather continue here, do it, but say plainly that a check in the same conversation is weaker.

Either way, treat the review as someone else's work. Ignore the "why this tier" sentences. For each finding:

1. Find the quoted text at the stated location. If it is not there, or says something different, reject the finding.
2. Read enough context to judge it. Many apparent errors are explained a paragraph away.
3. Decide whether it is actually an error. Consistency, the rubric's required rules, and plain correctness count. Style preferences do not.
4. Check the tier against the rubric. Re-tier if needed.

Mark each finding **confirmed**, **re-tiered** (with new tier), **rejected**, or **unverifiable** (with the reason). Every finding gets a verdict; none is silently dropped. Unverifiable Tier 1 and 2 findings stay on the must-fix list, marked "not verified".

Then output, in this order:

1. **Fix before delivery**: confirmed Tier 1 and 2, most severe first. Location, quote, problem, one line each.
2. **Fix if time allows**: Tier 3.
3. **Known and accepted**: Tier 4 and rejected findings, one line each.
4. **Recurring patterns**: any error type that appears three or more times, with a one-sentence guess at the process cause (a template problem, a step people skip, a figure computed by hand). These are worth fixing once at the source.

Add the Known and accepted items to the accepted list and update the patterns list (see Keeping state). When a pattern has appeared in three or more documents, say so: that is the strongest signal of where a process fix would save the most time.

## Fix

Only when asked. Using the document and the verified Fix-before-delivery list, draft exact edits: original text, replacement text, and the finding ID it resolves. Touch nothing else. Do not rewrite for style. If a fix needs information you do not have (a correct figure, a citation), say what is needed instead of inventing it.

A person reads every edit before it goes in.
