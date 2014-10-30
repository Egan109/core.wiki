# Database

## Goals
There are several goals with respect to the database:
###Platform Independence
PostGres and MySQL are both good open-source databases. Plus many use Oracle, even with its licensing costs. Users might prefer one over the other. Therefore want to be able to support both. 
###Be able to use AWS
Want to be able to use all the features of AWS including being able to use multiple platforms, replication, scaling, etc. Therefore want to use PostGres, MySQL, or Oracle
###Minimize SQL
To maintain platform independence need to minimize SQL since some SQL is specific to a database.
###Work with POJO objects
Want to specify an object, including all database attributes, in the Java class. Want all reads and writes to be transparent and happen automatically.

##Hibernate
Hibernate allows us to achieve our goals of platform independence, AWS, minimizing SQL, and working with POJO objects, and more.

Downside is that while hiding a great deal of the database work it can obscure problems and make things more difficult until one truly learns the Hibernate system.

