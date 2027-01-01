# Reuel Project: the Bible in English

A complete Bible in today's English, translated from the Hebrew, Aramaic and Greek. All 66 books, 31,102 verses, free for everyone.

> <sup>16</sup> For God so loved the world that he gave his one and only Son, so that everyone who believes in him may not perish but have eternal life.
>
> [John 3](books/43-John.md#chapter-3)

**[Start reading](books)** · [Genesis](books/01-Genesis.md) · [Psalms](books/19-Psalms.md) · [John](books/43-John.md) · German sister edition: [reuel-project-german](https://github.com/Reuel-Organization/reuel-project-german)

## Please know this first

- **This Bible was translated with AI**, straight from the original texts. It was then read a second time from beginning to end, also with AI.
- **No chapter has been approved by a person yet.** Once people have read and approved chapters, this page will say which.
- So compare it with an established translation before you teach from it or build on a single word. If you find a mistake, please tell us (see below).

## What makes it different

- **Nothing left out.** Every one of the 446,414 original words either has its place in the English sentence or is openly marked as a word that English does not express. You can check this yourself: `python3 check.py`.
- **Today's language.** Words and sentences that a fourteen-year-old understands at once.
- **As literal as good English allows.** Where the literal wording would be misunderstood, the text says what is meant and a note gives the literal wording.
- **God's own words are marked** in both testaments: what the Father, the Son or the Holy Spirit says directly. The files for Bible programs carry these marks, so that they can be shown in red. GitHub cannot show colors in the text.
- **Notes** explain wordplay, measures, literal wordings and places where old manuscripts differ. In `books/` a <sup>†</sup> shows that there is a note at the end of the chapter.

## The files

| Folder | What it is | For whom |
|---|---|---|
| [`books/`](books) | The text with its notes, one page for each book | Reading here on GitHub |
| [`usfm/`](usfm) | The same in USFM, the usual format of Bible programs; God's words stand between `\wj` and `\wj*`, also in the Old Testament | Bible apps and printing |
| [`json/`](json) | The same as JSON, one verse in each line | Programmers |
| [`aligned/`](aligned) | The translation with the number of the original word behind each word | Checking and improving the translation |
| [`original/`](original) | The Hebrew, Aramaic and Greek words with these numbers | The same |

**How to read `aligned/`:** `In the beginning1 God3 created2~4 the heavens5` means: word 1 of the verse became "In the beginning", word 3 became "God", word 2 became "created". `~4` is a word that English does not express. `is^` is a word that only English grammar needs. `⟦ ⟧` God speaks, `[[ ]]` a note, `¶` a paragraph, `¶q` poetry, ` / ` a new line. Verse 0 is the title of a psalm.

**In `json/`:** `start` says how a verse begins (`p` a paragraph, `q` a poem, `l` a new line of the same poem, empty: the verse goes on in the same line). `god` holds the places in the text where God speaks, each as the first character and the one after the last, counted from 0.

Verses are counted as in most English Bibles. Where the Hebrew Bible counts differently, `original/` gives its number: `1:17 (=2:1)`.

## Where the text comes from

- **Old Testament:** Westminster Leningrad Codex, after a Hebrew manuscript from about 1008. Public domain, [from eBible.org](https://ebible.org/find/details.php?id=hebwlc).
- **New Testament:** Textus Receptus, the Greek text behind the old Luther Bible and the King James Version. Public domain, [from eBible.org](https://ebible.org/find/details.php?id=grctr). It contains every verse that modern editions leave out or put in brackets; where the oldest manuscripts lack something, a note says so.
- **Word data:** how the words are divided, their basic forms, meanings and grammar were looked up in the free data of [STEP Bible](https://www.STEPBible.org) (Tyndale House, Cambridge, [CC BY 4.0](https://github.com/STEPBible/STEPBible-Data)). Those files are not part of this repository.
- No wording was taken from translations that are protected by copyright.

God's name, the four letters YHWH, is written "the LORD", as in most English Bibles.

## Found a mistake? Have a better idea?

Please [open an issue](https://github.com/Reuel-Organization/reuel-project-english/issues) with the verse, what is wrong and, if you can, why: which original word, which dictionary or which other translation. Suggestions from people who read Hebrew or Greek are especially welcome.

If you know your way around GitHub, you can also open a pull request with your wording in [`aligned/`](aligned); the other files are made from it.

Nobody but the owner of this project can change the text here. Every suggestion is looked at first, and only what the owner accepts goes in. Whatever you suggest falls under the same license as the rest.

## License

© 2026–2027 Reuel Project. The translation and its notes are free under [Creative Commons Attribution-ShareAlike 4.0](LICENSE) (CC BY-SA 4.0). You may copy, print, share, sell and change them, as long as you

1. name the source, for example: "Reuel Project, CC BY-SA 4.0, github.com/Reuel-Organization/reuel-project-english",
2. say so if you changed something, and
3. share your changed version under the same license.

The Hebrew, Aramaic and Greek texts are in the public domain.
