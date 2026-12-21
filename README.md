# Matthew Henry's Complete Commentary on the Whole Bible

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A complete Markdown edition of Matthew Henry's six-volume devotional exposition of the Old and New Testaments (1706–1721). Preserving the full commentary across all 66 books of the Bible—including all six volume prefaces, book introductions, and KJV Scripture passages—this repository reformats the classic text into clean, structured Markdown with Hugo-compatible YAML front matter for easy reading on any device and seamless integration with Markdown editors, note-taking apps, digital study tools, and static site generators.

Matthew Henry completed Volumes 1 through 5 (Genesis through Acts; Vol. 5 was left ready for the press prior to his death in 1714). As documented in the Preface to Volume VI, fourteen Nonconformist ministers—John Evans, Simon Browne, Daniel Mayo, Joshua Bayes, Samuel Rosewell, William Harris, Benjamin Andrews Atkinson, Jeremiah Smith, William Tong, S. Wright, Zec. Merrill, Joseph Hill, John Reynolds, and John Billingsley—completed Romans through Revelation posthumously using shorthand notes taken from Henry's family and congregational expositions.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Matthew Henry (1662–1714), with Romans–Revelation completed posthumously by fourteen Nonconformist ministers (listed in `volume-6/preface.md`) |
| **Composition Date** | 1706–1721 |
| **Original Language** | English (with occasional Latin and transliterated Greek/Hebrew phrases) |
| **Edition / Translator** | Six-Volume Complete Edition (Markdown digital edition) |
| **Repository Type** | Commentary |

## File Structure

