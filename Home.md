# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer Checker is a tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  Now you can centrally manage your local movie trailers without the hassle of managing them on each Kodi client, as well as the redundant storage required for these other types of solutions.  With the Mezzmo Trailer Checker you simply add the movie to your Mezzmo library, run the Mezzmo Trailer Checker tool with the "trailer" command and everything else is automatic.  


***

### What's New ?

Updated March 14, 2024

- v0.0.21 update released <br>
Updated yt-dlp.exe to eliminate 404 error messages <br>
Fixed minor bug detecting 1080P / 49k audio  format (140/139) <br>
Added logging of fetch and trailer formats results commands to logfile for easier troubleshooting <br>

- v0.0.20 update released <br>
Added the ability to manually enter your own IMDB trailer URLs vs. needing an IMDB key.  See config file. <br> 
Updated version of yt-dlp.exe to address IMDB download issues with certain newer trailers <br>
Minor bugfix where trailer format conversion from mp4 to mkv would stall if destination file name already existed. <tr>

- v0.0.19 update released <br>
Fixed a bug where a You Tube trailer URL which started with http:// vs. https:// would cause an index out of range error. <br>

- v0.0.18 update released <br>
Fixed a bug which would occur when an IMDB movie trailer had a comma in the name when fetched and the trailer needed the frame rate or audio adjusted. <br>
Added option to output trailers in mkv format instead of mp4.  This allows Roku devices and similar which don't support higher resolution mp4 video playback to be able to play local trailers.  There is also a new "adjust format" command to do bulk conversions from mp4 to mkv up to 200 trailers for each run.  <br>

- v0.0.17 update released <br>
Fixed bug introduced in v0.0.15 which was causing You Tube 403 errors due to an improper trailer format response parsing.  This would cause You Tube 720P trailer fetch attempts when a 720P trailer format was not available. <br>
Added logging to show format for attempted fetch trailer requests for IMDB or You tube. Previously only successful trailer fetch results would be logged. <br>
Updated yt-dlp.exe from v2023.02.17 to v2023.07.06 <br>



**Potential Upcoming Features**  <br>
* Add the ability to remove trailers from the tracker database when they are no longer in Mezzmo


***


### Features

* Read current You Tube movie trailer information from the Mezzmo database
* Movie trailers can be fetched by newest, oldest, movie name or movie number
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from You Tube and IMDB for local playback with daily limit setting
* Automatically normalize and trim the You Tube trailers names
* Detect You Tube trailers which cannot be downloaded and marks them "Bad"
* Automatically remove bad trailers from Mezzmo 
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Option to set the maximum duration of trailers
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for automatically [locking](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library#metadata-locking) the Mezzmo metadata to avoid overriding trailer information
* Option for how many movies to check in each batch run of the Mezzmo Trailer Checker
* Option to limit how many trailers per movie
* Option to order trailers by size
* Option to prefer official trailers
* Option for local trailers only
* Option for supporting [prefer local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#prefer-local-trailers) capability to allow You Tube trailers for Mezzmo web interface
* Option to [automatically adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) / standardize trailer frame rates
* Option to [adjust](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-trailers) trailer audio level  
* Option to set output trailer output format to mp4 or mkv and perform [bulk adjustments](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#adjusting-formats) to current local trailers - **New**
* Hardware encoding acceleration to improve speed
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Show and delete orphaned local trailer files with do not have a Mezzmo database trailer entry
* Full detailed logfile
* Full Trailer checker statistics
* [CSV Export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) of trailer information, checker history and movies in the Mezzmo DB without trailers.
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>

