## Building CyREST

CyREST can be built with Maven:

```mvn clean install```

Code coverage for tests is reported here: ```/target/site/jacoco/index.html``

## Architecture Overview

### Delayed Start

CyREST 

### OSGi JAX-RS Connector

CyREST makes use of the [OSGi JAX-RS Connector](https://github.com/hstaudacher/osgi-jax-rs-connector) project. This connector allows other Cytoscape Apps to add endpoints to the CyREST API by providing OSGi Services annotated with JAX-RS annotations.

The OSGi JAX-RS Connector ships as an OSGi bundle, and thus cannot be imported in the same manner as a Maven dependency. It must be installed and started from the CyActivator bundle when Cytoscape is already running. In addition, in order to run, the Connector requires specific bundles to be available in the OSGi context. Some of these bundles are already packaged, but not installed and started, within Karaf, the runtime on which Cytoscape is run. Others must be installed and started, in the same manner as the Connector itself. The order in which these bundles are installed is important, as there are dependencies that must be satisfied for each bundle to successfully install and start.

The management of the dependencies is done using this class: ```/src/main/java/org/cytoscape/rest/internal/task/OSGiJAXRSManager.java```

CyREST packages 



 