All 66 biblical books and six volume prefaces are organized into six volume directories (`1,268` Markdown content files excluding `README.md`: `73` `_index.md` files—root, 6 volumes, and 66 book introductions—plus `6` `preface.md` files and `1,189` chapter/psalm files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── volume-1/                    # Pentateuch (5 books: Genesis–Deuteronomy)
│   ├── _index.md
│   ├── preface.md
│   ├── genesis/
│   │   ├── _index.md            # Book introduction
│   │   ├── chapter-1.md
│   │   └── ... (chapter-50.md)
│   └── ... (exodus/, leviticus/, numbers/, deuteronomy/)
├── volume-2/                    # Historical Books (12 books: Joshua–Esther)
│   ├── _index.md
│   ├── preface.md
│   └── ... (joshua/ through esther/)
├── volume-3/                    # Poetical & Wisdom Books (5 books: Job–Song of Solomon)
│   ├── _index.md
│   ├── preface.md
│   ├── psalms/
│   │   ├── _index.md
│   │   ├── psalm-1.md
│   │   └── ... (psalm-150.md)
│   └── ... (job/, proverbs/, ecclesiastes/, song-of-solomon/)
├── volume-4/                    # Major & Minor Prophets (17 books: Isaiah–Malachi)
│   ├── _index.md
│   ├── preface.md
│   └── ... (isaiah/ through malachi/)
├── volume-5/                    # The Four Gospels (4 books: Matthew–John)
│   ├── _index.md
│   ├── preface.md
│   └── ... (matthew/, mark/, luke/, john/)
└── volume-6/                    # Acts to Revelation (23 books: Acts–Revelation)
    ├── _index.md
    ├── preface.md
    └── ... (acts/ through revelation/)
```

## Original Sources

* **Primary Source Edition:** Matthew Henry, *An Exposition of the Old and New Testament* (*Complete Commentary on the Whole Bible*), 6 vols. (London, 1706–1721; Vol. V first published posthumously in 1715 for M. Lawrence, R. Robinson, N. Cliff, and D. Jackson). CCEL upstream print basis: *"Originally published 1706–1721. This version may be from the Revell edition"* (New York: Fleming H. Revell Company; LCCN `BS490.H4`).
* **Digital Facsimile / Upstream Corpus:** Christian Classics Ethereal Library (CCEL), *Commentary on the Whole Bible*:
  * [Volume I (Genesis to Deuteronomy)](https://www.ccel.org/ccel/henry/mhc1.html)
  * [Volume II (Joshua to Esther)](https://www.ccel.org/ccel/henry/mhc2.html)
  * [Volume III (Job to Song of Solomon)](https://www.ccel.org/ccel/henry/mhc3.html)
  * [Volume IV (Isaiah to Malachi)](https://www.ccel.org/ccel/henry/mhc4.html)
  * [Volume V (Matthew to John)](https://www.ccel.org/ccel/henry/mhc5.html)
  * [Volume VI (Acts to Revelation)](https://www.ccel.org/ccel/henry/mhc6.html)

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the six-volume public-domain CCEL edition (`mhc1`–`mhc6`) and reformatted into structured Markdown with Hugo YAML front matter.
* **Spelling & Punctuation:** Preserves traditional British English orthography (e.g., *honour*, *favour*, *labour*, *Saviour*, *colour*, *endeavour*, *behaviour*, *fulness*, *skilful*), early-modern KJV diction within quoted Scripture (*maketh*, *leadeth*, *hath*, *thou*, *thy*), classical ligatures (`æ`, `œ`, `Æ`, `Œ`), accented Latin/French vowels (`à`, `â`, `è`, `ë`, `á`), and Unicode em-dashes (`—`).
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; text is indexed by volume, book, chapter/psalm, and topical section headings (many carrying Ussher-style chronological dates, e.g., `## The Creation (4004 BC)`, `## The Apostle's Commission (58 AD)`).
* **Omissions & Alterations:** No deliberate abridgment or textual modernization has been applied; the complete commentary text, all six volume prefaces, and all 66 book introductions are preserved from the upstream source, with formatting converted to Markdown headings, blockquotes, and emphasis. In `volume-5/preface.md`, the closing date has been updated from `1721` (the completion date of the full six-volume set carried in later reprints) to `1715` (Volume V's original publication year) with an editorial note explaining the 1714 drafting and 1715 posthumous publication context.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `group`, `listStyle`, `meta`, `toc`, `author`, `year`, and `cascade` where applicable).
* **Reference System:**
  * Directory layout: `volume-<1-6>/<book-slug>/chapter-<n>.md` (and `volume-3/psalms/psalm-<n>.md` for Psalms), with each book's `_index.md` holding its `## Introduction`.
  * Chapter files begin with `# <Book> <n>` (or `# Psalm <n>`), followed by an overview paragraph and topical `## <Section Heading>` subsections (`2,331` of `3,432` level-2 headings include parenthetical `BC`/`AD` dates).
  * Inline Scripture cross-references follow compact traditional abbreviations (e.g., `Ge 1:1`, `Ps 119:130`, `Ro 10:17`, `1Co 2:13`).
* **Annotations & Apparatus:**
  * `> **¹** ...` blockquotes present the KJV text for each pericope using bold Unicode superscript digits (`⁰`–`⁹`) for verse numbers and `*italics*` for KJV supplied words.
  * Multi-level homiletical outline markers use backslash-escaped Roman and Arabic numerals (`I\.`, `II\.`, `1\.`, `2\.`) to prevent unintended Markdown list indentation, paired with inline `(1.)` and `[1.]` sub-points.
  * `[...]` square brackets are used both for third-level outline markers (`[1.]`, `[2.]`) and occasional editorial or bibliographic insertions (e.g., `Mr. [afterwards Dr.] John Evans`, `[*Sixt. Senens. Biblioth. Sanct.* lib. 2]`).
  * `*italics*` mark quoted Scripture clauses, emphasis, and Latin/Greek phrases (often followed by an em-dash and inline English gloss, e.g., `*secundum artem—according to the rules of art*`).
  * No Markdown footnotes (`[^1]`), inline page markers, or Markdown hyperlinks are used (only four escaped `&lt;`/`&gt;` entities appear across the corpus).

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Matthew Henry's Complete Commentary on the Whole Bible (Digital Edition). GitHub.
https://github.com/lyteword/mhenry-complete
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical work (*An Exposition of the Old and New Testament*, 1706–1721, by Matthew Henry, d. 1714, and his 18th-century continuators) is in the **Public Domain** worldwide (published in the 18th century and all authors deceased more than 300 years ago).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
