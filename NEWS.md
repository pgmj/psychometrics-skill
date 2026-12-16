# psychometrics-review news

Versions are numbered major.minor.patch. A major version reverses a
recommendation or changes the review framework or output structure. A minor
version adds guidance, sections or references. A patch fixes wording or
citations without changing the advice. Each entry says whether a review made
with the previous version could now read differently.

## 0.6.0 (2026-12-16)

- New subsection "The manuscript's own decision rules" under cross-cutting
  concern 2. A review no longer argues within a fixed cutoff, whether the
  authors' or a conventional one: no tallies of items that "misfit by your
  own criterion", no fit verdicts from fixed ranges, and no replacement fixed
  values. Statistics are reported as values, and the request for
  simulation-based cutoffs comes first. A contradiction between the authors'
  rule and their conclusion is raised once, as a reporting problem, with the
  rule explicitly not endorsed.
- "What counts as evidence": a fail under a fixed rule is no more evidence
  of misfit than a pass is evidence of fit.
- The cutoff concern now comes before the sample size concern in all three
  templates, and before the criterion-by-criterion points in any report,
  including one laid out after an earlier report supplied by the user.
- DIF: the anchor question now opens the DIF section, as the question to
  settle before reading any item-level result. New caveat on which tests
  need an anchor: a global likelihood ratio test (Andersen) does not, every
  item-level test does, including Mantel-Haenszel, whose total-score
  matching is an implicit all-items anchor. "What counts as evidence" now
  excludes item-level DIF results with an unstated, all-other or centred
  anchor when DIF may be unbalanced. New references: Andersen (1973),
  Holland and Thayer (1986).
- Earlier reviews: may have counted items failing the authors' own fixed
  criteria as misfit, or led with that count instead of the request for
  simulation-based cutoffs. They may also have read item-level DIF results
  without first asking how the groups were linked, or treated
  Mantel-Haenszel results as anchor-free.

## 0.5.0 (2026-12-04)

- New section "What counts as evidence" in the evaluation framework, for all
  three modes. Only results that could have gone against a claim with a
  known or justified error rate count as support. Fit judged against fixed
  cutoffs, exploratory analyses of the data a model was then fitted to, and
  checks with no stated criterion do not, and a criterion supported only by
  these is untested.
- Appraisal: the bottom-line verdict is "supported" or "not supported by the
  reported evidence", and cannot be more favourable than the most severe
  issue ranked against the claim. "Supported with caveats" is removed from
  the template.
- Self-review: a criterion whose only evidence does not count is a must fix,
  and the verdict is "not ready to submit" while any must fix remains.
- Referee report: if a main claim does not stand on the reported evidence,
  the recommendation is at least major revision. Results that do not count
  as evidence are not listed as strengths.
- Earlier reviews: may have given more favourable verdicts, ranks or
  recommendations than their own issues allowed, or counted fixed-cutoff fit
  or an exploratory component pattern as support.

## 0.4.0 (2026-12-04)

- New guidance on item-level analyses of ordinal items outside the CFA
  ("Methodological hygiene"). Item means and SDs, Cohen's d per item, PCA or
  EFA on Pearson correlations and omega from a linear factor model all treat
  the category codes as equally spaced. Ask for category distributions,
  ordinal models or ordinal effect sizes, and polychoric or ordinal IRT
  analyses.
- Reliability (point 5): Pearson-based alpha refers to the observed sum score
  and is not wrong for that reason. Ordinal alpha is not a correction. For
  ordinal items, ask for an ordinal-model reliability of the observed sum
  score, with `semTools::compRelSEM()` as the software route.
- DIF: comparing item means between samples or language versions is not a
  DIF test.
- Three references added to `references/refs.bib`.
- Version number added to the SKILL.md header, a version line added to the
  templates, and this file started.
- Earlier reviews: may have accepted item-level mean comparisons as evidence
  of equivalence, or left linear-model omega for ordinal items unremarked.

## 0.3.0 (2026-11-23)

- New section "Software and default settings": item estimation, person
  estimation and item fit per program, each with the version and source
  checked, and an instruction never to state a program's defaults from
  memory.
- Item fit: the criticism now targets fixed cutoffs, whichever statistic they
  are applied to, not unconditional fit as such. Conditional fit also needs
  simulation-based cutoffs.
- Earlier reviews: may have criticized unconditional item fit that was judged
  against simulation-based cutoffs, or accepted conditional fit judged
  against fixed ranges.

## 0.2.0 (2026-11-17)

- Templates reduced to skeletons (headings, the question each section
  answers, a pointer to SKILL.md). All guidance and citations live in
  SKILL.md only.
- Appraisal: definitions for the three issue ranks, the reader's intended use
  is asked for or taken from the paper, the judgement of the evidence is kept
  apart from a judgement of the authors, and each open issue states the
  analysis that would settle it.
- Self-review: definitions for the three issue ranks. A criterion with no
  reported test is a must fix.
- Earlier reviews: no change in substance.

## 0.1.0 (2026-11-17)

- First release: SKILL.md with three modes (self-review, appraisal, referee
  report), the four measurement criteria, the cross-cutting concerns of
  sample size and cutoffs, CFA and invariance fit, and many-facet Rasch
  designs. Three Quarto templates, a reference library and an APA citation
  style.
