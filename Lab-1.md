# Lab Assignment 1 Finding Facebook mutual friends using Map Reduce, Counting and Summing, Hive and Solr Queries.

### **Team Id: 4**

### **Member 1: Nagababu Chilukuri**

### **Class Id: 4**

### **Member 2: Grace Sylvia**

### **Class Id: 30**

### **Member 3: PavanKumar Manchalla**

### **Class Id: 16**

------------------------------------------------------------------------------------------------------------------------

## **Introduction.**

This lab assignment deals with the implementation of the MapReduce algorithm for finding Facebook common friends problem and Counting and summing problem statement given and running the MapReduce job on Apache Hadoop. The second part deals with running the Hive and Solr queries for the given datasets.

## **Objective.**


### **1. Implement a MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram**

## **Approach.**

Take the input from the given use case A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D. For each user, iterate the friends and generate the keys of them. In the reducing phase, each intermediate key would get exactly two values. Compare the two values, that is their friend list and leave the repeated.

## **WorkFlow.**

### **Mapper.**

In Mapper phase from the given input, iterate the friends himself/herself and generate the key, value pairs of each friend.


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p1.PNG)

## **Reducer.**

In the reducer phase the key, value pairs of friends are grouped based on friends with same keys and then reduced to find mutual friends.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p12.PNG)



## **Algorithm**

![image](https://user-images.githubusercontent.com/15259752/59952462-e35fc400-9441-11e9-9d5a-fc189cf5327f.png)

## **Conclusion**

> ## Input.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab11input1.PNG?raw=true)

> ## Output.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab11output1.PNG?raw=true)

> Contributions.

 For this program, Nagababu Chilukuri did the mapper and reducer part and outputs and algorithm representation is by grace Sylvia. 

### **2. Implement a MapReduce algorithm for finding Average and count problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram**


## **Workflow**

In the mapper phase, the given input is processed and split into the key, value pairs. In the reducer phase grouping the occurrence of similar things and counting at the end of the reducer phase.

### **Mapper**

In the mapper phase, the input data is processed with “,” delimiter and gives the first part as keys and the second part as values which is sent over through the next phase for summation.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p23.PNG?raw=true)

### **Combiner**

In the combiner phase, the key-value pairs obtained is processed with summation and counting average which probably reduces the amount of data that need to be processed by the reducer.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p24.PNG?raw=true)

### **Reducer**

Finally, in the reducer phase the count, average obtained is processed and shows the output.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p25.PNG?raw=true)



## **Algorithm**


