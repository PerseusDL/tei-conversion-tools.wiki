Deprecated. `<speaker><sp></sp></speaker>` is preferred.

***

Some texts have speeches marked up using the `<speaker><sp></sp></speaker>` structure where the contents of speeches cross the citation hierarchy. 

In these cases the approach we have been taking has been to remove the `<speaker><sp></sp></speaker>` and wrap the child '<p/>` or '<l/>' tags with '<said/>` tags which identify the speaker of the line in the `@who` attibute using the `xml:id` of the speaker from the `<castList/>` element in the header for the text.

You can use the [speakerstosaid.xslt](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/speakerstosaid.xsl) transformation to do this, found in the xslt directory of this repo.  But note that it's currently imperfect in the following ways:

1. It creates xml:ids on the roles in any existing `castItem` elements from the text content of these elements, but doesn't verify that they are valid xml:id values

2. If the text doesn't already contain `castItem` elements it won't create them

3. When creating the `@who` attributes on the `said` tags it just creates these from the text content of the parent `speaker` elements and doesn't cross-check to be sure corresponding `role`s are defined in `castList/castItem` elements.
