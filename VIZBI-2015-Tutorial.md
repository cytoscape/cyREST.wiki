# For SDCSB Cytoscape Advanced Tutorial Participants
## If you are going to attend SDCSB Cytoscape Advanced Tutorial on 4/17/2015, please read [this](https://github.com/idekerlab/sdcsb-advanced-tutorial/wiki) page first.

----

![](http://cl.ly/XohP/logo300.png)

![](http://ipython.org/_static/IPy_header.png)

![](http://upload.wikimedia.org/wikipedia/commons/7/79/Docker_%28container_engine%29_logo.png)

# Cytoscape, IPython, Docker, and reproducible network data visualization workflows

## Welcome!
This is the introduction page for the [VIZBI 2015](http://www.vizbi.org/2015/) tutorial session on 3/24/2015 (Tuesday) in Boston.

* [Lecture Slides](http://www.slideshare.net/keiono/vizbi-2015-tutorial-cytoscape-ipython-docker-and-reproducible-network-data-visualization-workflows) for the Tutorial Session on 3/24 @Broad.

## News
* 3/24/2015: Lecture slides are available [here](http://www.slideshare.net/keiono/vizbi-2015-tutorial-cytoscape-ipython-docker-and-reproducible-network-data-visualization-workflows).
* 3/19/2015: Homework section updated.
* 3/16/2015: Overview section updated.
* 3/3/2015: Lecture outline updated.
* 2/2/2015: Outline of lecture and links added

## Introduction
![](http://www.cytoscape.org/images/logo/cy3logoOrange.svg)

Cytoscape _was_ a stand-alone desktop application designed primarily for point-and-click GUI operations.  However, as biological data sets grow, biologists need to manage large-scale data analysis and visualization workflows which require some tools for automation.  To solve this problem, we have developed a Cytoscape App called cyREST, a RESTful API module for Cytoscape.

In this tutorial, you will learn how to build reproducible network data analysis and visualization workflows with the following standard tools:

* [Cytoscape 3.2.x](http://www.cytoscape.org/)
* [cyREST App](http://apps.cytoscape.org/apps/cyrest)
* [IPython Notebook (Jupyter)](http://ipython.org/notebook.html)
* Popular Python libraries, such as [NetworkX](https://networkx.github.io/), [Pandas](http://pandas.pydata.org/), and [Bokeh](http://bokeh.pydata.org/en/latest/).
* [Docker](https://www.docker.com/)

### Prerequisites
* Some experience with Cytoscape
  * You don't have to be an expert of Cytoscape, but some basic knowledge, such as networks, tables, and Styles might help. 
* Basic knowledge of Python or similar scripting languages
  * Just the basics, like primitive data types, conditional statements, and loops.
  * We will use Python for examples, but will not go into details of Python-specific features.
* Familiarity with command line user interface
  * cd, ls, pwd, etc.
* Git and GitHub (Optional, but helpful if you know some basics)

## Overview of Tutorials
This tutorial session consists of two parts: quick tour of the latest version of Cytoscape (3.2.1) and building reproducible network data visualization workflow with modern environment. 

### Part 1: Quick Tour of Cytoscape 3.2 
#### 3/24/2015 9:30 AM - 10:30 AM

![](http://www.cytoscape.org/images/release_notes/cy32-release-kegg1.png)

Part I will focus on introducing participants to new capabilities released with Cytoscape 3.2, including adding charts and graphs to nodes, publishing Cytoscape networks to the web using Cytoscape.js.

* Loading and manipulating network data in Cytoscape
* Visualizing data using Cytoscape _Styles_
    * Charts and graphics onto nodes
* Adding graphical annotations such as text, images, shapes, and arrows to a Cytoscape network
* Export visualizations as a complete web application using [Cytoscape.js](http://js.cytoscape.org/) 

### Part 2: Building Reproducible Network Visualization Workflows with Docker, IPython, and Cytoscape
#### 3/24/2015 10:40 AM - 1:00 PM

![](http://cl.ly/aFB8/jupyter1.png)

Part II of this tutorial will focus on reproducibility of your workflow.  If you use Cytoscape as your workbench for network data visualization, you can share your __results__ as Cytoscape session files or as images in PDF.  But how about the __process__?  In this newly designed tutorial, you will learn how to build your own workflow with modern data analysis tools.   

#### Outline

##### Introduction
* Why [cyREST](http://apps.cytoscape.org/apps/cyrest)?
  * RESTful API and Resource-Oriented Architecture 
  * Cytoscape-as-a-service
* IPython Notebook / Jupyter
  * Reproducible workflows
  * _Sharable lab notebook for bioinformaticians_
* Docker for Science
  * Your data analysis environment as code
  * Sharing the whole data analysis environment as a container

##### Hands-On
###### _Hello-World_
* Run your portable data analysis environment on Docker
  * Docker Basics: start, stop, and remove containers
  * Edit Dockerfile
  * Build new image
* Drive Cytoscape via cyREST
  * Call Cytoscape from your web browser
  * Call Cytoscape from [curl](http://curl.haxx.se/)
  * Call Cytoscape from IPython Notebook

###### Building Data Visualization Workflow as an IPython Notebook
* cyREST basics
  * Create/load networks
  * GET/PUT/POST/DELETE data objects
* Call external services
  * Interaction / pathway databases
  * Annotations
* Data integration with Pandas
* Simple network data analysis with NetworkX
* (Semi-) Automatic Data visualization with Cytoscape and Cytoscape.js

###### Share the process, not only the result!
* GitHub for sharing your notebooks
* [nbviewer](http://nbviewer.ipython.org/) - A simple way to share Jupyter Notebooks
* [Docker Hub](https://registry.hub.docker.com/) for sharing your data analysis environments
* (Optional) Publish your visualization as a Web Application

###### Summary
* Reproducible _dry_ experiments
* Service-oriented world for biology

----

## Homework For Participants

### Important: Docker supports 64 bit machines only.  You need 64bit machine for this session.


__Since this is a very ambitious tutorial session packed with tons of new technologies, please setup your machine before the session!__

### Supported Platforms
* Mac OS X Mavericks or newer
* Windows 7 or 8 (64 bit version ONLY)
* Ubuntu (14.x highly recommended)

The workflows may work on other platforms, but not tested.

### Set up your machine
#### For Part 1:
For part 1, we will use _traditional_-style software installation, which is, install all software packages directly on your machine.  Here is the list of required software:

* [Latest version of Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.2.1](http://www.cytoscape.org/download.php)

These are easy to install.  Simply double-click the installers and follow instructions.

* Cytoscape Apps:
    * [cyREST](http://apps.cytoscape.org/apps/cyrest)
    * [KEGGScape](http://apps.cytoscape.org/apps/keggscape)

Note: Currently, we have an issue to install latest version of cyREST from __App Manager__.  To install the latest one, please use the _Install_ button on the App Store page. 

![](http://cl.ly/aHfT/cyrest_install.png)

#### For Part 2:
Usually, you need to install lots of software packages manually when you work on data analysis and visualization projects.  However, for this tutorial session, the only required software packages you need to install are [Docker](https://www.docker.com/) and [Git](http://git-scm.com/).

There are many books and free documents about Docker and git:
##### For Git
* [Pro Git](http://git-scm.com/book/en/v2)

##### For Docker
* [Docker in Practice](http://www.manning.com/miell/DockerInP_MEAP_ch1.pdf)

##### Install Git
![](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Git-logo.svg/512px-Git-logo.svg.png)

Examples and notebooks will be distributed via GitHub repository and you need to know at least how to _clone_ the repository.
 
* [Download and Install  Git](http://git-scm.com/downloads)

If you need GUI client, there are several choices:

* [SourceTree](http://www.sourcetreeapp.com/)
* [GitHub for Mac](https://mac.github.com/)

###### Setup your GitHub repo
To share your notebook and images through GitHub, you need an free GitHub account.  Here is an excellent document how to setup yours:

* [Set Up Git](https://help.github.com/articles/set-up-git/)

###### Clone tutorial repository

```
git clone https://github.com/idekerlab/vizbi-2015.git
``` 

##### Install Docker
![](http://cl.ly/aFm4/small_h-trans.png)

There are good documents for each platform at Docker web site:

* [Mac OS X](https://docs.docker.com/installation/mac/)
* [Windows](https://docs.docker.com/installation/windows/)
* [Ubuntu (Linux)](https://docs.docker.com/installation/ubuntulinux/)

###### Video
* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) - First few sections are free.  _Highly recommended_

After you install Docker (and boot2docker if necessary), make sure you can run the sample container on your machine:

For Windows / Mac Users (Boot2docker)
```
docker run -i -t ubuntu /bin/bash
```

For Linux Users
```
sudo docker run -i -t ubuntu /bin/bash
```

If you can run some shell command, like _ls_, now you are ready to go! 

### Run the Jupyter Notebook Server
The entire workflow will be executed in the container we provide.

* [Docker Image we will use for this tutorial](https://registry.hub.docker.com/u/idekerlab/vizbi-2015/)
* Sample Notebooks and Dockerfile: https://github.com/idekerlab/vizbi-2015

#### How to Run Sample Notebooks
1. Fork [this repository](https://github.com/idekerlab/vizbi-2015)
1. Clone to your machine
1. ```cd vizbi-2015```
1. To run this container, __AND__ mount notebooks in this repository, type the following command:

```
docker run -d -p 80:8888 -v $PWD:/notebooks -e "PASSWORD=you_can_use_your_own_pw" -e "USE_HTTP=1" idekerlab/vizbi-2015
```

where __you_can_use_your_own_pw__ is your password to access the IPython Notebook server.  This may take a while because it automatically downloads all required software to run complex data analysis pipeline.

Double check your boot2docker's IP address:

```
~/g/vizbi-2015 git:master ❯❯❯ boot2docker ip
192.168.59.103
~/g/vizbi-2015 git:master ❯❯❯
```

Once it's done, access your notebook from the following URL:

```
http://192.168.59.103
```

Once you login, you can see the following page:

![](http://cl.ly/aNoD/jupyter1.png)

Now go into ___tutorials___ directory.  You can see several sample notebooks.

__Congratulations!  Now you are running your own portable data analysis environment in the Docker container__ and ready to play with some samples to control Cytoscape from Jupyter.

We may use newer image in the tutorial, but for now, you just need to understand basic command how to run a Docker image. 


#### FAQ

##### Boot2docker (For Windows and Mac Users)
* I cannot access my container

    If you use boot2docker, you are running Docker container in a virtual machine and you cannot access container's services from __localhost__.  To check the IP address of the VM, type:

```
boot2docker ip
```

Sample rc file:

```bash
export DOCKER_HOST=tcp://192.168.59.103:2376
export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
export DOCKER_TLS_VERIFY=1
```

## Links

### Docker
* [Docker Official Web Site]()

### Jupyter / IPython Notebook
* [Jupyter Project](http://jupyter.org/)
* [IPython Notebook](http://ipython.org/notebook.html)

### cyREST
* [App Store Page for cyREST](http://apps.cytoscape.org/apps/cyrest)
* Example Code
    * [Python Examples](https://github.com/idekerlab/cy-rest-python)
        * [Python-cyREST Cookbook](http://nbviewer.ipython.org/github/idekerlab/cy-rest-python/blob/develop/basic/CyREST_Cookbook.ipynb)
    * [R Examples](https://github.com/idekerlab/cy-rest-R)

## Books
### Docker
* [Docker Cookbook](http://shop.oreilly.com/product/0636920036791.do)
* [Docker in Action](http://www.manning.com/nickoloff/)

#### Video Tutorial
* [Introduction to Docker](http://shop.oreilly.com/product/0636920035732.do) (First few sections are free.)

### Python and data analysis
* [Python for Data Analysis](http://shop.oreilly.com/product/0636920023784.do) - Great book by the author of [Pandas](http://pandas.pydata.org/) library

### Data Visualization

----
### Questions?
Please send your questions to [cytoscape-discuss](https://groups.google.com/forum/#!forum/cytoscape-discuss) Google Group or directly to me (kono at ucsd.edu).