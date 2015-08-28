The process for tracking data currently most exists [in the Python folder of this repo](https://github.com/PerseusDL/tei-conversion-tools/blob/master/python), as well as part of [Capitains/Hook](https://github.com/Capitains/Hook). This wiki page will be updated as the infrastructure is improved, and more steps are required of editors. For the time being:

1. Download [tracking_for_editors.py](https://github.com/PerseusDL/tei-conversion-tools/blob/master/python/tracking_for_editors.py) and save it in the root repository where you keep your canonical repositories. For example, if your structure is `Development/canonical-greekLit`, save and run it from `Development`. This will only need to be done once. 

2. [Make sure you have Python 3 installed](http://www.diveintopython3.net/installing-python.html). This will also only need to be done once. 

3. Prior to using [tracking_for_editors.py](https://github.com/PerseusDL/tei-conversion-tools/blob/master/python/tracking_for_editors.py):
    * Install [Jing](http://www.thaiopensource.com/relaxng/jing.html) and [Parallel](http://www.gnu.org/software/parallel/). If using Mac, the easiest way to do this is install [Homebrew](http://brew.sh/), if you haven't already, and then run `brew install jing` and `brew install parallel` from the command line. 
    * Once Jing and Parallel are installed, run this in your command line: `curl -O http://www.stoa.org/epidoc/schema/latest/tei-epidoc.rng`. 
These steps, also, will only need to be done once. 

4. After editing a file, [open your command line](http://www.davidbaumgold.com/tutorials/command-line/), navigate to the directory in which you stored `tracking_for_editors.py`, and run it in your command line. To do so, type `python3 tracking_for_editors.py <urn> <editor> <note>`, where `<urn>` is the urn of the file you just edited in the form `urn:cts:greekLit:tlg0028.tlg004.perseus-eng1`, `<editor>` is your name, and `<note>` is any commentary you'd like to add. The program should run, and tell you where it created or updated files. Check to be sure they're correct. If you see any issues or need any help, [enter a Git issue](https://github.com/PerseusDL/tei-conversion-tools/wiki/Questions-and-Decisions,-Asking-and-Reaching).

5. Make sure that you've [updated and validated the `<revisionDesc>` of any file that you edit](Revision-Descriptions-(revisionDesc))

6.  The current tracking data is available at the root of canonical repos (an example from canonical-greekLit can be found [here](https://github.com/PerseusDL/canonical-greekLit/blob/master/canonical-greekLit.tracking.json)), as well as in the folder of each XML file, with limitations including:
    * "fully_unicode" does not yet reflect any information about [Ancient Greek betacode conversion problems](https://github.com/PerseusDL/tei-conversion-tools/wiki/Greek-Betacode-to-Unicode-Transformations)
    * "has_cts_refsDecl" is only a basic implementation, and doesn't fully check this element
    * "last_editor" is not necessarily accurate, since it's drawn from the creation of the tracking files and not from the `<refsDecl>`
    * "target", "src", and "id" are not necessarily reflected in the new EpiDoc edition--in other words, there's not an explicit link in the tracking files between the original versions that were migrated to Github, and the renamed EpiDoc versions

7. **Make sure you commit the changes in the canonical repos to Git after running the tracking script!!!**