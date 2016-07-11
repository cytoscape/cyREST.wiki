## cyREST is a *Core App*
Since Cytoscape 3.3.0, cyREST is a part of Cytoscape core distribution and you don't have to install it separately.

### System Requirements
Once you install the latest version of Cytoscape, you can use cyREST out of the box.  You don't have to install any additional software.

* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.3.0 or later](http://www.cytoscape.org/download.php)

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
        "maxMemory": 28217 }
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
By default, cyREST opens port ***1234*** for communication with other applications.  This can be changed by editing Cytoscape Properties.

### Changing port number from Cytoscape Desktop
1. Click _**Edit &rarr; Preferences &rarr; Properties...**_
1. Click _**Add**_
1. Type **rest.port** and click OK
1. Type port number, like 8080, and click OK
1. Restart Cytoscape
1. Access the port (e.g. http://localhost:8080/v1) and make sure cyREST opens the specified port

### Changing port number from command line
You can also change the port number by passing a command-line argument when you start Cytoscape.  Let's say, you want to change the **port number from 1234 to 8080**.

1. Open a terminal
1. ```cd``` to your Cytoscape installation directory
1. Enter the following command:
    * Windows: ```./cytoscape.bat -R 8080```
    * Mac/Linux: ```./cytoscape.sh -R 8080```
1. Use browser/curl/etc. to access the port 8080 to make sure you can access Cytoscape from the new port:

    ```bash
❯❯❯ curl -v http://localhost:8080/v1 | jq .
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /v1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Headers: origin, content-type, accept, authorization
< Access-Control-Allow-Credentials: true
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS, HEAD
< Content-Type: application/json;charset=utf-8
< Date: Mon, 11 Jul 2016 21:38:10 GMT
< Content-Length: 126
<
{ [126 bytes data]
100   126  100   126    0     0  13941      0 --:--:-- --:--:-- --:--:-- 15750
* Connection #0 to host localhost left intact
{
  "apiVersion": "v1",
  "numberOfCores": 8,
  "memoryStatus": {
    "usedMemory": 483,
    "freeMemory": 2445,
    "totalMemory": 2929,
    "maxMemory": 28217
  }
}
```


## For Advanced Users: Pitfalls
If you are running all of your applications, including Cytoscape, Jupyter Notebook, RStudio, etc, in the same machine, you can skip this section.  However, in some cases, you want to run Cytoscape on your workstation for data visualization, and perform data analysis pipelines on AWS or your private clusters.  In that case, you may need to change some port settings and firewall configurations to make them talk to each other.  Please lead the following document to learn how to use such setup. 

* [cyREST and Cloud Computing](Running-your-workflow-in-the-clouds)