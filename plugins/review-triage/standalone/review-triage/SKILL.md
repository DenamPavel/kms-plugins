---
name: review-triage
description: Use when a team needs to QA a document, report, dataset, or other deliverable before it goes out and cannot afford to fix every flaw - sets up a team-specific four-tier severity rubric, reviews with quoted evidence, checks each finding in a separate refutation pass, and returns a short must-fix list, a needs-evidence list, a fix-if-time list, and recurring patterns. Also use when an earlier review has produced hundreds of findings and the team needs to know which ones matter. Not for code review of a diff.
---

# Review triage (standalone)

This is the single-file version of the review-triage plugin, for places that cannot install plugins: a chat app with uploaded skills, a locked-down work machine, or another agent harness. It needs no other files, agents, or tools beyond reading the document.

The team using this is behind schedule. A long list of undifferentiated findings makes that worse, because every item costs time to read and argue about. The job is to find the errors that matter, prove they are real, and keep the must-fix list as short as the facts allow.

The user may not be technical. Speak plainly, ask one or two questions at a time, and never make them choose between options they have no way to judge.

Do not run scripts or code; read and reason only. Arithmetic is done by hand, so label it that way, and for any Tier 1 figure that rests on adding up more than a handful of numbers, ask someone to confirm it in a spreadsheet or calculator.

The user drives it with four requests: **set up**, **review**, **verify**, **fix**.

## Keeping state

The method relies on three records that persist between reviews: the **rubric**, the **accepted list** (style and wording choices the team has decided to keep, so they are not raised again; never factual findings), and the **patterns list** (recurring error types).

- If you can write files, keep them as `rubric.md`, `accepted.md`, and `patterns.md` in a `review-triage/` folder in the working folder, and tell the user where.
- If you cannot write files, give each record to the user as a block of text at the end of the step that changes it, and tell them to save it and attach it next time (in a chat app, adding it to the project's files works).

If there is no rubric when the user asks for a review, run set up first and say why.

## Reading the document

Read the file the user provides. If it is a format you cannot read, ask for PDF, or one CSV per sheet for a spreadsheet (formulas do not survive that, so a wrong formula will only show up as a wrong number). Check what you can actually read, including scanned pages with no readable text, and tell the user what was excluded. Do not guess at content you could not read.

## Set up

Interview the user, one or two questions at a time:

1. What does the team produce, and who receives it?
2. What does the client, auditor, or accrediting body check before accepting it? What has been rejected or sent back before, and why?
3. Which mistakes cost money, standing, or accreditation, and which are embarrassing but harmless?
4. Which house-style or template rules are required, as opposed to preferred?
5. Where does the team deliberately accept risk to keep costs down? What do you choose not to polish because reviewers have accepted it before? This sets the line between Tier 2 and Tier 3; without it the rubric leans cautious and the must-fix list grows.

If the user can share one representative past deliverable, draft the examples from it and ask them to correct the draft.

Then write the rubric with these four tiers, each with two or three concrete examples drawn from the answers:

- **Tier 1, blocker.** Causes rejection, a compliance or accreditation problem, a wrong number or fact someone will act on, or a missing required element.
- **Tier 2, major.** A real error that changes a conclusion, misleads the reader, or breaks a rule the client requires. An error that is merely noticeable is Tier 3.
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

## Triaging an existing list

If the user already has findings from an earlier review (a pasted list, a report, comments), do not review from scratch. For each item, find and quote the text it refers to in the document, and assign a tier from the rubric. Items you cannot tie to quotable text go under **Questions to check**. Group duplicates. Then continue with Verify as usual.

## Verify

Verification is only worth something if it is independent of the review. The best option is a fresh conversation: tell the user to start a new chat, attach the document, the rubric, and the review, and ask for **verify**. If they would rather continue here, do it, but say plainly that a check in the same conversation is weaker.

Either way, treat the review as someone else's work. Ignore the "why this tier" sentences. For each finding:

1. Find the quoted text at the stated location. If it is not there, or says something different, reject the finding.
2. Read enough context to judge it. Many apparent errors are explained a paragraph away.
3. Decide whether it is actually an error. Consistency, the rubric's required rules, and plain correctness count. Style preferences do not.
4. Check the tier against the rubric. Re-tier if needed.

Mark each finding **confirmed**, **re-tiered** (with new tier), **rejected**, or **unverifiable** (with the reason). Never confirm or re-tier a finding without quoting the text you checked; if you cannot quote it, it is unverifiable. Every finding gets a verdict; none is silently dropped.

Then output, in this order:

Route re-tiered findings by their new tier everywhere below.

1. **Fix before delivery**: confirmed or re-tiered Tier 1 and 2, most severe first. Location, quote, problem, one line each.
2. **Needs evidence**: unverifiable Tier 1 and 2 findings, and any question whose answer could reveal a Tier 1 or 2 error. Say exactly what someone has to check.
3. **Fix if time allows**: Tier 3.
4. **Not fixing**: Tier 4 findings, and rejected findings with the reason, one line each.
5. **Recurring patterns**: any error type that appears three or more times, with a one-sentence guess at the process cause (a template problem, a step people skip, a figure computed by hand). These are worth fixing once at the source.

**Budget rule.** If confirmed Tier 1 and 2 findings exceed 15, lead with groups by cause, using only causes the evidence shows (the same wrong figure repeated, one stale source table), largest first, and keep the full list below. If they share no evident cause, say so.

Add the Tier 4 items to the accepted list as general style choices, never rejected factual findings, and update the patterns list (see Keeping state). When a pattern has appeared in three or more documents, say so: that is the strongest signal of where a process fix would save the most time.

The patterns list is one table. Before adding a row, reuse an existing label if the error type matches, so counts accumulate across documents:

| Error type | Documents | Total findings | Likely cause |
|---|---|---|---|

## Fix

Only when asked. Using the document and the verified Fix-before-delivery list, draft exact edits: original text, replacement text, and the finding ID it resolves. Touch nothing else. Do not rewrite for style. If a fix needs information you do not have (a correct figure, a citation), say what is needed instead of inventing it.

A fix that changes a number, date, name, or count can leave other text stale. For each such edit, search the whole document for the old value and anything computed from it (totals, rates, averages, per-unit figures, summary sentences, "above/below target" claims) and draft those edits too, with the arithmetic. If a dependent claim changes meaning, such as a figure moving outside a contractual limit, say so before anything else.

If the right fix depends on a fact the document does not contain (which of two conflicting figures is correct), do not choose. List it as a decision, and give the edit for each answer.

Then check your own edits in a separate pass, as if someone else wrote them: confirm each original text exists, redo the arithmetic, look for any new error the edit introduces, and search again for dependent places you missed. Say that this check was not independent. Group the output as: decisions needed, changes in meaning, edits ready to apply, edits waiting on a decision.

A person reads every edit before it goes in.
