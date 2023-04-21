# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer Checker is a tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  


***

### What's New ?

Updated April 17, 2023
- v0.0.3 update released -  The tool is now ready for broad testing<br>
Fixed bug with unicode characters in ffmpeg output file when calculating duration during check function that would cause Trailer Checker to stop. <br>
Added additional error checking for check function and a status display output for every 100 media file checks. <br>
Added checking for invalid trailer file names which ffmpeg cannot process.  Trailer files which contain an &. These would be manually added trailers since the checker will automatically remove an & from a trailer file name. <br>
Added checking for missing trailer files which are in Mezzmo but are not found in the trailer folder. <br>
Fixed issue where duplicate trailer entries could end up in mTrailer table after reordering due to user preferences causing Mezzmo trailer sequence renumbering and mTemp table not being cleared between movie trailer fetching. <br>  

- v0.0.2 update released <br>
Added checking to ensure ffmpeg, yt-dlp and the Mezzmo database files are found. <br>
Added checking for trailer resolution and duration  <br>
Added additional options including local trailers only, You Tube download limit, prefer local trailers, prefer official trailers and trailer checker option <br>
Added command line options for checking / updating trailer resolution, size and duration, and statistics <br>
- v0.0.1 initial alpha release

**Potential Upcoming Features**  <br>
* Add the ability to fetch trailers by movie name or list of names in a file
* Add the ability to remove trailers from the tracker database when they are no longer in Mezzmo
* Add the ability to clear statuses in the tracker database (i.e. Bad, Long, All etc..) 


***


### Features

* Read current You Tube movie trailer information from the Mezzmo database
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from You Tube for local playback with daily limit setting
* Automatically normalize and trim the You Tube trailers names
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
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Full detailed logfile
* Full Trailer checker statistics
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>

