# Psychometrics review skill

Instructions, templates and a reference library that let an AI assistant review
a psychometric validation analysis the way a methodologically demanding journal
reviewer would. It covers Rasch, IRT, confirmatory factor analysis and
many-facet Rasch models of questionnaires, patient-reported outcome measures
and expert rating panels.

## What it is for

The main use is **reviewing your own work before you submit it**. Give the
assistant your manuscript draft and your analysis code and output. It checks
the analysis against the four measurement criteria (unidimensionality, local
independence, invariance/DIF and monotonicity), flags rule-of-thumb cutoffs,
checks that the numbers in the text match the output, and lists the questions a
reviewer is likely to ask. The result is an internal memo with issues ranked as
*must fix*, *should fix* or *consider*, each with a concrete fix and a
methods citation.

A second use is **appraising a paper that is already published**. Before you
adopt an instrument, cite its validation study, include it in a systematic
review or present it at a journal club, the assistant can check which of the
paper's measurement claims the reported evidence supports. The result is a
memo that ranks each issue by how much it undermines the paper's claims and
says what it means for anyone using the scores, for example whether a total
score or the subscales can be trusted in a given population.

It can also draft a **referee report** on someone else's manuscript. Before
you do that, read the section on confidentiality below.

The guidance is opinionated. It favours simulation-based cutoffs over fixed
rules of thumb, conditional item fit, explicit tests of local dependence, and
DIF analysis with a stated anchor and stepwise resolution. Every
recommendation is tied to a methods paper in `references/refs.bib`.

## Contents

| Path | What it is |
|---|---|
| `SKILL.md` | The instructions: the review framework, the checks, and the output format. This is the file the assistant reads. |
| `templates/self-review.qmd` | Template for an internal pre-submission review memo. |
| `templates/appraisal.qmd` | Template for an appraisal memo on a published paper. |
| `templates/referee-report.qmd` | Template for a reviewer report to a journal. |
| `references/refs.bib` | Reference library (BibTeX), grouped by topic. Every citation key used in `SKILL.md` and the templates is in it. |
| `references/apa.csl` | APA 7th edition citation style for rendering. |
| `NEWS.md` | What changed in each version, and whether earlier reviews could now read differently. |

## Versions and updates

The version number is in the `SKILL.md` header (`metadata: version`), and
the self-review and appraisal templates record it in each memo. `NEWS.md`
lists the changes in each version. To update a cloned copy, run `git pull`
in its folder. If you uploaded or pasted `SKILL.md` elsewhere, compare its
version with the one in this repository and replace it if it is older.

## How to use it

`SKILL.md` is plain Markdown with a short YAML header. Any assistant that can
read a file, or accept pasted instructions, can use it.

### Claude Code

Claude Code loads skills from `~/.claude/skills/` (all projects) or
`.claude/skills/` inside a project. Clone the repository into one of them:

```bash
git clone https://github.com/pgmj/psychometrics_skill ~/.claude/skills/psychometrics-review
```

Then ask, for example, "review my manuscript in `paper/` and the analysis in
`analysis.qmd` before I submit it". Claude Code picks the skill from its
description, or you can call it by name with `/psychometrics-review`.

### Claude apps (claude.ai, desktop)

Where custom skills are supported, zip the folder and upload it as a skill.
Otherwise, create a Project, paste `SKILL.md` into the project instructions,
and add `references/refs.bib` and the templates as project files.

### ChatGPT, Gemini and other chat assistants

1. Start a new chat, or a custom GPT, Gem or project, so the instructions stay
   in context.
2. Paste the contents of `SKILL.md` as the instructions, or upload it and
   write "Follow the instructions in SKILL.md".
3. Upload `references/refs.bib` so the assistant cites from the library rather
   than from memory.
4. Upload your manuscript (or the published paper) and, for a self-review,
   your analysis code and output.
5. Ask for a self-review, an appraisal or a referee report using the matching
   template.

### Coding agents (Codex, Gemini CLI, Cursor and similar)

Copy the folder into your project, and add a line to the agent's instructions
file (for example `AGENTS.md`) saying "For psychometric reviews, follow
`psychometrics_skill/SKILL.md`". The agent can then read your code and output
directly, which is where self-review finds the most.

### Example requests

- "Self-review: here is my Rasch validation manuscript and the R code. Use the
  self-review template."
- "Check whether my DIF analysis would satisfy a reviewer. Which anchor did I
  use, and is that defensible?"
- "List every fixed cutoff in my methods section and suggest the
  simulation-based replacement with a citation."
- "Appraise this published validation study of the scale I plan to use. Does
  the evidence support using the subscale scores? Use the appraisal
  template."
- "Draft a referee report on this manuscript using the referee template."

## Rendering the output

The templates are [Quarto](https://quarto.org) documents that render to PDF
with Typst, which comes with Quarto 1.4 and later. Recent versions of RStudio
and Positron include Quarto, so no separate install is needed there. Otherwise,
download it from <https://quarto.org/docs/get-started/>.

Put the filled-in `.qmd`, a `refs.bib` with the cited entries, and `apa.csl`
in one folder, then run

```bash
quarto render self-review.qmd --to typst
```

Typst cannot read a bibliography or CSL file outside the render folder, so
both files must sit next to the `.qmd`. Without Quarto, ask the assistant for
the same structure in Markdown.

## Confidentiality when refereeing

A manuscript sent to you for review is confidential. Many journals and
publishers do not allow reviewers to upload manuscripts to generative AI
tools, and some require you to disclose any AI assistance. Check the journal's
policy before you use this skill on someone else's manuscript. For your own
work, check the terms of the AI service you use, especially for unpublished
data.

## Limitations

- The assistant can misread a manuscript, miss problems, or misstate what a
  paper says. Treat its output as a draft and check every claim against the
  manuscript and the cited paper.
- Citations should come from `references/refs.bib`. Check any reference the
  assistant adds from elsewhere before you use it.
- The skill reflects one methodological position. Where your field or journal
  works differently, edit `SKILL.md`.

## Contributing

Suggestions and corrections are welcome as issues or pull requests. New
recommendations should come with a methods citation, added to
`references/refs.bib` under the matching topic.

## License

Released under [CC0 1.0](LICENSE): public domain, free to use, adapt and
share without permission or attribution. The exception is
`references/apa.csl`, which comes from the Citation Style Language project and
keeps its own CC BY-SA 3.0 license.
