By invalid XML, we mean a basic structural problem in the XML markup--problematically formatted data. By incomplete XML, we mean a problem with the content of the file--missing data. 

When confronted with invalid XML or if you notice that data appears to be missing within a text, making it incomplete, whether in an XML file or in [a tracking file](Tracking-Data), **try not to panic.** Most probably, the steps required to make the XML valid or complete are not very long or difficult, although they may be somewhat or entirely manual. 

#Invalid XML

##Possible reasons for:

* Information has been stripped from the header. Often, the Perseus DTD declaration was deleted, e.g. `<!DOCTYPE TEI.2 PUBLIC "-//TEI P4//DTD Main DTD Driver File//EN" "http://www.tei-c.org/Guidelines/DTD/tei2.dtd" [
<!ENTITY % TEI.XML "INCLUDE">
<!ENTITY % PersProse PUBLIC "-//Perseus P4//DTD Perseus Prose//EN" "http://www.perseus.tufts.edu/DTD/1.0/PersProse.dtd" >
%PersProse;
]>`. 

* An element (or multiple) remains open that should be closed.

* A find-and-replace operation created something very invalid and unusual. 

* Other. 

##Fixing

1) [Enter an issue](https://guides.github.com/features/issues/) in the canonical repo of the text you're editing. If you know what script or process caused the problem, mention that. 

2) Open in [Oxygen XML Editor](http://www.oxygenxml.com/). If it's easily apparent what's causing the invalidity, feel free to fix. For example, if the Perseus DTD header has been stripped but the EpiDoc declaration (`<?xml-model href="http://www.stoa.org/epidoc/schema/latest/tei-epidoc.rng" schematypens="http://relaxng.org/ns/structure/1.0"?>`) hasn't yet been added, do that. For more complex problems, remember that you can [use Oxygen XML editor to find and replace within directories](http://mirror.oxygenxml.com/doc/ug-developer/index.html#topics/find-and-replace-text-in-files.html). You may need to [assign and update a new URN](Assigning-and-Updating-URNs). If you've fixed the problem and the file is now valid XML, proceed to step 7. Otherwise, proceed to step 3. 

3) If it's less clear what's causing the invalidity, [look at an old commit](https://www.atlassian.com/git/tutorials/viewing-old-commits/) within [the Git history](http://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) of the file you're concerned about. Is the XML still invalid? If so, proceed to step 4. If not, proceed to step 6.

4) [Find a pre-Github migration copy of the file from the CVS repo](Finding-Data-(including-legacy-versions)). Is the XML still invalid? If so, proceed to step 5. If not, proceed to step 6. 

5) [Ask a more senior Perseus editor about the file](Questions-and-Decisions,-Asking-and-Reaching). Try to keep the conversation in the Git issue that you opened, if at all possible, even if this means copying from the email thread you start (with the correspondent's permission!).

6) Decide whether you want to modify the old file or the new file to be valid. Remember that you can [use Oxygen XML editor to find differences and merge parts of files](http://www.oxygenxml.com/xml_editor/xml_diff_and_merge.html#compare_files). You may need to [assign and update a new URN](Assigning-and-Updating-URNs).

7) Close the Git issue, referencing your commit. Be sure to note the origin(s) of the resulting file, and the problem that was fixed, and be sure to [track the file appropriately](Tracking-Data). Seek [help on Git procedures](Github-Workflows-and-Etiquette), if required. 

#Incomplete XML

Incomplete XML, where, say a paragraph is missing within a section, or a date element appears to be lost, is usually caused one of the processes used by any of the number of editors working on the Perseus texts. There is always the possibility, however, that the data has been incomplete from the beginning. If you notice XML data that seems to be incomplete:

1) [Enter an issue](https://guides.github.com/features/issues/) in the canonical repo of the text you're editing. If you know what script or process caused the problem, mention that. 

2) [Look at an old commit](https://www.atlassian.com/git/tutorials/viewing-old-commits/) within [the Git history](http://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) of the file you're concerned about. Is the problem still there? If so, proceed to step 3. If not, proceed to step 5.

3) [Find a pre-Github migration copy of the file from the CVS repo](Finding-Data-(including-legacy-versions)). Is the problem still there? If so, proceed to step 4. If not, proceed to step 5. 

4) [Ask a more senior Perseus editor about the file and text](Questions-and-Decisions,-Asking-and-Reaching). Try to keep the conversation in the Git issue that you opened, if at all possible, even if this means copying from the email thread you start (with the correspondent's permission!). 

5) Decide whether you want to modify the old file or the new file to be complete. Remember that you can [use Oxygen XML editor to find differences and merge parts of files](http://www.oxygenxml.com/xml_editor/xml_diff_and_merge.html#compare_files). If it's only a small portion of data missing, say the name of a translator, and the new file is fully CTS/EpiDoc compliant, you probably want to just copy the information into the new file, commit the new file, and close the issue. If it's a larger problem, say a sentence missing from every section, and the missing sentences are all still in Greek betacode, you may want to replace the new file with the old file, and then run a CTS/EpiDoc conversion on the old file. If that's what you're doing, you may need to [assign and update a new URN](Assigning-and-Updating-URNs). 

6) Close the Git issue, referencing your commit. Be sure to note the origin(s) of the resulting file, and the problem that was fixed, and be sure to [track the file appropriately](Tracking-Data). Seek [help on Git procedures](Github-Workflows-and-Etiquette), if required. 

