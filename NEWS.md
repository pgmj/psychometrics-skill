# psychometrics-review news

Versions are numbered major.minor.patch. A major version reverses a
recommendation or changes the review framework or output structure. A minor
version adds guidance, sections or references. A patch fixes wording or
citations without changing the advice. Each entry says whether a review made
with the previous version could now read differently.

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
