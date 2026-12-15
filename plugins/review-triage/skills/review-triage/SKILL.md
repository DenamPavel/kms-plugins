---
name: review-triage
description: Use when a team needs to QA a document, report, dataset, or other deliverable before it goes out and cannot afford to fix every flaw - sets up a team-specific four-tier severity rubric, reviews with quoted evidence, sends findings to an independent verifier that tries to refute them, and returns a short must-fix list, a needs-evidence list, a fix-if-time list, and recurring patterns. Also use when an earlier review has produced hundreds of findings and the team needs to know which ones matter. Not for code review of a diff.
---

# Review triage

The team using this is behind schedule. A long list of undifferentiated findings makes that worse, because every item costs time to read and argue about. The job is to find the errors that matter, prove they are real, and keep the must-fix list as short as the facts allow.

The user may not be technical. Speak plainly, ask one or two questions at a time, and never make them choose between options they have no way to judge.

Do not run scripts or shell commands at any point in this workflow; read and reason only. Many users run this on locked-down machines. Arithmetic is done by hand, so label it that way, and for any Tier 1 figure that rests on adding up more than a handful of numbers, add a decision item asking someone to confirm the total in a spreadsheet or calculator.

## Files

Everything lives in a `review-triage/` folder in the current working folder. Tell the user the folder path the first time you write to it.

| File | Written by | Purpose |
|---|---|---|
| `rubric.md` | set up | The team's four tiers, with examples from their own work |
| `accepted.md` | verify | Style and wording items (Tier 4) the team has chosen not to fix. Review skips matches |
| `patterns.md` | verify | Running count of recurring error types across reviews |
| `<document-name>-<date>.md` | review, then verify | Findings and verdicts for one document |

If `rubric.md` does not exist when the user asks for a review, run set up first and say why.

## Reading the document

Read the file the user points to. PDFs, text, Markdown, and CSV can be read directly. If the file is `.docx` or `.pptx` and you cannot read it, ask the user to save it as PDF. For a spreadsheet you cannot read, ask for one CSV per sheet, and tell them that formulas do not survive the conversion, so a wrong formula will only show up as a wrong number.

Before reviewing, check what you can actually read: page or line count, and whether any pages are scanned images with no readable text. Tell the user what was excluded. Do not guess at content you could not read, and do not present a review of part of a document as a review of all of it.

## Set up

Interview the user, one or two questions at a time:

1. What does the team produce, and who receives it?
2. What does the client, auditor, or accrediting body check before accepting it? What has been rejected or sent back before, and why?
3. Which mistakes cost money, standing, or accreditation, and which are embarrassing but harmless?
4. Which house-style or template rules are required, as opposed to preferred?
5. Where does the team deliberately accept risk to keep costs down? What do you choose not to polish because reviewers have accepted it before? This sets the line between Tier 2 and Tier 3; without it the rubric leans cautious and the must-fix list grows.

If the user can share one representative past deliverable, read it and draft the examples from it, then ask them to correct the draft. That is faster for them than answering from memory.

Then write `rubric.md` with these four tiers, each with two or three concrete examples drawn from the answers:

- **Tier 1, blocker.** Causes rejection, a compliance or accreditation problem, a wrong number or fact someone will act on, or a missing required element.
- **Tier 2, major.** A real error that changes a conclusion, misleads the reader, or breaks a rule the client requires. An error that is merely noticeable is Tier 3.
- **Tier 3, minor.** A real error that does not change meaning or outcome.
- **Tier 4, nit.** Style, wording preference, or correct-as-written but improvable.

Show the rubric to the user and ask whether anything is in the wrong tier before saving it. Create empty `accepted.md` and `patterns.md` alongside it.

## Review

Dispatch `review-triage:triage-reviewer` agents. Each gets only the document path, the paths to `rubric.md` and `accepted.md`, its scope, and an ID prefix. Do not pass on anything from the conversation: what the user said about deadlines, which sections they trust, or what they hope the review finds. The reviewer's value is that it judges the text without that framing.

Choose the split by length. Check the page or line count first; do not read the whole document yourself.

- **Short** (about 30 pages or 1,500 lines or fewer): one reviewer, scope whole document, prefix `A`.
- **Longer**: split along the document's own sections into two to six parts of similar size. One reviewer per part (prefixes `A`, `B`, ...), all dispatched at once, plus one more with scope **consistency** and prefix `X`. Section reviewers cannot see contradictions between sections; the consistency reviewer covers them.

If a reviewer returns `UNREADABLE`, tell the user and stop; see Reading the document.

Merge the results:

- Where two reviewers report the same problem, keep one finding and list every location.
- Renumber as R1, R2, ... and keep the original IDs in brackets so the trail is clear.
- Collect every Questions list under one **Questions to check** heading.
- Add up the skipped counts.
- If an agent returned nothing, say which part of the document went unreviewed. Do not present a partial review as complete.

