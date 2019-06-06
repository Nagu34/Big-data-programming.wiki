Welcome to the Big-data Programming.
## Author: Chilukuri Nagababu.
> ## Introduction

## 1. Hadoop MapReduce and Hadoop Distributed File System.

### 1.1 Hadoop.
* Hadoop is an Apache open source framework written in Java that allows distributed processing of large datasets across clusters of computers using simple programming models.
* The Hadoop framework application works in an environment that provides distributed storage and computation across clusters of computers.
* Hadoop is designed to scale up from a single server to thousands of machines, each offering local computation and storage.
* Hadoop is an Open Source Implementation of MapReduce by Apache Software Foundation.
* Hadoop derived from Google's MapReduce and GoogleFile System (GFS) papers. 

### 1.2 Hadoop Architecture.



![](https://www.tutorialspoint.com/hadoop/images/hadoop_architecture.jpg)


### 1.2 Map Reduce.

* MapReduce is a parallel programming model for writing distributed applications devised at Google for efficient processing of large amounts of data (multi-terabyte data-sets), on large clusters (thousands of nodes) of commodity hardware in a reliable, fault-tolerant manner. 
* The MapReduce program runs on Hadoop which is an Apache open-source framework.
### 1.3 Hadoop Distributed File System(HDFS).

* Hadoop Distributed File System is a block-structured file system where each file is divided into blocks of a pre-determined size. 
* These blocks are stored across a cluster of one or several machines. Apache Hadoop HDFS Architecture follows a Master/Slave Architecture, where a cluster comprises of a single NameNode (Master node) and all the other nodes are DataNodes (Slave nodes). 
* HDFS can be deployed on a broad spectrum of machines that support Java. 
* Though one can run several DataNodes on a single machine, but in the practical world, these DataNodes are spread across various machines.


![](https://www.edureka.co/blog/wp-content/uploads/2013/05/Apache-Hadoop-HDFS-Architecture-Edureka.png)

> ## InClass Excercise.

1. Counting the frequency of words in the given input with MapReduce algorithm.

2. Counting the frequency of odd number and even numbers in the given input   with MapReduce algorithm

3. Count the frequency of characters in the given input with MapReduce algorithm