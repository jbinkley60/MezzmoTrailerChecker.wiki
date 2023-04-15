# Welcome to the Mezzmo Trailer Checker wiki!

## A tool designed to help you manage your Mezzmo Movie Trailers / Previews

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Trailer checker is an addon tool designed to help you manage the [local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#local-movie-trailers) capabilities of Mezzmo.  This tool communicates with your Mezzmo server, determines which movies have local trailers, downloads missing local trailers and will update the Mezzmo database with new local trailers.  Powerful Kodi addons like the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will then sync the new trailer information to all Kodi clients via its [sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync).  


***

### What's New ?

Updated April 10, 2023

- v0.0.1 Initial alpha code released.

### Features

* Read current You Tube movie trailer information from the Mezzmo database
* Track movies which have local trailers, which don't and last checked time
* Download high quality trailers from You Tube for local playback with daily limit setting
* Automatically normalize and trim the You Tube trailers names
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Option to set the maximum duration of trailers
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for automatically locking the Mezzmo metadata to avoid overriding trailer information
* Option for how many movies to check in each batch run of the Mezzmo Trailer Checker
* Option to limit how many trailers per movie
* Option to order trailers by size
* Option for local trailers only
* Option for supporting [prefer local trailers](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Movie-Trailers#prefer-local-trailers) capability to allow You Tube trailers for Mezzmo web interface


