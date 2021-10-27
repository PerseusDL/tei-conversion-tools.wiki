In order to employ CTS, each directory must have both a valid cts textgroup file and a valid cts work file.

The files are identically named as `__cts__.xml` (__ = two underbars), but nested differently within the data folders.

So each working repository must have a `data` folder:
      
     myworkingrepo/data

and within this, there are files organized by author/textgroup and works. For example, the file named `tlg0007.tlg065.perseus-grc2.xml` would be found here:

     myworkingrepo/data/tlg0007/tlg065/tlg0007.tlg065.perseus-grc2.xml

In this example, the author/textgroup is **tlg0007** and the work is **tlg065**, so the directory appears as follows:

