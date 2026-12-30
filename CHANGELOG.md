# Changelog

This history follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The guide uses numbered editorial revisions. Page references belong to the edition listed.

## [Unreleased]

No unreleased changes.

## [18.2] - 2026-12-29

Audited `PDF/X-4` and `PDF/UA-1` print-ready edition. The four filenames and root directory structure are unchanged. This revision upgrades the 135-page linearized catalog to strict **PDF 1.6** alignment with ISO 15930-7:2010 (`PDF/X-4`) prepress color management, single-plate `K` typography overprint and page-box geometry alongside ISO 14289-1 (`pdfuaid:part=1`), replaces the six Part II synthetic plates (`II 73`–`II 78`, pp. 81–83) with authentic official publisher hardcover covers, super-resolves all 287 unique raster images across 343 placements to `407–797 ppi` (median `409 ppi`, `0` at or below `400 ppi`), eliminates all 92 overlapping link hit-boxes, 120 page `/Trans` dictionaries and 32 non-`/XYZ` bookmarks, completes all `352/352` `/Figure` `/BBox` layout boxes and `4,292/4,292` `/AP /N` Form XObjects, corrects bibliographic and continuation details across Parts I–IV, synchronizes `LICENSE`, `README.md` and `CHANGELOG.md`, and optimizes the linearized PDF to `21,600,893` bytes (`20.60 MiB`) so packaged ZIP archives remain well below upload size limits.

### Added

- Aligned prepress architecture with ISO 15930-7:2010 (`PDF/X-4` on PDF 1.6): embedded the `Coated FOGRA39` (ISO 12647-2:2004) CMYK `/GTS_PDFX` `OutputIntent` with explicit `/Range`, bound all 135 page `/DefaultRGB` and `/DefaultGray` resources and all 287 `/Image` XObjects to embedded `ICCBased` v2 `sRGB` and `sGray` profiles (`/Intent /RelativeColorimetric`, `/Interpolate false`, `0` uncalibrated device colors), converted all vector typography, panels and hairline rules (`>= 0.42 pt`) to calibrated `Coated FOGRA39` `DeviceCMYK` (`TAC <= 238.0%`) with single-plate `100% K` nonzero overprint (`OPM 1`) on body type and `88% K` / `68–72% K` on captions and rules, configured `/ViewerPreferences` (`ViewArea`/`ViewClip` = `/TrimBox`, `PrintArea`/`PrintClip` = `/BleedBox`), set `/Trapped /False`, and wrote uncompressed padded XMP declaring `pdfxid:GTS_PDFXVersion` (`PDF/X-4`), `pdf:Trapped`, `xmpMM` rendition identifiers, `dc:rights`, `pdfuaid:part=1` and `pdfaExtension:schemas`.
- Replaced the six synthetic plates in [Deluxe and archive editions](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=81) (`II 73`–`II 78`, pp. 81–83) with authentic official Penguin Random House / publisher hardcover covers (*Absolute Swamp Thing by Alan Moore, Vol. 1*, Frank Frazetta’s *Eerie Archives, Vol. 1*, *Gideon Falls: Deluxe Edition, Book One*, Gou Tanabe’s *At the Mountains of Madness* Deluxe Edition, *Hellboy: Library Edition, Vol. 1* and *Locke & Key: Master Edition, Vol. 1*) at `0.00%` aspect-ratio distortion.
- Added verified page counts to four reading notes across Parts I and III: `178 pages` on *’68, Vol. 1: Better Run Through the Jungle* (`Note 05`, p. 8), `192 pages` on *The Ribbon Queen* (`Note 10`, p. 10), `144 pages` on *Wytches, Vol. 1* (`Note 26`, p. 18) and `50 pages` on *Murena: Purple and Gold* (`III 09`, p. 92).

### Changed

- Super-resolved and ICC-tagged all 287 unique raster images using edge-preserving chroma filtering, Lanczos-4 scaling and luminance unsharp masking so all 343 placements print between `407` and `797 ppi` (median `409 ppi`, `0 <= 400 ppi`, max aspect-ratio difference `0.25%`) while lowering linearized file size from `23,758,096` to `21,600,893` bytes (`20.60 MiB`).
- Standardized page geometry boxes across all 135 pages to strict ISO 15930-7 §6.4 nesting (`MediaBox = CropBox = BleedBox [0 0 630 810]` enclosing `TrimBox [9 9 621 801]` with `/ArtBox` and all 120 `/Trans` transition dictionaries omitted).
- Upgraded all five embedded TrueType font subsets with distinct 6-letter subset prefixes (`AAABBB+`..`AAAFFF+`), single-encoding Microsoft Symbol `(3,0)` format-4 `cmap` tables, `<0000>`-free `<= 100`-chunked `ToUnicode` CMaps (`/Registry (Adobe) /Ordering (UCS)`), and `0` width mismatches or `.notdef` glyphs.
- Enriched 130 terse `/Figure` `/Alt` descriptions and added all 19 missing `/BBox` layout boxes so `352/352` figures carry both edition-specific accessible descriptions (`>= 30` characters) and exact `/Layout` `/BBox` coordinates, attached valid `q Q` normal appearance Form XObjects (`/AP /N`) to all `4,292` `/Link` annotations, upgraded volatile retailer URLs on `II 74`–`II 78` (pp. 81–83) to official Penguin Random House, Simon & Schuster and IDW Publishing records, noted IDW’s `US$59.99` later-printing list price on *Locke & Key: Master Edition, Vol. 1* (`II 78`, p. 83), and updated [Image credits](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=127) (p. 127) and [Selection and sources](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=125) (p. 125).
- Adopted strict Keep a Changelog 1.1.0 bracketed release headings, `## [Unreleased]` and bottom comparison links in `CHANGELOG.md`, and expanded POSIX `sh` checksum and `PDF/X-4` / `PDF/UA-1` verification commands in `README.md`.

### Fixed

- Corrected *Absolute Swamp Thing by Alan Moore, Vol. 1* (`II 73`, p. 81) to note that Moore’s run opens with issue #20 (“Loose Ends”) ahead of issue #21 (“The Anatomy Lesson”) and uses modern digital recoloring in place of original 1980s newsprint colors; clarified Warren’s rare September 1965 ashcan #1 alongside 1966 issues #2–5 and the 2023 paperback reprint on *Eerie Archives, Vol. 1* (`II 74`, p. 81).
- Corrected creator and format notes in [Continuing series](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=104) (p. 104): clarified that Hal Foster’s run spans Vols. 1–18 within Fantagraphics’ 31 *Prince Valiant* hardcovers, added English digital scope (`EN 1–10`) on *Murena*, noted the *Thermae Romae Redux* sequel, and changed *Alix* from unconditional `Ward Lock 64-p. HC` to `Ward Lock 64-p. (1971)` to match the binding-dispute notes on pp. 113 and 123.
- Eliminated all 92 pairwise overlapping `/Link` hit-boxes across wrapped multi-line links (`0` overlaps across 4,292 annotations), converted all 32 `/Fit` bookmarks to strictly monotonic `/XYZ` destinations (`412/412` `/XYZ`), pointed `See also` links on pp. 81–83 and 111–112 to exact target entry Y-coordinates, resolved 231 glued multi-`Tj` MCID boundaries and six decorative rectangles inside `/P` structure elements, and compacted `/ParentTree` to 4,427 bijective keys (`0` orphaned MCIDs).
- Updated `LICENSE` to cite the Getty Julius Caesar portrait (`75.AA.46`, J. Paul Getty Museum, Los Angeles) on `p. 125` rather than stale `p. 110`, aligned the suggested attribution with Revision 18.2 (`29 December 2026`), and separated current Revision 18.2 verification scope from pre-18.1 historical notes below.

