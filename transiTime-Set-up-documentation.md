
 I'll be documenting my attempt at setting up transiTime to be used as help for anyone else trying to set up transiTime 
## Steps to set up transiTime
##1) Create database
-if this causes trouble, look to database documentation for help with this. Transtime works with Mysql, Postgresql, and oracle

-I'll be using Postgresql. 
##2) Setting up schema structure
For this navigate using command prompt(could also be done using eclipse) to "where you have transiTime stored"\core\transitime\target


where you should see a list of applications including SchemaGenerator.jar

to set up the SQL queries that will create the schema structure (ie.the tables required for transiTime) 

enter:

 java -jar SchemaGenerator.jar -o "where you want the outputted sql files to go" -p org.transitime.db.structs    


example :

java -jar SchemaGenerator.jar -o C:\Users\Brendan\Documents\Transitime\transiTimeWebSchema -p org.transitime.db.structs

this will send the files to where you previously instructed eg C:\Users\Brendan\Documents\Transitime\transiTimeSchema. find these files and run them in your SQL. this will create the schema structure for transiTime

When you're done it should look something like this:
![](http://i.imgur.com/PpieUBj.png)

note:there is a separate SQL file for each type of database software you may be using. you only need to run the one that applies to you. (i.e if you're using PostgreSQL run the PostgreSQL the others will not be compatible) 


you can also run this to make the schema for the webapp

Example:

java -jar SchemaGenerator.jar -o C:\Users\Brendan\Documents\Transitime\transiTimeSchema -p org.transitime.db.webstructs

## Running GTFSFileprocessor.jar (importing GTFS static data)
This will bring the GTFS data from the GTFS file into the transiTime database so it can be used by transiTime.

### Step 1)-Creating the transiTimeConfig.XML file
For this, you will need to create a transiTimeConfig.XML file(there may be another way to do this without creating the XML file but I'm not sure how to do it).

look here for an example of the config file you will need to create:

https://github.com/scrudden/transitime-docker/blob/master/config/transiTimeConfig.xml

Create this file somewhere you can reference it. I created it in the transiTime/core by duplicating the pom file and renaming it to transiTimeConfig.xml and then replacing everything in that file with the contents of the transitimeConfig.XML file that I linked to above.

### Step 2)-Altering the transiTimeConfig.xml file

You will need to make a few changes to this file for it to work with your setup

The first change will be to alter the database values.


transiTimeConfig.xml-orginal file (found on line 36)
>
>\<db>     
>       \<dbName>AGENCYNAME</dbName>\</dbName>

>      <dbHost>POSTGRES_PORT_5432_TCP_ADDR:POSTGRES_PORT_5432_TCP_PORT</dbHost>

>       <dbType>postgresql</dbType>

>       <dbUserName>postgres</dbUserName>

>       <dbPassword>PGPASSWORD</dbPassword>

>\<db>   
>

![](http://i.imgur.com/3NCZxTh.png)

This is a picture of my database set up I've highlighted which value are used for each variable in the config file.

transiTimeConfig.xml-My altered file
>
>\<db> 
       
>       <dbName>postgres</dbName>

>        <dbHost>localhost:5432</dbHost>

>        <dbType>postgresql</dbType>

>        <dbUserName>transitime</dbUserName>

>        <dbPassword>0000</dbPassword>

>\</db>  
>

You will also need to change the Hibernate config file to your own setup
eg
Orginal <Hibernate> from transiTimeConfig.XML file(found line 43)

>\<hibernate>

>       \<configFile>

>           /usr/local/transitime/config/hibernate.cfg.xml

>      \</configFile>        
>\</hibernate>

My altered Hibernate file:
>\<hibernate>

>      <configFile>

>           C:\Users\Brendan\Documents\Transitime\core\transitime\src\main\resources\postgres_hibernate.cfg

>      </configFile>     
   
>\</hibernate>

note:you do not need to make the hibernate file, it is included in the transiTime application, you just need to point to it correctly
### Step 3)-Running GtfsFileProcessor.jar

With that all done, you can run the line from where you ran SchemaGenorator.jar (eg "where you have transiTime stored"\core\transitime\target)

java -jar GtfsFileProcessor.jar -c <transitimeConfig.xmlfilelocation> -gtfsDirectoryName <GTFSfilelocation> -storeNewRevs  -maxTravelTimeSegmentLength 1000

Example

java -jar GtfsFileProcessor.jar -c C:\Users\Brendan\Documents\Transitime\core\transiTimeconfig.xml -gtfsDirectoryName C:\Users\Brendan\Documents\GTFS\GTFSAUS\ -storeNewRevs  -maxTravelTimeSegmentLength 1000

GtfsfileProcessor.jar can run with many different arguments (eg can use a URL for the GTFS instead of file on local machine)
for a full list type GtfsfileProcessor.jar -help

## Running CreateApikey
This is will create an api key for the system to use.

This will have to be run from the target directory of transitime like GtfsFileprocessor.
If running in code be aware that it will return the api key and you will need to store this someway for use later.

java -jar CreateAPIKey.jar -c "Whereyouhavetransitimestored/core/transitime/src/main/resources/transiTimeconfig.xml" -d "foo" -e "email@adress" -n "Name" -p "123456" -u "http://www.transitime.org"

example

java -jar CreateAPIKey.jar  -c "C:/Users/Brendan/Documents/Transitime/core/transitime/src/main/resources/transiTimeconfig.xml" -d "foo" -e "egan109@hotmail.com" -n "Brendan Egan" -p "123456" -u "http://www.transitime.org"

## Running Core.java

To run the Core of the transitime Application 
run the line 
java 
-Dtransitime.configFiles=C:\<whereyouinstalledtransitime>\core\transitime\src\main\resources\transiTimeconfig.xml -Dtransitime.core.agencyId=02 -Dtransitime.logging.dir=C\<whereyouinstalledtransitime>\core\transitime\logs - jar configRev 0 /dev/null 2>&1

transiTimeconfig.xml, agencyId, and logs location are virtual machine arguments while configRev is a program arugment,
The log location is where the output of core will go, ie the log files, it will create a series of folders for each day and month in the specified location

