# Reading & Collecting: Horror and Rome in Comics

Compiled and edited by Ryan Musante · Revision 17 · 12 December 2026

[Open the 115-page guide](Reading_and_Collecting_Horror_and_Rome_Rev17.pdf) · [Review the changes](CHANGELOG.md)

For a first horror read, start on page 5. For comics about Rome, start on page 77. To compare a hardcover with a seller’s listing, print page 115.

## Archive contents

The four files sit at the top level of `reading-collecting-horror-rome-rev17-four-files.zip`.

| File | Contents |
| --- | --- |
| [Reading_and_Collecting_Horror_and_Rome_Rev17.pdf](Reading_and_Collecting_Horror_and_Rome_Rev17.pdf) | Illustrated guide, indexes, chronology and printable worksheet |
| [LICENSE](LICENSE) | Attribution, license terms and third-party rights |
| `README.md` | Reading paths, PDF specifications and verification instructions |
| [CHANGELOG.md](CHANGELOG.md) | Revision history, editorial corrections and verification results |

## Contents

- [Reading paths and reference pages](#reading-paths-and-reference-pages)
- [How to compare editions](#how-to-compare-editions)
- [Sources and edition grades](#sources-and-edition-grades)
- [PDF specifications](#pdf-specifications)
- [Verification](#verification)
- [Rights](#rights)

## Reading paths and reference pages

| Pages | Section | How to use it |
| --- | --- | --- |
| 1–3 | Cover, contents and instructions | Select a cover panel, a contents row or a bookmark. |
| 4–43 | I · Reading Horror | Browse 173 titles across three paths. The 27 notes start on p. 7. The 163 catalog cards start on p. 26. |
| 44–75 | II · Collecting Horror | Compare 95 hardcovers. Read the evidence key on p. 45 and the selected records on p. 75. |
| 76–100 | III · Reading Rome | Use the reading order on p. 78 to choose among 46 readings. See p. 100 for Roman horror. |
| 101–106 | IV · Collecting Rome | Compare nine numbered hardcovers. Page 106 includes five more references and a separate Britannia note. |
| 107 | Edition notes and sources | Reconcile overlapping editions and check illustration credits. |
| 108–110 | Index of titles | Find 296 headings. Ignore an initial A, An or The when searching alphabetically. |
| 111–113 | Index of creators | Locate 332 selected contributors from Parts I and III. |
| 114 | Rome by date | Follow four dated events to relevant comics and historical sources. |
| 115 | A hardcover in hand | Review two examples and use the six writing lines to document a copy. |

The printed folios match the PDF page numbers. Cite the part, record type, number and page together. Part I reading note 04 and catalog card 004 refer to different entries. In both indexes the Roman numeral identifies the part and the Arabic number links to the page.

## How to compare editions

- Match publisher, binding, ISBN, printing and physical features. The same ISBN can appear on successive printings.
- The 163 cards cover 140 paperbacks, 21 hardcovers and two single issues. The 161 book cards give print ISBNs. Issue records use publication details.
- Twenty numbered horror notes share a title with a catalog card. Nineteen share the ISBN. Use pages 24–25 to check which matches apply.
- In Part II, **Sale** records a completed transaction. **Price** covers a list price, asking price, preorder or pledge. **Open** means no price was established for the specified variant.
- In Part IV, **Ask** identifies a dealer’s offer. **List** identifies a published price. Check the date, currency, condition, buyer’s premium and shipping before comparing amounts.
- A cover may illustrate another printing or format. See the two Asterix examples on p. 102. Select the cover to follow its link and the edition details to inspect the record.
- Print one page per sheet with the page fitted to the printable area of Letter or A4. For the worksheet, print only p. 115 or use a PDF reader’s text annotation tool.

## Sources and edition grades

The guide links to publisher, library, dealer and auction records. Use the source links beside each entry for edition details. Page 107 explains the counts and credits the illustrations.

The evidence grades on page 45 describe how well a record identifies an edition. A strong identification can coexist with an unknown price. For example, the standard and exclusive covers of *Misty: 45 Years of Fear* on page 66 have different pricing evidence.

Online records reflect the review on 12 December 2026. Some links open library searches. Dealer prices, stock and access to individual pages can change. The [changelog](CHANGELOG.md) records the scope of the checks.

## PDF specifications

| Property | Guide, Revision 17 |
| --- | --- |
| Document | Searchable, tagged PDF 1.7 in English, 115 pages |
| Exact size | 24,122,777 bytes, below the 25,000,000-byte limit |
| Geometry | 612 pt wide. Heights of 468, 576, 684 or 792 pt follow the source pages. |
| Navigation | 431 bookmarks, 2,404 internal links and 1,434 external links |
| Fonts | Embedded Noto Serif Display, Noto Serif and Noto Sans |
| Illustrations | 377 placements of 324 distinct JPEGs |

All 377 image placements retain their original image data and printed dimensions. Effective resolution uses the lower of the horizontal and vertical values at the specified print size.

| Effective resolution | Image placements |
| --- | ---: |
| Above 300 ppi | 265 |
| Exactly 300 ppi | 36 |
| At least 200 and below 300 ppi | 74 |
| Below 200 ppi | 2 |

The two images below 200 ppi are *Strange Kiss* on p. 53 at 122 ppi and *Alix: The Black Claw* on p. 86 at 133 ppi.

## Verification

Run these commands from the folder containing the ZIP to list its four files and test archive integrity.

```fish
unzip -Z1 reading-collecting-horror-rome-rev17-four-files.zip
unzip -t reading-collecting-horror-rome-rev17-four-files.zip
```

After extraction, run these commands from the folder containing the four files. The checks compare the guide and license with their SHA-256 digests and print the guide’s size in bytes.

```fish
printf '%s  %s\n' 6f3c7246c2b7b4569df87028541dedbac58ffe8a88c888229a8342dd2e011a50 Reading_and_Collecting_Horror_and_Rome_Rev17.pdf | sha256sum --check
printf '%s  %s\n' 2480b419b3b616a188c64ebf9d93bd744819b7e0af7bcb4ce67b45acba270e61 LICENSE | sha256sum --check
stat --format='%s' Reading_and_Collecting_Horror_and_Rome_Rev17.pdf
```

Expected output

```text
Reading_and_Collecting_Horror_and_Rome_Rev17.pdf: OK
LICENSE: OK
24122777
```

## Rights

Original author-controlled text, tables, figures and layout © 2026 Ryan Musante, CC BY 4.0. Third-party artwork, photographs, trademarks and fonts retain their respective rights. See [LICENSE](LICENSE) for attribution and terms. The Getty portrait credit appears on p. 107.
