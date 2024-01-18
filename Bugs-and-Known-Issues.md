Bugs-and-Known-Issues
===========



<sub>This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>



**Bugs**
========
Bug reports and feature requests should be via Github https://github.com/tomboy-notes/tomboy-ng/issues

There is some advice about DIY debugging further down this document.





**Known Issues**
========


   * On some  older Macs, when using the in note Find tool, a 'shadow highlight' can appear superimposed over the button bar. It does no harm, disappears when you move the mouse over the button but is unsightly. Its a know upstream problem, https://forum.lazarus.freepascal.org/index.php/topic,53055.0.html .

   * Do not set your notes directory to be on a network share.  Please keep your notes on a local disk and use the sync facility to share them with other machines (or even the same multiboot machine).

   * Qt versions do not always pick up System Colours, you need to give the app a hint what colour theme to use, see below.

   * Some Linux systems using Wayland to not bring an open note to the forground when another note's link to it is clicked.





**Specific Things with a Work Around**
========


**QT5 and Qt6 versions**
========


**Qt5 and Qt6 libraries**
--------
All FPC/Lazarus applications using Qt5 need to use libqt5pas library. A new version of that library was released in late 2023 and it has substantial improvements and is, therefore used with this release of tomboy-ng. Your distribution of Linux will probably not have a suitably up to date library yet. So, you MUST manually install the library yourself from -



https://github.com/davidbannon/libqt5pas/releases

https://github.com/davidbannon/libqt6pas/releases



Establishing colours can be a problem on some Linux Desktops. If you are lucky, your desktop will already have suitable setting for all Qt apps in place, if not, you may need to do it yourself using the QT_QPA_PLATFORMTHEME Enviournment variable. See the Dark Theme heading below.



**Qt5 and Wayland**
--------
If you launch tomboy-ng from the console on a Wayland using system, you see a number of harmless messages coming from the Qt libraries. Just ignore them.



Setting an Enviournment variable, QT_QPA_PLATFORM=xcb will tell a Qt app to try and use libxcb instead of Wayland, in many ways, that might be a good idea.



**Dark Theme**
--------
Sometimes, QT5 apps do not pick up the Dark Theme from the operating system. You can pass the executable a --dark-theme switch but the results are not great. A much better approach is to use Qt5's theme setting capability, using **QT_QPA_PLATFORMTHEME** env var. Some operating systems set this for you, other require you to do it. The easiest approach (on most Linux systems) is set it to your existing gtk2 or gtk3 theme, you will need to install the **qt5-style-plugins** package using your normal package manager, then, start tomboy-ng with the Enviournment variable set to either 'gtk2' or 'gtk3'. Small section below on setting the variable.



Another approach is to install the **qt5ct** package from your package manager and set any colour theme you like. The qt5ct command has a nice GUI, select 'custom' and choose the theme you want. Again, you will need to set the same environment variable, this time to 'qt5ct', it tells Qt apps (including qt5ct itself) that you are using qt5ct colours but only works after you have started qt5ct and selected a color scheme.



