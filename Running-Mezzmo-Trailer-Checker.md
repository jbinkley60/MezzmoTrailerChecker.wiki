Last updated April 19, 2023

There Mezzmo Trailer Checker is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.


### Command options

The Mezzmo Trailer checker has a small set of commands to operate the tool, download trailers, update your database and provide CSV output reports.

|       Command         |                   Function                                                                       |
|-----------------------|--------------------------------------------------------------------------------------------------|
| sync                  | Syncs the Mezzmo Trailer Checker to the Mezzmo database without fetching any trailers.           |
| trailer               | Runs the trailer checker normally starting with the first / oldest movie in the Mezzmo database. |
| trailer new           | Runs the trailer checker normally starting with the newest movie in the Mezzmo database.         |
| csv trailer           | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the trailer information in the Mezzmo Trailer Checker                    |
| csv history           | Creates a [CSV file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) with the history information in the Mezzmo Trailer Checker                    |
| check                 | Updates missing trailer duration, size or resolution information in the Checker database         |
| check new             | Updates and overwrites trailer duration, size and resolution fields in Checker database          |
| stats                 | Generates summary statistics for trailers                                                        | 
| show                  | Generates [a listing](https://user-images.githubusercontent.com/63779136/233056976-9612286d-c8b1-47b4-a84e-f1421c76d6cd.jpg) of all Mezzmo trailers with an error status                                  |                                                                                                

<br>

**Example use**: trailer_checker.py sync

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
* Run "trailer_checker.py check" after you have made manual changes to the trailer files     .


### Output and Logs

When you run the Mezzmo Trailer Checker it will output the most important information to the command window so you have a summary of what it is doing.  For example it will show the various checks, download statuses and Mezzmo database updates.  Certain errors, like a You Tube trailer no longer being available or skipping a movie which already has local trailer information will be displayed.

Here's a sample display of running the Mezzmo Trailer Checker against with the configuration file set to check 2 monies:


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






         