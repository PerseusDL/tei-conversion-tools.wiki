#Short version

Significant changes may indicate the need for a new CTS URN. Exactly when a new URN is required is ultimately the decision of the Perseus editorial board and if you are unsure [please check first](Questions-and-Decisions,-Asking-and-Reaching). Update from P4 to P5/Epidoc/CTS *does* require a new URN. 
  - If your change warrants a new URN:
    1. reserve the new URN in the Catalog and update the tracking   
    2. change the filename to reflect a new URN.
    3. Add MODS file for new URN to catalog_pending

See below for more information on these steps. 

# Long version

The current policy when updating a text to CTS/EpiDoc compliance is to make those edits in the same file, [tracked by Git](Github-Workflows-and-Etiquette). 

After completing edits, reserve a new URN for the edition using [the form designed for the Perseus Catalog](http://catalog.perseus.org/cite-collections/forms). 

Rename the file being worked on using the new URN that you've reserved, and insure that any internal references in the file to the URN have been updated, [particularly any n attributes referring to the URN](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/batch-add-urn-n-attribute.xsl).

Add MODS file for new URN to catalog_pending:
  1. Find the MODS file for the original version in the https://github.com/PerseusDL/catalog_data repository (these are kept in a directory structure organized by textgroup and work so they should be easy to find)
  1. copy this file, named according to the __new__ version into the directory for the author in the https://github.com/PerseusDL/catalog_pending directory, it for the new version (naming convention is  textgroup.work.version.mods.xml e.g. tlg0008.tlg001.perseus-grc2.mods.xml)
  1. make sure the schema version referenced in the parent mods:mods element is version 3.6, and update it to that if not: ```<mods:mods xmlns="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:mods="http://www.loc.gov/mods/v3" xsi:schemaLocation="http://www.loc.gov/mods/v3 http://www.loc.gov/standards/mods/v3/mods-3-6.xsd">```
  1. change the `mods:identifier` element with the old URN into a `mods:relatedItem @type='preceding'` element  e.g  change  ``` <mods:identifier type="ctsurn">urn:cts:greekLit:tlg0008.tlg001.perseus-grc1</mods:identifier>``` into ```<relatedItem type="preceding" otherTypeURI="tlg0008.tlg001.perseus-grc1"/>```
  1. add a new `mods:identifier @type="ctsurn"` element for the new urn.  E.g.
```<mods:identifier type="ctsurn">urn:cts:greekLit:tlg0008.tlg001.perseus-grc2</mods:identifier>```
  1. commit and push the new file to the catalog_pending repository      

[Update the tracking file](Tracking-Data).

Upon completion, [send a pull request](Github-Workflows-and-Etiquette) for your new changes. 

# Link version

[Form to reserve Perseus Catalog URNs](http://catalog.perseus.org/cite-collections/forms)

[Link to batch add URN script](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/batch-add-urn-n-attribute.xsl)

[Link to fix work URN script](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/fix-workUrn.xsl)