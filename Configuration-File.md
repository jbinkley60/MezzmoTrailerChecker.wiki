Last updated April 10, 2023

<br>

The Mezzmo Trailer Checker comes with a [sample configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/blob/main/config.txt).  Before using, you will need to review the file and modify for your environment.   

<br>


| Setting Option        |                         Definition and proper usage                                        |
|-----------------------|--------------------------------------------------------------------------------------------|
| d:\Mezzmo\            | The is the path to your Mezzmo database file from the PC running the Mezzmo Trailer Checker|
| u:\trailers\          | This is the local path from the PC running the Mezzmo Trailer Checker to your trailer      |
|                       | folder where trailers will be stored                                                       |
| e:\trailers\          | This is the trailer storage location from your Mezzmo server so it can find them           |
| 10                    | Number of movies to fetch trailers (1-20)                                                  |
| 10			| Number of local trailers per movie (1-20)                                                  |
| 1080			| Maximum resolution (1080, 720 or 480) of local trailers to be fetched                      |                           
| Yes			| Lock metadata in Mezzmo after completion                                                   |
| Yes			| Prefer Local Trailers (places local trailers ahead of You Tube URL trailers)               | 
| Yes                   | Order by size (largest trailers first)                                                     |
| No			| Local trailers only (If Yes, removes You Tube URL trailers once trailers are downloaded)   |
| logfile.txt		| Location of detailed logfile                                                               |


**Notes**

* Since this tool modifies your Mezzmo database, please backup your Mezzmo database before using the Mezzmo Trailer Checker
* It is also highly suggested to run this tool with the Mezzmo server service stopped and the Mezzmo GUI shutdown.


<br>



