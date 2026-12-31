# Alegreya

Two typefaces by Juan Pablo del Peral at Huerta Tipográfica: Alegreya, a serif for literature, and Alegreya Sans, the sans-serif that goes with it.

Scripts: Latin, Greek, and Cyrillic.

| Typeface | Short name | Styles |
|---|---|---|
| Alegreya | `alegreya` | Regular, medium, semibold, bold, extrabold, and black, each upright and italic. Small capitals in regular, medium, bold, extrabold, and black, each upright and italic |
| Alegreya Sans | `alegreyasans` | Thin, light, regular, medium, bold, extrabold, and black, each upright and italic, and small capitals in all of these |

Add both to a project:

    texish add alegreya

and name the first in the document:

    \setmainfont{Alegreya}

`\textsf` beside it is then in Alegreya Sans, which can be the main typeface too, by its own name.

The package needs texish 0.0.7. Up to version 1.1.0 it had Alegreya alone, and Alegreya Sans was the package `alegreyasans`; a document that names that takes it out of `packages`.

The license is the SIL Open Font License 1.1. Its text is in `LICENSE` and beside the fonts.