## [18.1] - 2026-12-29

The four filenames and root directory structure are unchanged. This linearized 135-page print-ready revision expands the catalog from 278 to 288 entries (`264` title headings, `415` indexed creators) by adding six collector horror hardcovers directly inside Part II (pp. 81–83) and four collector Roman hardcovers directly inside Part IV (pp. 111–112) with unique `402.2 ppi` collector plates and zero duplicate cover galleries, deduplicates Part III’s publishing-traditions guide (p. 105), places the ten-page read-only Reference charts, schematics and sales tables (pp. 115–124) ahead of Selection & Sources (p. 125), Image Credits (pp. 126–127) and the back-of-book Title and Creator Indexes (pp. 128–135) for front-to-back book flow, raises all 343 raster placements above 300 ppi (`310–617 ppi`, median `317 ppi`), and compresses the linearized PDF to `23,758,096` bytes (`22.66 MiB`).

### Added

- Added six collector horror hardcovers (`II 73`–`II 78`) in a dedicated [Deluxe and archive editions](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=81) subsection of Part II (pp. 81–83), expanding *Collecting Horror* from 72 to 78 entries: *Absolute Swamp Thing by Alan Moore, Vol. 1* (`9781779506955`), *Eerie Archives, Vol. 1* (`9781595822451`), *Gideon Falls: Deluxe Edition, Book One* (`9781534319189`), *H. P. Lovecraft’s At the Mountains of Madness* Deluxe Edition (`9781506740690`), *Hellboy: Library Edition, Vol. 1* (`9781593079109`) and *Locke & Key: Master Edition, Vol. 1* (`9781631402241`).
- Added four collector Roman hardcovers (`IV 09`–`IV 12`) across [Triumphs and estates](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=111) (p. 111) and [Annuals and studio editions](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=112) (p. 112) in Part IV, expanding *Collecting Rome* from eight to twelve entries: *Asterix and the Laurel Wreath* (1974 Brockhampton first UK hardcover, `9780340191071`), *The Mansions of the Gods* (1973 Brockhampton first UK hardcover, `9780340177198`), *The Trigan Empire* (1978 Hamlyn first hardcover, `9780600387886`) and *Hal Foster’s Prince Valiant: Studio Edition* (2017 Fantagraphics slipcased original-art restoration, `9781606998977`).
- Replaced standalone historical context pages in Part III with two comics-focused guides: [Continuing series](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=104) (p. 104, nine multi-volume comic runs verified through late-2026 French, Japanese and English volume counts) and a deduplicated pure-tabular [Traditions and crossover](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=105) guide (p. 105, comparing Franco-Belgian albums, British painted strips, Japanese manga and North American graphic novels with shared Horror/Rome creators).
- Added a ten-page read-only tagged comics reference section inside *Reference* (pp. 115–124) immediately following *How to compare prices* (p. 114) and preceding *Selection and sources* (p. 125), *Image credits* (pp. 126–127) and the back-of-book indexes (pp. 128–135):
  - [Charts and graphs](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=115) (pp. 115–116): catalog composition across all 288 entries, Goodreads reception histogram (`3.50/5` cutoff, `4.05/5` median across 268 Goodreads-indexed slots), collector hardcover price tiers across all 90 hardcovers (`57` list, `25` ask, `8` sale) and publication waves by decade (`1972–2026`).
  - [Diagrams and schematics](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=117) (pp. 117–118): sewn Smyth-signature vs. glued omnibus vs. slipcased hardcover binding construction, proportional trim-size scale (`5.13 × 7.25 in` to `11.0 × 14.0 in`, noting `16.7 × 21.5 in` and `17 × 23.25 in` Studio Editions), four-lane reader entry-point routing and a five-step collector verification workflow.
  - [Publishers and cross-part bridges](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=119) (pp. 119–120): pure-vector bar graph of top ten publishing groups (`151` slots), specialist and European press profiles, and a 21-title concordance pairing Part I horror reading editions with Part II collector hardcovers.
  - [Genres and creators](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=121) (pp. 121–122): ten horror subgenre clusters paired with Part II hardcover anchors, anthology-to-deluxe-edition guidance, and the twelve most-indexed creators across Parts I–IV.
  - [Collector inspection and sales benchmarks](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=123) (pp. 123–124): eight documented bibliographic anomalies (including softcover misindexing on *Alix* and *Asterix and the Laurel Wreath*), physical edition checks for indicia, bindings and fees, all nine verified completed sales in the guide, a hammer-to-landed-cost buyer’s-premium conversion matrix and archival omnibus storage guidelines.
- Added the verified page count (`144 pages`) to *Pax Romana* (`III 27`, p. 101), noted `ISBN 9781401225759` for the pictured 2010 recolored edition of *The Sandman, Vol. 1* (`Card 120`, p. 36), credited René Goscinny and Albert Uderzo in the Part IV *Asterix* entries (`IV 04`–`IV 05`, pp. 108–109) and Edward Gauvin in `IV 06` (*Salammbô*, p. 109), and integrated all 264 title headings and 415 contributors into the rebuilt [Title index](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=128) (pp. 128–131) and [Creator index](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=132) (pp. 132–135).

### Changed

- Reordered *Reference* into logical front-to-back publishing sequence so analytical reference chapters (pp. 114–124), colophon notes (p. 125) and image credits (pp. 126–127) precede the back-of-book Title Index (pp. 128–131) and Creator Index (pp. 132–135), synchronized all 78 entries in [Prices at a glance](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=84) (pp. 84–85) and all 16 rows in the [Roman hardcover checklist](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=113) (p. 113), and verified strict `(page, -y)` monotonicity across all 412 PDF bookmarks.
- Upgraded 208 existing cover XObjects via detail-preserving Lanczos-4 super-resolution, added ten non-duplicated `402.2 ppi` collector plates (`II 73`–`II 78`, `IV 09`–`IV 12`), pruned unreferenced history-page XObjects and linearized object streams (`qpdf --linearize --object-streams=generate`) so all 343 raster placements across 287 unique images print between `310` and `617` ppi (`0` placements at or below `300` ppi) at `23,758,096` bytes (`22.66 MiB`).
- Redesigned the front cover (p. 1) on a printer-friendly warm archival paper surface (`#FCFAF6`) in place of the full-bleed dark maroon toner fill, and upgraded text and graphical stroke tokens across all 135 pages to meet universal WCAG 2.2 AAA (`>= 7.0:1`) text contrast and universal SC 1.4.11 (`>= 3.0:1`) non-text graphical contrast.
- Tagged all 13 analytical and finder tables semantically under ISO 14289-1 (`pdfuaid:part=1`) using `/Table`, `/TR`, `/TH` (`/Scope /Column`) and `/TD` structure elements (`62` header cells and `904` data cells across `199` rows) and `352` `/Figure` `/Alt` descriptions across `4,427` strictly sorted bijective `/ParentTree` keys.
- Standardized verification shell blocks in `README.md` to POSIX `sh` and disambiguated release headings in `CHANGELOG.md` under Keep a Changelog 1.1.0.

