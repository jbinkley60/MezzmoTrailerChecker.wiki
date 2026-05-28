# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer Checker is a tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  Now you can centrally manage your local movie trailers without the hassle of managing them on each Kodi client, as well as the redundant storage required for these other types of solutions.  With the Mezzmo Trailer Checker you simply add the movie to your Mezzmo library, run the Mezzmo Trailer Checker tool with the "trailer" command and everything else is automatic.  


***

### What's New ?

Updated May 28, 2026

- v0.0.30 update released <br>
Fixed an issue with You Tube trailer downloads, added support for [Deno Javascript](https://deno.com/) parsing for You Tube format information and added [configuration option](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) to support Trailer Checker grabbing browser session cookies for [IMDB trailer fetching](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File#imdb-local-trailers).  See [Readme.txt](https://github.com/jbinkley60/MezzmoTrailerChecker/blob/main/README.txt) for all updates.

- v0.0.29 update released <br>
Increased the config setting for number of trailers per move to 100.  See [config file wiki page](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) for updated setting recommendations.

- v0.0.28 update released <br>
Added a fix to address an issue where TV-API (i.e. IMDB) was returning a trailer file URL where a portion of the URL was duplicated.  The trailer checker was still  working because the yt-dlp.exe downloader was ignoring the duplicate portion of the URL but I've gone ahead and added detection to fix the URLs just in case and improve the logging. <br>
Added improved error logging to make it easier to troubleshoot Python exceptions.

- v0.0.27 update released <br>
Added checking to ensure HW acceleration was successful during reformatting of trailers.  If not, Trailer Checker will drop back to software only. <br>
Added displaying and cleaning of trailer file entries with a status of Missing.  These are trailer file entries with no corresponding trailer file. 

- v0.0.26 update released <br>
Increased the maximum number of trailers to fetch per movie from 20 to 50. It is recommended to set to 50 if you have enabled only fetch TMDB YouTube trailers and ignore featurettes, video clips, shorts etc. If this is disabled then set the number much lower. <br>
Added a configuration file option to automatically clean skipped non-trailer files from the trailer DB if the same only fetch TMDB YouTube trailers option is enabled.  This avoids manually database cleaning of skipped files. <br>
Added automatic logfile pruning to 10,000 lines <br>
Fixed bug where command line Help would not work only ? worked <br>
Modified checking for yt-dlp.exe updates to once a day vs. each time the Trailer Checker is run. <br>
Added update command to force an immediate yt-dlp.exe update check <br>

- v0.0.25 update released <br>
Code updates to support .exe release option <br>
Now available in both native Python and Windows x64 exe formats <br>

- v0.0.24 update released <br>
Fixed typo on statistics output <br>
Updated yt-dlp.exe to eliminate warning messages  <br>
Added automatic yt-dlp.exe update checking/updating to the latest version  <br>
Added option to only fetch TMDB YouTube trailers and ignore featurettes,  video clips, shorts etc..  <br>


**Potential Upcoming Features**  <br>
* All planned features currently added


***


### Features

* Now available in both native Python and Windows x64 EXE formats  
* Read current YouTube movie trailer information from the Mezzmo database
* Movie trailers can be fetched by newest, oldest, movie name or movie number
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from YouTube and IMDB for local playback with daily limit setting
* Automatically normalize and trim the YouTube trailers names
* Detect YouTube trailers which cannot be downloaded and marks them "Bad"
* Automatically remove bad trailers from Mezzmo 
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Option to set the maximum duration of trailers
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for automatically [locking](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#metadata-locking) the Mezzmo metadata to avoid overriding trailer information
* Option for how many movies to check in each batch run of the Mezzmo Trailer Checker
* Option to limit how many trailers per movie
* Option to order trailers by size
* Option to prefer official trailers
* Option for local only trailers
* Option to only download TMDB YouTube trailers and ignore clips, featurettes, shorts etc...   
* Option for supporting [prefer local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#prefer-local-trailers) capability to allow YouTube trailers for Mezzmo web interface
* Option to [automatically adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) / standardize trailer frame rates
* Option to [adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) trailer audio level  
* Option to set output trailer output format to mp4 or mkv and perform [bulk adjustments](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-formats) to current local trailers
* Hardware encoding acceleration to improve speed
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Show and delete orphaned local trailer files with do not have a Mezzmo database trailer entry
* Full [detailed logfile](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#output-and-logs)
* Full Trailer checker statistics
* [CSV Export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) of trailer information, checker history and movies in the Mezzmo DB without trailers.
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>

