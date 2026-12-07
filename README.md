# Reading & Collecting: Horror and Rome in Comics

Compiled and edited by Ryan Musante. Revision 14 · 6 December 2026.

Start on p. 5 for a horror recommendation, p. 77 for a Roman comic or p. 119 to compare a hardcover with a listing. The four parts contain 323 entries. A work can appear in more than one part or binding.

## Files in this release

`reading-collecting-horror-rome-rev14.zip` contains exactly four files, all at the top level.

| Filename | Contents |
| --- | --- |
| [Reading_and_Collecting_Horror_and_Rome_Rev14.pdf](Reading_and_Collecting_Horror_and_Rome_Rev14.pdf) | The complete 119-page illustrated guide, including both indexes and the printable worksheet. |
| `README.md` | Reading paths, printing guidance, image resolution and verification commands. |
| [CHANGELOG.md](CHANGELOG.md) | Revision history, sources for corrections and results of the PDF checks. |
| [LICENSE](LICENSE) | Attribution, the CC BY 4.0 terms for author-controlled material and the scope of third-party rights. |

## Find your place

| Pages | Section | What you can do |
| --- | --- | --- |
| 2–3 | Contents and reader’s guide | Jump to a part, index or worksheet. |
| 4–43 | I · Reading Horror | Explore 173 titles through three reading paths, 27 numbered notes and 163 illustrated catalog cards. |
| 44–75 | II · Collecting Horror | Identify 95 editions. Check the evidence guide on p. 45 and the recorded-sales and availability finder on p. 75. |
| 76–103 | III · Reading Rome | Browse 46 numbered readings. The reading order is on p. 78 and the paired readings on p. 103. |
| 104–109 | IV · Collecting Rome | Compare nine numbered hardcovers and supplementary editions. Use the quick checklist on p. 109. |
| 110–111 | Edition notes and sources | Trace compilation decisions, market observation dates and image credits. |
| 112–114 | Index of titles | Find a work under one of 296 headings, then follow its individual page references. |
| 115–117 | Index of creators | Find 327 names credited in the two reading guides, Parts I and III. |
| 118 | Rome by date | Follow four historical events to matching comics and historical sources. |
| 119 | A hardcover in hand | Compare two documented examples. Print or annotate one worksheet per copy. |

## Reading the records

- A part and an entry number together identify a record. The printed folio matches the PDF page number.
- A catalog score opens its Goodreads record. Each of the 163 horror catalog cards contributes one average to the median on p. 24. The rating count shows its sample size.
- The collector catalogs distinguish asking prices, completed sales, list prices and crowdfunding pledges. Check the currency and observation date before comparing two copies. **Offered**, **sold** and **no offer** describe the cited listing on that date. A grade describes the evidence for an edition.
- Some covers illustrate a work using a different printing. Use the publisher, year, ISBN, printing statement and physical features to match a particular copy. The Asterix note on p. 105 gives an example.
- The three starting covers on p. 5 open their paperback records. The paired covers on pp. 22 and 103 open their reading notes. Both indexes have clickable alphabetical jump rows and individual page links. The bookmarks panel also opens parts, reading notes and both new reference pages.
- For a paper copy, select one page per sheet and fit each PDF page to the printable area on Letter or A4. To use the worksheet by itself, print p. 119 or enter your notes on its six lines with your PDF reader’s text annotation tool.

## PDF specifications

| Property | Revision 14 |
| --- | --- |
| Format | Tagged, searchable PDF 1.7 with Fast Web View, English (en-US) |
| Length and size | 119 pages, 23,943,820 bytes |
| Page geometry | 612 pt wide, with heights of 468, 576, 684 or 792 pt |
| Navigation | 164 bookmarks, 2,183 internal links and 1,264 external links |
| Artwork | 377 placements of 324 distinct JPEGs |
| Typography | Embedded Noto Serif Display, Noto Serif and Noto Sans |

### Image resolution

The guide contains 324 distinct JPEGs. Of these, 323 match the supplied Revision 13 image data byte for byte. On p. 5, the *Blackgas* paperback uses the front of Comic Cavalcade’s original wraparound JPEG in the same printed frame. That cover now displays at 492 ppi, up from 151 ppi. All other placements retain their printed sizes and original image data. [Blackgas paperback source](https://www.comcav.net/collections/best-sellers/products/warren-ellis-blackgas-tpb).

| Effective resolution at printed size | Placements |
| --- | ---: |
| Above 300 ppi | 265 |
| Exactly 300 ppi | 36 |
| 200 to under 300 ppi | 74 |
| Below 200 ppi | 2 |

At their PDF sizes, **301 of 377 placements reach at least 300 ppi**. The two below 200 ppi are *Strange Kiss* on p. 53 (122 ppi) and *Alix: The Black Claw* on p. 88 (133 ppi). The changelog explains how the exact counts were calculated.

## Verify your copy

From the directory containing the ZIP, list its four filenames and test the archive.

```fish
unzip -Z1 reading-collecting-horror-rome-rev14.zip
unzip -t reading-collecting-horror-rome-rev14.zip
```

After extraction, verify the PDF against its expected SHA-256 digest from the directory containing the PDF.

```fish
set expected_pdf_sha256 bb7c4a13f16fd7131dbb0116a354cfb0716bbb9ee3b480d1e9d0bbd33433c459
printf '%s  %s\n' "$expected_pdf_sha256" Reading_and_Collecting_Horror_and_Rome_Rev14.pdf | sha256sum --check
```

Expected output for a matching copy

```text
Reading_and_Collecting_Horror_and_Rome_Rev14.pdf: OK
```

### Compare with GitHub

From the directory containing the ZIP, compare its contents with a temporary checkout of the current `main` branch. Git prints the exact commit being compared. The final command exits with status 0 and prints nothing when all filenames and file contents match.

```fish
set compare_dir (mktemp -d)
git -c core.autocrlf=false clone --quiet --depth 1 --branch main https://github.com/ryanmusante/reading-collecting-horror-rome-comics.git "$compare_dir/github"
git -C "$compare_dir/github" rev-parse HEAD
unzip -q reading-collecting-horror-rome-rev14.zip -d "$compare_dir/zip"
diff --brief --recursive --exclude=.git "$compare_dir/github" "$compare_dir/zip"
```

## License

Original author-controlled text, tables, figures and layout © 2026 Ryan Musante, CC BY 4.0. Third-party artwork, photographs, fonts and trademarks retain their respective rights. Sources and the Getty portrait credit are on p. 111. [License and attribution](LICENSE).
