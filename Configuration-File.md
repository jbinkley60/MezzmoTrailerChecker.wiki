Last updated December 26,2026

<br>

The Mezzmo Trailer Checker comes with a [sample configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/blob/main/config.txt).  Before using, you will need to review the file and modify for your environment.   

<br>


| Setting Option        |                         Definition and proper usage                                        |
|-----------------------|--------------------------------------------------------------------------------------------|
| d:\Mezzmo\            | The is the path to your Mezzmo database file from the PC running the Mezzmo Trailer Checker|
| u:\trailers\          | This is the local path from the PC running the Mezzmo Trailer Checker to your trailer      |
|                       | folder where trailers will be stored                                                       |
| e:\trailers\          | This is the trailer storage location from your Mezzmo server so it can find them           |
| 10                    | Number of movies to fetch trailers (1-20 recommended, 50 Max)                              |
| 50			| Number of local trailers per movie (1-200) **Suggest 200 if Only add TMDB YouTube trailers is Yes otherwise use a smaller value like 10 or 20** |                                                  
| 1080			| Maximum resolution (1080, 720 or 480) of local trailers to be fetched                      |
| 240                   | Maximum duration of trailer to download in seconds (180-300 recommended)                   |
| Yes			| Lock metadata in Mezzmo after completion (prevents Mezzmo from overwriting trailer info)   |
| Yes                   | Prefer Local Trailers (places local trailers ahead of You Tube URL trailers)               |
| Yes                   | Prefer "official" trailers                                                                 |
| No                    | Order by size (largest trailers first) otherwise by highest resolution first               |
| No			| Local trailers only (If Yes, removes You Tube URL trailers once trailers are downloaded)   |
| logfile.txt		| Location of detailed logfile                                                               |
| 10000                 | Number of movies during check (max 10000)                                                  |
| 200                   | Daily You Tube download limit (recommended not to change. 400 max)                         |
| 23.976                | Trailer frame rate (0, 23.976, 24, 25, 30, 50) - Default is 23.976 0 - do nothing          |
| Yes                   | Keep original trailer backup copy when adjusting frame rate or audio level                 |
| 100                   | Trailer volume level adjustment.  30%-200% - Default is 100 for no changes                 |
| None                  | Hardware GPU encoding (nevc, amd, intel or none).  NEVC is nVidia encoding.                |
| None                  | IMDB API Key for IMDB trailers - None if no key or Manual for user entered URLs            |
|                       | (see IMDB trailer note below)                                                              |
| Yes                   | Prepend "ytube_" to You Tube trailers.  This is helpful if you have manual trailers        |
| mp4                   | Output format.  mp4 or mkv.  mp4 is default.                                               |
| No                    | Only add TMDB YouTube trailers to Mezzmo.  No is  default.                                 |
| No                    | Clean skipped non-Trailer TMDB files from Trailer DB.  No is  default.                     |
| None                  | IMDB Browser session type (None, firefox, chrome, edge).  None is default.                 |


**Notes**

* Since this tool modifies your Mezzmo database, please backup your Mezzmo database before using the Mezzmo Trailer Checker
* It is also highly suggested to run this tool with the Mezzmo server service stopped and the Mezzmo GUI shutdown.
* If all of your clients are Kodi clients then Local Trailers Only can be set to Yes but if you add web or other You Tube based trailer clients, the You Tube trailer URLs will no longer be in your Mezzmo database.  If you unsure, leave it set to No.  This does not take any more storage space since these are simply URLs and not trailer files.
* If you have Kodi clients it is highly recommended that you leave Prefer Local Trailers set to yes and enabled in the Mezzmo Kodi addon [settings](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Mezzmo-Kodi-Addon-Settings#view).
* While the location of trailers and the Mezzmo database can be run off of a NAS storage device, drive letters are required in Windows.  Virtual mount points like \\\MyNAS\MyDrive\ are currently not supported.  They need to be assigned a drive letter in Windows.  

**Recommendation**

While there are a number of options, the first 3 are the most important and define where the Trailer Checker will find your Mezzmo database and store downloaded trailers.  You might want to change the number of movies to fetch to 1 to start with to ensure things are working properly and then increase it once you are comfortable.  In most cases the default values will be fine for your environment.

### **IMDB Local Trailers**

An IMDB key is required to fetch IMDb local trailers automatically.  This is required to match the IMDB movie number to the download URL via their API.  Keys are available [here](https://imdb-api.com/pricing) .  A free key will allow downloading up to 100 IMDB trailers per day.  Higher capacity keys are available at a nominal cost.  An IMDB key can be shared between the Mezzmo Artwork Checker and the Mezzmo Trailer Checker.

Beginning with version 0.0.20 you can change the config file option to manual and you will be prompted to enter your own IMDB trailer URL which you can get from the IMDB website by right clicking on the trailer video. Typically the trailer URLs are in the form of:  

https://www.imdb.com/video/vi2101135129/?ref_=tt_vi_i_1 

The Mezzmo Trailer Checker will then fetch the trailer from IMDB and add it to the Mezzmo Kodi addon trailer and Mezzmo libraries.  You can also hit Enter when prompted for an IMDB trailer URL when you don't have a URL for a specific movie being fetched.

Beginning with version 0.0.3.0 an additional configuration option was added IMDB Browser session type.  This is because IMDB now requires browser session cookies in order to download a video. If you are going to download trailers from IMDB you will need yo change this setting to your browser type and when you are downloading iMDB trailers you will need to have your browser viewing any webpage on the IMDB website.  https://www.imdb.com will work just fine.  Then when Trailer Checker gets ready to download the trailer it will prompt you to refresh the page you are on so it can get the current session cookies from your browser. Once you refresh your browser and hit enter in the Trailer Checker window you will see the IMDB trailer fetching beginning.

<img width="847" height="480" alt="imdb1" src="https://github.com/user-attachments/assets/928d88a6-42a3-4a9b-9463-16bee668d920" />

Going forward I am hopeful that I can build getting the IMDB session cookies directly from Trailer Checker and not require launching your browser.  That is an aspiration for a future version.
  

<br>
<br>
<br>



