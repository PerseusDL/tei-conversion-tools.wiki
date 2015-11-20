In order for a text to be basically CTS compliant in the Perseus environment, it must:

1. Have a [working CTS refsDecl element](Reference-Declarations-(refsDecl)).

2. Have the text of the body encoded with closed elements, numbered with n attributes, that capture the citation scheme with which you hope to cite the text. The elements used for the citation scheme cannot be [empty elements](http://www.w3schools.com/schema/schema_complex_empty.asp) or unnumbered (lacking a numbered n attribute). 
    1. When converting from P4 to P5, you will often have to convert [Milestones to Divs](Milestones-to-Divs)

If you don't know the citation scheme you should be using, see [Citation Schemes, Determining](Citation-Schemes,-Determining). 

For more on the background of the CTS/CITE protocol and the services provided, please see [A gentle introduction to CTS & CITE URNs](http://www.homermultitext.org/hmt-doc/guides/urn-gentle-intro.html) and/or [the CTS 5.0 specification itself](http://www.homermultitext.org/hmt-docs/specifications/cts/specification.html). 
