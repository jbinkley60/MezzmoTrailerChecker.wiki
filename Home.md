# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer Checker is a tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  Now you can centrally manage your local movie trailers without the hassle of managing them on each Kodi client, as well as the redundant storage required for these other types of solutions.  With the Mezzmo Trailer Checker you simply add the movie to your Mezzmo library, run the Mezzmo Trailer Checker tool with the "trailer" command and everything else is automatic.  


***

### What's New ?

Updated July 5, 2023

- v0.0.15 update released <br>
Added option to prepend "ytube_" to You Tube trailer names to assist with future trailer sources, including manual local trailers. <br> 

- v0.0.14 update released <br>
Simplified the IMDB trailer naming, removing random generated characters by the trailer checker.  Now random characters will only be added to IMDB trailers  if the trailer file name is a duplicate of an already existing trailer file. This is consistent with how You Tube trailers are named.  The prior IMDB naming structure will continue to work fine.  This only impacts new IMDB local trailers. <br>
Added "clean bad" and "clean long" commands to remove trailer records from the Trailer Checker database which are displayed with a 'Show" command.  Trailers that are long or bad do not get updated into Mezzmo but will stay in the Trailer Checker database until cleaned.  This do not cause a problem.  These new commands just help keep the trailer database cleaner. <br>
Improved duplicate trailer name checking when multiple You Tube trailer URLs point to the same file name for the same new movie fetch. <br> 

- v0.0.13 update released <br>
Finally stomped out the bug with invalid characters in the trailer names for both You Tube and IMDB trailers which would not allow local trailers to be copied to the local trailer folder. <br>
Improved available formats matching for both You Tube and IMDB trailers <br>

- v0.0.12 update released <br>
Fixed a bug where file names which contained a + character could not be re-encoded by ffmpeg and the trailer file would not be copied to the local trailer folder <br>
Added support for fetching IMDB trailers.  When enabled and an IMDB trailer is found, they will be placed first in the list in Mezzmo.  <br>

- v0.0.11 update released <br>
Added "clean files" and "show files" commands to display and delete orphaned trailer files which do not have a Mezzmo trailer entry in the Mezzmo library <br>
Added IMDB movie numbers to the mTrailers table to prepare for upcoming support for local IMDB trailers <br>
Added commit to trailer database after each 500 checks during large full library trailer database checks <br>

- v0.0.10 update released <br>
Added hardware encoding support for nVidia to speed up converting trailers <br>
Fixed minor bug introduced with v0.0.9 which would cause long trailers to go through frame rate adjustments and be copied into the trailer folder vs. being discarded. <br>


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
* Hardware encoding acceleration to improve speed  - **New**
* Check feature to update trailer size, resolution and duration after manual trailer changes
* Added checks for missing trailer files and trailer files with invalid names
* Show and delete orphaned local trailer files with do not have a Mezzmo database trailer entry - **Mew**
* Full detailed logfile
* Full Trailer checker statistics
* [CSV Export](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Mezzmo-Trailer-Checker-Data-Export) of trailer information, checker history and movies in the Mezzmo Db without trailers.
* Command line backups of Mezzmo Trailer Checker database
* User ability to clear trailer information by movie name or database number 


<br>
<br>
<br>

