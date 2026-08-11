---
name: write-like-an-amazonian
description: Use when the user wants writing reviewed, critiqued, or rewritten against Amazon writing principles — mentions "write like an Amazonian", "Amazon style", "slop detector", six-pager/PRD/brief/memo review, weasel words, or wants Google-Docs-style annotated feedback on a document.
---

# Write Like an Amazonian — Slop Detector

## Overview

Review or rewrite any document (PRD, brief, memo, presentation notes) against
Amazon's writing principles, producing a self-contained Tufte-style HTML page.
The canonical rulebook is `references/amazon-principles.md` — always read it
first; never review from memory.

## Mode selection

- Argument contains `reauthor` or `rewrite` → **Re-author mode**.
- Otherwise → **Detection & Template mode** (default).
- Input is a file path or pasted text. If neither is given, ask for it.

## Detection & Template mode

1. Read `references/amazon-principles.md`, then the document.
2. State the author's intent in one sentence (what decision/action this doc
   wants, from whom). If unstated, infer it and label it as inferred.
3. Sweep rule-by-rule through the rulebook (S30, ADJ, WW, SW, 4A, JARG, NARR,
   BLUF, DATA, CUST, CLEAR). Quote exact spans; never paraphrase a violation.
   For S30, count words — don't eyeball.
4. Fill `references/detection-template.html` (copy it; follow the instructions
   in its header comment; keep its CSS/JS unmodified). Original text is
   reproduced faithfully — flag, don't fix.
5. Write the reviewer summary in the bar-raiser stance defined in the rulebook:
   intent, where arguments fall short, what is concretely good, top 3 fixes
   ranked by impact on the reader's decision.
6. Save as `<docname>-amazon-review.html` next to the source (or in cwd for
   pasted text). Also print the reviewer summary in your reply.

## Re-author mode

1. Read `references/amazon-principles.md`, then the document.
2. Write the rewrite as **markdown first**, applying every rule. Preserve the
   author's meaning and facts. Deleting content is allowed — required — when
   it fails the so-what test (SW); log every deletion in the change notes.
3. **Never invent facts.** Where a claim needs a number, owner, date, or
   plan the original doesn't have, insert a bracketed placeholder:
   `[X% — add measured value]`, `[owner — name the person]`.
4. Fill `references/reauthor-template.html` (copy it; follow its header
   instructions): rendered rewrite in the article, identical markdown in the
   `#md-source` block, every unique placeholder listed once in the checklist
   (with all its locations), change notes keyed to rule IDs.
5. Save as `<docname>-amazon-rewrite.html` next to the source.
6. In your reply, summarize what changed (counts by rule ID) and list the
   placeholders the author must fill.

## Verify before finishing (both modes)

- Counts are real — check with grep/script, not by memory:
  - Detection: marks = cards = stated comment count.
  - Re-author: the same unique placeholders appear in the article, the
    checklist, and the markdown; every count you cite in the change notes
    ("removed N weasel words") is one you actually counted.
- File opens clean: no `{{` left, no external requests, template header
  comments removed.
- Naming: `<docname>` is the source filename without extension;
  `{{SOURCE_FILE}}` is the filename, not the full path.
- Render it (browser tool or screenshot) if available; otherwise say you
  verified structurally only.

## Common mistakes

| Mistake | Fix |
|---|---|
| Reviewing from memory of "Amazon style" | Read the rulebook file; tag every comment with a rule ID |
| Stated comment count drifts from actual | Count marks and cards with grep before writing the count |
| Rewrites that invent plausible metrics | Placeholders only; the checklist section exists for this |
| Hand-rolling new CSS/JS per run | Templates are proven; fill them, don't redesign them |
| Softening the summary into generic praise | Use the reviewer-stance probes; praise only concrete things |
