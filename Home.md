# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer checker is an addon tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  


***

### What's New ?

Updated April 16, 2023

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
* Full detailed logfile
* Full Trailer checker statistics


<br>
<br>
<br>

