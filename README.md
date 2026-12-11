# Reading & Collecting: Horror and Rome in Comics

Compiled and edited by Ryan Musante. Revision 16 · 10 December 2026.

Start on p. 5 for a horror recommendation, p. 77 for a Roman comic or p. 115 to compare a hardcover with a listing. The four parts contain 323 entries. A work can appear in more than one part or binding.

## Files in this release

`reading-collecting-horror-rome-rev16.zip` contains exactly four files, all at the top level.

| Filename | Contents |
| --- | --- |
| [Reading_and_Collecting_Horror_and_Rome_Rev16.pdf](Reading_and_Collecting_Horror_and_Rome_Rev16.pdf) | The complete 115-page illustrated guide, including both indexes and the printable worksheet. |
| `README.md` | Reading paths, printing guidance, image resolution and verification commands. |
| [CHANGELOG.md](CHANGELOG.md) | Revision history, sources for corrections and results of the PDF checks. |
| [LICENSE](LICENSE) | Attribution, the CC BY 4.0 terms for author-controlled material and the scope of third-party rights. |

## Find your place

| Pages | Section | What you can do |
| --- | --- | --- |
| 2–3 | Contents and reader’s guide | Jump to a part, index or worksheet. |
| 4–43 | I · Reading Horror | Explore 173 titles through three reading paths, 27 numbered notes and 163 illustrated catalog cards. |
| 44–75 | II · Collecting Horror | Identify 95 editions. Check the evidence guide on p. 45 and the recorded sales and edition references on p. 75. |
| 76–100 | III · Reading Rome | Browse 46 numbered readings. The reading order is on p. 78 and the paired readings on p. 100. |
| 101–106 | IV · Collecting Rome | Compare nine numbered hardcovers and supplementary editions. Use the quick checklist on p. 106. |
| 107 | Edition notes and sources | Check edition overlaps, sources and artwork credits. |
| 108–110 | Index of titles | Find a work under one of 296 headings, then follow its individual page references. |
| 111–113 | Index of creators | Find selected writers, artists and other contributors credited in Parts I and III. |
| 114 | Rome by date | Follow four historical events to matching comics and historical sources. |
| 115 | A hardcover in hand | Compare two documented examples. Print or annotate one worksheet per copy. |

## Reading the records

- A part and an entry number together identify a record. The printed folio matches the PDF page number.
- The 163 horror catalog cards link to records for 161 books with print ISBNs and two single issues. Page 24 explains the formats. Page 25 shows where a reading note and catalog card cover the same edition.
- In Part II, **Sale** marks a completed transaction, **Price** a dealer’s ask, list price or pledge, and **Open** an unresolved edition price. In Part IV, **Ask** and **List** identify the two price types. Compare the binding, currency, condition and fees. The evidence grade describes how the edition was identified.
- Some covers illustrate a work using a different printing. Use the publisher, year, ISBN, printing statement and physical features to match a particular copy. The Asterix note on p. 102 gives an example.
- The three starting covers on p. 5 open their paperback records. The paired covers on pp. 22 and 100 open their reading notes. Both indexes have clickable alphabetical jump rows and individual page links. The bookmarks panel also opens parts, reading notes and the two reference pages.
- For a paper copy, select one page per sheet and fit each PDF page to the printable area on Letter or A4. To use the worksheet by itself, print p. 115 or enter your notes on its six lines with your PDF reader’s text annotation tool.

## PDF specifications

| Property | Revision 16 |
| --- | --- |
| Format | Tagged, searchable PDF 1.7, English (en-US) |
| Length and size | 115 pages, 24,338,634 bytes |
| Page geometry | 612 pt wide, with heights of 468, 576, 684 or 792 pt |
| Navigation | 164 bookmarks, 2,171 internal links and 1,431 external links |
| Artwork | 377 placements of 324 distinct JPEGs |
| Typography | Embedded Noto Serif Display, Noto Serif and Noto Sans |

### Image resolution

All 377 artwork placements retain their original image data and printed dimensions. The four consolidated pages use the guide’s existing typography, cover art and section colors. The *Blackgas* cover on p. 5 uses the front of Comic Cavalcade’s wraparound JPEG at 492 ppi. [Blackgas paperback source](https://www.comcav.net/collections/best-sellers/products/warren-ellis-blackgas-tpb).

| Effective resolution at printed size | Placements |
| --- | ---: |
| Above 300 ppi | 265 |
| Exactly 300 ppi | 36 |
| 200 to under 300 ppi | 74 |
| Below 200 ppi | 2 |

At the printed dimensions specified in the PDF, **265 placements exceed 300 ppi, 36 measure exactly 300 ppi, and 76 fall below 300 ppi**. The two below 200 ppi are *Strange Kiss* on p. 53 (122 ppi) and *Alix: The Black Claw* on p. 86 (133 ppi). The Revision 14 verification notes in the changelog describe the resolution calculation.

## Verify your copy

From the directory containing the ZIP, list its four filenames and test the archive.

```fish
unzip -Z1 reading-collecting-horror-rome-rev16.zip
unzip -t reading-collecting-horror-rome-rev16.zip
```

After extraction, verify the PDF against its expected SHA-256 digest from the directory containing the PDF.

```fish
set expected_pdf_sha256 72cfb5f20ec41ef44509f799d27403179f03e320691cf49371609c33dd8ea215
printf '%s  %s\n' "$expected_pdf_sha256" Reading_and_Collecting_Horror_and_Rome_Rev16.pdf | sha256sum --check
```

Expected output for a matching copy

```text
Reading_and_Collecting_Horror_and_Rome_Rev16.pdf: OK
```

### Compare with GitHub

From the directory containing the ZIP, compare its contents with a temporary checkout of the current `main` branch. Git prints the exact commit being compared. The final command lists filenames that differ. It exits with status 0 when all filenames and file contents match.

```fish
set compare_dir (mktemp -d)
git -c core.autocrlf=false clone --quiet --depth 1 --branch main https://github.com/ryanmusante/reading-collecting-horror-rome-comics.git "$compare_dir/github"
git -C "$compare_dir/github" rev-parse HEAD
unzip -q reading-collecting-horror-rome-rev16.zip -d "$compare_dir/zip"
diff --brief --recursive --exclude=.git "$compare_dir/github" "$compare_dir/zip"
```

## License

Original author-controlled text, tables, figures and layout © 2026 Ryan Musante, CC BY 4.0. Third-party artwork, photographs, fonts and trademarks retain their respective rights. Sources and the Getty portrait credit are on p. 107. [License and attribution](LICENSE).
