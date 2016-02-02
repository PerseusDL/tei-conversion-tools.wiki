# Existing XSLT

## Generic XSLTs
- `entities.xslt` : Copy the document which in turn resolves the entities
- `divX.xslt` : Converts div1, div2, div3 to div and moves div{X}'s @type to div/@subtype
- `generic_div.xsl` : Converts most of classical P4->Epidoc issues and add some more tags for further editing
- `text_n_to_epidoc_div.xsl` : Generate a div[@type='edition'] using the filename for urn

# Prose
- `milestone_in_p_to_seg.xsl`
- `milestone_p_to_seg.xsl` : If p are numbered and contain end and start of subreferences, milestone in p are changed to seg
- `milestones_to_divs.xsl` : **Deprecated**
- `milestone_to_div_new_version.xsl` : Convert direct milestone children of div to epidoc divs.

## Plays and Drama
- `castList_to_personLit.xsl` : 
- `speakerstosaid.xsl`

## Numbering
- `line_numbering.xsl` : Numbers lines
- `pnumber.xs`l : Numbers paragraph

## Text specific 

## Project specific
- IRT-p4top5_eagle.xsl

- nameregatttoregelem.xsl
- sic_to_choice.xsl
- lemma_to_app.xsl
- stoa0255.xsl
- phi1017.xsl
