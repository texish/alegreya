# Alegreya

Alegreya is a typeface for literature, by Juan Pablo del Peral at Huerta Tipográfica, with a sans-serif that goes with it and small capitals of both.

Scripts: Latin, Greek, Cyrillic.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/Alegreya` | Regular, Medium, SemiBold, Bold, ExtraBold, Black, each upright and italic | 2.009 | `alegreya` |
| `fonts/AlegreyaSC` | Regular, Medium, Bold, ExtraBold, Black, each upright and italic | 2.003 | `alegreya`, its small capitals |
| `fonts/AlegreyaSans` | Thin, Light, Regular, Medium, Bold, ExtraBold, Black, each upright and italic | 2.004 | by its file |
| `fonts/AlegreyaSansSC` | Thin, Light, Regular, Medium, Bold, ExtraBold, Black, each upright and italic | 2.003 | by its file |

## Where it is from

The projects are at [huertatipografica/Alegreya](https://github.com/huertatipografica/Alegreya) and [huertatipografica/Alegreya-Sans](https://github.com/huertatipografica/Alegreya-Sans). As far as can be told, the files are an earlier build of Google Fonts: those it gives for download today are of the same version, and not the same byte for byte.

Nothing is changed in them for texish. They are collected here for [texish](https://github.com/texish/texish).

## In texish

    {\typeface{alegreya} …}

It comes with the other typefaces of texish: `brew install edadma/tap/texish-fonts`.

texish has no name for the folders that say so above, so a document loads the file, and names it:

    \loadfont{alegreyasans}{fonts/AlegreyaSans/AlegreyaSans-Regular.ttf}
    {\typeface{alegreyasans} …}

Each other file that is loaded under the same name adds its style to it.

## License

Alegreya is under the SIL Open Font License 1.1. The text is in `LICENSE`, and beside the fonts in each folder.

> Copyright 2011 The Alegreya Project Authors (https://github.com/huertatipografica/Alegreya)

> Copyright 2013 The Alegreya Sans Project Authors (https://github.com/huertatipografica/Alegreya-Sans)
