![](./images/cyrest-cloud.png)

## Running your workflows on servers

For some use cases, your laptop is not powerful enough to analyze large data sets.  If you want to use Cytoscape to visualize the final results from complex data analysis pipeline, this is the setup you need to use. You can use your private servers or commercial clouds to perform such analysis and can use Cytoscape as a frontend for such workflows.

In this document, I will show you how to setup the workspace using Cytoscape and Jupyter Notebook running in clouds. 

## How it works
The figure above is the overview of the setup.  On your laptop, you will run two client software:

1. Cytoscape Desktop (3.3+) - For visualizing network data
1. Web Browser - For writing your own workflow in Jupyter Notebook

## How to setup

1. Install Cytoscape on your laptop (client machine)
1. Check the IP address of your laptop and write it down.
1. Setup your s