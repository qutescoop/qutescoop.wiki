[TOC]

Using QuteScoop [outdated]
===============
This is no manual yet (we are looking for users wanting to contribute one!) - but we describe some use cases here.


------------------------------------


## Working with QuteScoop's settings
Settings in QuteScoop are saved in places that are dependant on the used operating system. If you are interested, see [Help/QuteScoop's data locations](http://sourceforge.net/p/qutescoop/wiki/Help/) for where they normally end up.

In a lot of scenarios, exporting and importing settings can come handy. For example when installing QuteScoop on a new system or if you want to play around with preferences and save a backup before messing things up.

1. Export settings
Select ''Preferences -> Special -> export all settings to file'' to write out to a human-readable .ini-file.

* Edit the settings file
In some cases it is useful to edit the written .ini-file. I am not able to write down all keys and their meanings here but most of them should be quite self-explanatory. They must be seen as a fixed pair of \[SECTION\]/KEY and VALUE. So it matters under which \[SECTION\] a KEY appears! Any setting looks like KEY=VALUE and must be in ONE line.
Here is an example:
    * **Transferring only the list of friends**
Open the .ini-file in a text editor. Find the key ''friendList''. Delete everything but the SECTION heading ''\[friends\]'' and the KEY ''friendList''. Your file should look similar to this:
  >     [friends]
  >     friendList=1033359, 999887, 1179599, 1018079, 1116949, 994753, 1034951, 1120665, 918957, 952810, 841181, 853347, 962468, 1119615, 1045706, 839736, 812178, 1229862, 1212048, 1196986, 1201645, 1125821, 1131096, 928756, 881387, 971511, 1207297, 1157764, 1125672, 940702, 1068951, 984980, 1179662, 1058643, 951884, 975965, 867703, 810315, 1107190, 1205749, 969368, 1023319, 1103308, 1128877, 954916, 1018822, 984053, 1042431, 1098173, 1030642, 888417, 1118430, 991619, 810809, 1003540, 1151068, 887329, 906571, 1109691, 919486, 904599, 813283, 883337, 1072771, 895156, 903273

3. Import settings
Select ''Preferences -> Special -> import settings from file'' to import the settings into the currently running QuteScoop instance. **Only the settings that are present in this file will be overridden. This allows you to selectively import settings.** You can delete the file afterwards.


------------------------------------

## Taking movies of the traffic flow
QuteScoop allows, through coupling of different functions, to capture pictures of traffic situations in very small intervals.

An example can be seen here: [VATSIM Cross the Pond westbound 2011 (QuteScoop capture time-lapse)](http://www.youtube.com/watch?v=oiutpbNhVn4)

1. Have Whazzup data saved via ''Preferences -> Network -> Whazzup -> save Whazzup''. 
* Let QuteScoop run and save Whazzups for the whole timespan you want to capture.
* Enter ''Time Warp'' mode, check "only use downloaded" and select the start of the timespan to capture.
* Check ''Preferences -> Whazzup -> save screenshots''. Try out the available methods and select the one that best works on your system. Before you start the real run, clean up the directory to make it easier to identify the real shots.
* Hit the ''Run'' (the footsteps) button on the ''Time Warp Panel'' and select the desired ''Step''. 
* Now you have screenshots in your /screenshots directory ;) You may link them together to a video with any video editting software. On Linux and Mac, you can use ffmpeg/mencoder with the following command to generate an MPEG4-movie (best suited for re-use on the web): 
>     mencoder mf://*.png -mf type=png:fps=8 -ovc lavc -lavcopts vcodec=mpeg4 -oac copy -o QuteScoopMovie.avi


This compresses each Whazzup-screenshot (usually each 2 minutes) to an 8fps-movie, resulting in approx. 1s movie per 15 minutes reality.