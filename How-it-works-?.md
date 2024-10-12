## Mezzmo Trailer Checker Overview

Updated October 12, 2024

[Mezzmo](http://www.conceiva.com/products/mezzmo/default.asp)is a powerful and flexible Windows based media server that lets you stream all your media to your devices and web browsers inside your home and [outside your](http://www.mezzmo.com/wiki/doku.php?id=streaming_outside_your_home) home. Install Mezzmo onto your PC or laptop and start streaming all your files in minutes! The Mezzmo Trailer Checker is a tool designed to work with Mezzmo and the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to enrich your viewing experience and make it much easier to manage local movie trailers.  

![trailer-checker1](https://user-images.githubusercontent.com/63779136/232294781-3492fc47-8798-405a-9001-63a5039d852e.jpg)

The Mezzmo Trailer Checker runs on a Windows PC with Python 3.x loaded or beginning with version 0.0.25 it is available in a Windows x64 exe format and doesn't require Python to be installed.  The Mezzmo Trailer Checker database syncs with Mezzmo's database to retrieve and update trailer information.  As new local trailers are downloaded, the Mezzmo Trailer Checker will update its database to track which Mezzmo movies have local trailers and when the last time they were checked.  If the checker has downloaded new local trailers it will update the Mezzmo database with the new local trailer information based upon the preferences you have selected in the [configuration file](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Configuration-File) and move the local trailers to the appropriate storage location.  The various Mezzmo clients will then be able to play the updated local trailers from the Mezzmo server.  The Mezzmo Kodi addon will handle distributing trailer information via its sync process between Mezzmo and the Kodi clients.

The Mezzmo Trailer checker is written in Python but leverages 2 very common tools to do a lot of the work.  First, the [YT-DLP](https://github.com/yt-dlp/yt-dlp) tool is used to handle the You Tube downloading of trailers and trailer format information.  Additionally the [ffmpeg](https://ffmpeg.org/) tool is used to mux audio / video streams together for 1080P trailers and to provide trailer information like trailer duration.  If you download the Mezzmo Trailer Checker tested releases these files are included. You are welcome to provide your own version of these files but support will be limited if there are issues.  

Another question which often arises is that since Python, YT-DLP and ffmpeg all have Linux versions, can I run the Mezzmo Trailer Checker on Linux ?  I won't say that it isn't possible but the Mezzmo Trailer Checker is currently written to run on Microsoft Windows, like Mezzmo.  There might be a Linux tested version available in the future but it currently is not planned.        


<br>

### Trailer Preferences

The Mezzmo Trailer checker has a few preferences in the configuration file to allow tailoring to your specific needs.  I generally recommend not changing the default configuration preferences but there may be times where you want to or changes are required for specific needs.  Most of the preferences are specifically designed to place the trailers in your preferred order so that the ones highest in the trailer listing are the ones you prefer to view.  

Due to all of the various options, there is a specific sequence which the Mezzmo Trailer Checker goes through to decide the proper trailer order.  

Here are more details on the Mezzmo Trailer Checker decision process for keeping and ordering Mezzmo trailers:

1. Decides on the number of trailers to keep based upon the **Number of local trailers per movie (1-20)** option.
2. Only downloads trailers based upon the **Maximum resolution (1080, 720 or 480) of local trailers to be fetched** option
3. Discards downloaded trailers which exceed the **Maximum duration of trailer to download in seconds** option.  Note that trailers must first be downloaded to determine duration.
4. Order starts based upon the **Local trailers only (If Yes, removes You Tube URL trailers once local trailers are downloaded)** option and then the **Prefer Local Trailers (places local trailers ahead of You Tube URL trailers)** option
5. Next the ordering is based upon the **Prefer "official" trailers** option to place official trailers highest in the local trailer list.
6. Lastly, the ordering is based upon **Order by size (largest trailers first) otherwise by highest resolution first** option.

<br>

This may seem a bit daunting but the goal is to provide you with flexibility and automate to your preferences so that you minimize your manual efforts managing your environment.  

<br>

### Screen Output & Stats

When you run the Mezzmo Trailer Checker, I've tried to balance what is written to the screen vs. what is logged to the Logfile setting in the configuration file.  The logfile will contain a lot more information and I may add a debug setting / option in the future for much more information to be written to the logfile.  As well as you can expect a few more tweaks and enhancements to the logfile logging in the next few releases.

Here's a sample output of the Mezzmo Trailer Checker:

![output3](https://user-images.githubusercontent.com/63779136/232313942-3a9163ac-8729-4f4c-b1d9-8a5d6e38fef9.jpg)

Here's the more detailed logfile.txt logging:

![output4](https://user-images.githubusercontent.com/63779136/232314006-2d9e2766-047a-4cbc-8467-6d7a4a5f790f.jpg)

Each time you run the Mezzmo Trailer Checker with the trailer command, in addition to the screen output above, you will get a set of statistics for that run of the checker and for the day:

<br>

![output5](https://user-images.githubusercontent.com/63779136/232314476-4d1f5582-25c1-48ce-b3f1-19d15c160efc.jpg)

<br>

Lastly, when you run the Mezzmo Trailer Checker with the stats command, you can see a current sets of statistics from the tracker database.


![stats3](https://user-images.githubusercontent.com/63779136/234723931-e2c7b916-466b-4f42-904b-05e454d7f3fa.jpg)





<br>
<br>
<br>