![image](https://user-images.githubusercontent.com/15259752/59974460-199c6100-9572-11e9-829d-2de37e9146af.png)



## **Conclusion**

> ## Input.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p21.PNG?raw=true)

> ## Output.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1p22.PNG?raw=true)

>Contributions.

For this program Nagababu Chilukuri did the mapper and combiner part, Grace Sylvia did the reducer part and outputs and Pavan Kumar did the algorithm representation.

## **3. Create a Hive Table including Complex Data Types:**


 
> 1. Creating hive table using zomato with complex data types as follows:

 ![image](https://user-images.githubusercontent.com/15259752/59972623-1d22ee80-9558-11e9-98a2-f450eb0b761d.png)



Here the table is created using complex data types with side properties to handle quotes and comma delimiter in zomato dataset.

> 2. Creating the second table and upload it in the hive as follows:

 ![image](https://user-images.githubusercontent.com/15259752/59972625-29a74700-9558-11e9-9912-9e9804d10467.png)

Use built-in functions in your queries:


> 3. Max() and row_number() are the 2 built in functions we have used in hive:
 
![image](https://user-images.githubusercontent.com/15259752/59972626-3166eb80-9558-11e9-8e72-bf159b55fe41.png)
 
> 4. The row_number() function is useful while handling sql query in database:

 ![image](https://user-images.githubusercontent.com/15259752/59972632-5f4c3000-9558-11e9-948e-78fd7eb7d87d.png)


The row id is column is inserted at the end of the column as follows:

 
![image](https://user-images.githubusercontent.com/15259752/59972630-58bdb880-9558-11e9-9077-c49c308906c6.png)
 
C.Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of the box.

> 5.  Pattern recognition is done as follows:

![image](https://user-images.githubusercontent.com/15259752/59973035-13e95000-955f-11e9-99ea-d9aba003dc17.png)



> 6.  Nullvalue deletion in the hive table:

![image](https://user-images.githubusercontent.com/15259752/59973066-a12ca480-955f-11e9-8a33-fe61341c269c.png)

> 7.  By selecting the not null values and creating the row number we will delete most of the null values inside the table while doing the table cleaning process:

![image](https://user-images.githubusercontent.com/15259752/59972641-7ee35880-9558-11e9-8d55-69ebc6cd1e79.png)
 



> 8. By creating the distinct table so that the duplicate values are deleted in the table which is also a cleaning process:

![image](https://user-images.githubusercontent.com/15259752/59972644-86a2fd00-9558-11e9-9c47-c00f0f9c5a40.png)


> 9. Creating views in a database is always known for hiding certain personal information so that everyone cannot see the hidden view in a database.

![image](https://user-images.githubusercontent.com/15259752/59972646-8dca0b00-9558-11e9-8b36-974911e1f8f5.png)5 r

 
 
> 10. AS in the columns in the dataset are similar hence we perform joints as follows:

1.Equijoin:

![image](https://user-images.githubusercontent.com/15259752/59972648-94588280-9558-11e9-8023-6fa3d70657d1.png)
 
2.Right outer join:
 
 
![image](https://user-images.githubusercontent.com/15259752/59972651-9de1ea80-9558-11e9-97c9-3dba509b963f.png)

>Contributions.

For this queries everyone in the team distributed equally.


Thus using the dataset of 9558 rows and 22 columns including rowid we have cleaned the dataset and got the output for all important queries that is necessary for the corporate culture.


## **a. Create a Solr Collection including our own Field Types**

## **b. Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of the box.**

## **c. Implement at least 5 nested queries among the 10.**

## **d. Record the time execution for the queries.**


## **Dataset**

A. Zomato Restaurants Data 

https://www.kaggle.com/shrutimehta/zomato-restaurants-data

## **Queries**

> ## 1. A number of rows with data color Green.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s2.PNG?raw=true)

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s21.PNG?raw=true)

> ## 2. The average cost for two people greater than 1000.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s3.PNG?raw=true).

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s31.PNG?raw=true)

> ## 3. A number of rows with delivery yes.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s4.PNG?raw=true)


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s41.PNG?raw=true)

> ## 4. A number of rows with range two people 100 to 1000.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s5.PNG?raw=true)


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s51.PNG?raw=true)

> ## 5. A number of rows with Juan City.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s7.PNG?raw=true)


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s71.PNG?raw=true)


> ## 6. Count the Number of rows with delivery yes.

![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s8.PNG?raw=true)


![](https://github.com/Nagu34/Big-data-programming/blob/master/lab-1/Documentation/lab1s81.PNG?raw=true)

> ## 7. Selecting the rows with Human raced Male superheroes.

![image](https://user-images.githubusercontent.com/15259752/59998279-9b4cc700-9624-11e9-8a8b-5e81bca1077a.png)

### **Elapsed Time: 3msec.**

> ## 8. Selecting the rows with 0<height<150 female superheroes.

![image](https://user-images.githubusercontent.com/15259752/59998291-a273d500-9624-11e9-8d6c-e49375bba7d3.png)


### **Elapsed Time: 5msec.**

> ## 9. Selecting the no of rows with Height>200 Human race superheroes

![image](https://user-images.githubusercontent.com/15259752/59998297-a7d11f80-9624-11e9-9147-a2c4ff2e85da.png)


### **Elapsed Time: 10msec.**

> ## 10. Selecting the no of rows with the superheroes who are females and have good 

![image](https://user-images.githubusercontent.com/15259752/59998307-ae5f9700-9624-11e9-8955-479a7aa2bec9.png)


### **Elapsed Time: 6msec.**

> ## 11. Selecting the rows with the superheroes who are not having hair and from the human race

![image](https://user-images.githubusercontent.com/15259752/59998329-b8819580-9624-11e9-8261-167425a1494f.png)


### **Elapsed Time: 15msec.**

>Contibutions.

For this solr part first part is shared equally with everyone in the team, final part nested queries are done by Pavan Kumar. Whole wiki page documentation is done by Nagababu Chilukuri and documentation references are provided by the teammates.