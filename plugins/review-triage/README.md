# review-triage

`review-triage` QA-checks a document, report, or dataset against your team's severity rubric, has a second reviewer try to refute each finding, and returns a short list of what to fix before delivery.

Each review produces five sections:

- **Fix before delivery**: confirmed blockers and major errors.
- **Needs evidence**: possible blockers that could not be confirmed or ruled out from the document alone, with what to check.
- **Fix if time allows**: real but minor errors.
- **Not fixing**: nits and rejected findings. Nits are saved as style choices so future reviews skip them.
- **Recurring patterns**: error types that repeat across reviews, worth fixing at the source.

If confirmed blockers and major errors exceed 15, the summary groups them by shared cause before listing individual items.

## Your data

The document you review is sent to Claude like anything else you put in a chat. Check your organization's policy before reviewing client or confidential material.

## Install

### Claude Code plugin (recommended)

```bash
claude plugin marketplace add DenamPavel/kms-plugins
claude plugin install review-triage@kms-plugins
```

Inside a Claude Code session (including the desktop app's Code tab), run `/plugin marketplace add DenamPavel/kms-plugins` and `/plugin install review-triage@kms-plugins`, then start a new session.

### Standalone skill (no plugins)

For chat apps with uploaded skills, locked-down machines, or other agent harnesses, download [`standalone/review-triage/SKILL.md`](https://raw.githubusercontent.com/DenamPavel/kms-plugins/main/plugins/review-triage/standalone/review-triage/SKILL.md):

- **Chat app with skills**: upload the file as a skill.
- **Claude Code without plugins**: copy the `review-triage` folder into `~/.claude/skills/`.
- **Other harnesses reading `~/.agents/skills/`**: copy the folder there.
- **Anything else**: paste the contents into project or system instructions.

## How it works

In the plugin, review, verification, and fix drafting run in separate read-only agents. The reviewer does not see your conversation, the verifier does not see the reviewer's reasoning, and none of the agents can edit your document. Long documents are split by section and reviewed in parallel, with an extra pass for cross-section contradictions. The standalone version runs the same checks in separate passes (start a new chat for **Verify**).

Neither version calls external services, runs scripts, or needs credentials. Arithmetic is done by hand, and large Tier 1 totals are flagged for a spreadsheet check.

## Who does what

- **Whoever sets quality standards** (a director, lead, or QA owner) runs set up once and owns the rubric. It records where the team draws the line between what must be fixed and what is acceptable risk for the cost.
- **Whoever does QA** runs reviews against that rubric without remaking the judgment calls.
- **Whoever owns schedule and budget** reads **Needs a decision** and **Changes in meaning** at the top of the fixes file: facts to look up, and corrections that change a commitment, such as a figure that now breaks a contractual cap.

## Usage

Ask in plain language:

1. **Set up** (once): *"Use review-triage to set up."* Answer a few questions (or share a past deliverable) to generate your four-tier rubric. Adjust anything in the wrong tier.
2. **Review**: *"Review this with review-triage"* and provide the file. If you already have findings from another review, pass those too and it will triage your list instead of starting over.
3. **Verify**: runs automatically in the plugin. In the standalone version, start a new chat, attach the document, rubric, and review, and ask to verify.
4. **Fix** (optional): *"Draft fixes for the must-fix list."* Produces exact before-and-after edits, knock-on updates for dependent figures, open decisions, and flagged meaning changes—all checked by the verifier. Review every edit before applying it.

If a `.docx` or `.pptx` file cannot be read directly, export it as PDF. For spreadsheets, export one CSV per sheet (note that formulas do not survive CSV export).

## Files

The plugin writes to `review-triage/` in your working directory (the standalone version writes there if it can, or outputs text to save and reattach):

| File | Contents |
|---|---|
| `review-triage/rubric.md` | Your four severity tiers with examples |
| `review-triage/accepted.md` | Accepted Tier 4 style choices skipped in future reviews |
| `review-triage/patterns.md` | Running counts of recurring error types across reviews |
| `review-triage/<document>-<date>.md` | Findings and verdicts for one review |
| `review-triage/<document>-<date>-fixes.md` | Proposed edits, knock-ons, and open decisions |
