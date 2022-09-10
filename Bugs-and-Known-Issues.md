<underline>tomboy-ng Bugs and Known Issues</underline>
===========



<sub>This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>



**Bugs**
========
Bug reports and feature requests should be via Github https://github.com/tomboy-notes/tomboy-ng/issues

There is some advice about DIY debugging further down this document.





**Known Issues**
========


* On some  Macs, when using the in note Find tool, a 'shadow highlight' can appear superimposed over the button bar. It does no harm, disappears when you move the mouse over the button but is unsightly. Its a know upstream problem, https://forum.lazarus.freepascal.org/index.php/topic,53055.0.html .

* Do not set your notes directory to be on a network share.  Please keep your notes on a local disk and use the sync facility to share them with other machines (or even the same multiboot machine).



**Specific Things with a Work Around**
========


**QT5 versions and Dark Theme**
--------
On a number of Linux Distros, the QT5 version does not pick up the Dark Theme from the operating system. You can pass the executable a --dark-theme switch but much better to install qt5ct and set what colours you like. You will need to set an environment variable that tells Qt apps (including qt5ct itself) that you are using qt5ct colours, either by adding an environment variable when you start tomboy-ng  -



    QT_QPA_PLATFORMTHEME=qt5ct tomboy-ng [enter]


Or you could set that generally so it makes all QT apps look the same by, eg, adding this to your  /etc/environment file (and logging out and back in again) -



    QT_QPA_PLATFORMTHEME=qt5ct


**Dark Theme**
--------
At present, seems only GTK2 can pick up its colours from the OS :-(

So, its now possible to pass --dark-theme to the application on the command line and you get, sort of, a Dark Theme.  Sadly, some forms in the application are based on components that simply will not play, Settings being a good example. Sorry.



**QT5 versions and Gnome Desktops**
--------
Almost all Gnome Desktops now use the Wayland Display Manager instead of X (or XCB). QT5 has a plugin that will manage the connection between a QT5 app and Wayland, typically called qtwayland5, you may find it already installed or need to manually install it yourself.  If you run a QT5 app, such as the QT5 version of tomboy-ng, you may see a warning to the effect that its ignoring the request to run under Wayland, if you want it to run under Wayland, do something like -



QT_QPA_PLATFORM=wayland  tomboy-ng [enter]



You can do so (if you have qtwayland5 installed) but it seems to make little or no difference and does trigger a couple of warning messages from the QT libraries. So, honestly, don't worry about it.



**System Tray Issues**
--------
Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux





**Long term 'maybe' stuff**
========
These are things I have no immediate plans to fix, but they might be addressed some time in the future if there is some demand from end users.

* On Linux GTK2 based versions, using the Compose Key approach to entering accented characters results in a bad character also being inserted. This is a known, upstream issue,  https://bugs.freepascal.org/view.php?id=38454 . Qt5 versions do not have this problem.

* Stop house keeping from moving viewport.

* Restoring cursor position on note load.

* Network Sync - most users happy with file sync or Github sync. With sshfs, you can sync to any server you can ssh to. Tomboy-ng does not connect to the old Rainy or Snowy servers that Tomboy used.

* Dark theme is less than perfect on Windows and unknown on Mac.  Windows will not let us set a dark background to buttons, must look at owner draw modes.

* Lines starting with an '*' should be auto converted to a Bullet.

* Tabs do not work.

* Embed images in a note. Technically something we can now do, indeed, some users have noted they can paste an image in there now but it does not last over a save / reload cycle. Images will break compatibility with old Tomboy and probably Tomdroid, so it will have to be optional. Will have to invent a means to save those images and, of course, work with the recover and archive models. Hmm....

* Move notes into database (ie sqlite for small users, something bigger for BIG users). Multithreaded indexing of large collections of file based notes indicates there is little advantage.

* Better export abilities - at present plain text, markdown and RTF. What about html, PDF etc ? Man pages can be exported by TomboyTools. 

* Import ability. Import a directory of Tomboy notes. Import other formats.

* Revise controls, at present modelled on Tomboy, we can improve.





**Debugging**
========
If you have problems with the application, or wish to make a feature request, please report via the github tomboy-ng issues facility.

If tomboy-ng crashes or does something unexpected, there are a number of command line switches that may reveal whats going on (to either yourself of, if posted to 'issues', the author).  Using these command line switches is easy in Linux but Windows or Mac users need to capture the information in a file, see below -



**Command Line Switches**



   * `-delay-startn                Delay startup by 2 Seconds to allow OS to settle`

   * `-l CCode  --lang=CCode       Force Language, supported es, nl`

   * `--debug-log=SOME.LOG         Direct debug output to SOME.LOG.`

   * `-h --help                    Show this help message and exit.`

   * `--version                    Print version and exit`

   * `--no-splash                  Dont show small status/splash window`

   * `--debug-sync                 Show debug messages during Sync`

   * `--debug-index                Show debug messages while indexing notes`

   * `--debug-spell                Show debug messages while spell setup`

   * `--config-dir=PATH_to_DIR     Create or use an alternative config`

   * `-o --open-note=PATH_to_NOTE  Open indicated note, switch is optional`

   * `--save-exit                  After import single note, save and exit.`



**Capturing to a file**

Windows and Mac do not, for this purpose, have a console. But they too  can be told to capture this log info to a file using  another  command  line  switch or by setting an env variable that specifies a file name. Please ensure you have permission to write to the location specified. For example a linux user would  -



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








