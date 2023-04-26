
Mezzmo and Kodi together offer a powerful combination of capabilities to maximize your media viewing experience.  This FAQ page is focused on answering questions related to the Mezzmo Trailer Checker which is designed to help you manage your You Tube and local movie trailers more easily  and automatically.  For specific questions related to the Mezzmo Kodi addon, please see [the wiki](https://github.com/Conceiva/MezzmoKodiPlugin/wiki). 


**This page is still under development with additional questions being added daily.  Please check back often.**  <br>
Last updated April 26, 2023

### Features and Functionality

**Q.**  There is a lot of mention around the Mezzmo Kodi addon.  Is it required to run the Mezzmo Trailer Checker ? <br>
**A.**  No.  They are separate pieces of software but they are designed to work together with the Mezzmo Kodi addon taking full advantage of the Mezzmo Trailer checker's features and capabilities. If you are running Kodi, it highly suggest that you look at running the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to maximize your Kodi / Mezzmo experience. <br>

**Q.**  The Getting Started page says that Python3 and Microsoft windows are required.  Since this runs on Python can I run it on Linux instead ? <br>
**A.**  Conceptually the Mezzmo Trailer Checker could be run on Linux but the enclosed binaries are just for Microsoft Windows and some of the Python code is specific to a Windows environment.  While it is technically possible, running on Linux isn't supported. <br>

**Q.**  I want to store my trailers on my NAS.  is that possible ? <br>
**A.**  Yes, it is possible as long as you have assigned drive letters in Microsoft Windows on both the machine running the Mezzmo Trailer Checker and Mezzmo have been assigned.  Raw share names like:  \\\MyNAS\Trailers isn't supported. <br>

**Q.**  I am already running Kodi with a movie trailer tool.  Why do I need the Mezzmo Trailer Checker ? <br>
**A.**  I believe the Mezzmo Trailer Checker is far superior to other solutions with its level of integration with Mezzmo, the features it provides (including downloading trailers, options for automatic reordering, automatic trailer availability validation, setting trailer limits etc..) and performance with using local trailers vs. Internet real time playback.  <br> 

**Q.**  can I run the Mezzmo Trailer Checker with my existing Kodi trailer tool ? <br>
**A.**  Yes, you should be able to with no problems.  The Mezzmo Trailer Checker does not integrate with Kodi directly.  That is handled by the Mezzmo Kodi addon.  [See here](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/How-it-works-%3F) for more information on how the pieces fit together. <br>

<br>

### Running Mezzmo Trailer Checker  

**Q.**  When I run the Mezzmo Trailer Checker with the trailer command, how do I stop it from hanging after downloading the trailers for a movie ? <br>
**A.**  The most likely cause is that the Mezzmo GUI and/or Mezzmo server service are still running.  The Mezzmo database is limited to one application writing at a time.  Shut down the Mezzmo sever service and Mezzmo GUI and try again.  <br>

**Q.**  I didn't backup my Mezzmo Trailer checker database and have lost it.  what do i do now ? <br>
**A.**  While this situation isn't preferred, just run the Mezzmo Trailer Checker as normal and the database will be rebuilt from Mezzmo.  You will lose the download history and trailer check statuses but they will be rebuilt as you continue to run the Mezzmo Trailer Checker.  Losing the Mezzmo Trailer Checker database will not impact any of your trailer files or trailer information in Mezzmo <br> 

**Q.**  I don't like the order of the local trailers in Mezzmo.  Can I manually change them or must the Mezzmo Trailer Checker do this ? <br>
**A.**  Yes, you can manually update the trailer order in the Mezzmo properties window.  Once you have done that then run the trailer checker with the clean name or clean number command for the movie in which you reordered the trailers so that the Mezzmo Trailer Checker will have an updated listing of your changes. See this [wiki page](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/Running-Mezzmo-Trailer-Checker#updating-local-trailers)for help.<br>

  









<br>
<br>
<br>

 


