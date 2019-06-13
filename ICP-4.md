WElcome to Icp-4
 > Introduction.
  
## HIVE.

 * A data warehousing system to store structured data on Hadoop file system
*  Provide an easy query these data by execution Hadoop MapReduce plans
*  Make the unstructured data looks like tables regardless how it really lay out
*  SQL based query can be directly against these tables 
*  Generate specify execution plan for this query

## HIVE Architecture.

![](http://sungsoo.github.com/images/hive_architecture.png)

> InClass Exercise.

### **1.In real life what is the total amount of petrol in volume sold by every distributor?**


> SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive1.PNG)

### **2.Which are the top 10 distributors ID’s for selling petrol and also
display the amount of petrol sold in volume by them individually?**

>SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;

