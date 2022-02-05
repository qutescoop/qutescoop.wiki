[TOC]

Help / get in touch [old]
===================

### Contact ###
If you have questions or want to get in touch:
**Please include a debug log (see below) when reporting bugs!**

* You can use the **project forums on SourceForge**: https://sourceforge.net/projects/qutescoop/forums
* The most active **developper and user channel** can be found on the VATSIM Germany forum: http://board.vacc-sag.org/49/28031 (German, but no problem if you post in English)
* Individual developpers are found in the program's *About* box or the *README.html* file in the application directory. Please consider the other contact possibilities first for initial contact as we try to build up a publically accessible knowledge-base.


## Free software? - what the heck? ##
QuteScoop is not only 'free' as in 'free beer', but it gives you a much wider range of freedom by supplying the source code ('the beer recipe'). This **Open Source development model** has several widely known advantages that you can grasp by googling it, but one perspective is often overseen and I want to point it out:

Open Source software **allows you to take control**! 
If you want a specific function in it or experience a nasty error but we as the developpers do not want/are too lazy/have no time to work on it, you have **the full right to do it yourself**. This is **very different to what most people are experienced** so far. In open source software, the producer (developper) will provide you **with all means to make the product (software) yourself** - and even change it from the ground up!

As most users are not capable to make, change or fix programs themselves, though, this does not shine as an advantage to most. It is, in fact! Even **if you cannot do it yourself, you can get a software developper** to do it for you. Software developpers are like most humans: they will be more likely to help you out if you approach them nicely and provide all information they need when asked. If the specific software developper is reluctant to your nice approach, you have more options: You can give more incentives (money, music, a travel invitation, your girlfriend) or you can just ask another developper to do the work you want to be done in QuteScoop. You should tell the person in question that QuteScoop uses C++/Qt/OpenGL so that he/she knows what to expect when jumping onto the code.

Thanks for reading. As our userbase has been growing and specific situations happened, I felt the need to wright some paragraphs about this very topic. - Jonas

### Your and our rights in short ###
* *everybody*: use the software. 
* *you*: use the sourcecode and build your own program. If you want to publish the program, you will have to provide your changed sourcecode to the public, just as we do. If we accept your changes, they can be published on this site. If we don't, this will be a so-called 'fork', a second project building up on the same codebase.
* *you*: get somebody to work on what you want to see in QuteScoop. This can be, but is not limitted to, us ;) (see the paragraph above)
* *you*: there is no guarantee that we will help you! We are not required to give you any support you ask us for! (see the paragraph above)
* *we*: use [this very site](http://sourceforge.net/p/qutescoop) to publish our versions and keep in touch with our users.

As you see, the only thing that puts us as QuteScoop's current developpers apart from the rest of the world is that we are the only ones to publish code and program here on this site. You can read more about our motivation on the [Ideas page](Ideas).

QuteScoop is licensed under the GNU Public License (GPL) 3.

## Getting QuteScoop ##

You can either download **ready-to-run packages** or **compile QuteScoop** on your own - because this is really free software you have both options!


### Ready-to-run packages ###
We are providing binary (ready-to-run) packages for as many platforms as we can [on the project page](http://sourceforge.net/projects/qutescoop/files/QuteScoop/). They are provided in a way so that you only have to start them. QuteScoop will either start right away or an installer will put all files in the correct locations and install launchers on the desktop and/or in the applications menu.

QuteScoop is supported by ![Bitrock Installer](http://qutescoop.sourceforge.net/pics/bitrockinstaller.png).

### Compile on your own ###
Please see [Compile QuteScoop from source code](Compile).

## QuteScoop's data locations ##
We know 3 locations:
1) **application directory**: holds unchangeable program data that does not need to have write-permissions by the user - this is where the QuteScoop(.exe) binary and some other unchangeable files reside.
Typical locations are:
  * Linux: $HOME/QuteScoop
  * Windows XP: C:\Programs\QuteScoop
  * Windows 7: C:\Programs (x86)\QuteScoop
2) **application data directory**: user-writable location (holds textures, auto-updateable sector, continent, airline... data, saved VATSIM-status, user-changeable textures, cloud layer download, ...). - See Debug Log where your user data is stored.
Typical locations are:
  * Linux: ~/.local/share/data/QuteScoop/QuteScoop
  * Windows XP: C:\Documents and Settings\USERNAME\Local Settings\Application Data\QuteScoop\QuteScoop/
  * Win7: C:\Users\USERNAME\AppData\local\QuteScoop\QuteScoop
  * Mac OSX: /Users/USERNAME/Library/Application Support/QuteScoop/QuteScoop
3) **settings location**: All preferences, window locations,... - uses the platform's recommended way to save settings. See Debug Log where your settings are stored.
Typical locations are:
  * Linux: $HOME/.config/QuteScoop/QuteScoop.conf
  * Windows: in the registry (run regedit.exe to edit): \HKEY_CURRENT_USER\Software\QuteScoop\QuteScoop
  * Mac OSX: $HOME/Library/Preferences/org.QuteScoop.QuteScoop.plist


Reporting errors/bugs
=====================

Contact us as mentioned above or use our [bug tracker](http://sourceforge.net/p/qutescoop/tickets) to report bugs. 

Please(!) provide a debug log (see below) when reporting bugs. 

## Obtaining a "Debug Log" ##
A debug log contains informational messages about QuteScoop's actions as well as their results. It gives us a lot of essential information on how QuteScoop runs on your system and what you did with it before the error occured.
**Include it if you are reporting bugs, it protects our souls ;) !**

Either

* start QuteScoop from the console/terminal
    * open a terminal
    * navigate to the directory where you installed QuteScoop
    * start the executable by enterring "QuteScoop" (Windows) or "./QuteScoop" 

... or ...

* "log.txt" from the application data directory (see above "QuteScoop's data locations").

... or ...

* within QuteScoop: **View** › **Debug Log** › **Save output** or › **Copy to clipboard**