If the agent tool is unavailable, review the document yourself using the rules in `../../agents/triage-reviewer.md` (relative to this skill's folder), and tell the user the review was not independent of this conversation.

Each reviewer reports the lines or pages it covered. If any part of the document is not covered by some reviewer, say so in the findings file and in your reply.

Write the findings file. Start it with one line of counts per tier.

## Triaging an existing list

If the user already has findings from an earlier review (a pasted list, a report, comments), do not review from scratch. For each item, find and quote the text it refers to in the document, and assign a tier from the rubric. Items you cannot tie to quotable text go under **Questions to check**. Group duplicates. Then continue with Verify as usual.

## Verify

Dispatch the `review-triage:triage-verifier` agent. Give it only:

- the path to the document
- the path to `rubric.md`
- each finding's ID, tier, location, quote, and problem sentence

Do not give it the "why this tier" sentences or any of your own reasoning. Its value is that it has not been persuaded by the reviewer.

If the agent tool is unavailable, do the verification yourself in a clearly separate pass: reread each quoted location in the document and try to prove the finding wrong before accepting it. Tell the user the verification was not independent.

When verdicts come back, check that every finding ID has one. **A finding with no verdict, or with verdict `unverifiable`, is not dropped.** Tier 1 and 2 go under **Needs evidence** (below) with the reason; Tier 3 and 4 go on their usual lists marked "not verified". Say how many there were.

Append to the findings file, in this order:

Route re-tiered findings by their new tier everywhere below.

1. **Fix before delivery**: confirmed or re-tiered Tier 1 and 2, most severe first. Location, quote, problem, one line each.
2. **Needs evidence**: unverified Tier 1 and 2 findings, and any question whose answer could reveal a Tier 1 or 2 error. Say exactly what someone has to check.
3. **Fix if time allows**: Tier 3.
4. **Not fixing**: Tier 4 findings, and rejected findings with the verifier's reason, one line each.
5. **Recurring patterns**: any error type that appears three or more times, with a one-sentence guess at the process cause (a template problem, a step people skip, a figure computed by hand). These are worth fixing once at the source.

Then append the Tier 4 items to `accepted.md` as general style choices ("'utilize' is acceptable"), not as document-specific facts. Never add a rejected factual finding to `accepted.md`: a figure that was right in one document can be wrong in the next. Update the counts in `patterns.md`. When a pattern has appeared in three or more documents, say so to the user: that is the strongest signal of where a process fix would save the most time.

`patterns.md` is one table. Before adding a row, reuse an existing label if the error type matches, so counts accumulate across documents:

| Error type | Documents | Total findings | Likely cause |
|---|---|---|---|

**Budget rule.** If confirmed Tier 1 and 2 findings exceed 15, do not lead with the list. Group them by cause, using only causes the evidence shows (the same wrong figure repeated, one stale source table, one template section). Lead with the groups, largest first, and what fixing each at the source would clear. Keep the full list in the file. If the findings share no evident cause, say so rather than inventing one.

Give the user the Fix-before-delivery list (or the groups) and the Needs-evidence list in your reply. Point to the file for the rest. Your reply restates only what the files say: no new claims, and keep any uncertainty the files record.

## Fix

Only when asked. Fixes go through two agents, and neither can edit the document.

1. Dispatch `review-triage:triage-fixer` with the document path, the rubric path, and the verified Fix-before-delivery list (ID, tier, location, quote, problem). It returns exact edits (`F` lines), knock-on edits other places need because a value changed (`K` lines), facts someone must look up (`NEEDS`), and claims whose meaning changes (`MEANING`).
2. Dispatch `review-triage:triage-verifier` with the document path, the rubric path, and the `F` and `K` lines. It checks each edit and reports any dependent place the fixer missed (`MISSED`).
3. Write `<document-name>-<date>-fixes.md` with, in this order:
   - **Needs a decision**: every `NEEDS` item. These come first because nothing else can be finished until someone answers them.
   - **Changes in meaning**: every `MEANING` item, such as a figure that moves outside a contractual limit. Say these to the user in your reply as well.
   - **Edits ready to apply**: each `F` with its `K` lines under it that the verifier marked ok and that depends on no open decision.
   - **Edits waiting on a decision**: any edit, or branch of alternative edits, that depends on a `NEEDS` item. Mark each with the decision it waits on, even if the verifier marked it ok.
   - **Edits marked wrong**: with the verifier's correction.
   - **Missed knock-ons**: every `MISSED` line, as an edit if you can draft one.
4. Check that every finding ID appears in an `F` or `NEEDS` line, and every edit ID got a verifier verdict. List any that did not.

If the agent tool is unavailable, do the same steps yourself, searching the document for every changed value, and say the check was not independent.

Do not edit the document unless the user asks you to apply the edits. A person reads every edit before it goes in. If they ask, apply only edits ready to apply. Apply a waiting edit only after the user has answered its decision and named the branch. List what you skipped.
