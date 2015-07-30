Part of the conversion process is converting [HTML entities](http://www.w3schools.com/html/html_entities.asp) to their UTF-8 equivalents. 

In the past, some of the files have been converted using the html2uni() function in [the epidocConversions.scala script](https://github.com/PerseusDL/tei-conversion-tools/blob/master/scala/epidocConversions.scala), while Perseus-specific entities were converted using find-and-replace functionality also in this script, plus [currentTransforms.txt](https://github.com/PerseusDL/tei-conversion-tools/blob/master/scala/currentTransforms.txt). 

However, **moving forward, HTML entity conversions should be completed using [the Perseus DTDs](https://github.com/PerseusDL/tei-conversion-tools/tree/master/dtd) in the DTD folder of the repo**.

For more on DTDs, see [the W3C DTD tutorial](http://www.w3schools.com/xml/xml_dtd_intro.asp).