### Fixed

- Corrected alphabetical sorting in the creator index so `Mœbius` files under `Moe-` between `Mochizuki, Minetaro` and `Moench, Doug`, verified `100%` visible-text and tooltip destination parity across all `2,780` internal links (`0` mismatches), and pruned all orphaned `/ParentTree` keys.
- Repaired running headers across pp. 42, 102, 104–105, 107–112, 114 and 126–135: eliminated `READING NOTES / 29–29` and `REFERENCE REFERENCE`, added `/ 161–162` on p. 42 and `/ 01–02`..`/ 11–12` across Part IV hardcovers, separated `TITLE INDEX` (pp. 128–131) from `CREATOR INDEX` (pp. 132–135), added `1 OF 2` / `2 OF 2` to multi-page spreads, and disambiguated the two `Prices at a glance` bookmarks (pp. 84–85).
- Replaced dead or mismatched external URLs and normalized domains across PDF link annotations and `CHANGELOG.md`: replaced the expired HTTP-404 eBay link and mismatched paperback slug on *Grimm Fairy Tales: Return to Wonderland* (`II 44`, p. 66) with live AbeBooks (`9780978687489`) and MyComicShop records, replaced the HTTP-503 catalog link on *Rachel Rising* (`Card 113`, p. 36), normalized `my.comics.org` to `www.comics.org` (`II 62`, p. 75), normalized all bare `goodreads.com` addresses to `www.goodreads.com`, and aligned *Haunted Horror: Banned Comics, Vol. 1* in *Prices at a glance* (p. 84).
- Repackaged the ZIP archive with standard POSIX directory (`0755`) and file (`0644`) permissions in place of `0000` / `0600`.

## [18.0] - 2026-12-28

The four filenames and directory are unchanged. The checksum distinguishes this 120-page edition from the 122-page original. All earlier entries below refer to their respective releases.

### Changed

