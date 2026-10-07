> [!NOTE]
> Apply the checks relevant to the file and source edition. The markup examples illustrate project conventions, not changes required in every text. This checklist is a sample review and does not cover every encoding nuance.

## Table of Contents

- [TEI Header Review Checklist](#tei-header-review-checklist)
  - [Schema and Root Element](#schema-and-root-element)
  - [Title, Authorship, and Credits](#title-authorship-and-credits)
  - [Publication and Licensing](#publication-and-licensing)
  - [Source Bibliography](#source-bibliography)
  - [Editorial Practice and Citation Structure](#editorial-practice-and-citation-structure)
  - [Languages and Revision History](#languages-and-revision-history)
  - [Final Checks](#final-checks)
- [TEI Body Conversion Checklist](#tei-body-conversion-checklist)
  - [Language and Version Identification](#language-and-version-identification)
  - [Divisions and Citation Structure](#divisions-and-citation-structure)
  - [Milestones](#milestones)
  - [Headings and Paragraphs](#headings-and-paragraphs)
  - [Quotations and Apostrophes](#quotations-and-apostrophes)
  - [Numbers and Roman Numerals](#numbers-and-roman-numerals)
  - [Notes and Dates](#notes-and-dates)
  - [Characters and Stray Marks](#characters-and-stray-marks)
  - [Source Fidelity and Critical Markup](#source-fidelity-and-critical-markup)
  - [Validation](#validation)

## TEI Header Review Checklist

### Schema and Root Element

- [ ] **Schema declaration:** Check that the EpiDoc schema URL uses the appropriate host and HTTPS, and that `schematypens` is correct.
- [ ] **Root element:** Check the `<TEI>` namespace.

### Title, Authorship, and Credits

- [ ] **Title and authorship:** Verify the work title, author, editors, translators, roles, and certainty attributes in `<titleStmt>`. Use the print title(s) for the edition/translation rather than regularizing with a canonical name.
- [ ] **Project credits:** Verify sponsors, principal investigator, responsibility statements, and funding information.

### Publication and Licensing

- [ ] **Publication information:** Check the publisher, publication place, authority, release date, and associated attributes.
- [ ] **Filename identifier:** Ensure `<idno type="filename">` records the intended XML filename.
- [ ] **Availability and licensing:** Check that the licence text and target URL are present and agree.

### Source Bibliography

- [ ] **Source bibliography:** Verify the source title, editors, translators, publication place, publisher, and date.
- [ ] **Volume information:** Record the volume in `<biblScope unit="volume">`, where applicable.
- [ ] **Contents:** Record the contents of multi-work volumes in `<biblScope n="contents">` if useful.
- [ ] **Series information:** Record the series in `<series>`, where applicable.
- [ ] **Source links:** Check that references point to the correct source edition and location.

### Editorial Practice and Citation Structure

- [ ] **Editorial declaration:** Confirm that the correction method, status, and description accurately describe the text’s preparation.
- [ ] **CTS pointer pattern:** Check the citation level, `matchPattern`, `replacementPattern`, and explanatory text against the actual body structure.
- [ ] **Reference states:** Check that `<refState>` entries describe the citation hierarchy; review obsolete or commented-out declarations.
- [ ] **Citation structure:** Check the `<citeStructure>` hierarchy, paths, delimiters, and attributes against the actual divisions and citation base.
- [ ] **Consistency of citation declarations:** Ensure all reference declarations describe the same citation system. Use lowercase citation-level labels, such as `chapter`, `book`, and `section`.

### Languages and Revision History

- [ ] **Language declarations:** Check that the listed languages reflect the file’s contents and use the appropriate identifiers, such as `eng`, `lat`, `grc`, and `fra`.
- [ ] **Revision history:** Record relevant changes with accurate `who`, `when`, and descriptions.

### Final Checks

- [ ] **XML and formatting:** Check well-formedness, element and attribute spelling, nesting, indentation, and unintended whitespace changes.

## TEI Body Conversion Checklist

### Language and Version Identification

- [ ] **Language:** Check the text’s language identifier and tag passages in other languages.
  - Main text: `<text xml:lang="eng">`
  - Greek passage: `<foreign xml:lang="grc">...</foreign>`

- [ ] **Greek encoding:** Convert remaining Ancient Greek Beta Code to Unicode, including in notes and quotations.

- [ ] **Version identification:** Check that the body’s citation base and wrapper URN agree with the filename and header.
  - `<body xml:base="urn:cts:latinLit:phi1351.phi001.perseus-lat2">`

### Divisions and Citation Structure

- [ ] **Edition or translation wrapper:** Check the wrapper type, language, and CTS URN.
  - Edition: `<div type="edition" xml:lang="lat" n="urn:cts:latinLit:phi1351.phi001.perseus-lat2">`
  - Translation: `<div type="translation" xml:lang="eng" n="urn:cts:latinLit:phi1351.phi001.perseus-eng3">`

- [ ] **Division markup:** Update older division types.
  - Before: `<div type="chapter" n="4">`
  - After: `<div type="textpart" subtype="chapter" n="4">`

- [ ] **Numbering and completeness:** Check division numbering and order, and identify missing or duplicated divisions. Preserve intentional gaps in abridged editions.

- [ ] **Text breaks:** Verify division boundaries against the print, checking for incorrectly combined or split sections and misplaced automatically inserted breaks.

- [ ] **Division citation bases:** Check `xml:base` at each level of the hierarchy.
  - Chapter: `<div type="textpart" subtype="chapter" xml:base="urn:cts:latinLit:phi1351.phi001.perseus-lat2" n="4">`
  - Section: `<div type="textpart" subtype="section" xml:base="urn:cts:latinLit:phi1351.phi001.perseus-lat2:4" n="1">`

- [ ] **Citation compatibility:** Ensure nesting agrees with the header’s citation declarations.

### Milestones

- [ ] **Placement:** Check that milestones occur within paragraphs at the correct point, rather than at the end of the preceding paragraph.

- [ ] **Identification and sequence:** Check `unit`, clear `n` values, and numbering against the source.
  - `<p>Text... <milestone unit="section" n="2"/> Text...</p>`

### Headings and Paragraphs

- [ ] **Headings:** Verify wording, placement, and rendering against the print. Preserve the edition’s title.
  - `<head rend="align(center)">De Vita et Moribus Iulii Agricolae</head>`

- [ ] **Paragraph boundaries:** Verify printed paragraph breaks. Separate `<p>` elements required by section divisions may represent a continuing printed paragraph.

- [ ] **Rendering:** Check indentation and any exceptions.
  - Indented paragraph: `<p rend="align(indent)">Text...</p>`
  - A section continuing a printed paragraph may use `<p>` without indentation.

- [ ] **Whitespace:** Preserve word separation when changing line wrapping or inline markup.

### Quotations and Apostrophes

- [ ] **Quotation markup:** Check quotation boundaries, nesting, and language. `type` attributes are optional.
  - Spoken quotation: `<q rend="double">Text...</q>`
  - Citation: `<quote rend="single" xml:lang="grc">Text...</quote>`

- [ ] **Continuing quotations:** When a `<q>` or `<quote>` spans multiple containers, encode separate segments and include `merge` in the `rend` value on continuation segments.
  - First segment: `<q rend="single">Text...</q>`
  - Continuation: `<q rend="single; merge">Text...</q>`

- [ ] **Quotation rendering:** Review `single`, `double`, `align(blockquote)`, `spacing`, and `smallcaps` as appropriate. Remove literal quotation marks when markup supplies them.

- [ ] **Apostrophes:** Replace straight text apostrophes with `’` (U+2019), preserving quotation marks used in XML syntax.

### Numbers and Roman Numerals

- [ ] **Roman numerals:** Check `<num>` markup, accurate `n` values, lowercase Unicode characters, overlines, and `rend="smallcaps"`. Remove underscores or obsolete notation.
  - `<num n="800" rend="smallcaps">dccc</num>`
  - `<num n="800000" rend="smallcaps">ⅾ̅ⅽ̅ⅽ̅ⅽ̅</num>`

- [ ] **Greek numerals:** Mark Greek numerals with `xml:lang="grc"` and keep them distinct from Roman numerals.

### Notes and Dates

- [ ] **Notes:** Preserve content and attachment to the correct passage. Review older attributes and assign responsibility where possible; placement is optional.
  - `<note place="inline" resp="perseus">Text...</note>`

- [ ] **Dates:** Check that `when` agrees with the displayed date.
  - `<date when="0093">A. D. 93</date>`

### Characters and Stray Marks

- [ ] **Hyphens and digits:** Check disconnected hyphens, remnants of line-end hyphenation, and stray page or footnote numbers. Preserve meaningful characters.

- [ ] **Unicode and diacritics:** Check unexpected symbols, replacement characters, malformed sequences, and meaningful diacritics against the print.

- [ ] **Legacy entities:** Replace obsolete named entities and decimal or hexadecimal character references with Unicode where appropriate. Preserve required XML escaping.
  - Character reference: `&#x2019;` → `’`
  - Required escaping: `&amp;` for a literal ampersand.

### Source Fidelity and Critical Markup

- [ ] **Source fidelity:** Verify wording, word order, spelling, punctuation, and abbreviations against the particular edition. Check suspected errors against the print before correcting them; preserve intentional editorial readings.

- [ ] **Critical markup:** Check square brackets, angle brackets, daggers, and other editorial signs against the edition’s conventions. Encode their meaning appropriately and avoid omitted or duplicated signs.
  - Editorial intervention: `<add>...</add>` or `<del>...</del>`, as appropriate.
  - Paired alternatives: `<choice>...</choice>` with appropriate child elements.

- [ ] **Text preservation:** Compare old and new text for unintended additions, omissions, or alterations, accounting for markup and formatting changes.

### Validation

- [ ] **XML:** Check well-formedness, element and attribute spelling, and nesting.
- [ ] **Schema:** Validate against the declared EpiDoc schema.
- [ ] **Citations:** Confirm that citation patterns resolve to the intended divisions.