                                                 welcome to ICP-11

                                           

> ## **INTRODUCTION**

### **GraphX**

GraphX is a new component in Spark for graphs and graph-parallel computation. At a high level, GraphX extends the Spark RDD by introducing a new Graph abstraction: a directed multigraph with properties attached to each vertex and edge. To support graph computation, GraphX exposes a set of fundamental operators (e.g., subgraph, joinVertices, and aggregate messages) as well as an optimized variant of the Pregel API. In addition, GraphX includes a growing collection of graph algorithms and builders to simplify graph analytics tasks



### **GraphX Vs GraphFrames**

* GraphX is to RDDs as GraphFramesare to DataFrames
* GraphFrames represent graphs:  vertices (e.g.,  users)  and edges  (e.g., relationships between users). 
* GraphFramesare based  upon Spark DataFrames
* GraphXare based  upon RDDs



> ## **InClass Exercise**


Dataset:**https://umkc.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb**

Graph Frames in Pyspark/ ScalaConsider the datasets attached above

Part –1:

1. Import the dataset as a CSV file and create data frames directly on import than create a graph out of the data frame created.
1. Concatenate chunks into list & convert to DataFrame
1. Remove duplicates
1. Name Column
1. Output DataFrame
1. Create vertices
1. Show some vertices
1. Show some edges
1. Vertex in-Degree
1. Vertex out-Degree
1. Apply the motif findings.

## **Results:**

**1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.**
**trip_data_df = spark.read.format("csv").option("header", True).option("inferSchema", True).load("/201508_trip_data.csv")**
**station_data_df = spark.read.format("csv").option("header", True).option("inferSchema", True).load("/201508_station_data.csv").**

> **2.Concatenate chunks into list & convert to DataFrame:**
**station_data_df.select(concat(col("lat"), lit(" "), col("long")).alias("loc")).show(10, False);**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/concat.PNG)

**3.Remove duplicates:**

> **station_data_df.select("dockcount").distinct().show()**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/Remdup.PNG)

**4.Name Columns:**

> **print(station_data_df.columns)**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/Namecol.PNG)

**5.Output DataFrame:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/DFOP.PNG)

**6.Create vertices**

> **v = station_data_df.select(col("name").alias("id"), "lat", "long")**
> **g.vertices.show(10, False)**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/outputDF.PNG)

**7.Show some edges:**

> **e = trip_data_df.select(col("Start Station").alias("src"), col("End Station").alias("dst"), col("Subscriber Type").alias("relationship"))**
> **g.edges.show(10, False**)

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/sV.PNG)

**9.Vertex in-Degree**
> **g.inDegrees.show(10, False)**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/ID.PNG)

**10.Vertex out-Degree**

> **g.outDegrees.show(10, False)**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/ID.PNG)

**Degree:**

>**g.degrees.show(10, False)**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp5m2/degree.PNG)

## **Bonus:**

1.Vertex degree

2.what are the most common destinations in the dataset from location to location.

3.what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

4.Save graphs generated to a file.


![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-12/documentation/g3.PNG)

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-12/documentation/g4.PNG)


