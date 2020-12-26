# **Data Partition**
* Partitioning Method
* Partitioning Criteria
* Common problems of Data Partitioning

Data Partitioning is a technique to break up a database into small parts. it is a process of splitting up a DB/table across multiple machines to improve the manageability, scalability, performance, and load balancing of an application. 

## Partitioning Method

### 1. Horizontal Partition: 
In this approach, we are adding more machine horizontally and divide the tables into a certain number. suppose we have 10000 rows, then in the first machine keep 5000 data and in another machine keep 5000 data. in this fashion, if we need to add more rows then it is easier to add more machines. 
this is also called range based partitioning as we are storing different ranges of data in separate tables. Horizontal partitioning is also called Data Sharding.

The key problem with this approach is that if the range is not chosen carefully then partitioning schema will lead to unbalanced servers.
