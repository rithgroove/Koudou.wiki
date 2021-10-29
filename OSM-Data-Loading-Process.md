# Overview

[[/images/Data_loading.jpg |Data loading process]]

The OSM data loading process can be divided into two process:
1. converting the data to Osmium Map (Load Process)
2. converting the data to Koudou Map (Data Cleansing, Processing, and Reconstruction)

## Load Process (OSMHander)

**File : osm_handler.py**

Load process requires the Osmium library to be installed. In this process, we use Osmium simpleHandler to extract informations from the .osm files. 

Information we extracted are: 
* nodes **(Dictionary)**
* ways **(Dictionary)**
* bounds **(BoundingBox)**

## Koudou Map

From the osm data, we do several steps:
1. Road data cleansing
* Not all Open Street Map data are connected to each other. In this process, we separate the roads into several graph and choose the graph with the highest number of nodes. This usually will indicate the main road which can be used by the agent to travel around the map.
2. Calculating building's connection to the road
* Buildings in Open Street Map does not have direct connection to the road. This process consist of generating node in the centroid of the building and then connect it to the road of the building.
3. Retagging the building
* Buildings in Open Street Map usually does not have the type of the buildings. In this step, we assign building types to building that doesn't have any information about it's type.