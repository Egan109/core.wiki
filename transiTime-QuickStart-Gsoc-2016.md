#  Google Summer of Code 2016


##Project 

To create a QuickStart version of the transiTime application

##Details

Currently, the set up of transtime is very complex with little available documentation this creates the first barrier to entry, preventing adoption and lowering ease of use, my goal is to create a QuickStart version of the TransitTime application similar to the current OneBusAway's Quickstart 

## Mentors
My mentors for this project are Séan  Óg Crudden,Stefan Steiniger along with Sean Barbeau.

##To try out the transitimeQuickStart:

https://github.com/Egan109/core/wiki/TransitimeQuickStart-manual

##Links to project

https://github.com/Egan109/core/commits/master

All code produced for the project:

https://github.com/Egan109/core/tree/master/transitimeQuickStart

Wiki page with slide/images of transitime running:

https://github.com/Egan109/core/wiki/transiTime-QuickStart-Gsoc-2016

Set up documentation produced during construction of code for future developers to work on transiTime.

https://github.com/Egan109/core/wiki/transiTime-Set-up-documentation

## Transitime Working!
TransitimeQuickStart has gotten to a functional level with only a few issues remaining, which can be seen here:

https://github.com/Egan109/core/issues

Here are some pictures of it running.

The first GUI element, the Input Panel

![](http://i.imgur.com/SDB4IOv.png)

This leads to the second panel the Output Panel

![](http://i.imgur.com/Ilc7vLC.png)

From here you can select open in browser to see the web app running in your default browser.

Here you can see an example running with the default gtfs files for transitimeQuickStart.

![](http://i.imgur.com/gZj2BcK.png)

Here is another example with same data. different route. note the bus information

![](http://i.imgur.com/kCFTass.png?1)


 
## **Report**

### 8th to 12th
Change the config file used from transiTimeconfig.xml to transitime.properties file.

Implement the solution to allow transitimeQuickStart to run as a .jar

Document in java docs the transitimeQuickStart Code.


### 1st to 5th of august

Added multiple functions to web apps. It now uses the right API key for API calls.

The map in the Web app now works.

We now have a working gtfs RealtimeFeed. Thanks to Sheldon, and sound transit for supplying this. This will be the new default data used in the TransitimeQuickStart.

Added an exception panel that will show when an exception occurs in starting transitimeQuickStart.

Added opening web app in default browser from output panel.

### 25th to 29th
Transitime Tests using database now pass.

Added web app unit test.

Added web app calling to transitimeQuickStart.

The Web app and API now run on the same server.
### 18th to 22nd July

Jetty API has been debugged.

The TransitimeQuickStart can now run from maven using the command:
mvn exec:java -Dexec.mainClass="org.transitime.gui.TransitimeQuickStart".

With help from my mentor, the issue which stopped transitimeAPI.war running from the quickstart jar now has a solution. This solution needs to be integrated.

All tests in the transitimeQuickStart run and pass.

Gui has been tidied up. Real output locations/URLs added.

The code has been tidied up, try catch blocks added to all methods. along with logger output.

### 11th to 15th July

Added API in Jetty unit test

Added API in jetty function to QuickStart

### 3rd to 8th July

Ran the Apikeymanager successfully.

Added calling Apikeymanager to QuickStart.

Added Apikeymanager output to QuickStart .

Completed a Jetty tutorial.

Started work on starting API web app in Jetty from a unit test.

### 27th to 1st July

Created a unit test for the transitime Core.

Added Core calling function to transiTimeQuickStart.

Added realtimefeedURL input to transiTimeQuickStart.

Added log location input to transiTimeQuickStart.

Added placeholder outputs to output panel.

### 20th to 24th June

Configured and ran The Core of the transiTime application,

Fixed errors relating to the Postgres to hsql migration. All tests now run successfully.

Add calling the GtfsFileProcessor function to the QuickStart gui, however not fully functioning.

Further implemented the browse function in the transitimeQucikStart. you can now select zip files using a file browser.

### 13th to 17th June

Completed junit test for GtfsFileProcessor,

Added license information to created java files

Completed a tutorial on  Hibernate/HSQL/Maven allowing greater understanding of the transitime project.

Configured the Junit Test for GtfsFileProcessor to work with HSQL instead of PostgreSQL. 

### 7th to 10th June

Started work on GUI for transitimeQuickStart. This is on GitHub. 

https://github.com/Egan109/core/tree/master/transitimeQuickStart

Created welcome, input and output panels.

![](http://imgur.com/qUZ0wv4.png)
![](http://imgur.com/xiUkZzT.png)
![](http://imgur.com/yl1faeM.png)

Added Information page and file browsing elements to GUI.
Configured transitimeQuickStart module to successfully build with maven and run on foreign (mentors) machine. This was done by altering the pom file. 
Created junit test stub for GtfsFileProcessor.
I had a call with my mentor. This is arranged to happen weekly.
### 30th-3rd June

I made progress in setting up transiTime.
I created and set up the database needed for transiTime. 
I set up the schema structure for the transiTime core, created the transiTimeConfig.xml file and configured it for my own setup.
I imported GTFS data from a GTFS file into the transiTime database.
During this process, I identified a bug in the GTFS file processor and raised it as an issue on the transiTime Github.
https://github.com/Transitime/core/issues/32#issuecomment-223153813

I heavily documented everything to help anyone else trying to set up transiTime, this can be found here:

https://github.com/Egan109/core/wiki/transiTime-Set-up-documentation

I had a call with my mentor. This is arranged to happen weekly.



###  27th to 28th May

![GUI, OBA, Transitime, Installation, QuickStart, OSgeo, Gsoc, report](http://i.imgur.com/vruNIiB.png)
-Created draft design for gui detailing input fields and expected output.  
                            This is a general concept of the Installation gui for the transiTime QuickStart. I designed it                             to mimic the OBA Quickstart to a degree as users using this will most likely be familiar with the OBA version.This I hope will add to the ease of use. 

-Researched further into GTFS and GTFS realtime feeds gaining a greater understanding of the project with help from my                          mentor.

### 10th to 26th May

-Study+exams-finished on the 26th

-Git commits-done

### 8th to 10th May

1. Start OBA QuickStart-done

2. Install Postgres Sql-done

### 2nd to 7th May

1. 1-Introduce Myself and project on TransiTime mailing list and OBA mailing lists.-done

2. Set up and link Github Wiki from Osgeo website-done

3. Put sample test project into Github, get use to GitHub-done
Ref-https://www.youtube.com/watch?v=HVsySz-h9r4

4. Clone TransiTime from Github and build with maven then pull into eclipse using eclipse maven plugin-done

5. Clone OneBusAway and build with maven then pull into eclipse using eclipse maven plugin-done

### 24th April to 1 May

1. Installing and understanding maven.-done

2. Installing Eclipse -done

##Student's Biography
2nd year Computer science and Software Engineering student at Maynooth University  
