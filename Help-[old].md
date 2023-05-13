# Help / get in touch [old]

### Contact ###
If you have questions or want to get in touch:
* You can use the **project forums on SourceForge**: https://sourceforge.net/projects/qutescoop/forums
* The most active **developper and user channel** can be found on the VATSIM Germany forum: http://board.vacc-sag.org/49/28031 (German, but no problem if you post in English)
* Individual developpers are found in the program's *About* box or the *README.html* file in the application directory. Please consider the other contact possibilities first for initial contact as we try to build up a publically accessible knowledge-base.


## Free software? - what the heck? ##
QuteScoop is not only 'free' as in 'free beer', but it gives you a much wider range of freedom by supplying the source code ('the beer recipe'). This **Open Source development model** has several widely known advantages that you can grasp by googling it, but one perspective is often overseen and I want to point it out:

Open Source software **allows you to take control**! 
If you want a specific function in it or experience a nasty error but we as the developpers do not want/are too lazy/have no time to work on it, you have **the full right to do it yourself**. This is **very different to what most people are experienced** so far. In open source software, the producer (developper) will provide you **with all means to make the product (software) yourself** - and even change it from the ground up!

As most users are not capable to make, change or fix programs themselves, though, this does not shine as an advantage to most. It is, in fact! Even **if you cannot do it yourself, you can get a software developper** to do it for you. Software developpers are like most humans: they will be more likely to help you out if you approach them nicely and provide all information they need when asked. If the specific software developper is reluctant to your nice approach, you have more options: You can give more incentives (money, music, a travel invitation, your girlfriend) or you can just ask another developper to do the work you want to be done in QuteScoop. You should tell the person in question that QuteScoop uses C++/Qt/OpenGL so that he/she knows what to expect when jumping onto the code.

Thanks for reading. As our userbase has been growing and specific situations happened, I felt the need to write some paragraphs about this very topic. - Jonas

### Your and our rights in short ###
* *everybody*: use the software. 
* *you*: use the sourcecode and build your own program. If you want to publish the program, you will have to provide your changed sourcecode to the public, just as we do. If we accept your changes, they can be published on this site. If we don't, this will be a so-called 'fork', a second project building up on the same codebase.
* *you*: get somebody to work on what you want to see in QuteScoop. This can be, but is not limitted to, us ;) (see the paragraph above)
* *you*: there is no guarantee that we will help you! We are not required to give you any support you ask us for! (see the paragraph above)
* *we*: use [this very site](https://github.com/qutescoop/qutescoop/releases) to publish our versions and keep in touch with our users.

As you see, the only thing that puts us as QuteScoop's current developers apart from the rest of the world is that we are the only ones to publish code and program here on this site.

QuteScoop is licensed under the GNU Public License (GPL) 3.


## QuteScoop's data locations

We know 3 locations:
1) **application directory**: holds unchangeable program data that does not need to have write-permissions by the user - this is where the QuteScoop(.exe) binary and some other unchangeable files reside.
2) **application data directory**: user-writable location (holds auto-updateable sector, continent, airline... data, saved VATSIM-status, ...). - See Debug Log where your user data is stored.
Typical locations are:
3) **settings location**: All preferences, window locations,... - uses the platform's recommended way to save settings. See Debug Log where your settings are stored.
Typical locations are:
  * Linux: $HOME/.config/QuteScoop/QuteScoop.conf
  * Windows: in the registry (run regedit.exe to edit): \HKEY_CURRENT_USER\Software\QuteScoop\QuteScoop
  * Mac OSX: $HOME/Library/Preferences/org.QuteScoop.QuteScoop.plist
When started from a console, QuteScoop will tell you where it loaded its settings from.

## Reporting errors/bugs

Please include the `log.txt` from the application directory.