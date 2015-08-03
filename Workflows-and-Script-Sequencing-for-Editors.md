###Note: these steps assume a basic understanding TEI XML and how to edit it. 
_If this poses for a problem for you, please see [TEI by Example](http://www.teibyexample.org/), [the TEI Guidelines](http://www.tei-c.org/Guidelines/), and download a trial version of the [Oxygen XML Editor](http://www.oxygenxml.com/) to try to figure it out._


#####0. Fork the PerseusDL/canonical repository into your personal Github account. If you've never used Github before, create an account, figure out how to work with Git repositories in your Desktop, and read, Google or ask someone about how to enter Github issues, push, and send pull requests. 

I use [SourceTree](http://www.sourcetreeapp.com/) for much of this, which I find to be great free software. You can also check out [Github for Mac](https://mac.github.com/) and [Github for Windows](https://windows.github.com/)



#####1. Want to work with a Perseus text? 

-if _YES_, proceed to step 2.

-if _NO_, if you want to use a text you independently marked up, first enter a Github issue requesting a CTS URN for your text. Please provide as much information as possible about your text. When a namespace and CTS URN have been assigned, proceed to step 4. 



#####2. Search [The Perseus Catalog](http://catalog.perseus.org/) for your text to find its CTS URN. 

For more on CTS URNs, please see [An overview of the CTS URN notation](http://www.homermultitext.org/hmt-doc/cite/cts-urn-overview.html).



#####3. Check if your text already exists in PerseusDL/canonical. 

-if _YES_, proceed to step 4.

-if _NO_, go to the Perseus Catalog entry for your text, click on the atom link, and look for the `online` element. Find the "docname" address, copy the number, and enter a Github issue requesting that text, e.g., "please rename and upload 1999.01.0170.xml for use in Perseids." When the text is online, proceed to step 4. 



#####4. Make sure your text is CTS and EpiDoc compliant.

To be CTS compliant, the units you want to cite must be fully enclosed within elements. With legacy Perseus texts, this often requires converting `milestone` elements to `div` elements, closing `sp` tags, etc. To be EpiDoc compliant, it must adhere to the EpiDoc schema for TEI XML. When the text is CTS and EpiDoc compliant, proceed to step 5. 

*See [an example of a CTS EpiDoc compliant Perseus text (prose).]
(UPDATE THIS)

*See [an example of a CTS EpiDoc compliant Perseus text (poetry).]
(UPDATE THIS)

*See [a list of common conversions required for EpiDoc compliance.](https://docs.google.com/spreadsheets/d/1t2XnfYZj0H8Dq85sLM8TZq3LyUzvcc3tk8_i_2rrLDk/edit?usp=sharing)

*See [the EpiDoc homepage](http://sourceforge.net/p/epidoc/wiki/Home/).


#####5. Track your changes. 


#####6. Push your changes to Github and send PerseusDL/canonical a pull request for your changes. 

Note: Please be patient, it can take some time to make sure your text is valid and accept your pull request!


#####8. Thanks for contributing! 
