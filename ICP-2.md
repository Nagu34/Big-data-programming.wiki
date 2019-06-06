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


### 1.3 Map Reduce.

* MapReduce is a parallel programming model for writing distributed applications devised at Google for efficient processing of large amounts of data (multi-terabyte data-sets), on large clusters (thousands of nodes) of commodity hardware in a reliable, fault-tolerant manner. 
* The MapReduce program runs on Hadoop which is an Apache open-source framework.
### 1.4 Hadoop Distributed File System(HDFS).

* Hadoop Distributed File System is a block-structured file system where each file is divided into blocks of a pre-determined size. 
* These blocks are stored across a cluster of one or several machines. Apache Hadoop HDFS Architecture follows a Master/Slave Architecture, where a cluster comprises of a single NameNode (Master node) and all the other nodes are DataNodes (Slave nodes). 
* HDFS can be deployed on a broad spectrum of machines that support Java. 
* Though one can run several DataNodes on a single machine, but in the practical world, these DataNodes are spread across various machines.


![](https://www.edureka.co/blog/wp-content/uploads/2013/05/Apache-Hadoop-HDFS-Architecture-Edureka.png)

> ## **InClass Excercise.**

## **1. Counting the frequency of words in the given input with MapReduce algorithm.**

> ## **Logic Of given Program**

![Capturelogic1](https://user-images.githubusercontent.com/15259752/59008061-26415b00-87f7-11e9-92bc-3956150bf191.PNG)

> ## **Running the JOb using map-reduce**

![Capture1](https://user-images.githubusercontent.com/15259752/59008055-26415b00-87f7-11e9-8f6d-e470e1a41139.PNG)
![Capture2](https://user-images.githubusercontent.com/15259752/59008056-26415b00-87f7-11e9-8911-accae78b8b10.PNG)
![Capture3](https://user-images.githubusercontent.com/15259752/59008057-26415b00-87f7-11e9-8d50-5ce83561e139.PNG)

> ## **Inputs & Results in Hue**

![Capturewinput](https://user-images.githubusercontent.com/15259752/59008053-25a8c480-87f7-11e9-858f-37373cbdaf9e.PNG)
![Capturewoutput](https://user-images.githubusercontent.com/15259752/59008054-25a8c480-87f7-11e9-8e1b-2fb31c80ff23.PNG)

## **2. Counting the frequency of odd number and even numbers in the given input   with MapReduce algorithm**

> ## **Logic of a given program**

![Capturelogic2](https://user-images.githubusercontent.com/15259752/59008062-26415b00-87f7-11e9-88bc-759b2e2681f7.PNG)
> ## Execution & Running the job 
![Capture4](https://user-images.githubusercontent.com/15259752/59008058-26415b00-87f7-11e9-9f54-654f7f454768.PNG)
![Capture5](https://user-images.githubusercontent.com/15259752/59008059-26415b00-87f7-11e9-8089-0b5198430eaf.PNG)
![Capture6](https://user-images.githubusercontent.com/15259752/59008060-26415b00-87f7-11e9-9b90-de685c56990e.PNG)

>## **Inputs and Outputs in Hue**
![Captureoinput](https://user-images.githubusercontent.com/15259752/59008051-25a8c480-87f7-11e9-8406-fbdd73443c64.PNG)
![Captureooutput](https://user-images.githubusercontent.com/15259752/59008052-25a8c480-87f7-11e9-9f65-4400da4d191b.PNG)
