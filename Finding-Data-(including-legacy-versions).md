This page assumes you know the legacy Perseus document name for a particular primary source file and are trying to find it's URN and/or location in the CVS repo, or the other way around. For secondary sources the process is much the same, but please also see [the wiki page dedicated to secondary sources](Secondary-Sources-(including-Intros,-Conclusions,-Summaries,-Commentaries-and-Dictionaries)).

Some resources that are most frequently helpful in finding files and document names include:

* [The P4 to P5 Text Migration Spreadsheet](https://docs.google.com/spreadsheets/d/1ioyT7_RItEN3y309ot3-ls10FoPI3x3aWJLRavyxYUk/pubhtml)   
_While [the P4 to P5 Text Migration Spreadsheet](https://docs.google.com/spreadsheets/d/1ioyT7_RItEN3y309ot3-ls10FoPI3x3aWJLRavyxYUk/pubhtml) is mostly deprecated with respect to tracking files (for more on current ways of tracking files, see [Tracking Data](Tracking-Data)), it can still be a good place to look if you're trying to find a particular text._

* [classics.xml](https://github.com/PerseusDL/tei-conversion-tools/blob/master/summary_data/classics.xml)

* [The Perseus Catalog](http://catalog.perseus.org/)  
_The atom links for particular editions or works are frequently the most helpful. You can find them under "Alternate Representations" in the upper righthand corner after you've clicked on a particular author, work, or edition. You can also find them directly by URN. [Here](http://data.perseus.org/catalog/urn:cts:latinLit:phi0878.phi001/atom) is an example. There is also an [ATOM Response API](http://sites.tufts.edu/perseuscatalog/documentation/user-guide/searching/atom-response-api/) that can be programmatically searched; see [here](http://sites.tufts.edu/perseuscatalog/f-a-q/is-there-a-search-api-available/) for more information._

* The CVS repo  
_You'll need to have a Tufts UTLN to gain access to the CVS repos with legacy data, or ask someone with access to find the file for you. If you choose to do the latter, find out the CVS file name from [The P4 to P5 Text Migration Spreadsheet](https://docs.google.com/spreadsheets/d/1ioyT7_RItEN3y309ot3-ls10FoPI3x3aWJLRavyxYUk/pubhtml), and [enter an issue in the appropriate Git Repo](Questions-and-Decisions,-Asking-and-Reaching)._

*  The Perseus canonical repos  
_The Perseus canonical repos are kept in [the PerseusDL Github account](https://github.com/PerseusDL), organized by language of the original edition. For example, canonical repos available right now include:_  
    * [canonical-latinLit](https://github.com/PerseusDL/canonical-latinLit) for Latin literature
    * [canonical-greekLit](https://github.com/PerseusDL/canonical-greekLit) for Ancient Greek literature
    * [canonical-itaLit](https://github.com/PerseusDL/canonical-itaLit) for Italian literature
    * [canonical-norseLit](https://github.com/PerseusDL/canonical-norseLit) for Norse literature (which, by the way, is fully EpiDoc/CTS compliant, fairly large, and would make an excellent best-case repo for testing services)
    * [canonical-angLit](https://github.com/PerseusDL/canonical-angLit) for Old English literature
    * [canonical-farsiLit](https://github.com/PerseusDL/canonical-farsiLit) for Farsi literature

