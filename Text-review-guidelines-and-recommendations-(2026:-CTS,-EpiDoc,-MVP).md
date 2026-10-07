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
- [ ] **Contents:** Adding volume contents for multiword volumes may included in <biblScope n="contents"> if useful.
- [ ] **Series information:** Record the series in `<series>`, where applicable.
- [ ] **Source links:** Check that references point to the correct source edition and location.

### Editorial Practice and Citation Structure

- [ ] **Editorial declaration:** Confirm that the correction method, status, and description accurately describe the text’s preparation.
- [ ] **CTS pointer pattern:** Check the citation level, `matchPattern`, `replacementPattern`, and explanatory text against the actual body structure.
- [ ] **Reference states:** Check that `<refState>` entries describe the citation hierarchy; review obsolete or commented-out declarations.
- [ ] **Citation structure:** Check the `<citeStructure>` hierarchy, paths, delimiters, and attributes against the actual divisions and citation base.
- [ ] **Consistency of citation declarations:** Ensure all reference declarations describe the same citation system. Use lowercase.

### Languages and Revision History

- [ ] **Language declarations:** Check that the listed languages reflect the file’s contents and use the appropriate identifiers, such as `eng`, `lat`, `grc`, and `fra`.
- [ ] **Revision history:** Record relevant changes with accurate `who`, `when`, and descriptions.

### Final Checks

- [ ] **XML and formatting:** Check well-formedness, element and attribute spelling, nesting, indentation, and unintended whitespace changes.