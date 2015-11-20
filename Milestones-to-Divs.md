[milestones_to_divs.xsl](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/milestones_to_divs.xsl) is the script to use for converting problematic milestones into CTS (though not necessarily EpiDoc!) compliant divs. It can be found in [the XSLT folder](https://github.com/PerseusDL/tei-conversion-tools/tree/master/xslt) of this repo. 

As currently writtent, this xslt transformation sometimes requires a little fiddling to get it to work, depending upon the state of the text - if anyone wants to take the time to make the parameters for running it a little more robust and configurable, that would be welcome!

Here are the things that can currently be configured by passing parameters to the script:

1. the "unit" of the milestone that should be converted to a div. This is the value of the "@unit" attribute on the milestone elements in the to-be-converted file. This is a string parameter and defaults to 'section'

2. whether or not to wrap the contents of the newly-created divs in `<p/>` tags. This is a boolean parameter and defaults to true().

Here are the things that need to be tweaked

1. Currently the transform assumes that the to-be transformed file is not namespaced, so it looks for all elements in the default namespace (which is none).  If you are transforming a file which has a TEI namespace declaration you need to either (a) remove it before running the transform, and then put it back afterwards or (b) update the transform to be aware of the tei namespace.

2. The transform currently looks for milestones in any of the following elements: div, div1, div2.  For files which have milestones outside divs (i.e. directly under the body tag) these will be missed, unless you add body to the list starting elements matched on in the transform.  Similarly, if the file has milestones inside p tags, these will also be missed unless you add p to the list of starting elements matched in the transform.  Generally for the latter case it's better to change p tags to `<milestone unit="para"/>` before doing the transform, because it will likely fail otherwise.  This requires some thought though if the paragraphs are meant to be a level in the citation scheme.

A [new, simpler version](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/milestone_to_div_new_version.xsl) of the this transform might work better for some texts.  This version was derived from the examples on the [TEI Wiki](http://wiki.tei-c.org/index.php/MilestoneXSLT) 

