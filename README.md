# LaTeX Template for Reports — Analytic Computing, University of Stuttgart

This template is for scientific theses, reports, and student projects at the
[Analytic Computing](https://www.uni-stuttgart.de/en/analytic-computing/) department,
University of Stuttgart.

It is a fork of the [scientific-thesis-template](https://github.com/latextemplates/scientific-thesis-template)
by latextemplates, extended with elements specific to our institute.

## Quick start

1. Clone or download this repository.
2. Edit `main.tex` to set the title, author, examiners, and dates.
3. Write your content in the chapter files (`01-Introduction.tex`, `02-RelatedWork.tex`, etc.).
4. Compile with `latexmk main` or `make`.

## Structure

| File | Purpose |
|------|---------|
| `main.tex` | Main document: title page, preamble, chapter includes |
| `00-Abstract.tex` | Abstract |
| `01-Introduction.tex` | Introduction |
| `02-RelatedWork.tex` | Related Work |
| `03-Foundations.tex` | Foundations / Preliminaries |
| `04-ProblemStatement.tex` | Problem Statement |
| `05-Method.tex` | Method |
| `06-Evaluation.tex` | Evaluation |
| `07-Conclusions.tex` | Conclusion and Outlook |
| `A-Appendix.tex` | Appendix |
| `bibliography.bib` | Bibliography (biblatex format) |
| `abbreviations.tex` | Acronyms and abbreviations |
| `macros.tex` | Advisor/student comment commands |
| `commands.tex` | Custom LaTeX macros |

## Documentation

- [Writing guide](docs/writing-guide.md) — what to write in each section, writing patterns, and common pitfalls.
- [Technical setup](docs/technical-setup.md) — compilation, editor configuration, troubleshooting, and FAQs.
- [LaTeX hints](latexhints-english.tex) — examples of figures, tables, citations, and other LaTeX features (compile with the template to see rendered output).

## License

The license of this work is [0BSD](https://spdx.org/licenses/0BSD.html).

This project is a fork of [scientific-thesis-template](https://github.com/latextemplates/scientific-thesis-template) (also licensed under 0BSD).
