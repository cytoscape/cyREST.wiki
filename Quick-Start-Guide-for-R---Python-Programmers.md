# Quick Start Guide for Impatient Coders

## Setup

### What you need to start using cyREST

* Java **8** (REQUIRED!)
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
cyREST is designed to use with other tools to build reproducible workflows.  And [Docker]() is recommended to make your analysis environment portable. 
If you prefer running your notebook/RStudio server in Docker Container, you can  


## Test Drive

### Python
1. Clone this repository:
    * [Python examples for cyREST](https://github.com/idekerlab/cy-rest-python.git)
    * ```git clone https://github.com/idekerlab/cy-rest-python.git```
1. Go into the cloned directory
1. Read [this document](https://github.com/idekerlab/cy-rest-python/blob/develop/README.md)
1. Start IPython Notebook: ```ipython notebook```
1. Click ___index.ipynb___



## Questions?
Send an email to me (kono at ucsd edu.)