# Long version

The current policy when updating a text to CTS/EpiDoc compliance is to make those edits in the same file, [tracked by Git](Github-Workflows-and-Etiquette). 

After completing edits, reserve a new URN for the edition using [the form designed for the Perseus Catalog](http://catalog.perseus.org/cite-collections/forms). 

Rename the file being worked on using the new URN that you've reserved, and insure that any internal references in the file to the URN have been updated, [particularly any n attributes referring to the URN](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/batch-add-urn-n-attribute.xsl).

[Update the tracking file](Tracking-Data).

Upon completion, [send a pull request](Github-Workflows-and-Etiquette) for your new changes. 

# Link version

[Form to reserve Perseus Catalog URNs](http://catalog.perseus.org/cite-collections/forms)

[Link to batch add URN script](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/batch-add-urn-n-attribute.xsl)

[Link to fix work URN script](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/fix-workUrn.xsl)