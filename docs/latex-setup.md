# LaTeX Installation and Editors

> **PDF version**: These guides can be read as a single PDF compiled from the
> LaTeX sources in this directory. Run `latexmk guide` inside `docs/` to
> produce `guide.pdf`.

## Installing TeX Live

The template requires a reasonably recent [TeX Live](https://www.tug.org/texlive/) distribution (2022 or newer).

### Linux

Most distributions ship TeX Live in their package repositories. Install the
full distribution to avoid missing packages:

- **Debian / Ubuntu**: `sudo apt install texlive-full`
- **Fedora**: `sudo dnf install texlive-scheme-full`
- **Arch Linux**: `sudo pacman -S texlive`

If your distribution ships an outdated TeX Live, install the latest version
directly from TUG using the [official net installer](https://www.tug.org/texlive/acquire-netinstall.html).

### macOS

Install [MacTeX](https://tug.org/mactex/), which provides a full TeX Live
distribution and a native preferences pane for managing it. Alternatively,
install via [Homebrew](https://brew.sh/):

```bash
brew install --cask mactex
```

### Windows

Two options are available:

- [TeX Live](https://www.tug.org/texlive/) — same distribution as on Linux
  and macOS, available via the [net installer](https://www.tug.org/texlive/acquire-netinstall.html).
- [MiKTeX](https://miktex.org/) — a Windows-native distribution that installs
  missing packages on the fly. Keep it up to date via the
  [MiKTeX Console](https://miktex.org/howto/miktex-console).

After installing MiKTeX, open a terminal and run:

```bash
mpm --update-db
mpm --update
mpm --install=tex-gyre
mpm --install=tex-gyre-math
mpm --install=cm-super
initexmf --update-fndb
initexmf --mklinks --force
```

### Docker

For reproducible builds or CI environments, use the
[Island of TeX Docker image](https://gitlab.com/islandoftex/images/texlive#tex-live-docker-image):

```bash
docker pull registry.gitlab.com/islandoftex/images/texlive:latest
docker run --rm -v "$(pwd):/workdir" -w /workdir \
  registry.gitlab.com/islandoftex/images/texlive:latest \
  latexmk main
```

A `Dockerfile` is included in the repository for convenience.

## Editors

Any text editor can be used for LaTeX. The following are popular choices with
good LaTeX support. Editor-specific configuration for this template is
described in [technical-setup.md](technical-setup.md).

### VS Code

[VS Code](https://code.visualstudio.com/) with the
[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
extension provides compilation, preview, SyncTeX, and autocompletion. Add
[LTeX+](https://marketplace.visualstudio.com/items?itemName=ltex-plus.vscode-ltex-plus)
for offline grammar and spell checking powered by
[LanguageTool](https://languagetool.org/).

### Emacs

[AUCTeX](https://www.gnu.org/software/auctex/) is the standard LaTeX editing
environment for Emacs. It provides syntax highlighting, multi-file project
support, and direct compilation. Each chapter file in this template includes
local variables that set `TeX-master` to `main.tex`, so AUCTeX compiles the
correct master file from any chapter buffer.

Useful companion packages:

- [digestif](https://github.com/astoff/digestif) or the built-in RefTeX —
  cross-reference and citation completion.
- [flycheck-languagetool](https://github.com/emacs-languagetool/flycheck-languagetool) —
  grammar checking via LanguageTool.
- [cdlatex](https://github.com/cdominik/cdlatex) — fast input of math symbols
  and environments.

### TeXStudio

[TeXStudio](https://www.texstudio.org/) is a dedicated LaTeX IDE with an
integrated PDF viewer, biber support, and built-in autocompletion. It can be
configured to use [LanguageTool](https://languagetool.org/) for grammar and
spell checking (point to `languagetool-server.jar` in the settings).

When opening the template for the first time, TeXStudio may ask to allow
`--shell-escape` and to switch the bibliography tool to biber. Answer
"(a) allow for this document" in both cases.

### Other editors

A comprehensive list of LaTeX editors is maintained at
[TeX.SX](https://tex.stackexchange.com/questions/339/latex-editors-ides).
Notable alternatives include [Texmaker](https://www.xm1math.net/texmaker/),
[Kile](https://kile.sourceforge.io/) (KDE), and
[TeXShop](https://pages.uoregon.edu/koch/texshop/) (macOS).

## JabRef for managing literature

[JabRef](https://www.jabref.org) is an open-source bibliography manager that
works directly with `.bib` files. It is available for Linux, macOS, and
Windows. Install it from your package manager or download it from the
[JabRef website](https://www.jabref.org/#download).

<!-- markdownlint-disable-file MD013 -->
