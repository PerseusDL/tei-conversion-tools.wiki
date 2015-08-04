The process for tracking data is currently [under construction in the Python folder of this repo](https://github.com/PerseusDL/tei-conversion-tools/blob/master/python/tracking.py), as well as part of [Capitains/Hook](https://github.com/Capitains/Hook). This wiki page will be updated as the infrastructure is improved, and more steps are required of editors. For the time being:

* Make sure that you [update and validate the `<revisionDesc>` of any file that you edit](Revision-Descriptions-(revisionDesc))

* Are aware that a first draft of tracking data is available at the root of canonical repos (an example from canonical-greekLit can be found [here](https://github.com/PerseusDL/canonical-greekLit/blob/master/canonical-greekLit.tracking.json)), as well as in the folder of each XML file, with limitations including:
    * "fully_unicode" does not yet reflect any information about [Ancient Greek betacode conversion problems](https://github.com/PerseusDL/tei-conversion-tools/wiki/Greek-Betacode-to-Unicode-Transformations)
    * "has_cts_refsDecl" is only a basic implementation, and doesn't fully check this element
    * "last_editor" is not necessarily accurate, since it's drawn from the creation of the tracking files and not from the `<refsDecl>`
    * "target", "src", and "id" are not necessarily reflected in the new EpiDoc edition--in other words, there's not an explicit link in the tracking files between the original versions that were migrated to Github, and the renamed EpiDoc versions