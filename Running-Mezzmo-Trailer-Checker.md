Last updated May 19, 2023

There Mezzmo Trailer Checker is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.


### Command options

The Mezzmo Trailer checker has a small set of commands to operate the tool, download trailers, update your database and provide CSV output reports.

|       Command         |                   Function                                                                       |
|-----------------------|--------------------------------------------------------------------------------------------------|
| sync                  | Syncs the Mezzmo Trailer Checker to the Mezzmo database without fetching any trailers.           |
| trailer               | Runs the trailer checker normally starting with the first / oldest movie in the Mezzmo database. |
| trailer new           | Runs the trailer checker normally starting with the newest movie in the Mezzmo database.         |
| trailer name          | Runs trailer checker for movie name (i.e. trailer name "Christmas Vacation" )                    | 
| trailer number        | Runs trailer checker for movie number (i.e. trailer number 1215)                                 | 
| csv trailer           | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the trailer information in the Mezzmo Trailer Checker                    |
| csv history           | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the history information in the Mezzmo Trailer Checker
| csv notrail           | Creates a CSV file with a listing of all movies in the Mezzmo database with no trailers          |
| check                 | Updates missing trailer duration, size or resolution information in the Checker database         |
| check new             | Updates and overwrites trailer duration, size, resolution and frame rate fields in Checker database          |
| stats                 | Generates summary statistics for trailers                                                        | 
| stats frame           | Generates frame rate summary statistics for local trailers                                       | 
| show                  | Generates [a listing](https://user-images.githubusercontent.com/63779136/233056976-9612286d-c8b1-47b4-a84e-f1421c76d6cd.jpg) of all Mezzmo trailers with an error status                                  |                                                                                                
| show name             | Displays trailer information for movie name (i.e. show name "Christmas Vacation" )               | 
| show number           | Displays trailer information for movie number (i.e. show number 1215)                            | 
| clean name            | Clears trailer trailer information for movie name (i.e. clean name "Christmas Vacation" )        | 
| clean number          | Clears trailer database information for movie number (i.e. clean number 1215)                    | 
| backup                | Creates a time stamped file name backup of the Mezzmo Trailer Checker database                   | 

<br>

**Example uses**: 

trailer_checker.py sync <br>
trailer_checker.py trailer new <br>
trailer_checker.py show <br>

<br>
    
### Recommended Usage Sequence

Open a command window and run trailer_checker.py

* run trailer_checker.py sync
* run trailer_checker.py trailer
* run trailer_checker.py check
* run trailer_checker.py csv trailer
* review CSV file which has a complete listing of Mezzmo trailers


**Notes**
* The sync command is only suggested as the first step when running the Mezzmo Trailer Checker for the first time.  This step will ensure the tool can connect to your Mezzmo database server, get current trailer information and import the data into the Mezzmo Trailer checker prior to attempting to download trailers.
* When you run the trailer command the sync process is one of the first things the Mezzmo Trailer Checker does, to grab any new trailers which have been added to Mezzmo since the last time the tool was run.  
* Run "trailer_checker.py check" after you have made manual changes to the trailer files.
* A "check new" can take awhile since it will check every local trailer in your trailer folder.  It will also identify any that are missing and will provide a status after every 100 trailers it checks. 

<br>


***


### How to add local trailers

If you are a Mezzmo Kodi addon user or have read this Wiki, you will notice that the theme of almost everything is centered around making things easy to use and as automated as possible.  Adding local movie trailers with the Mezzmo Trailer Checker is no different.  It's a simple 3 step  process:

1. Stop the Mezzmo server process and GUI
2. Run the Mezzmo Trailer Checker tool with "trailer_checker.py trailer" or "trailer_checker.py trailer new"
3. Restart the Mezzmo server process and GUI

I run the "trailer_checker.py trailer new" command when I add new movies to Mezzmo.  This causes the tool to find the newest movies without local trailers, download them and added them to the Mezzmo database.  It's all automatic.  No more manually downloading trailers, cutting and pasting the names into Mezzmo and then moving them to the trailer folder.  The Mezzmo Trailer checker does it all.    

Here's an example of running the tool against a single movie to see the tool in action.  First we look at the movie in Mezzmo where we see the movie is unlocked and only has You Tube trailers.


![usage1](https://user-images.githubusercontent.com/63779136/233150813-5630df66-e420-4130-b128-c9ccceec9154.jpg)

Next I shut down the Mezzmo server service and GUI, then run the Mezmo Trailer Checker Tool, observing the output.

![usage2](https://user-images.githubusercontent.com/63779136/233150817-d6d64c96-c9ad-4ae7-b59d-3813559997b8.jpg)

Lastly, I restart the Mezzmo server service and GUI.  Now I see the movie is locked and the local trailers have been placed ahead of the You Tube trailers (based upon my config preferences).

![usage3](https://user-images.githubusercontent.com/63779136/233150820-fce3b65c-24c6-4c15-bd11-b9adca9c9094.jpg)

The new local trailers are now ready for playback on the various Mezzmo Kodi and non-Kodi clients.

<br>

### Updating Local Trailers

Another common task that the Mezzmo Trailer Checker helps make easier and automate is modifying or updating your Mezzmo local trailers.  In this example I run the "show" command to get a list of all movie with bad trailers.  

![usage4](https://user-images.githubusercontent.com/63779136/233767164-8a20c3a5-828c-4746-b332-af09ef8e65f1.jpg)

In this example I pick a movie to fix and look at it on Mezzmo in the movie properties tab..  

![usage5](https://user-images.githubusercontent.com/63779136/233767165-b040463c-a8e9-44a9-9674-bb7acb6e536f.jpg)

Then I run Mezzmo's "Get Online Video Metadata" feature which updates the trailers in Mezzmo with 4 new You Tube trailers..

![usage6](https://user-images.githubusercontent.com/63779136/233767166-8e37bd8c-5c9c-43c5-b02f-3f30097bfecb.jpg)

Next I clear the existing trailer information out of the Mezzmo Trailer checker database with the "clean name Jumper" command.

![usage7](https://user-images.githubusercontent.com/63779136/233767371-ccc326b6-0597-4729-a24e-f12abad99f3a.jpg)

The run the "trailer" command to instruct the Mezzmo Trailer Checker to download the 4 new You Tube trailers and make them local trailers. 

![usage8](https://user-images.githubusercontent.com/63779136/233767372-68ee0390-24b5-492c-af31-8d6e2eb4c967.jpg)

Lastly, I go back into the movie properties in Mezzmo and I see the movie locked and the local trailers now in the movie. I also notice that the 1080P Official trailer is first in the list, ahead of the official 360P official trailer.  

![usage9](https://user-images.githubusercontent.com/63779136/233767373-78397356-1448-4f72-bbac-bee7da3df4a8.jpg)

If you wanted to get rid of the 360P official trailer but keep everything else, the easy process would be:

1. Delete the 360P official trailer in the Mezzmo movie properties
2. Run the "clean name Jumper" command in the Mezzmo Trailer Checker
3. Run the "sync" command in the Mezzmo Trailer Checker

This is mostly the same as the example above except the "sync" command just updates the Mezzmo Trailer checker database whereas the "trailer" command does both a sync and downloads new local trailers.  Sync would be quicker and not increment your daily You Tube download totals.  

<br>

***


### Output and Logs

When you run the Mezzmo Trailer Checker it will output the most important information to the command window so you have a summary of what it is doing.  For example it will show the various checks, download statuses and Mezzmo database updates.  Certain errors, like a You Tube trailer no longer being available or skipping a movie which already has local trailer information will be displayed.

Here's a sample display of running the Mezzmo Trailer Checker against with the configuration file set to check 2 movies:


![output3](https://user-images.githubusercontent.com/63779136/230903914-767bbdd4-babb-4f9d-ac80-292d10be19ab.jpg)

<br>

Here is the more detailed corresponding output from the logfile, specified on the configuration file.

![output4](https://user-images.githubusercontent.com/63779136/230904701-05ca54c5-96f5-487d-8d56-88ab2a95c250.jpg)

<br>

Here is the output when you run "trailer_checker.py show"  You can see the status of all trailers via the [CSV export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) capability. 

![show1](https://user-images.githubusercontent.com/63779136/233056976-9612286d-c8b1-47b4-a84e-f1421c76d6cd.jpg)


Additional logging enhancements will be added in upcoming releases of the tool.

<br>
<br>






         