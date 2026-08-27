# DnD-character-journal

D\&D character journal in A5 booklet format, written in LaTeX.

## Contents

- A compact D\&D character sheet (core stats and character details)
- A combat stats page (armor class, initiative, speed, hit points, hit dice, death saves)
- A large notes section for campaign notes
- An alternative, more space-efficient ability score page
  (`page-abilities-alt.tex`), included right after the original one for
  comparison: the six ability scores sit in a 2x3 grid with the saving
  throw built into each card, and skills are laid out in two columns,
  leaving less unused space than the original single-column layout.

## Build

From the repository root run:

```bash
pdflatex booklet.tex
```
