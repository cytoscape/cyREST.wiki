![](./images/cyrest-cloud.png)

## Running your workflows on servers

For some use cases, your laptop is not powerful enough to analyze large data sets.  If you want to use Cytoscape to visualize the results from complex data analysis pipeline, this is the setup you need.  You can use your private servers or commercial cloud services to perform such analysis and can use Cytoscape as a frontend for such workflows.

In this document, I will show you how to setup your workspace using Cytoscape and Jupyter Notebook running in clouds. 

## How it works
The figure above is the overview of the setup.  On your laptop, you need to run two client applications:

1. Cytoscape Desktop (3.3+) - For visualizing network data
1. Web Browser - For writing your own workflows in Jupyter Notebook

And on the server(s), you need to install the following:

1. Data analysis software packages, such as numpy/scipy/pandas/igraph/R/Bioconductor/etc.
1. Jupyter Notebook Server

In this setup, Jupyter Notebook server running on cloud services works as the hub for the entire workflow.  You can write your workflows in Jupyter Notebook, and run all CPU/IO intensive tasks on the servers.  Results of the analysis can be sent to Cytoscape via cyREST to see the results on your laptop.
  
## How to setup
Essentially, there is no difference between running your workflow on your laptop or remote servers because Jupyter Notebook is a server application.  The only difference is the IP address parameter for cyREST.

I assume that you are familier with your firewall settings.  Since this setup uses remote machine and your laptop, 

1. Install Cytoscape on your laptop (client machine)
1. Check the IP address of your laptop and write it down.
1. Check your laptop's firewall settings and make sure the __port 1234__ is accessible from remote machines.  Port 1234 is the default port number of cyREST, and it may be different if you have already set different port number. 
1. Setup your server instances.
1. Install all required software packages for your data analysis to the remote server(s).
1. Install Jupyter Notebook on the remote server
1. Check the Jupyter Notebook server's IP address and port.  Default port number for Jupyter Notebook is 8888.
1. Make sure your server opens the port for Jupyter Notebook
1. 