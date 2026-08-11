# Amazon Writing Principles — Rulebook

Each rule has a stable ID. Use the ID as the tag on every comment/annotation so readers
can see which rule a flag belongs to. Rules W1–W6 come verbatim from the "Write Like an
Amazonian" whiteboards (published 2018). Rules A1–A5 are documented Amazon practice, with
sources cited — do not extend the rulebook beyond what is documented.

## Core rules (from the whiteboards)

### S30 — Use fewer than 30 words per sentence
Long sentences smuggle in multiple ideas and lose the reader. Split them.
Also compress wordy phrases:
- "Due to the fact that" → "because"
- "Totally lacked the ability to" → "could not"

Flag: any sentence ≥ 30 words. Count them — do not eyeball. Also flag wordy filler
phrases even in short sentences.

### ADJ — Replace adjectives and adverbs with data
Adjectives are imprecise and don't contribute to making a decision. Most Amazonians
react negatively to buzzwords and qualifications without data.
- "We made the performance much faster" → "We reduced server-side tp90 latency from 10 ms to 1 ms"
- "Sales increased significantly in Q4, due to use of holiday promotions" → "Unit sales increased by 40% in Q4 2011, compared to Q4 2010, because of holiday promotions"
- "This will make the endeavor extremely successful" → "This will increase output by 2.5%"

Flag: evaluative adjectives/adverbs attached to claims (fast, seamless, robust,
best-in-class, cutting-edge, world-class, significantly, dramatically, extremely,
truly, very). Descriptive adjectives that carry information ("red button",
"server-side latency") are fine.

### WW — Eliminate weasel words
Weasel words are vague and create the impression of meaning. Don't use them.
- "nearly all customers" → "87% of Prime members"
- "significantly better" → "+25 basis points (bps)"
- Known offenders: "would help the solution", "might bring clarity", "should result
  in benefits", "arguably the best", "probably", "likely", "potentially", "we believe",
  "the team feels", "hopefully", "substantially", "meaningful"

Flag: any hedge or quantifier that dodges a number or a commitment.

### SW — The "so what" test
Every paragraph must matter to the reader's decision. If a paragraph can be deleted
without changing what the reader decides or does, it fails.

Flag: paragraphs of throat-clearing, context nobody asked for, or self-congratulation.

### 4A — Answer questions with one of the four Amazon answers
1. Yes.
2. No.
3. A number.
4. I don't know (and will follow up when I do).

Flag: answers to direct questions that are none of the four — e.g. "we think it
mostly should", "probably not too much". Applies to FAQ/Open Questions sections and
to any rhetorical question the doc raises and then dodges.

### JARG — No unexplained jargon or acronyms
Jargon and acronyms exclude non-experts and newcomers. Always explain technical
terms, acronyms, and abbreviations the first time they appear:
"After we sign the Non-Disclosure Agreement (NDA)…"

Flag: every acronym or term of art not expanded/defined at first use. List each one.

## Extended rules (documented Amazon practice)

### NARR — Narrative prose over bullets
Structure arguments as narrative prose. Bullet points hide the connective reasoning
between claims. (Source: Bezos's 2004 S-Team email banning PowerPoint —
"well structured, narrative text"; Bryar & Carr, *Working Backwards*.)

Flag: argument-bearing content presented as disconnected bullets. Reference lists
(e.g. a list of acronym definitions, a data table) are fine, and FAQ/Open
Questions sections are exempt — they are reference structure by design.

### BLUF — Conclusion first
State the conclusion, recommendation, or ask up front; don't bury the lede. The
reader should know what you want from them by the end of the first paragraph.
(Source: *Working Backwards*; standard six-pager practice.)

Flag: docs where the ask/recommendation first appears mid-document or never.

### DATA — Claims carry numbers with baselines
A quantitative claim needs the metric, the number, the baseline, and the comparison
period: "increased 40% in Q4 2011 vs Q4 2010", not "increased recently".
(Source: whiteboard tip #2's subjective→objective examples; *Working Backwards* on
metrics reviews.)

Flag: trend claims with no number, numbers with no baseline, and percentages with no
denominator or period.

### CUST — Start from the customer
The doc must name the customer and the customer problem, and work backwards from
there. A doc that never says who is affected and how fails Amazon review regardless
of style. (Source: 1997 shareholder letter; the Working Backwards PR/FAQ process.)

Flag: problem statements framed only in company/internal terms with no named customer
impact. Tie-break: if a customer appears but stays generic ("nearly all
customers…") — that vagueness is usually already flagged as WW/DATA — raise the
missing concrete customer in the reviewer summary rather than as a CUST mark.

### CLEAR — Active voice, subject-verb-object, one idea per sentence
Prefer "We shipped X" over "X was shipped". Each sentence carries one idea.
(Source: *Working Backwards*' guidance on clear writing in six-pagers.)

Flag: passive constructions that hide the actor, and sentences stacking multiple
claims joined by "and/which/though".

## Reviewer stance (for the summary assessment)

Review as a skilled Amazon bar-raiser reading the doc against the author's intent.
First state the intent in one sentence (what decision or action is this doc trying to
produce, for whom). Then probe:

1. **Is the ask explicit?** Can the reader say yes/no to something concrete?
2. **Would each claim survive "how do you know?"** Every assertion needs data or a
   stated assumption. "We believe" is not evidence.
3. **Are the risks quantified or hand-waved?** "Some dependencies may not materialize"
   is a hand-wave; a date, an owner, and a fallback is a plan.
4. **Does it pass the so-what test end to end?** What would the reader delete?
5. **Whose problem is this?** If the customer never appears, say so.

Verdict style: direct, specific, non-cruel. Praise only what is concretely good
(a real number, a clear ask). Give the top 3 fixes ranked by impact on the reader's
decision, not by count of violations.
