## System Requirements

* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.2.1 and later](http://www.cytoscape.org/download.php)
    * [Latest Cytoscape 3.3 nightly build](http://code.cytoscape.org/jenkins/job/cytoscape-3-gui-distribution/lastSuccessfulBuild/org.cytoscape.distribution$cytoscape/)

## Installation
# WARNING: App Manager Bug
### There is a known bug in App Manager and you cannot install cyREST version 0.9.10+ from the menu.  You need to use App Store's Install button instead to install latest version of cyREST.

### From Cytoscape App Store
1. Start Cytoscape
1. Open [cyREST page](http://apps.cytoscape.org/apps/cyrest) with your web browser
1. Click ___Install___ button
  ![](http://chianti.ucsd.edu/~kono/images/app_store_install_button.png)

### **From Cytoscape App Manager: NOT WORKING NOW**
1. Start Cytoscape
1. Click _**Apps &rarr; App Manager**_
1. From the list of Apps, select cyREST and click install

  ![](http://cl.ly/Yttz/cyrest_install1.png)

That's it!

#### From JAR File
1. Download [latest version as JAR file](https://github.com/idekerlab/cyREST/releases).
1. __Apps &rarr; App Manager &rarr;__ and click __Install from file...__
1. Select the JAR file you just downloaded

#### From Source Code
```
git clone https://github.com/idekerlab/cyREST.git
cd cyREST
mvn clean install
```

This creates new JAR file in _target_ directory.  Then, follow the instruction in _From JAR File_ section of this document. 

### Test Your Installation
1. Make sure cyREST is up and running.
  * Click Apps &rarr; AppManager
  * Click **Currently Installed** tab
  * Make sure you can see *Installed* in the status column

    ![](http://cl.ly/XoBF/cyrest_installed.png)
1. Open web browser
1. Type the following URL:
    ```
    http://localhost:1234/v1
    ```
1. If you get status message like the following, you are ready to use cyREST!
```
{
    apiVersion: "v1"
    numberOfCores: 8
    -memoryStatus: {
        usedMemory: 532
        freeMemory: 1430
        totalMemory: 1963
        maxMemory: 28217
    }
}
```

### Change Port Number
By default, cyREST opens port _**1234**_.  This can be changed by editing Cytoscape Properties.

1. Click _**Edit &rarr; Preferences &rarr; Properties...**_
1. Click _**Add**_
1. Type **rest.port** and click OK
1. Type port number, like 8080, and click OK
1. Restart Cytoscape
1. Access the port (e.g. http://localhost:8080/v1) and make sure cyREST opens the specified port

----

## REST Clients
cyREST provides a platform-independent API to access Cytoscape.  This means you can use any programming languages and tools to access its API.  Here is a list of popular clients:

#### For Web Browsers
* [Advanced REST client for Chrome](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)
* [Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm)  

#### Command Line Tools
* [curl](http://curl.haxx.se/)
* [resty](https://github.com/micha/resty)

#### For Python
* [Requests: HTTP for Humans](http://docs.python-requests.org/en/latest/)

#### For R
* [RCurl: General network (HTTP/FTP/...) client interface for R](http://cran.r-project.org/web/packages/RCurl/index.html)

#### For Node.js
* [node-rest-client](https://github.com/aacerox/node-rest-client)