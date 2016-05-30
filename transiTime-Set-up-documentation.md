# transiTime set up
 i'll be documenting my try at setting up transiTime to be used as help for anyone else trying to set up transiTime 
## Steps to set up transiTime
##1) Set up database
-if this causes trouble look to database documentation for help with this. Transtime works with Mysql, Postgresql, and oracle

-i'll be using Postgresql. 
##2) Setting up Schema structure
for this navigate using command prompt(could also be done in eclipse) to <where you have transiTime stored>\core\transitime\src\main\java\org\transitime\applications

where you should see a list of applications including SchemaGenerator.jar

enter SchemaGenerator.jar -o "where you want the outputted sql files to go" -p org.transitime.db.structs    

to set up the schema structure (ie.the tables required for transiTime) 

example :SchemaGenerator.jar -o C:\Users\Brendan\Documents\Transitime\transiTimeSchema -p org.transitime.db.structs