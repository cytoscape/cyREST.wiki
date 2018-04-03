## CyREST is a *Core App*
Since Cytoscape 3.3.0, CyREST is a part of the Cytoscape core distribution; there is no need to install it separately. If a newer version of CyREST is available, you can follow [these instructions](#upgrading-cyrest) to upgrade it.

### System Requirements
Once you install the latest version of Cytoscape, you can use cyREST out of the box. You don't have to install any additional software.

* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.3.0 or later](http://www.cytoscape.org/download.php)

## Testing cyREST
 
Two quick methods for testing if cyREST is available are listed below. Note that the port number in these examples is cyREST's default port: 1234. If your cyREST port is different, replace any instances of 1234 in these examples with the current port number.

### Testing cyREST with a Web Browser

To test if cyREST is active with a Web Browser, such as Google Chrome, you can use the following steps:

1. Start Cytoscape
1. Open web browser
1. Enter the following URL:

    ```
    http://localhost:1234/v1
    ```
1. If your browser displays a status message like the following, you are ready to use cyREST!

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

### Testing cyREST from the command line with curl

To test cyREST from the command line, open a terminal in your operating system and execute the following commands:

```bash
❯❯❯ curl -v http://localhost:1234/v1 | jq .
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

## Upgrading cyREST
Although cyREST is a part of Cytoscape's _Core Apps_, you can upgrade it separately once a new version of cyREST is available.  There are two ways to do it:

1. Start Cytoscape
1. Upgrade cyREST:
    * **Option 1: Update from the [App Manager](http://manual.cytoscape.org/en/stable/App_Manager.html)**
        1. Open the App Manager (*Apps &rarr; App Manager...*)
        1. Select the *Check for Updates* tab
        1. If newer version of cyREST is available, it will appear in the list
        1. Select cyREST and click *Update Selected*
    * **Option 2: Update from the [App Store](http://apps.cytoscape.org)**
        1. Open the [App Store page for cyREST](http://apps.cytoscape.org/apps/cyrest)
        1. If you can see orange ***Upgrade*** button, a newer version is available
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
You can also change the port number by passing a command-line argument when you start Cytoscape.  For example, to change the **port number from 1234 to 8080**, you can follow these steps:

1. Open a terminal in your operating system.
1. ```cd``` to your Cytoscape installation directory
1. Enter the following command:
    * Windows: ```./cytoscape.bat -R 8080```
    * Mac/Linux: ```./cytoscape.sh -R 8080```
1. Use browser/curl/etc. to access the port 8080 to make sure you can access Cytoscape from the new port, as described [here](#testing-cyrest).

## Additional Info

For more advanced topics in using cyREST, such as the integration with scripting languages such as R and Python, and adding Cytoscape Automation to Cytoscape Apps, please visit the [Cytoscape Automation repository](https://github.com/cytoscape/cytoscape-automation). 