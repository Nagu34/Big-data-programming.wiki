                                                 Welcome to Lab Assignment-2


### **Team Id: 4**

### **Member 1: Nagababu Chilukuri**

### **Class Id: 4**

### **Member 2: Grace Sylvia**

### **Class Id: 30**

### **Member 3: PavanKumar Manchalla**

### **Class Id: 16**

------------------------------------------------------------------------------------------------------------------------

## **Introduction.**

This lab assignment deals with the implementation of the MapReduce algorithm for finding Facebook common friends problem and Counting and summing problem statement given and running the MapReduce job on Apache Spark. The second part deals with running the Hive and Solr queries for the given datasets.

## **Objective.**


### **1. Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark**

## **Approach.**

Take the input from the given use case A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D. For each user, iterate the friends and generate the keys of them. In the reducing phase, each intermediate key would get exactly two values. Compare the two values, that is their friend list and leave the repeated.

## **WorkFlow.**

### **Mapper.**

In Mapper phase from the given input, iterate the friends himself/herself and generate the key, value pairs of each friend.
## **Reducer.**

In the reducer phase the key, value pairs of friends are grouped based on friends with same keys and then reduced to find mutual friends.


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/1.PNG)



## **Algorithm**

![image](https://user-images.githubusercontent.com/15259752/59952462-e35fc400-9441-11e9-9d5a-fc189cf5327f.png)

## **Conclusion**

> ## Input.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/input.PNG)

> ## Output.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/output.PNG)

> Contributions.

 For this program, Nagababu Chilukuri did the mapper and reducer part and outputs and algorithm representation is by grace Sylvia and Pavan Kumar. 

## **2.Spark Data Frames:**

1.FIFA World Cup :https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv


1. ### **Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.**
1. ### **Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box.**
1. ### **Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results**

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/2.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/3.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/4.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/5.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/6.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/7.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/8.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/9.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/10.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/11.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/12.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/13.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/14.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/15.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/16.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/17.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/18.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/19.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/10.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/21.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/22.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/23.PNG)
![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/24.PNG)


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