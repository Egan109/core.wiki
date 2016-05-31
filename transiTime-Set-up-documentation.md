
 i'll be documenting my try at setting up transiTime to be used as help for anyone else trying to set up transiTime 
## Steps to set up transiTime
##1) Set up database
-if this causes trouble look to database documentation for help with this. Transtime works with Mysql, Postgresql, and oracle

-i'll be using Postgresql. 
##2) Setting up Schema structure
for this navigate using command prompt(could also be done in eclipse) to "where you have transiTime stored"\core\transitime\target


where you should see a list of applications including SchemaGenerator.jar

to set up the SQL queries that will create the schema structure (ie.the tables required for transiTime) 

enter SchemaGenerator.jar -o "where you want the outputted sql files to go" -p org.transitime.db.structs    


example :SchemaGenerator.jar -o C:\Users\Brendan\Documents\Transitime\transiTimeSchema -p org.transitime.db.structs

this will send the files to where you previously instructed eg C:\Users\Brendan\Documents\Transitime\transiTimeSchema. find these files and run them in your sql. this will create the Schema structure for transiTime

note:there is a separate sql file for each type of database software you may be using. you only need to run the one that applies to you. (i.e if your using postgresql run the postgresql the others will not be compatible) 

## Running GTFSFileprocessor.jar (importing GTFS static data)
