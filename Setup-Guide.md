## cyREST is a *Core App*
Since Cytoscape 3.3.0, cyREST is a part of Cytoscape core distribution and you don't have to install it separately.

### System Requirements
Once you install the latest version of Cytoscape, you can use cyREST out of the box.  You don't have to install any additional software.

* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.3.0 and later](http://www.cytoscape.org/download.php)

## Test cyREST
Checking cyREST is active or not is very simple.  You just need a web browser to test it: 

1. Start Cytoscape
1. Open web browser
1. Enter the following URL:

    ```
    http://localhost:1234/v1
    ```
1. If your browser display a status message like the following, you are ready to use cyREST!

    ```json
{
    "apiVersion": "v1",
    "numberOfCores": 8,
    "memoryStatus": {
        "usedMemory": 532,
        "freeMemory": 1430,
        "totalMemory": 1963,
        "maxMemory": 28217
    }
}
```

## Upgrading cyREST
Although cyREST is a part of the _Core Apps_, you can upgrade it separately once new version of cyREST is available.  There are two ways to do it:

1. Start Cytoscape
1. Upgrade cyREST:
    * **Option 1: Update from App Manager**
        1. Open App Manager (*Apps &rarr; App Manager...*)
        1. Select *Check for Updates* tab
        1. If newer version of cyREST is available, it will appear in the list
        1. Select cyREST and click *Update Selected*
    * **Option 2: Update from App Store**
        1. Open [App Store page for cyREST](http://apps.cytoscape.org/apps/cyrest)
        1. If you can see orange ***Upgrade*** button, newer version is available
        1. Click *Upgrade*



## Changing port number
 