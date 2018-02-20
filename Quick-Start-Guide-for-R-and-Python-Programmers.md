---

### This page is here for legacy information. For more recent info on accessing Cytoscape through R or Python, please refer to the [Cytoscape Automation Repository](https://github.com/cytoscape/cytoscape-automation).

---


## Setup

### What you need to start using cyREST

* Java **8** (__REQUIRED!__  Does NOT wirk with Java 7/6)
* Cytoscape 3.2.1+
* cyREST ([Installation Guide](Installation-Guide#from-app-manager))

#### For Python Users

* Install ___py2cytoscape___: ```pip install py2cytoscape```
* Some recommended dependencies:
    * requests
    * pandas
    * NetworkX
    * igraph
    * pygraphviz
* Or, you can simply use Anaconda distribution to install all of popular scientific computing packages at once:
    * [Anaconda](https://store.continuum.io/cshop/anaconda/) 

#### For R Users
* RStudio (Highly recommended)
* Recommended packages
    * igraph
    * httr
    * RJSON

Currently, wrapper for R is under development by Bioconductor team.  For now, you need to use raw REST API to use cyREST features.

### Advanced Users
cyREST is designed to use with other tools to build reproducible workflows.  And [Docker](https://www.docker.com/) is recommended to make your analysis environment portable. 
If you prefer running your notebook/RStudio server in Docker Container, you can find examples from these repositories:

* https://github.com/idekerlab/vizbi-2015
* https://github.com/idekerlab/sdcsb-advanced-tutorial  

## Test Drive

### Python
1. Clone this repository:
    * [Python examples for cyREST](https://github.com/idekerlab/cy-rest-python.git)
    * ```git clone https://github.com/idekerlab/cy-rest-python.git```
1. Go into the cloned directory
1. Read [this document](https://github.com/idekerlab/cy-rest-python/blob/develop/README.md)
1. Start IPython Notebook: ```ipython notebook```
1. Click ___index.ipynb___

Note: For Python users, there are two ways to call cyREST features;

1. Call raw REST API using HTTP client
1. Use py2cytoscape instead

Essentially, py2cytoscape is a syntactic sugar for Python users.  __I recommend to use py2cytoscape__ because it eliminates lots of boilerplate code.

Please [read this](https://github.com/idekerlab/py2cytoscape/blob/develop/README.md) for more background about this topic.

### R
1. Clone this repository:
    * [R examples for cyREST](https://github.com/idekerlab/cy-rest-R)
    * ```git clone https://github.com/idekerlab/cy-rest-R.git```
1. Go into the cloned directory
1. Read [this document](https://github.com/idekerlab/cy-rest-R/blob/develop/README.md)
1. Start RStudio
1. Start from ___Basic___ tutorials in the *r_markdown* directory
    * https://github.com/idekerlab/cy-rest-R/blob/develop/r_markdown/basic1.Rmd

Note: We don't have fully-featured R wrapper yet and you need to call raw REST API from R to call cyREST functions.  We are working on it with Bioconductor team.  Please be patient...

 * [RCy3: An Bioconductor Package for cyREST](https://github.com/tmuetze/Bioconductor_RCy3_the_new_RCytoscape)


## Questions?
Send an email to me (kono at ucsd edu.)