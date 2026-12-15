# review-triage

`review-triage` sorts the errors in a document by how much they matter, has a second reviewer try to prove each one wrong, and gives you a short list of what to fix before it goes out. It is for teams that are behind schedule and are being shown more errors than they have time to fix.

Each review ends with four lists:

- **Fix before delivery**: blockers and major errors that survived the second reviewer.
- **Fix if time allows**: real but minor errors.
- **Needs evidence**: possible blockers the reviewers could not confirm or rule out from the document alone, with what someone has to check.
- **Not fixing**: nits and rejected findings. Nits are saved as style choices so the next review does not raise them again.
- **Recurring patterns**: error types that keep coming back, which are cheaper to fix once at the source.

If a document has more than 15 confirmed blockers and major errors, the summary groups them by shared cause, so you see the few source problems behind them before the full list.

## Two ways to use it

| You have | Use |
|---|---|
| Claude Code (terminal, or the Code tab in the Claude desktop app) and can install plugins | The plugin |
| A chat app that accepts uploaded skills, a machine where plugin installs are blocked, or another agent harness | `standalone/review-triage/SKILL.md` |

In the plugin, the review, the verification, and the fixes each run in a separate agent. The reviewer never sees your conversation, the verifier never sees the reviewer's reasoning, and neither the reviewer nor the fixer can edit your document. Long documents are reviewed section by section in parallel, with one extra pass for numbers and dates that disagree between sections. The standalone file does the same checks in separate passes, and works best if you start a new chat for the verify step.

Neither version calls outside services, runs scripts or code, or needs credentials. Arithmetic is checked by hand, and the review asks you to confirm any large Tier 1 total in a spreadsheet. Both only read the document you give them, and the plugin writes its records to a `review-triage/` folder in your working folder.

### Install the plugin

```bash
claude plugin marketplace add DenamPavel/kms-plugins
claude plugin install review-triage@kms-plugins
```

Inside a Claude Code session, including the Code tab of the desktop app, the same commands work as `/plugin marketplace add DenamPavel/kms-plugins` and `/plugin install review-triage@kms-plugins`. Then start a new session.

### Use the standalone file

Download [`standalone/review-triage/SKILL.md`](https://raw.githubusercontent.com/DenamPavel/kms-plugins/main/plugins/review-triage/standalone/review-triage/SKILL.md). Where to put it depends on the tool:

- **A chat app with skills support**: upload it as a skill, following that app's instructions.
- **Claude Code without plugins**: copy the `review-triage` folder into `~/.claude/skills/`.
- **An agent harness that reads `~/.agents/skills/`**: copy the folder there.
- **Anything else**: paste the file's contents into the project or system instructions.

## Using it

Ask in plain words. The four steps are:

1. **Set up** (once): "Use review-triage to set up." Claude asks about your work, what has been rejected before, and which mistakes are costly, then writes a rubric with examples from your own work. Check it and correct anything in the wrong tier.
2. **Review**: "Review this with review-triage" and attach or name the file. If you already have a list of findings from another review, give it that too, and it will triage your list instead of starting over.
3. **Verify**: in the plugin this runs straight after review. In the standalone version, start a new chat, attach the document, rubric, and review, and ask to verify.
4. **Fix** (optional): "Draft fixes for the must-fix list." You get exact before-and-after edits, plus the other places each change affects, such as a rate that depends on a corrected total. Anything that needs a fact looked up is listed first, and any change that alters a conclusion (a figure moving outside a contractual limit) is called out. The verifier checks every edit. Read each one before it goes in.

If the document is a Word, Excel, or PowerPoint file that Claude cannot read, save it as PDF (or CSV for a spreadsheet) and give it that.

## Files it keeps

| File | What it holds |
|---|---|
| `review-triage/rubric.md` | Your four tiers with examples |
| `review-triage/accepted.md` | Items judged not worth fixing |
| `review-triage/patterns.md` | Recurring error types across reviews |
| `review-triage/<document>-<date>.md` | Findings and verdicts for one review |
| `review-triage/<document>-<date>-fixes.md` | Proposed edits, knock-ons, and decisions needed |

The standalone version keeps the same records as files if it can write them, and otherwise hands them to you as text to save and attach next time.
