## System Requirements

* [Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
    * __cyREST is not fully tested on Java 8__.  Please use latest version of Java 7 for now.
* [Cytoscape 3.1.1 and later](http://www.cytoscape.org/download.php)
    * **Cytoscape 3.2.0 is recommended**

##### Notes for Java 8 Users
The nightly build of Cytoscape supports Java 8.  If you want to use cyREST with Java 8, please download the nightly build.

* [Latest Cytoscape 3.3 nightly build](http://code.cytoscape.org/jenkins/job/cytoscape-3-gui-distribution/lastSuccessfulBuild/org.cytoscape.distribution$cytoscape/)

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

----

## Installation

#### From Cytoscape App Store
1. Start Cytoscape
1. Click _**Apps &rarr; App Manager**_
1. From the list of Apps, select cyREST and click install

  ![](http://cl.ly/Yttz/cyrest_install1.png)

That's it!


#### From JAR File
* Download [latest version as JAR file](https://github.com/keiono/cy-rest/releases).
* __Apps &rarr; App Manager &rarr;__ and click __Install from file...__
* Select the JAR file you download



#### From Source Code
```
git clone https://github.com/keiono/cy-rest.git
cd cy-rest
mvn clean install
```

This creates new JAR file in _target_ directory.  Then, follow the instruction in _From JAR File_ section of this document. 

### Test Your Installation
1. Make sure you can see the App from App Manager:
![](http://cl.ly/XoBF/cyrest_installed.png)
1. From your web browser, access the following URL:
```
http://localhost:1234/v1
```
1. If you get the status message, you are ready to use cyREST!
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