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

This lab assignment deals with the implementation of the MapReduce algorithm for finding Facebook common friends problem and Counting and summing problem statement given and running the MapReduce job on Apache Spark. The second part deals with running the Spark dataframes.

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

 For this program, Nagababu Chilukuri did the mapper and reducer and algorithm part and outputs and representation is by grace Sylvia and Pavan Kumar. 

## **2.Spark Data Frames:**

1.FIFA World Cup :https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv


1. ### **Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.**
1. ### **Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box.**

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

> Creating RDD and finding the winners and year.


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/12.PNG)


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/13.PNG)


2. ### **Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results**

> Selecting the highest no of goals with winning country and venue are same.


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/14.PNG)



![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/15.PNG)

 

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/16.PNG)

>Selecting no of times Brazil won the World Cup.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/17.PNG)



![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/18.PNG)

> Selecting the Argentina WorldCup statistics.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/19.PNG)



![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/10.PNG)

> Selecting highest no of goals scored by a country greater than 150.


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/21.PNG)

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/22.PNG)


3. ### **Spark Streaming Task**

**Perform Word-Count on Twitter Streaming Data using Spark.**

## **Approach.**
 
Hook up to Apache Streaming to the incoming Twitter stream data and then filter the stream for keywords and then capture the tweets with specific filter and apply word count on them.

## **WorkFlow**


In the listner code the twitter developer credentials to grab the twitter stream data with local host connection.


![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/23.PNG)

After getting the specific tweet data stream and then count the words with incoming tweets.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/24.PNG)

## **OutPut:**

Here the specific tweets are about Cricket with no of tweet counts.

![](https://github.com/Nagu34/Big-data-programming/blob/master/Lab-2/Documentation/listner.PNG)

>Contibutions.

For this Spark DataFrame part is done by Nagababu and Grace Sylvia, final part Twitter are done by Pavan Kumar. Whole wiki page documentation is done by Nagababu Chilukuri and documentation references are provided by the teammates.