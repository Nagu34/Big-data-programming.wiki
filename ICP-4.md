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

> ## **1. InClass Exercise.**

### **1.In real life what is the total amount of petrol in volume sold by every distributor?**


> **SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;**`

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive1.PNG)

### **2.Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?**

>**SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive2.PNG)

### **3)Find real life 10 distributor name who sold petrol in the least amount.**

>**SELECT distributer_id,vol_OUTFROM petrol order by vol_OUTlimit 10;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive3.PNG)

### **4)List all distributors who have this difference, along with the year and the difference which they have in that year.**
>**SELECT distributor_name,year,(vol_in-vol_out) from pterol where (vol_in-vol_out)>500;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive4.PNG)

> ## **2.InClass Excercise.**

### **1) Using the dataset list the total number of medals won by each country in swimming.**

>**select country,SUM(total) from olympicwhere sport = “Swimming” GROUP BY country;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive5.PNG)

### **2)Display real life number of medals India won year wise.**

 > **select year,SUM(total) from olympic where country = “India” GROUP BY year**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive6.PNG)

### **3)Find the total number of medals each country won display the name along with total medals.**

>**select country,SUM(total) from olympic GROUP BY country;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive7.PNG)

### **4)Find the real life number of gold medals each country won.**

> **select country,SUM(gold) from olympicGROUP BY country;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive8.PNG)

### **5) Which country got medals for Shooting, year wise classification?**

> **select country,total from olympic where sport ="Shooting" order by year;**

![](https://github.com/Nagu34/Big-data-programming/blob/master/ICP-4/Documentation/hive9.PNG)
