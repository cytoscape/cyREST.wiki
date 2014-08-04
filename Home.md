# RESTful API for Cytoscape 3

## Introduction
[Cytoscape](http://www.cytoscape.org/) is a de-facto standard platform for biological network analysis and visualization.  However, it is not limited to life science domain.  Cytoscape core is domain-independent and can be used as a general network visualization tool.  It is a Java desktop application designed for non-programmers who want to use it from GUI.

__cy-rest__ module provides a new way to control Cytoscape for users who regularly use data analysis platforms like [RStudio](http://www.rstudio.com/) or [IPython Notebook](http://ipython.org/notebook.html).  The module adds low-level access to Cytoscape public API via REST.  We applied modern RESTful API design principles and users perform CRUD operations on Cytoscape data objects.

```
GET http://localhost:1234/v1/networks
``` 

## News
*  August 4 2014: cy-rest module released as pre-alpha status.  This is for early adopters and we need your feedback!

### Questions?
Please send us your questions and comments to our mailing list:

* https://groups.google.com/forum/#!forum/cytoscape-discuss




## Documentation

## License

