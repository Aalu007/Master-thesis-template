# Writing Guide

> **PDF version**: These guides can be read as a single PDF compiled from the
> LaTeX sources in this directory. Run `latexmk guide` inside `docs/` to
> produce `guide.pdf`.

The writing suggestions in this guide are drawn from several sources,
including [Widom][widom], [Olson][olson], [Schimel][schimel],
[Pinker][pinker], and [Strunk and White][strunk]. The guide describes what to
write in each section of your thesis, introduces useful writing patterns, and
lists common antipatterns to avoid.

## The scientific argument

Your entire thesis makes a **scientific argument** following the scientific
method. Every chapter contributes to one or more of these steps:

1. **SM1 — State of the art**: Explicate assumptions and prior knowledge.
2. **SM2 — Research question**: Formulate a clear problem or hypothesis.
3. **SM3 — Method**: Describe your method so that others can reproduce it.
4. **SM4 — Execution**: Provide specific details of how you applied the method.
5. **SM5 — Results**: Report measurements without interpretation.
6. **SM6 — Interpretation**: Contextualize results and draw conclusions.

These steps must appear in this order. The most common structural mistake is
writing interpretation (SM6) before the results (SM5) have been fully
described.

---

## What to write in each chapter

### Abstract

Write the abstract **last**. Replace each bullet below with one sentence (two
if you must):

- What is the topic?
- What is the key research question?
- Why has nobody adequately answered it yet?
- How did you tackle it? (your approach)
- How did you carry out the research? (experiments, software, case studies)
- What is the key finding or impact?

### Chapter 1 — Introduction

The introduction is a **self-contained summary** of your entire thesis. A reader
should understand the problem, method, results, and their interpretation by
reading the introduction alone. By the time a reviewer finishes your
introduction, they have likely made an initial decision about your work — the
rest of the thesis either confirms or revises that impression. Write the
introduction after the other chapters, but take notes as you go.

The introduction should answer the following five questions (adapted from
Widom):

1. **What is the problem?**
   Introduce the general subject, the specific topic, and the objective.
   Every term with a specific meaning must be defined. (SM1)
2. **Why is it interesting and important?**
   Motivate the problem with real-world relevance or scientific
   significance. (SM1)
3. **Why is it hard?**
   Explain why naive approaches fail or why existing solutions are
   insufficient. Establish a **knowledge gap**. (SM1)
4. **Why hasn't it been solved before?**
   Contrast the current state of the art with the objective. Make
   assumptions explicit. State how you address the gap and break it into
   sub-questions. (SM1, SM2)
5. **What are the key components of your approach and results?**
   Outline your method step by step, with forward references to later
   chapters. Summarize evaluation setup, results, and interpretation.
   Include any specific limitations. (SM3–SM6)

Close the introduction with a **summary of contributions**: a bullet list
of the major contributions, each mentioning in which chapter it can be found.
This doubles as an outline of the rest of the thesis.

### Chapter 2 — Related Work

Provide a comprehensive discussion of prior work. For each piece of related
work, explain **in which way** the problem you are solving has not been solved
by it. Close by clarifying the positioning of your research question relative
to all prior work.

### Chapter 3 — Foundations

Provide exactly the background knowledge needed to understand your technical
chapters. Assume the reader is a fellow student in your program who has not
studied your specific topic. Only introduce definitions you actually use later.

### Chapter 4 — Problem Statement

Introduce the problem context in more detail than the introduction allowed.
Include data descriptions, context assumptions, and requirements. Then
formulate more concrete sub-problems and a more detailed method.

### Chapter 5 — Method

Describe your method in enough detail for another student to reproduce your
work. Give each major step its own section. For each step, first explain the
concept (SM3), then provide execution details (SM4).

Every section should **tell a story**: keep the reader engaged at every step
and looking forward to the next one. Do not narrate the entire history of how
you arrived at your results — just tell the story of the results themselves.
Whenever possible, use a **running example** introduced early in the thesis and
revisited throughout the technical chapters to make abstract concepts concrete.

### Chapter 6 — Evaluation

This should be the most rigorous chapter. Structure it as:

| Section | Purpose |
|---------|---------|
| Objective | What do you evaluate? What do you measure? (SM2) |
| Setup | Data, tools, participants, baselines, metrics. (SM3) |
| Execution | All details needed for reproducibility. (SM4) |
| Results | Report measurements. Describe figures and tables. **Do not interpret.** (SM5) |
| Discussion | Now interpret. Base your interpretation only on the written results. (SM6) |

### Chapter 7 — Conclusion and Outlook

Your conclusions are not a factual summary. They **position, interpret, and
defend** your findings against the state of the art. Discuss concretely:

- Which findings advance knowledge toward the general objective?
- Which parts did you solve? Which parts did you fail at?
- What are the limitations?
- What specific future work would overcome them?

### Acknowledgements

Do not forget the acknowledgements. Thank anyone who contributed through
discussions, feedback on drafts, implementation help, or access to data and
infrastructure. When in doubt about whether to include someone, include them.

### Appendix

Supplementary material: additional figures, tables, proofs, code listings, raw
data. Include material that is necessary for reproducibility but would
interrupt the flow of the main text. Appendices should not contain material
necessary for understanding the contributions — they serve as random-access
substantiation of underlying details.

---

## Writing patterns

The following numbered patterns are useful structures for paragraphs and
sections in scientific writing.

### P1 — ABT (And, But, Therefore)

The **ABT pattern** (Randy Olson, *Houston, We Have a Narrative*) is the
fundamental structure of a scientific argument:

> [Context] **and** [further context], **but** [problem/gap],
> **therefore** [what we do about it].

Example:
> Machine learning models are widely deployed in production **and** are
> expected to maintain their accuracy over time, **but** data distributions
> shift in practice, causing silent degradation, **therefore** we develop a
> method to detect distribution shifts using explanation distributions.

Use ABT for: introductions, abstracts, motivation paragraphs, and the opening
of any section that introduces a problem.

### P2 — Topic sentence first

Begin every paragraph with a **topic sentence** that states the main claim or
point. The rest of the paragraph supports it. A reader skimming only the first
sentence of each paragraph should be able to follow the overall argument.

### P3 — Known-to-new

Each sentence should start with **known information** (already introduced or
generally accepted) and end with **new information**. This creates a natural
flow where the reader is never lost.

### P4 — One idea per paragraph

Each paragraph should develop exactly **one idea**. If you find yourself
making two points, split the paragraph. If a paragraph is only one sentence,
it probably belongs to the previous or next paragraph.

### P5 — Signposting

Use forward references and transition sentences to guide the reader through
the structure:

> Section 3.1 introduces the data model. Section 3.2 describes the
> extraction pipeline. Section 3.3 evaluates extraction quality.

This is especially important at the beginning of chapters.

### P6 — Describe before you interpret

When presenting results, **first describe** what the reader can observe in the
figure/table/measurement (SM5), **then interpret** what it means (SM6). Never
combine description and interpretation in the same sentence.

### P7 — Active voice

Prefer active voice over passive voice. Active voice is shorter, clearer, and
assigns responsibility:

- Passive: "The model was trained on the dataset."
- Active: "We trained the model on the dataset."

### P8 — Parallel structure

When listing items, keep them grammatically parallel:

- Bad: "The system handles parsing, to transform data, and storage of results."
- Good: "The system parses input, transforms data, and stores results."

### P9 — Use "that" for defining, "which" for non-defining

"That" introduces a defining (restrictive) clause; "which" introduces a
non-defining (non-restrictive) clause set off by commas:

- Defining: "The algorithms *that* are easy to implement all run in linear time."
- Non-defining: "The algorithms, *which* are easy to implement, all run in linear time."

### P10 — Avoid nonreferential "this"

Do not use "this", "that", "these", or "it" without making clear what the
pronoun refers to. Requiring explicit identification enforces clarity:

- Vague: "This shows that the approach works."
- Clear: "This improvement in recall shows that the approach works."

---

## Antipatterns

The following are common mistakes in scientific writing. Avoid them.

### A1 — Weasel words

Weasel words are vague qualifiers that sound meaningful but say nothing
precise. They weaken your claims and signal a lack of rigor.

| Weasel word | Problem | Fix |
|-------------|---------|-----|
| focus | Hides what you actually do. "We focus on X" �� do you study it? Implement it? Evaluate it? | State the concrete action: "We evaluate X", "We implement X" |
| leverage | Pretentious synonym for "use" | Write "use" |
| utilize | Same as above | Write "use" |
| various | How many? Which ones? | Be specific: "three datasets" |
| significant | Statistically significant or just "big"? | Use "statistically significant (p < 0.05)" or choose a precise adjective |
| novel | Let the reader judge novelty from your contribution | Remove it, or state specifically what has not been done before |
| state-of-the-art | Often used without evidence | Cite the actual state of the art and compare |
| in order to | Verbose | Write "to" |
| it is important to note that | Filler | Delete it and just state the thing |
| it should be noted that | Same | Delete |
| a number of | How many? | State the number |

### A2 — Dangling motivation

Starting a section with "In recent years, X has gained increasing attention..."
without ever connecting it to your specific problem. If a sentence does not
contribute to your argument, remove it.

### A3 — Interpretation before results

Claiming that a method "works well" or "outperforms" before presenting the
actual measurements. Describe the numbers first, then interpret them.

### A4 — Wall of references

Citing five or more references in a row without discussing any of them:
"[1, 2, 3, 4, 5]". Each citation should serve a purpose. If you cite it,
discuss it — even briefly.

### A5 — Orphan figures and tables

Including a figure or table without referencing it in the text, or referencing
it without explaining what the reader should observe. Every figure and table
must be:

1. Referenced in the text (`\cref{fig:...}`)
2. Described: explain how to read it, what the axes/columns mean
3. Discussed: point out the key observations

### A6 — Jargon without definition

Using a technical term before defining it. The first occurrence of any
domain-specific term must include a clear definition or explanation.

### A7 — Overclaiming

Claiming generality beyond what your experiments support. If you evaluated on
three datasets, do not write "our method works for all image data." Write "our
method performed well on the three datasets we evaluated."

### A8 — Missing baselines

Presenting results without comparing them to any baseline or existing method.
Without a point of comparison, the reader cannot judge whether your results are
good.

### A9 — Passive voice overuse

Occasional passive voice is fine, but entire paragraphs in passive voice
obscure who did what and make the text harder to follow. See pattern P7.

### A10 — Long sentences

If a sentence requires more than two commas or exceeds three lines, split it.
Scientific writing should be precise, not elaborate.

### A11 — Vague "etc."

Do not use "etc." unless the remaining items are completely obvious.
Acceptable: "We number the phases 1, 3, 5, 7, etc." Unacceptable:
"We measure performance factors such as volatility, scalability, etc."

### A12 — Italics for emphasis

Italics are for definitions and quotations, not for emphasis. Your writing
should be constructed so that context alone provides sufficient emphasis. If
you feel the need to italicize a word for emphasis, rewrite the sentence
instead.

---

## Recommended reading

- Jennifer Widom, [*Tips for Writing Technical Papers*][widom] — concise,
  practical advice on every section of a research paper.
- Randy Olson, *Houston, We Have a Narrative* — the ABT pattern and narrative
  structure in science.
- Joshua Schimel, *Writing Science* — how to structure papers and theses as
  stories.
- Steven Pinker, *The Sense of Style* — modern guide to clear writing.
- Strunk and White, *The Elements of Style* — concise classic on English prose.

[widom]: https://cs.stanford.edu/people/widom/paper-writing.html
[olson]: https://press.uchicago.edu/ucp/books/book/chicago/H/bo21174162.html
[schimel]: https://global.oup.com/academic/product/writing-science-9780199760244
[pinker]: https://stevenpinker.com/publications/sense-style-thinking-persons-guide-writing-21st-century
[strunk]: https://www.pearson.com/en-us/subject-catalog/p/elements-of-style-the/P200000005765
