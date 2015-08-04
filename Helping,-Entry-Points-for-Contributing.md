_**Note for contributors to this list: ideally all entry points should reference a Git issue or other form of guidance**_

The following is a list of tasks that are relatively self-contained, high priority, and would serve as good entry points into the Perseus ecosystem, for students, new hires, interested hobbyists, or longtime employees with extra time on their hands. 

_**If you develop any scripts or programs as part of these tasks, please [add them to this repo](Adding-scripts-to-the-tei-conversion-tools-repo)!!!!!!**_

###For people _**with Ancient Latin/Greek knowledge**_ and _**little to no scripting ability**_:

* [Figuring out the logic for a programmatic solution to the Ancient Greek UTF-8 errors](Greek-Betacode-to-Unicode-Transformations) 

* [Identification of canonical citation schemes for texts cited by page number](Editions-Cited-By-Page-Number)

###For people _**with scripting ability**_ and _**little to no knowledge of Ancient Latin/Greek**_:

* [XSLT for EpiDoc flavor](EpiDoc-Conversions)

* [Converting legacy `<revisionDesc>` elements](Revision-Descriptions-(revisionDesc)). 

* [Checking comments and `<revisionDesc elements against P4 versions](https://github.com/PerseusDL/canonical/issues/150)

* [Write UI for testing scripts and tracking files](https://github.com/Capitains/Hook/issues/1)

* [Integrate testing scripts and tracking files with Git](https://github.com/Capitains/Hook/issues/1)

* [Refine speaker to said XSLT](Speaker-to-Said)

###For people _**with Ancient Latin/Greek knowledge**_ and _**some scripting ability**_:

* [Work on `<refsDecls>`](Reference-Declarations-(refsDecl))

* [Convert notes in Greek Betacode to UTF-8, standardizing betacode first if necessary](https://github.com/PerseusDL/canonical/issues/81)

* [Check for missing partial secondary sources in P4 CVS repo, name them, and migrate them](https://github.com/PerseusDL/canonical-pdlrefwk/issues/1)

###For people _**with little to no Ancient Latin/Greek knowledge**_ and _**little to no scripting ability**_:

* [Ask an editor what manual markup tasks they have available](Questions-and-Decisions,-Asking-and-Reaching)

###For people _with knowledge of library procedures and metadata_: 

* [Assign URNs to the current list of URN-less entries in the P4 to P5 spreadsheet](https://github.com/PerseusDL/tei-conversion-tools/blob/master/summary_data/urnLessEntries.json), then migrate those texts to Github under their new URNs
