![](http://cl.ly/XohP/logo300.png)

![](http://ipython.org/_static/IPy_header.png)

![](http://upload.wikimedia.org/wikipedia/commons/7/79/Docker_%28container_engine%29_logo.png)

## Cytoscape, IPython, Docker, and reproducible network analysis workflows

This is a support page for the tutorial session at [VIZBI 2015](http://www.vizbi.org/2015/).

### News
* 3/3/2015: Lecture outline updated.
* 2/2/2015: Outline of lecture and links added

### Introduction
Cytoscape _was_ a stand-alone desktop application designed primarily for point-and-click GUI operations.  However, as biological data sets grow, biologists need to manage large-scale data analysis and visualization workflows which require some sort of automation.  To solve this problem, we have developed a Cytoscape App called cyREST, a RESTful API module for Cytoscape.

In this tutorial session, you will learn how to build reproducible network data analysis and visualization workflows with the following tools:

* [Cytoscape 3.2.x](http://www.cytoscape.org/)
* [cyREST App](http://apps.cytoscape.org/apps/cyrest)
* [IPython Notebook](http://ipython.org/notebook.html)
* Popular Python libraries, such as [NetworkX](https://networkx.github.io/)
* [Docker](https://www.docker.com/)

### Outline of the tutorial

#### Part 1: Quick Tour of Cytoscape 3.2
Part I will focus on introducing participants to new capabilities released with Cytoscape 3.2, including adding charts and graphs to nodes, publishing Cytoscape networks to the web using Cytoscape.js.

* Loading and manipulating network data in Cytoscape
* Visualizing data using Cytoscape _Styles_
    * Charts and graphics onto nodes
* Adding graphical annotations such as text, images, shapes, and arrows to a Cytoscape network
* Export visualizations as a complete web application using [Cytoscape.js](http://js.cytoscape.org/) 

#### Part 2: Building Reproducible Workflows with Docker, IPython, and Cytoscape

##### Background
* Why cyREST?
  * Demand for automation
  * Cytoscape-as-a-service
* IPython Notebook and Science
  * Reproducible workflows
  * _Sharable lab notebook for bioinformaticians_
* Docker for Science
  * Sharing the whole data analysis environment as a container

##### Hands-On
* _Hello-World_
  * Call Cytoscape from your web browser
  * Run Docker container
  * Call Cytoscape from IPython Notebook running on Docker
* Building data analysis workflow as an IPython Notebook
  * cyREST basics:
    * Create/load networks
    * GET/PUT/POST/DELETE data objects
  * Call external services
  * Simple network data analysis with NetworkX
* (Optional) Publish your visualization as a Web Application

----
### Homework

#### Install Docker on your machine
Usually, you need to install lots of software packages when you work on data analysis and visualization projects.  However, for this tutorial session, the only required software you need to install on your machine is [Docker]().

#### FAQ

##### Boot2docker
* I cannot access my machine from the exposed port 