- Reduced 323 entries to 278 and 296 title headings to 254. The 42 removed headings accounted for 45 entries across four parts. Two starting books also appeared as collector editions, and one Roman reading had its own hardcover entry.
- Reorganized Part I into [three paths](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=5) and Part III into [29 readings](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=84). Kept the two-volume sequences together and numbered the companion story.
- Replaced references to removed titles in the running text, illustrations, contents, reading lists, prices, chronology, credits, bookmarks and indexes. Earlier release notes retain their historical references.
- Linked scores and independent reviews separately from edition and seller sources. See the [selection criteria](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=110). Scores are snapshots. Single-issue evidence and material from parts of larger sets are labeled.
- Spread 72 horror hardcovers across 36 pages. The [price finder](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=81) shows both recorded sales of *The Crow*.
- Rebuilt the [title index](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=113) and [creator index](Reading_and_Collecting_Horror_and_Rome_Rev18.pdf#page=117). Restored several contributor links previously shared by entries on one page.

### Fixed

- Corrected the numbering of *The Haunt of Fear*. The first three installments carried numbers 15–17 before the fourth appeared as issue 4. The five-book set contains 28 issues.
- Distinguished the original DC issue of “August” from its later collection. Clarified the disputed year of the Graphitti edition of *The Crow*, the standard jacket pictured for *The Walking Dead* and the earlier title of *Tales from the Crypt*.
- Updated the print title for *Black Magick*, the ISBN for *Hellraiser: Anthology*, edition links, text, cover captions and the portrait credit. The Creative Commons license text is unchanged.

### Removed

The cutoff was 3.50/5. The following historical records explain the exclusions. An opening collection is identified where its score informed a decision on a larger set. The last group had insufficient supporting recommendations. No low score was inferred from missing data.

| Former entry | Title | Evidence at review |
| --- | --- | --- |
| Note 03 | Wolf Moon | [3.49/5](https://www.goodreads.com/en/book/show/25241733-wolf-moon) · 230 ratings |
| Note 13 | Moonshine | [3.41/5](https://www.goodreads.com/book/show/32777861.Moonshine__Vol__1) · 1,981 ratings |
| II 001 | Blackgas | [3.12/5](https://www.goodreads.com/book/show/2314879.Blackgas) · 685 ratings |
| II 003 | Atmospherics | [3.03/5](https://www.goodreads.com/book/show/43721.Atmospherics) · 313 ratings |
| II 004 | Caligula | [3.19/5](https://www.goodreads.com/book/show/13101133) · 257 ratings |
| II 007 | The Disciples | [2.92/5](https://www.goodreads.com/en/book/show/29847020-the-disciples) · 64 ratings |
| II 008 | Event Horizon: Dark Descent | [3.45/5](https://www.goodreads.com/book/show/243315169) · 289 ratings |
| II 010 | Faust: Love of the Damned | Omnibus, [3.09/5](https://www.goodreads.com/en/book/show/203143752-faust) · 11 ratings |
| II 011 | Ferals | [3.48/5](https://www.goodreads.com/book/show/13547345-ferals-volume-1) · 296 ratings |
| II 014 | John Carpenter’s Asylum | Opening story, [3.21/5](https://www.goodreads.com/book/show/24807419-john-carpenter-s-asylum-city-of-angels-hearts-of-darknes) · 29 ratings |
| II 018 | Neonomicon | [3.46/5](https://www.goodreads.com/book/show/41215228-neonomicon) · 7,271 ratings |
| II 022 | The Squidder | [3.45/5](https://www.goodreads.com/book/show/23241667-the-squidder) · 383 ratings |
| II 023 | Stitched | [3.32/5](https://www.goodreads.com/en/book/show/13494528-stitched-volume-1) · 299 ratings |
| II 024 | Strange Kiss | [3.38/5](https://www.goodreads.com/en/book/show/43728.Strange_Kiss) · 382 ratings |
| II 059 | The Furry Trap | [3.05/5](https://www.goodreads.com/book/show/14475342-the-furry-trap) · 410 ratings |
| II 062 | House | [3.17/5](https://www.goodreads.com/book/show/1090885.House) · 565 ratings |
| II 081 | EC Epitaphs from the Abyss | First collection, [3.37/5](https://www.goodreads.com/en/book/show/220160466-ec-epitaphs-from-the-abyss-vol-1) · 230 ratings |
| III 01 | Conquest: Julius Caesar’s Gallic War | [3.21/5](https://www.goodreads.com/book/show/42758140-conquest) · 54 ratings |
| III 02 | Dead Romans | [3.31/5](https://www.goodreads.com/book/show/125875491) · 116 ratings |
| III 04 | The Last Battle | [3.00/5](https://www.goodreads.com/book/show/13503177-the-last-battle) · 61 ratings |
| III 11 | The Aeneid: A Graphic Novel | [3.49/5](https://www.goodreads.com/book/show/35756049) · 131 ratings |
| III 21 | Expedition: The Lion of Nubia | [3.46/5](https://www.goodreads.com/book/show/18040800) · 52 ratings |
| III 23 | Maxentius: The Nika Revolt | [3.43/5](https://www.goodreads.com/en/book/show/51909309-maxentius-vol-1) · 37 ratings |
| III 24 | Spartacus: The Life of a Roman Gladiator | [3.23/5](https://www.goodreads.com/book/show/2919271-spartacus) · 30 ratings |
| III 30 | Britannia | [3.38/5](https://www.goodreads.com/book/show/36473458) · 817 ratings |
| III 31 | Aquila | [3.46/5](https://www.goodreads.com/book/show/28582001-aquila) · 52 ratings |
| III 39 | Expedition: The Niangara Rebellion | [3.15/5](https://www.goodreads.com/series/155980-l-exp-dition) · 41 ratings |
| III 41 | Maxentius: The Augusta | [3.43/5](https://www.goodreads.com/book/show/31934512-l-augusta) · 21 ratings |
| III 45 | The Wicked + The Divine: 455 AD | [3.48/5](https://www.goodreads.com/book/show/34518177-the-wicked-the-divine) · 437 ratings |
| III 46 | Rome West | [3.11/5](https://www.goodreads.com/en/book/show/35585918-rome-west) · 157 ratings |
| II 009 | The Fallen | Insufficient independent support |
| II 021 | SINK: City of Killers | Insufficient independent support |
| II 027 | Chaotica: Spellbound | Insufficient independent support |
| II 035 | Hellwitch: The Forsaken | Small sample of 18 ratings without sufficient corroboration |
| II 063 | Kokou | Insufficient independent support |
| II 064 | Lime Dill Halloween | Insufficient independent support |
| II 079 | Devil Tales | Insufficient independent support |
| II 082 | Gore Shriek Delectus 2020 | Insufficient independent support |
| III 05 | Caesar’s Conquests | Insufficient independent support |
| III 16 | Falx | Insufficient independent support |
| III 19 | Julius Caesar: The Graphic Novel | Insufficient independent support |
| III 28 | Ben-Hur | Small sample of 13 ratings without sufficient corroboration |

### Verification

- Rendered all 120 pages. Checked PDF syntax, page geometry, internal destinations, bookmark targets, cover placement and ISBN check digits.
- Checked the four archive members and the two published checksums. A web access failure does not establish a broken link. Some historical figures remain dependent on the cited survey.
- The PDF retains structural tags, link descriptions and alternative text. The previous edition’s formal PDF/UA result does not carry over to this edition.

## [18.0-pre] - 2026-12-22

Every page, statement, link, and picture of Revision 17 was checked again, within the [limits](#verification-limits) listed at the end. All 323 entries keep their numbers.

### Added

- Listed all 95 horror hardcovers in *Prices at a glance*, p. 77. The earlier table showed 38.
- Printed the year for 110 editions, the page count for 95, and the ISBN for 26 that lacked them. For *John Carpenter’s Asylum*, *Lucio Fulci’s Zombie*, and *The Ogre Gods Saga* it is the year of the announcement.
- Named colorists and translators in the reading notes where a source credits them, and more creators in 23 hardcover entries. The index of creators now covers all four parts and 485 contributors, up from 332.
- Named the source of every cover picture on p. 115.
- Added panels on Caesar’s siege lines at Alesia and the cavalry mask from Kalkriese, pp. 82 and 84.
- Added the original prices of *Blackgas*, *From Hell*, *Neonomicon*, *Providence*, and *Wytches* beside the sellers’ figures, and the announced price of *Somna*.
- Added later offers of 2026-12-22. Book Palace asked £75 for *The Trigan Empire*, £62 for the deluxe *Wulf the Briton*, and £125 for its leather edition. Ben Templesmith’s store listed signed copies of *The Squidder* at US$79 with a sketch and US$195 with painted art.

### Changed

- Reset the whole guide on US Letter pages, in place of four page heights, with one layout for each kind of entry. It grew from 115 to 122 pages. No text is smaller than 7.5 points.
- Gave every page the same trim and bleed boxes. In Revision 17, 44 of the 115 pages had no bleed.
- Gave every edition line one order: publisher, binding and year, contents, page count, and ISBN.
- Labeled prices as sale, asking price, list price, preorder, or pledge. These labels replace *Sale*, *Price*, *Ask*, *List*, and *Open*.
- Gave every numbered hardcover an evidence grade, including *Blackgas*, *Conquest*, and *The Absolute Sandman*, which had none. Raised *The Fallen*, *By Chance or Providence*, *In the Dark*, *Salammbô*, and *Thermae Romae* from Medium to High.
- Rewrote the key to Parts II and IV, p. 45. *High* now also covers an edition identified by a creator, a distributor, an auction house, a specialist dealer, or a press report. A new row explains the condition grades that sellers use.
- Read the prices of 2026-12-12 again on 2026-12-22. An amount that changed carries its date. A price that could not be read again stands as surveyed.
- Named *Caligula*, *Neonomicon*, *Providence*, *The Eagles of Rome*, and *Murena* in the reader note, p. 3.
- Shortened the README and moved its price guidance and some of its edition notes into the guide.

### Removed

- Left out the README’s other comparisons of catalog records, ebook covers, and first printings.
- Removed the *Open* label, because every hardcover now has a price on record.
- Removed the link to Hake’s record for copy 1010 of *The Crow*. Its address no longer exists. The sale is printed in full on pp. 55 and 112.
- Left out progressive loading, which Revision 14 added. The file of 2026-12-17 had already lost it.

### Fixed

- Prices: *EC Epitaphs from the Abyss* is US$125. The brown-and-gold *Misty* exclusive is listed at £45. Rebellion lists *40 Years of Scream!* at £49.99. The five results from Heritage are now described as including the buyer’s premium, worked out from the amounts.
- Editions: corrected the standard cover of *Misty*, which shows blue-and-green rings, not a black cloak against red, and the box of *The Sixth Gun*, which is printed to look like a chained coffin but is not shaped like one. Identified the 2024 *Conquest* as a reprint, *Providence* Act 1 as the second printing by its indicia, the two signed hardcovers of *The Last Zombie*, the lettered *Wulf the Briton*, the reprints of *Nemesis the Warlock* and *Pim & Francie*, and the convention sale of the *Wytches* hardcover in 2015-07. Listed *Alix: The Black Claw* as a hardcover, although one index lists a softcover.
- Print runs: the publisher confirms the 66 copies of *The Fallen*. DSTLRY gives the signed edition of *Somna* both 400 and 300 copies. Of the 1,000 copies of *Atmospherics*, the artist counts 350 with a color painting. Copy 40 of *In the Dark* is numbered out of 1,100, not 100. The publisher limits the deluxe *Lime Dill Halloween* to 99 copies. Records differ on whether Richard Corben signed 1,000, 1,500, or 2,000 copies of *Bloodstar*.
- Contents: corrected the issues in *The Goon* Fancy Pants Edition, the 26 stories in *Sucker Bait*, and the art of *The Coffin*, which was drawn in black and white. Noted that DSTLRY gives one story in *Somna* both eight and 11 pages.
- Titles: *Afterlife with Archie*, Book One; *Black Magick*, Vol. 1: Awakening; *Colder Omnibus*; *Feral*, Vol. 1: Indoor Cats; *Frankenstein Alive, Alive!*; *Gore Shriek Delectus 2020*; *The Ogre Gods Saga*; *’Tain’t the Meat… It’s the Humanity!*; and *W0RLDTR33*, Vol. 1, without a subtitle.
- Credits: corrected the artists of *Fall of Cthulhu*, added Christopher Golden to the writers of *B.P.R.D.: Plague of Frogs*, credited Max Fiumara with issue 2 of *Blackgas 2*, and credited H. P. Lovecraft for the two stories adapted by Gou Tanabe. Named Julius Caesar as the original author of two adaptations. Corrected the spelling of Alfredo Alcala, Alejandro Aragon, and Minetaro Mochizuki.
- Stories: corrected the descriptions of *The Biologic Show*, *Dick Briefer’s Frankenstein*, *The Disciples*, *Frankenstein’s Womb*, *The Furry Trap*, *Gnomicide*, *Gore Shriek Delectus 2020*, *Haunted Horror*, *Heros the Spartan*, *Howard Nostrand’s Nightmares*, *John Carpenter’s Asylum*, *Kokou*, *Rachel Rising*, *The Squidder*, and *Strange Kiss*, the notes on *The Aeneid*, *Ben-Hur*, *Pax Romana*, *Prince Valiant*, *The Wicked + The Divine: 455 AD*, and *Wulf the Briton*, and the cards for *The Autumnal*, *Black Stars Above*, *Clive Barker’s Nightbreed*, *Coraline*, *Grendel, Kentucky*, *Hellblazer: Dangerous Habits*, *Hellboy Omnibus*, *The Kurosagi Corpse Delivery Service*, *The Last Halloween*, *The Low, Low Woods*, *MADK*, *Nailbiter*, *The Night Eaters*, and *The Walking Dead*. Smaller corrections of wording are not listed.
- History: added that Titus died in 81 CE and that his arch also marks the victory in Judaea, described Caesar’s circus as masonry instead of walled, placed the earlier arena at Capua near the amphitheater instead of under it, noted that the Capitoline wolf may originally have stood alone, and gave Barrow as the official name of Utqiaġvik until 2016.
- Pictures: replaced 41. Those of *Afterlife with Archie*, *Baltimore*, *Bob Powell’s Terror*, *Creepshow*, *The Crossroads at Midnight*, *Curse*, *The Damned*, *Damn Them All*, *Dead Romans*, *The Deviant*, *Dick Briefer’s Frankenstein*, *Dracula: A Symphony in Moonlight & Nightmares*, *Feral*, *Gideon Falls*, *I, Julius Caesar*, *The Low, Low Woods*, *My Friend Dahmer*, *Once & Future*, *The Red Mother*, *Rover Red Charlie*, *Salammbô*, *The Shadows of Thule*, *Wytches*, and *Year Zero* showed another edition, another printing, or an early design. Those of *Prison Pit*, *SINK*, *The High Cost of Dying*, *Sucker Bait*, *’Tain’t the Meat…*, *40 Years of Scream!*, and *The Walking Dead* had black patches. That of *28 Days Later* carried the mark of an online preview, that of *Hellraiser: Anthology* a shop’s mark, and that of *Hellspawn* a wide white border. That of *Alix: The Black Claw* was too small. Those of *Chilling Adventures of Sabrina*, *Cinema Panopticum*, *Hellboy: The Corpse and the Iron Shoes*, *Rachel Rising*, *Through the Woods*, and *Uzumaki* now come from the sources named on p. 115. The descriptions of other covers now say when they show a different edition.
- Links: replaced or removed 59 addresses that had failed or moved, opened another edition, did not support the words beside them, belonged to a comparison now left out, carried tracking codes, or had a shorter or more exact form. Caesar, Suetonius, and Procopius now open at Perseus, Fordham University, and Project Gutenberg, because the certificate of the earlier site lapsed on 2026-12-19. Where a publisher’s page does not print the ISBN, the number now opens a record that does.
- Accessibility: restored word spaces and whole words in the tagged text, matched each link description to its target, put headings before their pictures, and marked phrases in Latin and Irish.

## [17] - 2026-12-17

Issued on 2026-12-12 and corrected on 2026-12-15, twice on 2026-12-16, and on 2026-12-17. Prices were surveyed on 2026-12-12. All five files share one name, so use the [checksums](#pdf-checksums) to identify a copy. The corrected proof of 2026-12-15 repaired links and added the limit of both *Crow* sets and the ISBN of *By Chance or Providence*. The corrected proof of 2026-12-16 added the page count of *Alix: The Black Claw* and told the *Strange Kiss* scriptbook from the collection. The reference proof of the same day revised 32 pages, redirected 76 links, and added the auction example on p. 115. The file of 2026-12-17 changed the text order and the *Harrow County* link. It still prints 16 December on its cover.

### Added

- Added creator navigation and bookmarks for every numbered catalog card and collector edition in the [original Revision 17](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/ea29d89ad99ec11995ab02f3e05091e758d6fcc4).
- Added the 1,500-copy limit and shared extras for both *Crow* sets on p. 54. Dated the Hake’s sale to 2016-07-14.
- Added printing and cover checks for *Caesar’s Conquests*, *Ben-Hur*, and *Boudicca*, and records for *Gyo*, *The Goon*, *The Kurosagi Corpse Delivery Service*, and *The Chilling Archives* to the README.
- Added alternate sources for *Caesar’s Spy*, *Salammbô*, the denarius of 44 BCE, the papyrus of Hunefer, Aquileia, and the Arch of Titus.
- Added comparisons of ebook covers with print ISBNs and of the *Asterix* and *Wulf* bindings to the README.

### Changed

- Rebuilt both indexes, aligned the contents, and standardized edition details, credits, prices, and evidence grades across 323 entries.
- Revised the cover, reading paths, evidence key, indexes, and price comparisons on 32 pages without changing pagination.
- Replaced the blank lines on p. 115 with a worked auction example for *The Crow*. It separates a US$100 bid from the US$15 premium already included in the reported result.
- Redirected 76 links to alternate sources, including all 11 Goodreads cover links. The *Devilman* card opens the publisher’s hardcover record.
- Distinguished WorldCat searches from individual library records on pp. 3 and 107.
- Clarified how buyer’s premiums, condition, and copy numbers affect auction comparisons.
- Placed reading tools before page navigation in the text order of pp. 2–3, 24–25, 46, 77–78, 100, 102, and 106.
- Packaged the guide, README, changelog, and license together at the root of the ZIP.

### Fixed

- ISBNs: noted that the catalog page for *The Beauty* lists the ebook number. Linked *American Vampire* to its [paperback record](https://catalog.wake.gov/Record/727249), ISBN 9781401229740. Restored seller-reported ISBN 9780985196233 for *By Chance or Providence*. Its grade remained Medium.
- Titles and credits: noted catalog records that differ on the subtitle of *Sweet Tooth*, Vol. 1, and on the artist of the *Colder* omnibus, Juan Ferreyra. Restored six contributors to *Creepshow*: Jorge Corona, DaNi, Fran Galán, Erica Henderson, Marianna Ignazzi, and Adriano Lucas. Clarified Liam Cobb’s cover credit for *Spread* and the spelling of Umezu in *Cat Eyed Boy*.
- Page counts: corrected *Another* to 738 pages in paperback, the publisher’s figure. Its figure for the ebook is 720. Specified 64 pages for *Alix: The Black Claw*, whose binding remained unconfirmed, and identified the conflicting counts for *Boudicca*.
- Editions: distinguished the 48-page *Strange Kiss* scriptbook from the 72-page collection and recorded its two cover prices. Separated the 352-page deluxe *Wulf the Briton* from the 376-page leather edition, and their print runs. Told the Reskinned hardcover of *The Last Zombie* apart from the signed paperback.
- Editions: linked the issue list for *SINK* volume 3 to its campaign and the *Harrow County* cover to the hardcover record. Identified the 2025 imprint of *A Guest in the House*, the Johnny Craig reprint in *Shiver SuspenStories*, the later paperback covers in Part IV, and the edition of *The Cartoon History of the Universe II*. Told the source of the *Goon* cover apart from the edition its link opens.
- Prices: attributed the two prices for *40 Years of Scream!* and reclassified the £45 *Kokou* offer as a preorder. Linked the archived listing for *The Strange Tale of Panorama Island*. Distinguished nine completed sales across eight horror titles, including separate auction records for the two *Crow* sets.
- Prices: distinguished the brown-and-gold *Misty* exclusive from the standard cover, described as black and red. The price of the exclusive remained unverified. Revision 18 corrected both points.
- Counts: explained why 20 horror notes match catalog titles but only 19 match catalog ISBNs. Accounted for both Revision 10 substitutions.
- Text: distinguished Caesar’s Commius from Cammius in *The Last Battle*. Corrected the *Rome West* description, the first-printing reference on p. 60, the copyright credit on p. 107, navigation on pp. 114–115, and the earlier checksum instructions.
- Links: repaired those on pp. 34–37 and those for *Wytches*, *The Number*, *Event Horizon*, *Nocturnals*, *40 Years of Scream!*, Alesia, *Alix*, the UK *Asterix* editions, and Valiant’s *Britannia* collection. Clarified 18 title index links on pp. 108–110 and four page references on pp. 3 and 107.
- Corrected font and Unicode mappings and updated accessibility metadata.

## [16] - 2026-12-10

### Changed

- Reduced the guide from 119 to 115 pages and brought the PDF below 25 MB. Kept all 323 entries, both indexes, and the printed artwork sizes.
- Combined the Roman readings and edition notes shown below. Updated the contents, bookmarks, and cross-references.
- Moved the chronology to p. 114 and the worksheet to p. 115.

| Revision 15 | Revision 16 | Material |
| --- | --- | --- |
| 80–81 | 80 | *The Last Battle* and Caesar in Gaul |
| 82–83 | 81 | *The Eagles of Rome*, the court, and the Senate |
| 97–98 | 95 | *The Trigan Empire* and *Prince Valiant* |
| 110–111 | 107 | Edition notes, sources, and artwork credits |

### Removed

- Removed duplicate footer links and moved the “About this edition” history to this changelog.

## [15] - 2026-12-10

### Changed

- Replaced dated Goodreads ratings on 163 horror cards with 161 print ISBNs and two single-issue records. Revision 14 retains the ratings.
- Identified 27 references to repeated editions on p. 110 and clarified shared stories across collections.
- Updated the market table and the 38-title finder for 95 horror hardcovers. Eight entries documented sales, 86 recorded other prices, and one had no verified price.
- Specified bindings and price types for all nine numbered Roman hardcovers.

### Fixed

- Distinguished the 240-page *Crossed* hardcover from the 256-page C2E2 edition limited to 750 copies.
- Matched the US$101 winning bid for *The Eyes of the Cat* to its numbered hardcover.
- Included the buyer’s premium and two partially detached spines in the [*30 Days of Night* comparison](https://www.mycomicshop.com/search?IID=13438211).
- Flagged conflicting accounts of the print run for copy 40 of *In the Dark* and the binding of Ward Lock’s *Alix*.
- Flagged the unconfirmed *Misty* exclusive price. Revision 17 corrected the colors of the exclusive, and Revision 18 those of the standard cover.

## [14] - 2026-12-06

### Added

- Added *Rome by date* on p. 118 with paired readings for [Alesia](https://musee-archeologienationale.fr/en/node/1592), [Teutoburg Forest](https://www.kalkriese-varusschlacht.de/en/museum-park/exhibitions/the-varus-battle-exhibition.html), [Pompeii](https://whc.unesco.org/en/list/829/), and [Constantinople](https://archive.org/details/historyoflaterr02buryuoft/page/39).
- Added *A hardcover in hand* on p. 119 with two examples and six lines for recording a copy’s condition, signatures, fees, and limitation number.
- Added Gabriel Andrade, Warren Ellis, Max Fiumara, and David Lapham to the creator index. Linked Garth Ennis and Jacen Burrows to their opening books.

### Changed

- Linked the paired covers to their reading notes and enabled progressive loading in compatible viewers.
- Replaced obsolete photo captions with reading questions and revised the openings for *Rover Red Charlie*, *Gyo*, and *Wolf Moon*.
- Labeled the median rating of 4.04/5 and the observation dates. Of 163 cards, three had fewer than 100 ratings and 44 had at least 10,000.
- Replaced the *Blackgas* image in the final proof with [Comic Cavalcade’s wraparound cover](https://cdn.shopify.com/s/files/1/0230/7913/products/bgastpb.jpeg?v=1571265159). The front cover now prints at 492 ppi.

### Fixed

- Distinguished H. P. Lovecraft’s prose from Gou Tanabe’s adaptations and artwork in [*The Shadow Over Innsmouth*](https://www.penguinrandomhouseretail.com/book/?isbn=9781506736037) and [*The Call of Cthulhu*](https://prhcomics.com/book/?isbn=9781506741406).
- Separated the [*Blackgas* solicitation](https://www.comcav.net/collections/best-sellers/products/warren-ellis-blackgas-tpb) from a dealer offer and identified the [sequel artists](https://www.comics.org/series/25339/overview/).
- Corrected the [Ganymede setting](https://blackmaskstudios.com/the-disciples/) and [exclusive hardcover](https://blackmaskstore.com/collections/limited-editions/products/copy-of-lcsd-2016-the-disciples-hardcover) for *The Disciples* and linked the [*Strange Kiss* hardcover](https://www.mycomicshop.com/search?TID=15756961).
- Restored the [signed *Event Horizon: Dark Descent* listing](https://web.archive.org/web/20261027153732/https://idwpublishing.com/products/event-horizon-dark-descent-idw-exclusive-signed-hardcover). The 2026-10-27 capture showed US$49.99 and sold-out status.
- Distinguished the 2021 *Something Is Killing the Children* slipcase from the [2022 foil variant](https://prhcomics.com/book/?isbn=9781684158706).
- Identified the [2016 debut](https://sdccblog.com/2016/07/idw-unveils-san-diego-comic-con-exclusives-debuts/) of the signed *Underwater Welder* and the blank limitation number on the [dealer’s copy](https://stuartngbooks.com/products/the-underwater-welder-limited-signed-and-numbered-edition).
- Clarified Druillet’s treatment of Carthage, the [*Salammbô* dimensions](https://www.penguinrandomhouse.com/books/598820/salammbo-by-written-and-created-by-philippe-druillet/), and the *Asterix* paperback covers. Separated the setting of *Thermae Romae* from the later [Baths of Caracalla](https://www.turismoroma.it/en/node/1108).
- Added the requested credit for [Getty’s Caesar portrait, 75.AA.46](https://www.getty.edu/art/collection/object/103T1E) under its [image guidelines](https://www.getty.edu/projects/open-content-program/faqs/).
- Linked nine titles to edition records while keeping separate Goodreads links for scores. These included *Another*, *The Beauty*, *Cat Eyed Boy*, *Clean Room*, *Dangerous Habits*, *Panorama of Hell*, *Providence*, *Witch Doctor*, and *B.P.R.D.: Plague of Frogs*.
- Corrected links to catalog columns, added descriptive index labels, and restored missing spaces in tagged text.
- Corrected the count of images at or above 300 ppi from 292 to 300. The new *Blackgas* cover brought it to 301 of 377.

## [13] - 2026-12-06

### Added

- Added a page of sources and cover credits with the Caesar portrait attribution and a [Getty Open Content](https://www.getty.edu/projects/open-content-program/) reference.
- Added 48 alphabetical jumps and matching bookmarks across the title and creator indexes.

### Changed

- Standardized pages to four heights at a width of 612 points. Enlarged small text and navigation targets where space allowed.
- Moved the title index to pp. 112–114 and the creator index to pp. 115–117. Retained the compilation notes on p. 110.
- Reduced the 117-page PDF below 25 MB without resampling the retained artwork.

### Removed

- Removed 30 contextual photographs from 60 locations, along with empty frames, obsolete captions, and links. Kept all 323 entries, the covers, and the Caesar portrait.
- Removed the standalone `SHA256SUMS` file. The package retained the PDF, [README](README.md), changelog, and [license](LICENSE).
- Withdrew the PDF/UA-1 declaration pending validation. The file of 2026-12-17 carries it again.

### Fixed

- Repaired overlapping links, bookmark positions, missing accessibility tags, figure boundaries, and reading order.
- Corrected the document metadata and added page references to links on the cover and part openers.

## [12] - 2026-12-03

### Added

- Added two-column section lists to the part openers and a 0.125-inch bleed to the cover color and part tabs.
- Published the README, changelog, and [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/legalcode.txt) on GitHub on 2026-12-04.

### Changed

- Redesigned the cover and aligned all four part openers, page ranges, and headings.

### Fixed

- Corrected rating dates, the Davis index order, E. M. Carroll’s initials, and the crowded *Conquest* row on p. 109.

## [11] - 2026-12-03

### Changed

- Replaced two low-resolution covers, set badges and revision labels in 7-point type, and rewrapped a Part IV paragraph.

## [10] - 2026-12-03

### Changed

- Replaced Part I notes 04 and 07 with titles already in the catalog, bringing the total to 173 distinct titles.

## [9] - 2026-12-03

### Changed

- Replaced 22 catalog cards based on ratings and readership.
- Replaced Part I notes 11, 18, 20, and 21 and Part III entry 44.

## [1–8] - 2026-12-01

### Added

- Added Part III entries 43–46, three photographs, and a Roman horror reading path.
- Added the *Britannia* hardcover to Part IV.
- Dated the price and rating observations.
- Added a PDF/UA-1 declaration, later withdrawn in Revision 13.

### Changed

- Reduced catalog listing types to three and checked Part IV against its sources.

### Fixed

- Corrected references, an ISBN, a date, page counts, credits, captions, reading notes, and both indexes.

## First compilation - 2026-11

### Added

- Combined *Reading Horror* and *Reading Rome* from November 2026 with *Rare Independent Horror Hardcovers* dated 2026-11-23.
- Added Part IV, *Collecting Rome*, with nine hardcovers on 2026-11-25.

### Removed

- Excluded five of 180 *Reading Horror* titles, 30 of 125 *Rare Independent Horror Hardcovers*, and three of 45 *Reading Rome* selections. This left 175 horror reading titles before Revision 10.

## Earlier changes - date and revision unrecorded

### Changed

- Replaced ten covers, updated the condition note for Part II entry 017, and standardized dates, titles, and edition terms.

### Removed

- Removed obsolete cross-references.

### Fixed

- Repaired two MyComicShop links.

## PDF checksums

Each SHA-256 identifies an unmodified PDF. Adding annotations changes the checksum. Use the [verification instructions](README.md#verification) for the current audited edition (Revision 18.2).

| Revision and copy | File name | Bytes | SHA-256 |
| --- | --- | --- | --- |
| 18.2 · 2026-12-29 audited 135-page 288-entry PDF/X-4 & PDF/UA-1 >407 ppi linearized edition | `Reading_and_Collecting_Horror_and_Rome_Rev18.pdf` | 21,556,275 | `c88c26a3e30b3dbd81cfd574c069467b200460bdf0bedc7b9c1afd195048d2eb` |
| 18.1 · 2026-12-29 audited 135-page 288-entry linearized print-ready edition | `Reading_and_Collecting_Horror_and_Rome_Rev18.pdf` | 23,758,096 | `8d80ae50d5e80d5b5cf666c6a9af7a95bbbff71c9f9670b513e828aa2c60ba7b` |
| 18 · 2026-12-28 selected edition | `Reading_and_Collecting_Horror_and_Rome_Rev18.pdf` | 20,449,151 | `2267d0772f05cae09e8c0f71585df655843e61cf0501c6b4563ad9db32462c65` |
| 18 · 2026-12-22 | `Reading_and_Collecting_Horror_and_Rome_Rev18.pdf` | 24,808,798 | `61476c06513a4b6856f1c0b165660000fb35ba97eaa60af4f49a93b848e79478` |
| 17 · 2026-12-17 reading order and links | `Reading_and_Collecting_Horror_and_Rome_Rev17.pdf` | 24,127,585 | `c7d324f1cf118237af04a5e39de138191923d0258247c2bebe4ef9b48b5e8647` |
| 17 · 2026-12-16 reference proof | `Reading_and_Collecting_Horror_and_Rome_Rev17.pdf` | 24,127,492 | `ea65e02bbf9a65fbbc8409dbc55d406984212bfaa7bc02120eb3f3abd5cce63c` |
| 17 · 2026-12-16 corrected proof | `Reading_and_Collecting_Horror_and_Rome_Rev17.pdf` | 24,125,013 | `0d4dd2a5812a934864c8485d0c8073bf4c1719879ba4deb4e8c0c023f787ae9d` |
| 17 · 2026-12-15 corrected proof | `Reading_and_Collecting_Horror_and_Rome_Rev17.pdf` | 24,104,624 | `e875eb555ab68642a0f3cc36b84e58fe4f1a784dfd8eb9d975559a5e0784358b` |
| 17 · 2026-12-12 original | `Reading_and_Collecting_Horror_and_Rome_Rev17.pdf` | 24,122,777 | `6f3c7246c2b7b4569df87028541dedbac58ffe8a88c888229a8342dd2e011a50` |
| 16 | `Reading_and_Collecting_Horror_and_Rome_Rev16.pdf` | 24,338,634 | `72cfb5f20ec41ef44509f799d27403179f03e320691cf49371609c33dd8ea215` |
| 15 | `Reading_and_Collecting_Horror_and_Rome_Rev15.pdf` | 26,331,396 | `fb624bcd2905ad133b0807d1d0bddc5a509ad77e6a585df6ab13255164d0abcd` |
| 14 · final proof | `Reading_and_Collecting_Horror_and_Rome_Rev14.pdf` | 23,943,820 | `bb7c4a13f16fd7131dbb0116a354cfb0716bbb9ee3b480d1e9d0bbd33433c459` |
| 14 · [earlier publication](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commit/e5cd0622658b1db5432bb3717a18c98ed48fe356) | `Reading_and_Collecting_Horror_and_Rome_Rev14.pdf` | 23,558,729 | `ec4faf07ead08f3ab152eb548c25c5b2be28d89dd2851fd3dc234981a0c1cd1a` |
| 13 · final | `Reading_and_Collecting_Horror_and_Rome_Final.pdf` | 24,781,144 | `c088c20bada507ab1d900bec2649dd69f6b3b136c4e24057383895547f21e071` |
| 13 · structural optimization | `Reading_and_Collecting_Horror_and_Rome_Final.pdf` | 24,780,687 | `2c7deeccaf784833e4d07584c5ae137d462a1223fabb0e3dda7d8810334ba064` |
| 13 · index navigation | `Reading_and_Collecting_Horror_and_Rome_Final.pdf` | 24,939,788 | `9bad6b63e55820cea4540b65790876f56116fdc72955060f75406aee58da779a` |
| 13 · standardized digital edition | `Reading_and_Collecting_Horror_and_Rome_Final.pdf` | 24,799,374 | `32897466c5b32c9bf1af562efe989f53d4ebbb04915b4399b8ab6a7c54bd6c9e` |
| 12 | `Reading_and_Collecting_Horror_and_Rome.pdf` | — | `e2041eac7373a5aaa61f42b0a020285af79977a450b50c1c708e396c2c1ab07f` |

## Verification limits

### Current audited edition (Revision 18.2)

- **Dual prepress and accessibility profile (`PDF/X-4` + `PDF/UA-1`)**: The PDF aligns with ISO 15930-7 (`PDF/X-4`) prepress exchange rules—embedding a `Coated FOGRA39` (ISO 12647-2) CMYK `/GTS_PDFX` `OutputIntent`, ICC-calibrated `sRGB` and `sGray` color spaces across all 135 pages and all 287 raster XObjects (`0` uncalibrated device colors), nested page boxes (`MediaBox = CropBox = BleedBox [0 0 630 810]` enclosing `TrimBox [9 9 621 801]` with `/ArtBox` omitted), `/Trapped /False`, 100% embedded TrueType fonts, and uncompressed XMP `pdfxid:GTS_PDFXVersion` and `dc:rights` metadata—while retaining 412 `/XYZ` bookmarks and 4,292 invisible-border (`/Border [0 0 0]`) interactive `/Link` annotations for ISO 14289-1 (`pdfuaid:part=1`) universal accessibility. If an automated press RIP enforces strict non-interactive ISO 15930-7 §6.12 rules prohibiting `/Link` annotations inside `BleedBox`, strip `/Annots` from a press-only copy before imposition.
- **External web records and market snapshots**: Ratings and prices reflect dated December 2026 snapshots. Some external storefronts block automated crawlers, require sign-in or expire after a copy sells; auction realizations and dealer offers describe specific copies on specific dates.
- **Physical copy verification**: Valid ISBN-10 and ISBN-13 check digits do not guarantee binding state or impression number where publishers reused numbers across reprints or where secondary catalogs disagree (such as the 1971 Ward Lock *Alix: The Black Claw* and 1974 Brockhampton *Asterix and the Laurel Wreath*). Inspect the physical boards, indicia and limitation page in hand.
- **Accessibility testing**: Structural tags, bijective `/ParentTree` mappings, table headers (`/Scope /Column`), non-overlapping link targets and 352 descriptive `/Figure` `/Alt` strings are machine-verified, which complements rather than replaces testing with assistive reader software.

### Historical notes (Revisions 17 to 18.0)

- On 2026-12-22 (Revision 18.0-pre), 133 of 684 external addresses refused automated crawler requests (compared with 146 of 614 on 2026-12-16); unaffected bibliographic details were corroborated from secondary library or publisher records.
- In earlier 323-entry editions prior to the Revision 18.0 `3.50/5` selection cutoff, no reliable page count was confirmed for 28 horror hardcovers and five reading entries, no edition-specific ISBN was confirmed for 38 entries, no publication year was confirmed for *Hellwitch: The Forsaken*, and *Strange Kiss* used a small source image before both entries were excluded in Revision 18.0.

[Unreleased]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/compare/main...HEAD
[18.2]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/releases/tag/v18.2
[18.1]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/releases/tag/v18.1
[18.0]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commit/7d8056d9122dfe992be681246ba950dd2b92b616
[18.0-pre]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[17]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/ea29d89ad99ec11995ab02f3e05091e758d6fcc4
[16]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[15]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[14]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commit/e5cd0622658b1db5432bb3717a18c98ed48fe356
[13]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[12]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[11]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[10]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[9]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
[1–8]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/commits/main
