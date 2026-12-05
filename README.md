# LaTeX character sheets

This project contains Junior's D&D character sheet and the shared LaTeX
template it uses. You can build it with TeX Live, standard Overleaf, or
GitHub Actions. You do not need access to the author's Overleaf server.

| Path | Purpose |
| --- | --- |
| `main.tex` | Root entry point used by Overleaf and GitHub Actions |
| `characters/junior.tex` | Junior's character data and additional pages |
| `characters/images/` | Character illustrations |
| `dndtemplate.sty` and `template/` | Shared character-sheet layout and commands |
| `latex/dnd/` | Bundled RPGTeX package, including `dnd.sty` |
| `latexmkrc` | Adds the bundled package directory to LaTeX's search path |

The GitHub workflow writes the compiled sheet to
[`characters/junior.pdf`](characters/junior.pdf) after the first successful
run. The source archive includes the files needed to build that PDF.

## Build with TeX Live

Install TeX Live with LuaLaTeX and latexmk. A full TeX Live installation
includes the packages this sheet uses, including PSTricks, `enumitem`,
`fontspec`, and `tcolorbox`. Open a terminal at the project root and run:

```bash
latexmk -lualatex -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

Open `build/main.pdf` to check the sheet. To update the copy tracked in Git:

```bash
cp build/main.pdf characters/junior.pdf
```

## Build with Overleaf

Upload the source as a ZIP using **New Project → Upload Project**. Set
**Main document** to `main.tex` and **Compiler** to **LuaLaTeX**. Keep
`main.tex` and `latexmkrc` at the project root. Overleaf's compile preview
can be downloaded directly. If a hosted build hits the available compile
time or lacks a dependency, use a local TeX Live build or GitHub Actions.

## Build with GitHub Actions

Commit the project with `.github/workflows/build-character-pdf.yml` at the
repository root and enable Actions. A push that changes a build-related file
on the default branch runs the workflow. You can also use **Actions →
Build Junior's character sheet → Run workflow** on the default branch.

The workflow uses a full TeX Live container and commits a successful build
to `characters/junior.pdf`. GitHub must allow the workflow to write to the
default branch. If a branch rule blocks direct pushes, use the local build
commands and submit the PDF through your normal pull-request process.
Overleaf's GitHub synchronization is optional.

## Make another character

Copy `characters/junior.tex` to a new file under `characters/`. Replace
Junior's details and image references with your own, then point the
`\input{...}` in `main.tex` to the new file. Keep paths to shared files
relative to the project root. The included GitHub workflow is configured
for Junior, so update its PDF destination if you repurpose it for another
character.

## Credits and licences

- The character-sheet layout and `dndtemplate.sty` are adapted from
  [Mat Savage's D&D 5e LaTeX Character Sheet Template](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template).
- [RPGTeX's D&D 5e LaTeX Template](https://github.com/rpgtex/DND-5e-LaTeX-Template)
  provides the bundled `latex/dnd/dnd.sty` and supporting files. See its
  [MIT licence](latex/dnd/LICENSE).
- The bundled [Kalam fonts](https://github.com/google/fonts/tree/main/ofl/kalam)
  are credited to Indian Type Foundry and include their
  [SIL Open Font License](template/fonts/OFL.txt).

Third-party notices apply to their respective files. Before making a
public copy, confirm redistribution permission for the Mat Savage layout
and any artwork you include.
