                                                      Welcome to ICP5

> ## Introduction:

## Sqoop:

* Designed for efficiently transferring bulk data between Hadoop and structured data stores such as relational databases Sqoop imports data from external structured databases into HDFS or related data stores like Hive
* Sqoop can also used to export from Hadoop to external structured databases
* Sqoop works with relational databases such as : Teradata, Oracle, MySQL, PostgreSQL and etc..
* It provides scalable processing environment for structured and unstructured data
* Sqoop act like ETL tool used to copy data between HDFS and SQL databases.

## Sqoop Architecture:

![image](https://user-images.githubusercontent.com/15259752/59705162-7212dd80-91c3-11e9-8fbf-07406ea82969.png)


> ## InClass Exercise-1:


### 1.Create table in MySQL and Import into HDFS through Sqoop.
### 2.Export table from HDFS to MySQL

> creation of table in mysql:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/TablecreaNinsert.PNG)

> Importing by using the sqoop:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/sqoopimport.PNG)

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/sqoopimp1.PNG)

> InClass Exercise-Part2:

### Create HIVE tables using Hbase;

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/Hivetabcreation.PNG)

> Creating target table in mysql:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/targetabmql.PNG)

> exporting in hadoop:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/exportinginhadoop.PNG)

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/exportedhadoop.PNG)

> Table in mysql:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/tableinql.PNG)

> InClass Exrcise-Part3:

### **Here Stocks dataset is taken for Implementation.**

> Create table in hive and load the dataset:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/part3.1hivetable%20creation.PNG)

> creating the table in mysql to import from hive:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/part3.2sqlTC.PNG)

> Importing from hive to sql using sqoop:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3importtosqlPNG.PNG)

Form 3 intuitive questions from your dataset:

1.Statistics

2.WordCount

3.Identifying pattern

### **1.statistical query in hbase using the stock table:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3statistics.PNG)

**### 2. Wordcount query in hbase:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/wcquery.PNG)

> **WordCount Output:**

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/wc%20output.PNG)

### **3.Identifying pattern:**

 The pattern "LIKE" in hbase to find %24% inbetween occurring values in the stock dataset.

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3Identifypattern%20output.PNG)


