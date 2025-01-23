Last updated January 23, 2025

The Mezzmo Trailer Checker is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.  

**Note that the native Python and Windows x64 exe formats of the Mezzmo Trailer Checker have the exact same command structures.  You can use trailer_checker.py and trailer_checker.exe interchangeably depending upon which version you are running.** <br>

### Command options

The Mezzmo Trailer checker has a small set of commands to operate the tool, download trailers, update your database and provide CSV output reports.

|       Command           |                   Function                                                                       |
|-------------------------|--------------------------------------------------------------------------------------------------|
| sync                    | Syncs the Mezzmo Trailer Checker to the Mezzmo database without fetching any trailers.           |
| trailer                 | Runs the trailer checker normally starting with the first / oldest movie in the Mezzmo database. |
| trailer new             | Runs the trailer checker normally starting with the newest movie in the Mezzmo database.         |
| trailer name            | Runs trailer checker for movie name (i.e. trailer name "Christmas Vacation" )                    | 
| trailer number          | Runs trailer checker for movie number (i.e. trailer number 1215)                                 | 
| csv trailer             | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the trailer information in the Mezzmo Trailer Checker                    |
| csv history             | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the history information in the Mezzmo Trailer Checker
| csv notrail             | Creates a CSV file with a listing of all movies in the Mezzmo database with no trailers          |
| check                   | Updates missing trailer duration, size or resolution information in the Checker database         |
| check new               | Updates and overwrites trailer duration, size, resolution and frame rate fields in Checker database          |
| adjust frame            | Adjust trailers by current frame rate (i.e. adjust frame 25)                                     |
| adjust number           | Adjust trailers by movie number or range (i.e. adjust movie 1 or adjust movie 1 10)              |
| adjust format           | Adjust trailer output format (i.e. adjust format 20 .  Converts format for 20 trailers) 200 is max |
| adjust format x number  | Adjust trailer format output for movie number x                                                |
| stats                   | Generates summary statistics for trailers                                                        | 
| stats frame             | Generates frame rate summary statistics for local trailers                                       | 
| show                    | Generates [a listing](https://user-images.githubusercontent.com/63779136/233056976-9612286d-c8b1-47b4-a84e-f1421c76d6cd.jpg) of all Mezzmo trailers with an error status                                  |                                                                                                
| show name               | Displays trailer information for movie name (i.e. show name "Christmas Vacation" )               | 
| show number             | Displays trailer information for movie number (i.e. show number 1215)                            | 
| show files              | Displays orphaned local trailer files which do not have a Mezzmo database trailer entry          | 
| clean name              | Clears trailer database information for movie name (i.e. clean name "Christmas Vacation" )       | 
| clean number            | Clears trailer database information for movie number (i.e. clean number 1215)                    |
| clean bad               | Clears trailer database information for trailers with Bad status                                 | 
| clean long              | Clears trailer database information for trailers with Long status                                |
| clean skip              | Clears trailer database information for trailers with Skip status                                | 
| clean  files            | Deletes orphaned local trailer files which do not have a Mezzmo database trailer entry           | 
| backup                  | Creates a time stamped file name backup of the Mezzmo Trailer Checker database                   |
| update                  | Force update check for yt-dlp.exe.  Otherwise check is once a day.                               | 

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

***


### Adjusting Trailers

One of the problems with You Tube trailers is a lack of consistency on trailer frame rates and volume.  The Mezzmo Trailer Checker provides two ways to help address the problem for a more consistent viewing experience.  Both options are based upon 3 settings in the [configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File).

| Setting Option        |                         Definition and proper usage                                        |
|-----------------------|--------------------------------------------------------------------------------------------|
| 23.976                | Trailer frame rate (0, 23.976, 24, 25, 30, 50) - Default is 23.976 0 - do nothing          |
| Yes                   | Keep original trailer backup copy when adjusting frame rate or audio level                 |
| 100                   | Trailer volume level adjustment.  30%-200% - Default is 100 for no changes.                |  

When the Frame rate is set to something other than 0 (0 means do not adjust the frame rate of the downloaded trailer) or if the audio level is set to something other than 100, the Mezzmo Trailer Checker will adjust the downloaded trailer to match the frame rate and/or audio level setting.  If you have the backup option set the Mezzmo Trailer Checker will keep a copy of the originally downloaded trailer in a folder called backup located in your local trailer folder.  This way if you don't like the adjusted trailer you can simply copy the original trailer from the backup folder to the local trailer folder without downloading it again.  I highly suggest leaving the frame rate set to 23.976.  In my downloading of local trailers I have seen 60+ frame rates from You Tube, which can cause sync issues when playing [Mezzmo Movie Previews](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#mezzmo-movie-previews) and a set of movie previews have differing frame rates. 

The second way to adjust trailers is on demand with a few commands    

|       Command         |                   Function                                                                       |
|-----------------------|--------------------------------------------------------------------------------------------------|
| csv trailer           | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the trailer information in the Mezzmo Trailer Checker    |  
| check new             | Updates and overwrites trailer duration, size, resolution and frame rate fields in Checker database          |
| adjust frame          | Adjust trailers by current frame rate (i.e. adjust frame 25)                                     |
| adjust number         | Adjust trailers by movie number or range (i.e. adjust movie 1 or adjust movie 1 10)              | 

If you have previously downloaded local trailers where you didn't adjust the trailers but want to now or you've added your own local trailers from another source and you now want to adjust them, the Mezzmo Trailer checker provides the ability to adjust on demand. The settings above work the same way.  The adjustments will be made based upon the frame rate and audio level configuration file settings.  Before doing manual on demand adjustments I suggest running the **check new** command to update the frame rate values in your Mezzmo Checker database and then the **csv trailer** command to output the results to a CSV spreadsheet to see the results.  You can also run the **stats frame** command to see them on the screen.    

Once you have run these commands and have the config file set to how you want, you are ready to do on demand trailer adjustments.  Up to 50 trailers at a time can be adjusted.  

Example on demand adjustments:

|       Command         |                   Function                                                                       |
|-----------------------|--------------------------------------------------------------------------------------------------|
| adjust frame 25       | This will adjust all trailers in the database which have a frame rate of 25 to the frame rate    |
|                       | setting in the configuration file. If the audio setting is not 100, the audio level will also be |
|                       | adjusted to the configuration file setting                                                       |
| adjust number 1000    | This will adjust all trailers in the database for movie number 1000 which have a frame rate      |
|                       | which doesn't match the configuration file frame setting to be adjusted.  If the trailer frame   |
|                       | rate matches then the trailer will be skipped, unless the audio level setting is something       |
|                       | than 100, in which case just the audio will be adjusted. If the trailer frame rate doesn't match |
|                       | and the audio level is not 100 both the frame rate and audio level will be adjusted.             |                                        
| adjust number 1 100   | This is the same as adjust number above except it will adjust all movie trailers beginning with  |
|                       | with movie number 1 through movie number 100.                                                    | 


**Note -** if you request more than 50 the Mezzmo Trailer Checker will adjust the first 50 which match your requested criteria.  If you want to do more than the 50 just run the command again and the Mezzmo Trailer checker will do the next 50. 


### Adjusting Formats

Like adjusting trailer frame rates and audio levels, beginning with v0.0.18 you can now download trailers in either mp4 or mkv format or if you've downloaded in either format you can convert your trailers to the other format.  Before doing any format adjustments you will need to ensure the [configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) has the desired format setting.  This setting controls new downloads and trailer format adjustments.  The only valid options are mp4 and mkv with mp4 being the default.However, some devices such as Roku units are unable to play high resolution mp4 files but can play the mkv format.

**Before doing trailer format adjustments you should do a backup of your Mezzmo database and stop the Mezzmo server service and GUI.**


|       Command           |                   Function                                                                         |
|-------------------------|----------------------------------------------------------------------------------------------------|
| adjust format x         | Adjust trailer output format (i.e. adjust format 20 .  Converts format for 20 trailers) 200 is max |
| adjust format x number  | Adjust trailer format output for movie number x                                                    |

**Note** - when running the **adjust format x** command the most recently added  x number of trailers will be converted.  This is intended for bulk conversions, in a situation where you are wanting to convert all of your trailers to another format.   

<br>

When running either command you will see the screen output for what is happening and everything will be logged to the logfile specified in the configuration settings.



![usage10](https://github.com/jbinkley60/MezzmoTrailerChecker/assets/63779136/cb67794b-f2e1-4085-bf62-02a371ee1ec2)





<br>
<br>






         