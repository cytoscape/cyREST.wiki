## Install
### Plugin
The CytoBridge plugin is available from the Cytoscape Plugin Manager. To install the plugin, open the plugin manager (Plugins-->Manage Plugins) and select CytoBridge plugin under the "" category.
### R
To install the R code, you must download the R package from "...". Then run the following commands in R:
`install.packages("cytobridge", lib="<PATH TO WHERE YOU DOWNLOADED THE R PACKAGE>")`
`library(cytobridge, lib.loc="<PATH TO WHERE YOU DOWNLOADED THE R PACKAGE>")`

## Using the Plugin

## Quick Start Use Cases
In case you are unfamiliar with iGraph in R this should get you started.

###Case 1: Just the Graph
    
     #First create an iGraph
     g <- graph.ring(45)
     
     #Now we will push just the network to Cytoscape
     g <- pushNetwork("Test1",g,table=FALSE)
     
     #Lets modify the graph a bit`
     g <- g - vertex(5)`
     g <- g + vertex(45)
     g <- g + edge(45,4)
     
     #Push again (just the network again)
     g <- pushNetwork("Test1",g,table=FALSE)
     
###Case 2: Graph + Table
	#Create another iGraph
	g <- graph.ring(32)

	#Add some attributes
	V(g)$weight <- 1:32				#Set a vertex attribute
	E(g)$distance <- 2:33				#Set an edge attribute
	g <- set.graph.attribute(g,"AtName","Attr")	#Set a network attribute

	#Push the graph to Cytoscape
	g <- pushNetwork("Test2",g)	#This is the same as pushNetwork("Test",g, table=TRUE)

	#Again lets modify the graph a bit
	g <- g - vertex(5)
	g <- g + vertex(32)
	g <- g + edge(32,4)

	#And one more push
	g <- pushNetwork("Test2",g)

###Case 3: Graph + Table Seperate
	#By default pushTables will push all three tables, ie. pushTables("NetName",g)

	#Create Graph
	g <- graph.ring(32)

	#Add some attributes
	V(g)$weight <- 1:32				#Set a vertex attribute
	E(g)$distance <- 2:33				#Set an edge attribute
	g <- set.graph.attribute(g,"AtName","Attr")	#Set a network attribute

	#Push the graph
	g <- pushNetwork("Test3",g,table=FALSE)

	#Push the Network Table
	pushTables("Test3",g,TRUE,FALSE,FALSE)

	#Push the Node Table
	pushTables("Test3",g,FALSE,TRUE,FALSE)

	#Push the Edge Table
	pushTables("Test3",g,FALSE,FALSE,TRUE)

###Case 4: Just a Table