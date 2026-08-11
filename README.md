# Write Like an Amazonian — Slop Detector

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that reviews or rewrites any document — PRD, brief, memo, presentation notes — against Amazon's "Write Like an Amazonian" writing principles. Output is a self-contained, Edward-Tufte-styled HTML page ([tufte-css](https://github.com/edwardtufte/tufte-css)) that works offline from `file://`.

## Two modes

**Detection & Template mode** (default) reproduces your text with Google-Docs-style margin comments. Each violating span is highlighted and paired with a comment card: rule ID, why it fails, and a concrete fix. A bar-raiser-style reviewer summary states your document's intent, where the arguments fall short, and the top 3 fixes ranked by impact.

```
/write-like-an-amazonian path/to/doc.md
```

**Re-author mode** rewrites the document per the principles and renders it with a **Copy as Markdown** button. It never invents data: where a claim needs a number, owner, or date the original lacks, it inserts a visible placeholder like `[X% — add measured value]` and lists every one in a "Data you need to fill in" checklist.

```
/write-like-an-amazonian reauthor path/to/doc.md
```

Sample outputs from the test fixture: [detection review](test-fixtures/sloppy-prd-amazon-review.html) · [rewrite](test-fixtures/sloppy-prd-amazon-rewrite.html) (download and open locally — GitHub previews don't run the page's JS).

## The principles

The core rulebook comes verbatim from the "Write Like an Amazonian" whiteboards:

| Rule | Meaning |
|------|---------|
| `S30` | Fewer than 30 words per sentence ("due to the fact that" → "because") |
| `ADJ` | Replace adjectives with data ("much faster" → "tp90 latency 10 ms → 1 ms") |
| `WW` | Eliminate weasel words ("nearly all customers" → "87% of Prime members") |
| `SW` | Every paragraph passes the "so what" test |
| `4A` | Answer questions with: yes, no, a number, or "I don't know (and will follow up)" |
| `JARG` | No unexplained jargon; expand acronyms on first use |

Extended with documented Amazon practice only (sources cited in the rulebook): narrative over bullets (`NARR`, Bezos's 2004 no-PowerPoint email), conclusion first (`BLUF`), numbers with baselines (`DATA`), working backwards from the customer (`CUST`, 1997 shareholder letter), and active voice (`CLEAR`) — from *Working Backwards* (Bryar & Carr).

### Source whiteboards

<p align="center">
  <img src="assets/tips-for-amazon-writers.png" alt="Tips for Amazon Writers: use less than 30 words per sentence, replace adjectives with data, eliminate weasel words, the so-what test, the four Amazon answers" width="500">
</p>
<p align="center">
  <img src="assets/amazon-writing-tip-2.png" alt="Amazon Writing Style Tip #2: be objective, avoid adjectives and adverbs, subjective vs objective examples" width="500">
</p>
<p align="center">
  <img src="assets/amazon-writing-tip-3.png" alt="Amazon Writing Style Tip #3: avoid jargon and acronyms, explain technical terms on first use, don't use weasel words" width="500">
</p>

## Install

```bash
git clone https://github.com/mohammedri/write-like-amazon-skill.git
ln -s "$(pwd)/write-like-amazon-skill/write-like-an-amazonian" ~/.claude/skills/write-like-an-amazonian
```

Then invoke `/write-like-an-amazonian` in any Claude Code session.

## Repo layout

```
write-like-an-amazonian/
  SKILL.md                          # workflow: mode parsing, review process, verification
  references/
    amazon-principles.md            # the rulebook: 11 rules with IDs, examples, sources
    detection-template.html         # annotated-review page (embedded Tufte CSS + comment rail)
    reauthor-template.html          # rewrite page (embedded Tufte CSS + copy button)
test-fixtures/
  sloppy-prd.md                     # deliberately awful PRD used to test the skill
  sloppy-prd-amazon-review.html     # sample detection output
  sloppy-prd-amazon-rewrite.html    # sample re-author output
assets/                             # the source whiteboard photos
```

## How it was built

With the TDD-for-documentation process from [superpowers](https://github.com/obra/superpowers): a baseline agent reviewed the sloppy PRD *without* the skill (documenting what it improvised or got wrong), the skill was written to close those gaps, then fresh agents ran both modes *with* the skill — script-verifying comment counts, placeholder consistency, and rendering — and their reported ambiguities were folded back into the rulebook and templates.
