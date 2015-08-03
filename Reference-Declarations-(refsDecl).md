Each text must have a working CTS refsDecl element in order to be accessed with various services in the Perseus ecosystem. 

#The short version

For details on what this `<refsDecl>` should look like, either for manual creation or to write your own scripts, please see [the Capitains documentation on `<refsDecl`>](http://capitains.github.io/pages/guidelines.html#refsdecl-element).

#The script version

For help with the automatic insertion of a `<refsDecl>`, see the scripts below:

[batch-add-refsDecl.xsl](https://github.com/PerseusDL/tei-conversion-tools/blob/master/xslt/batch-add-refsDecl.xsl)

[add-refsDecl.xsl](add-refs-decl.xsl)

#Prerequisites for working with `<refsDecl>`

For help with understanding XPath for use in the `<refsDecl>`, please see [the W3C XPath tutorial](http://www.w3schools.com/xsl/xpath_intro.asp). 

For more background on the requirements and origin of the CTS protocol, please see [the wiki page on CTS compliance](CTS-Compliance,-Basic-(and-Abstracted)-Markup-Requirements). 

pointer to Thibault's documentation + W3C XPath tutorial

...should we include a discussion of supporting multiple refsDecls?