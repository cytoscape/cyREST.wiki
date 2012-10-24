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

**_Note: For any of these use cases, swapping out the iGraph g for a graphNEL g will work as well._**

###Case 1: Just the Graph
    
Take note that when you push a graph to Cytoscape, it will be updated to maintain an extra id attribute for maintaining its link with Cytoscape. Therefore, if you plan on making any modifications to the graph and pushing it again at a later time it is imperative that you assign the return value of pushNetwork back to the graph itself, rather than just calling the function alone and throwing away its return value.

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
It is also possible to just push a table independent of a network. To do this you must have the table in the form of a dataframe in R. The syntax is similar to that above. Here is a simple example:

	#Create vectors for ages, heights, and names
	age = c(1,2,5,7,3,8,3,2)
	height = c(24,36,46,50,32,49,32,21)
	name = c("Amy","Bert","Joe","Kayla","Melissa","John","Alex","Linda")
	
	#Create a dataframe for these vectors
	people = data.frame(age=age, height=height, name=name)
	
	#Push the table represented by DataFrame people
	pushTable("The People", people)