To test it, from the command line, you might do one of (remembering that the THEME setting might be one of 'qt5ct', 'gtk2', gtk3' ) -



$>   QT_QPA_PLATFORMTHEME=qt5ct tomboy-ng [enter]



$>   QT_PLATFORM=xcb  QT_QPA_PLATFORMTHEME=qt5ct  tomboy-ng [enter]



**Setting that Enviournment Variable**
--------
So far, we have identified two env vars we may want to set for your Qt5 app. You can set both or one or the other. And there are several ways to do so. You can mix these modes too, setting the colours in .xsessionrc so all apps look the same but setting PLATFORM to xcb only for tomboy-ng.



**In .xsessionrc**

Set everything, eg, make all your Qt5 app have a nice uniform look. Set that var in either /etc/environment (requires root) or, far simpler in a .xsessionrc file in your home dir.



    cd ; echo "export QT_QPA_PLATFORMTHEME=qt5ct" >> .xsessionrc


And logging out and back in again.



**For a Specific App**

Assuming you are opening tomboy-ng from the menu system, the best place to set one or more env vars is in its desktop file. Its usually /usr/share/applications/tomboy-ng.desktop and needs root access to edit it. You will find it has a line that looks like this -



    Exec=tomboy-ng %f


You need to make it look like this (eg) -



    Exec=env QT_PLATFORM=xcb QT_PLATFORMTHEME='gtk2'  tomboy-ng  %f


That example shows setting both vars, you can, of course, just set one or the other.



**Using a script**

Create a 'bin' directory in your home directory (if its not already there) and put a script like this in there -



    #!/usr/bin/bash
    QT_QPA_PLATFORM=xcb /usr/bin/tomboy-ng %f


Debian nicely adds ~/bin to your PATH (on next login) and the menu system will find the script before it finds the tomboy-ng binary. However, if you have tomboy-ng set to autostart, that happens before the OS fixes up you PATH and autostart will directly try to start the real binary. Solution, edit $HOME/.config/autostart/tomboy-ng.desktop to set an absolute path to the script, the Exec line like this -



    Exec=/home/YOURNAME/bin/tomboy-ng %f
Assuming your user name is not "YOURNAME", you should substitute your real user name there.





**Cancelled Bullets**
--------
When text is bulleted and then converted back to plaintext, it has a small indent that is not removable. It goes away when next the note is loaded and is not show in printed copy but is annoying! Its an upstream issue and its being worked on.



**Dark Theme**
--------
GTK2 (and Qt5 using tricks mentioned above) do a clean and functional Dark Theme. Windows can pick up Dark from the OS but its not a completely satisfactory solution.



It also possible to pass a --dark-theme switch to the application on the command line and you get, sort of, a Dark Theme.  Sadly, some forms in the application are based on components that simply will not play, Settings being a good example. Sorry.





**System Tray Issues**
--------
Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux - generally only a problem for people using the Gnome Desktop



**Calc separator**
--------
In the calculator, many countries use the comma instead of a period as a decimal separator. Quite difficult to fix, my apologies to people from locales where this is an issue. https://forum.lazarus.freepascal.org/index.php/topic,56305.msg418384.html#msg418384



**Long term 'maybe' stuff**
========
These are things I have no immediate plans to fix, but they might be addressed some time in the future if there is some demand from end users.

   * On Linux GTK2 based versions, using the Compose Key approach to entering accented characters results in a bad character also being inserted. This is a known, upstream issue,  https://bugs.freepascal.org/view.php?id=38454 . Qt5 versions do not have this problem.

   * Dark theme is less than perfect on Windows and unknown on Mac.  Windows will not let us set a dark background to button.

   * Lines starting with an '*' should be auto converted to a Bullet.

   * Tabs do not work and probably never will.

   * Revise controls, at present modelled on Tomboy, we can improve.





**Legacy Fixes**
========
**Notes, kept in case needed but generally do not apply anymore.**



**Qt and KDE Desktop Issues**
--------
On some (but not all) Wayland using Desktops, there are still a few Qt5 problems. This is particularly the case **Debian KDE Bookworm**. The solution is to force the app to use xcb instead of direct to Wayland. Set an environment variable, QT_PLATFORM=xcb and it all works perfectly. Test this from the command line like this



$> QT_PLATFORM=xcb tomboy-ng [enter]



And if you like the result, set it permanently, see Setting that Environment Variable



**QT5 (or Qt6) versions and Gnome Desktops**
--------
It appears that even Qt5 apps can now use XWayland so much of this is unnecessary, leave it here for now, just in case.

Almost all Gnome Desktops now use the Wayland Display Manager instead of X (or XCB). QT5 has a plugin that will manage the connection between a QT5 app and Wayland, typically called qtwayland5, you may find it already installed or need to manually install it yourself.  If you run a QT5 app, such as the QT5 version of tomboy-ng, you may see a warning to the effect that its ignoring the request to run under Wayland, if you want it to run under Wayland, do something like -



QT_QPA_PLATFORM=wayland  tomboy-ng [enter]



You can do so (if you have qtwayland5 installed) but it seems to make little or no difference and does trigger a couple of warning messages from the QT libraries. So, honestly, don't worry about it.



**Debugging**
========
If you have problems with the application, or wish to make a feature request, please report via the github tomboy-ng issues facility.

If tomboy-ng crashes or does something unexpected, there are a number of command line switches that may reveal whats going on (to either yourself of, if posted to 'issues', the author).  Using these command line switches is easy in Linux but Windows or Mac users need to capture the information in a file, see below -



**Command Line Switches**



      * `--dark-theme`

      * `-l --lang=CCode               Force Language, en, es, uk, fr, nl`

      * `-h --help                     Show this help message and exit.`

      * `--version                     Print version and exit`

      * `--no-splash                   Do not show small status/splash window`

      * `--debug-sync                  Show debug messages during Sync`

      * `--debug-index                 Show debug msgs while indexing notes`

      * `--debug-spell                 Show debug messages while spell setup`

      * `--config-dir=PATH_to_DIR      Create or use an alternative config`

      * `--open-note=PATH_to_NOTE      Open indicated note, switch is optional`

      * `--debug-log=SOME.LOG          Direct debug output to SOME.LOG.`

      * `--import-txt=PATH_to_FILE     Import file into Note Repo  also -t`

      * `--import-md=PATH_to_FILE      Import file into Note Repo  also -m`

      * `--import-note=PATH_to_NOTE    Import file into Note Repo  also -n`

      * `--title-fname                 Use Filename as title for import txt & md`

   * `--useappind=[yes|no]           Ctrl use of AppInd (ie TrayIcon) on Linux`



**Capturing to a file**

Windows and Mac do not, for this purpose, have a console. But they too  can be told to capture this log info to a file using  another  command  line  switch or by setting an env variable that specifies a file name. Please ensure you have permission to write to the location specified. For example a Linux user would  -



       set tomboy-ng_debuglog=c:\%userprofile%\debug.txt



**Mac** users can do something similar from a terminal :



       open /Applications/tomboy-ng.app --args     "--debug-log=$HOME/tomboy-ng.log"  "--debug-sync"



       Linux users who need a debug log file can also :



       tomboy-ng --debug-sync --debug-log=$HOME/tomboy-ng.log



**Windows** users should do something like this -



   * Right click the startbutton and select "run".  In the field, enter this command line exactly as show (including the inverted commas) -

   * "C:\Program Files\tomboy-ng\tomboy-ng.exe" --debug-index --debug-log=%userprofile%\Desktop\tomboy-log.txt

   * Press enter, tomboy-ng should start up normally. Close it.

   * A file called tomboy-log.txt will have been created on your desktop.



In all cases, you may need to zip that file up to post it on Github. If  you  do intend to post such a log file to (eg) the Tomboy help system, do please check through it first to ensure there is nothing there you don't want the world to see. It may include things like note Titles for example. Note that a debug file will capture very little data unless of the debug switches is also set.








