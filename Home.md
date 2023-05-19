# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer Checker is a tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  


***

### What's New ?

Updated May 19, 2023

- v0.0.8 update released <br>
Improved trailer file naming for You Tube trailers with very short names filled with odd characters. <br>
Fixed command line error if the first argument was invalid.  Now the help screen will appear vs. a Python error. <br>

- v0.0.7 update released <br>
Improved trailer file name dupe checking when a movie has many trailers with the same name after trimming extraneous You Tube characters. <br>
Added average trailer file size calculation to the stats output <br>
Added "CSV notrail" command to generate a listing of all movies in the Mezzmo database which have no trailers. <br>
Increased movies per fetch maximum to 50 per run and You Tube trailer fetches per day to 400. <br>
Code cleanup and additional Python level error checking <br>

- v.0.0.6 update released <br>
Added detection for trailer files where the video stream is missing or the resolution cannot properly be determined by ffmpeg. <br>
Fixed minor bug which could cause a movie file viewed with "show name" to have it also cleaned from the Mezzmo Trailer Checker database. <br>
Added the ability to fetch specific movie trailers by name or number <br>

- v0.0.5 update released <br>
Added # of files and storage consumed by the trailer folder to the stats output. <br>
Fixed another minor bug which was causing Long and Invalid statuses to be changed to bad in the mTrailer table. <br>
Fixed issue where after trimming extraneous You Tube characters in local trailer names, a duplicate trailer name might exist. <br> 
Added the ability to delete trailers from the Mezzmo Trailer Checker database by movie name or number.  This is useful when you want to update trailers in Mezzmo and have the tracker learn/check them again. <br>
Added backup command to create backups of the Mezzmo Trailer Checker database  <br> 


**Potential Upcoming Features**  <br>
* Add the ability to remove trailers from the tracker database when they are no longer in Mezzmo


***


### Features

* Read current You Tube movie trailer information from the Mezzmo database
* Movie trailers can be fetched by newest, oldest, movie name or movie number
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from You Tube for local playback with daily limit setting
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
* Option to adjust / standardize trailer frame rates  - **New**
* Option to adjust trailer audio level  - **New** 
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Full detailed logfile
* Full Trailer checker statistics
* [CSV Export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) of trailer information, checker history and movies in the Mezzmo Db without trailers.
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>

