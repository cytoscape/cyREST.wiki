# RESTful API for Cytoscape 3

## News
*  __8/5/2014__: cy-rest module pre-alpha version [released](https://github.com/keiono/cy-rest/releases/latest) for evaluation.  This is for early adopters and we need your feedback!

## Introduction

![R+Cytoscape](http://cl.ly/WvA4/cytoscape-R-igraph-sample.png)

(High-res version is available [here](http://cl.ly/WvA4/cytoscape-R-igraph-sample.png))

### Background
[Cytoscape](http://www.cytoscape.org/) is a de-facto standard platform for biological network analysis and visualization.  However, it is not limited to life science domain.  Cytoscape core is domain-independent and can be used as a general network visualization tool.  It is a Java desktop application designed for non-programmers who want to use it from GUI.

### Motivation
If you are an advanced Cytoscape user, you may have the following problems:

* _I want to load 100+ networks from multiple data sources and visualize them with dynamically generated Visual Styles in Cytoscape.  How can I do that?_
* _I have my custom network module finder written in Python.  I want to send the results directly to Cytoscape from my IPython Notebook session._
* _I usually analyze my data sets with igraph in R.  Is it possible to visualize my results in Cytoscape directly from my igraph object?_
* _Cytoscape Session File is great way to keep my analysis and visualization results, but I want to keep reproducible workflow to apply the same protocol to other data sets._

If you have similar problems, this is the tool for you.


![ipython-sample1](http://cl.ly/Wfcn/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202014-07-21%209.09.53.png)

__cy-rest__ module provides a new way to control Cytoscape for users who regularly use data analysis platforms like [RStudio](http://www.rstudio.com/) or [IPython Notebook](http://ipython.org/notebook.html).  The module adds low-level access to Cytoscape public API via REST.  We applied modern RESTful API design principles and users perform [CRUD operations](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) on Cytoscape data objects: Network, Table, and Visual Style.

The goal of this project is providing a __complete set of low-level API to access Cytoscape data objects programmatically from virtually all programming languages__.  Now advanced users have new way to use Cytoscape in large data analysis and visualization workflows and they do not have to click the icons hundreds of times!  

### We Need Your Feedback!
__This project is in pre-alpha status and we need your feedback to cover most of your real-world use cases.  Please send us your comments about current API design.__


## Examples
The design principle of this REST API is simple: make programmer-friendly, easy-to-use API for advanced users.  These days, almost all popular web services including Google, Twitter, and Facebook have REST API.  They are following basic RESTful API design principles and once you learn one of them, it is relatively easy to learn others because they simply map their operations on data objects to basic HTTP operations, which are __Create (POST), Read (GET), Update (PUT), and Delete (DELETE)__. 

* http://codeplanet.io/principles-good-restful-api-design/

Cytoscape RESTful API module is following this design principle.  Operations on Cytoscape objects are mapped to CRUD.

### Examples as Raw URLs

#### Get data from Cytoscape (GET)
* Get all networks as JSON

  ```
GET http://localhost:1234/v1/networks
  ``` 

* Get Visual Style named _Directed_ as JSON

  ```
GET http://localhost:1234/v1/styles/Directed
  ```

* Get Visual Style named _Directed_ as JSON

  ```
GET http://localhost:1234/v1/styles/Directed
  ```



* Apply _force-directed_ layout to network with SUID 53

  ```
GET http://localhost:1234/v1/apply/layouts/force-directed/53
  ``` 


#### Create new objects in Cytoscape
* Send network and its table as JSON

  Network to be sent:
  ```JSON
{
    "data": {
      "name": "my network 1"
    },
    "elements": {
      "nodes":[...],
      "edges":[...]
    }
}
  ```

  ```
POST http://localhost:1234/v1/networks
  ```

#### Update existing data
* Add new nodes to existing network with SUID 52

  ```
PUT http://localhost:1234/v1/networks/52
  ```

#### Delete existing objects
* Delete all networks in current session

  ```
DELETE http://localhost:1234/v1/networks
  ```

* Delete a network with SUID 52

  ```
DELETE http://localhost:1234/v1/networks/52
  ```

* Delete a node with SUID 1200

  ```
DELETE http://localhost:1234/v1/networks/52/nodes/1200
  ```

## Documentation

### Quick Start Guide

* Current build is available [here](https://github.com/keiono/cy-rest/releases/latest)
* Install the JAR file from __Apps-->App Manager-->Install from File...__
    * Or, directly copy the JAR file into __~/CytoscapeConfiguration/3/apps/installed/__ directory
* Default port number is __1234__.  To change this, set ```port.number``` property and restart Cytoscape.
* Try to access the following URL:

    ```
http://localhost:1234/v1/version
    ```

* If you can see the version numbers, you are ready to go!

    ```JSON
{
        "apiVersion": "1.0.0",
        "cytoscapeVersion": "3.1.1"
}
```


* [Full API documentation](REST-API-Document-V1)

### Platform Specific Examples
Although this REST API module is platform-independent, we officially test API with Python and R.

* [Python Examples as IPython Notebooks](Python-Examples)
* [R Examples](R-Examples)



### Questions?
Please send us your questions and comments to our mailing list:

* https://groups.google.com/forum/#!forum/cytoscape-discuss


## License
* Source Code: [The MIT license](http://opensource.org/licenses/MIT)
* Documentation: [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/)