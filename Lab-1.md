# Lab Assignment 1 Finding Facebook mutual friends using Map Reduce, Counting and Summing, Hive and Solr Queries.

### **Team Id: 4**

### **Member 1: Nagababu Chilukuri**

### **Class Id: 4**

### **Member 2: 4**

### **Class Id: 4**

### **Member 3: 4**

### **Class Id: 4**

------------------------------------------------------------------------------------------------------------------------

## **Introduction.**

This lab assignment deals with the implementation of MapReduce algorithm for finding Facebook common friends problem and Counting and summing problem statement given and running  the MapReduce job on Apache Hadoop. The second part deals with running the Hive and Solr queries for the given datasets.

## **Objective.**


### **1. Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram**

## **Approach.**

Take the input from the given use case A -> B C D,B -> A C D E,C -> A B D E,D -> A B C E,E -> B C D. For each user, iterate the friends and generate the keys of them.In the reducing phase, each intermediate key would get exactly two values. Compare the two values, that is their friend list, and leave the repeated.

## **WorkFlow.**

### **Mapper.**

In Mapper phase from the given input, iterate the friends himself/herself and generate the key,value pairs of each friends.


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p1.PNG)

## **Reducer.**

In reducer phase the key,value pairs of friends are grouped based on friends with same keys and then reduced to find the mutual friends.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p12.PNG)


## **DataSet**

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p12.PNG)



## **Algorithm**

![image](https://user-images.githubusercontent.com/15259752/59952462-e35fc400-9441-11e9-9d5a-fc189cf5327f.png)

## **Conclusion**


### **2. Implement MapReduce algorithm for finding Average and count problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram**


## **Workflow**

In mapper phase the given input is processed and split into key,value pairs. In reducer phase grouping the occurrence of similar things and counting at the end of reducer phase.


## **Dataset**


## **Algorithm**



## **Conclusion**
