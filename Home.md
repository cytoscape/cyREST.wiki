![](http://cl.ly/XohP/logo300.png)

# _cyREST_: RESTful API for Cytoscape

![](https://cl.ly/2j3U0b2u1E1h/cyrest0.png)

__Build and share your own Cytoscape workflows with R, Python, and all other standard tools__

## Important: Read this section first!
cyREST is a **built-in feature** and **you don't have to install it separately**.  However, when the new version of cyREST is available, you can upgrade it anytime from [Cytoscape App Store](http://apps.cytoscape.org/apps/cyrest).

## cyREST Paper

### Please cite this paper for project sustainability:

__Ono, Keiichiro, et al. "[CyREST: Turbocharging Cytoscape Access for External Tools via a RESTful API](http://f1000research.com/articles/4-478/v1)." F1000Research 4 (2015).__

----

## Introduction and Examples

**With cyREST, you can:**
* Obtain, create, update, and delete [Cytoscape](http://www.cytoscape.org/) data objects from [Jupyter Notebook](http://jupyter.org/)
* Script your workflows in your favorite programming languages

### Highlights

![](https://cl.ly/2C2e1G321L1h/lang-logo.svg)

#### Language-Agnostic
* cyREST provides programmer-friendly simple RESTful API.  This means you can use virtually all kinds of programming languages to access Cytoscape basic functions, such as loading networks, visualizing them with custom Visual Styles, and generating PDF/SVG/PNG files from your network views.
* Wrappers for popular languages - Python and R are two most-widely used programing languages for network data analysis and visualizations.  We provides wrappers for those languages for more natural APIs for R and Python programmers.
    * [RCy3](https://github.com/cytoscape/RCy3) - Wrapper for R
    * [py2cytoscape](https://github.com/cytoscape/py2cytoscape) - Wrapper for Python
    * Additional info and sample scripts available in the [Cytoscape Automation repository](https://github.com/cytoscape/cytoscape-automation)

![](http://jupyter.org/assets/main-logo.svg)

#### Perfect partner for your existing workflows written in [Jupyter Notebooks](http://jupyter.org/)
* Instead of using limited network visualization features in Python/R libraries, you can use powerful network visualization engine in Cytoscape - **without touching your mouse!**

#### Samples
![R+Cytoscape](http://cl.ly/WvA4/cytoscape-R-igraph-sample.png)
[High-res version](http://cl.ly/WvA4/cytoscape-R-igraph-sample.png)

![](http://cl.ly/Xemf/networkx_cytoscape.png)
[High-res version](http://cl.ly/Xemf/networkx_cytoscape.png)

![](https://cl.ly/0V0X2z1D3t15/structure-aware-layout-small.png)
Network visualization using statistics calculated from network structure.  The entire workflow is available as an [R script](https://github.com/idekerlab/cy-rest-R/blob/develop/workflow1_structure_based_visualization.R).

[High-res version](http://f.cl.ly/items/4422150d2C1v1S2H2U2O/structure-aware-layout.png)

----

## Useful Links

### Introduction
* [What is cyREST?](Introduction)
* Current version and release history available in the [Cytoscape App Store](http://apps.cytoscape.org/apps/cyrest)

### Before you start...
* [Setup Guide](Setup-Guide)

### User Guides
* [Trying Cytoscape Automation](https://github.com/cytoscape/cytoscape-automation/wiki/Trying-Automation)
* More examples and tutorials available at the [Cytoscape Automation repository](https://github.com/cytoscape/cytoscape-automation)

### References
* cyREST paper: [CyREST: Turbocharging Cytoscape Access for External Tools via a RESTful API](http://f1000research.com/articles/4-478/v1)

----

## Questions?
Please send us your feature suggestions and bug reports to our [issue tracker](https://github.com/cytoscape/cyREST/issues), and any questions or concerns to the [Cytoscape Help Desk](https://groups.google.com/forum/#!forum/cytoscape-helpdesk).

## License
* Source Code: [The MIT license](http://opensource.org/licenses/MIT)
* Documentation: [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/)