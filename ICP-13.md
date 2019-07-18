                                                 welcome to ICP-13

                                           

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

1. **Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.**
1. **Triangle Count**
1. **Find Shortest Paths w.r.t. Landmarks**
1. **Apply Page Rank algorithm on the dataset.5.Save graphs generated to a file.**

## **Results:**

### **1. Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created with Triangle Count:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/trOP.PNG)

### **2.Find Shortest Paths w.r.t. Landmarks:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/SLOP.PNG)

### **3.Apply Page Rank algorithm on the dataset:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/pROP.PNG)

### **4. Save graphs generated to a file.**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/parquet.PNG)

## Bonus:

### **1. Apply Label Propagation Algorithm"**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/LPAOP.PNG)

### **2.Apply BFS algorithm:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/icp6m2/BFSOP.PNG)

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-13/DOCUMENTATION/g7.PNG)