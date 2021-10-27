In order to employ CTS, each directory must have both a valid cts textgroup file and a valid cts work file.

The files are identically named as `__cts__.xml` (__ = two underbars), but each are nested in different, appropriate locations. 

So each working repository must have a `data` folder:
      
     myworkingrepo/data

and within this, there are files organized by author/textgroup and works. For example, the file named `tlg0007.tlg065.perseus-grc2.xml` would be found here:

     myworkingrepo/data/tlg0007/tlg065/tlg0007.tlg065.perseus-grc2.xml

In this example, the author/textgroup is **tlg0007** and the work is **tlg065**. 

Each of the folders that contain the author/textgroup and the work must have its own cts metadata file.

So the author/textgroup cts metadata file is here:

     myworkingrepo/data/tlg0007/__cts__.xml

and the work cts metadata file is here:

     myworkingrepo/data/tlg0007/tlg065/__cts__.xml

This is visually represented on a GUI as:

<img src="https://github.com/PerseusDL/tei-conversion-tools/blob/master/images/ctsillustration.png" width="250"/>


