# Technical Setup

> **PDF version**: These guides can be read as a single PDF compiled from the
> LaTeX sources in this directory. Run `latexmk guide` inside `docs/` to
> produce `guide.pdf`.

## Prerequisites

- **Linux**: Recent TeX Live distribution
- **macOS**: Recent [TeX Live](https://www.tug.org/texlive/) (e.g., through [MacTeX](https://tug.org/mactex/))
- **Windows**: Recent [MiKTeX](http://miktex.org/)

See [latex-setup.md](latex-setup.md) for detailed installation instructions.

## Compilation

The main document is `main.tex`. Compile with:

```bash
latexmk main
```

Or using the Makefile:

```bash
make
```

To enable latexmk, move `_latexmkrc` to `.latexmkrc`.

For automatic recompilation on file changes:

```bash
latexmk -pvc main
```

### Manual compilation

```bash
lualatex --synctex=1 --shell-escape main
biber main
lualatex --synctex=1 --shell-escape main
lualatex --synctex=1 --shell-escape main
```

### Makefile targets

- `make` — build the PDF
- `make clean` or `latexmk -C` — remove build artifacts
- `make format` — reformat `.tex` files (one sentence per line)
- `make aspell` — interactive spell checking
- `make stand` — create a snapshot PDF
- `make view` — open the PDF viewer
- `make mrproper` — clean up including editor backup files

## Editor Configuration

### VS Code

Recommended extensions:

- [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
- [LaTeX Utilities](https://marketplace.visualstudio.com/items?itemName=tecosaur.latex-utilities)
- [LTeX+](https://marketplace.visualstudio.com/items?itemName=ltex-plus.vscode-ltex-plus) — offline grammar and spell checker

Configure LaTeX Workshop to use `biber`. Press <kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>P</kbd>, select "Preferences: Open Settings (JSON)", and add:

```json
"latex-workshop.latex.recipes": [
    {
        "name": "lualatex + biber + lualatex x2",
        "tools": ["lualatex", "biblatex", "lualatex", "lualatex"]
    }
],
"latex-workshop.latex.tools": [
    {
        "name": "biblatex",
        "command": "biblatex",
        "args": ["%DOCFILE%"],
        "env": {}
    }
]
```

Additional recommended settings are in [vscode.settings.json](../vscode.settings.json).

Remove the magic comments (`% !TeX program ...`) at the top of `main.tex` if using LaTeX Workshop — they do not work reliably.

### Emacs

Each chapter file includes local variables that set `TeX-master` to `main.tex`. AUCTeX will compile the correct master file from any chapter buffer.

### LTeX+ tips

Add a magic comment to set the language:

```latex
% LTeX: language=en-US
```

Use `\foreignlanguage{language}{text}` for inline language switching.

## Usage with Docker

```bash
docker build -t ltg .
docker run --rm -v "$(pwd):/workdir" ltg latexmk
```

## Template Features

- [lualatex] compiler (pdflatex also supported)
- [biblatex]+[biber] for bibliography management (UTF-8, `\citeauthor`, etc.)
- [microtype] for microtypographic extensions
- [cleveref] for smart cross-references (`\cref`, `\Cref`)
- [csquotes] for proper quotation marks (`\enquote{...}`)
- [hyperref] for hyperlinked references
- [minted] support (optional) for syntax-highlighted code listings
- Copy-paste-safe ligatures via `glyphtounicode`
- TODO annotations via [pdfcomment]
- [latexmk] for automated compilation
- [latexindent] configuration for consistent formatting

## FAQs

### Q: I get `! pdfTeX error (font expansion): auto expansion is only possible with scalable fonts.`

Install the `cm-super` package. Then run `initexmf --mkmaps`.

### Q: I get `Package csquotes Error: Unbalanced groups or invalid nesting.`

Choose between `\MakeOuterQuote{"}` (plain quotes) or `application"=specific` (babel hyphenation). You cannot use both.

### Q: How can I reformat my `.tex` files?

```bash
latexindent -l -s -sl -w main.tex
```

Or: `make format`.

### Q: Font not found errors (`LatinModernMath-Regular`, `TeXGyreTermes`, `LinuxLibertineO`, etc.)

Install the corresponding TeX package manually: `lm-math`, `tex-gyre`, `tex-gyre-math`, `libertine`.

### Q: `! TeX capacity exceeded, sorry [main memory size=3000000].`

```bash
lualatex -shell-escape --extra-mem-top=10000000 --synctex=1 main.tex
```

### Q: `ngerman-x-latest` is reported missing

Install the package `dehyph-exptl`.

### Q: MiKTeX complains about missing `.sty` files.

Open the [MiKTeX console](https://miktex.org/howto/miktex-console) and refresh the package index.

### Q: biber/biblatex too old

Update your TeX distribution. See the installation hints above.

### Q: Final version checklist

- Remove all `\todo{...}` notes and `\usepackage{todonotes}` if present.
- Search the PDF for "TODO".
- Run `lualatex` at least three times — check for "undefined references".
- Use `\largepage` and `\shortpage` to fix widows/orphans.
- Do **not** change the margins unless you know exactly what you are doing.

## Further reading

- [The LaTeX Companion](https://www.latex-project.org/news/2023/03/17/TLC3/) by Frank Mittelbach and Ulrike Fischer
- [How to Write Technical Reports](https://doi.org/10.1007/978-3-540-69929-3) by Lutz Hering and Heike Hering
- [Cite Right](http://www.press.uchicago.edu/ucp/books/book/chicago/C/bo10702043.html) by Charles Lipson
- Other LaTeX templates: <https://latextemplates.github.io/>

[biber]: https://www.ctan.org/pkg/biber
[biblatex]: https://www.ctan.org/pkg/biblatex
[cleveref]: https://ctan.org/pkg/cleveref
[csquotes]: https://www.ctan.org/pkg/csquotes
[hyperref]: https://ctan.org/pkg/hyperref
[latexindent]: https://ctan.org/pkg/latexindent
[latexmk]: https://www.ctan.org/pkg/latexmk
[lualatex]: http://www.luatex.org/
[microtype]: https://ctan.org/pkg/microtype
[minted]: https://ctan.org/pkg/minted
[pdfcomment]: https://www.ctan.org/pkg/pdfcomment

<!-- markdownlint-disable-file MD001 MD013 MD026 -->
