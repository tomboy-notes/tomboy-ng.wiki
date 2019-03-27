# tomboy-ng ToDo List

This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.

## Bugs and Feature Requests

The correct place to discuss issues relating to tomboy-ng is the existing Tomboy mailings list. See  http://lists.beatniksoftware.com/listinfo.cgi/tomboy-list-beatniksoftware.com

Formal bug reports and feature requests should be via Github https://github.com/tomboy-notes/tomboy-ng/issues

## Tested Platforms

tomboy-ng is currently tested on a number of platforms -

* Ubuntu Mate 16.04 and 18.04; XUbuntu 18.04; Ubuntu 17.10; Ubuntu 18.04; SUSE Leap 15; Arch Linux, Mageia 6. Fedora 29 (but see Known Issues)
* Windows 10 64 bit and Windows 7 32bit
* Mac Sierra (64bit system but running a 32bit tomboy-ng, yes, Apple complains but it works fine for now). 

Reports of your experiences are very welcome ! 

## Known Issues

### All Platforms
We don't do multilevel bullets.
Tabs do not work like real tabs should.

### Linux
Some Gnome 3 systems (such as Fedora 28, 29) have had their System Tray disabled (ask the Gnome developers, not me!).  That means you don't see the small green tomboy-ng icon in your System Tray. So, to interact with tomboy-ng you must leave the small splash screen visible. Perhaps start tomboy-ng with the -g option so you don't accidentally dismiss the splash screen. You can restore a more normal behaviour by installing TopIcons, please see the Note titled "The Gnome Icon Issue".

### Mac
The 64bit version is still less than perfect. In particular, printing does not work and its substantially slower (a factor on older hardware and bigger notes).  The 32bit versions works fine on all current Mac OSs but next release of MacOS will be 64bit only.



## Here is a todo list (updated 2019/02/19)

Recent fixes show as strikeout.

* ~~A dark theme ?~~  after v0.21 Now working but ugly (but I reckon dark themes are always ugly)  feed back welcome
* Embed images in a note. Technically something we can now do, indeed, some users have noted they can paste an image in there now but it does not last over a save / reload cycle. Images will break compatibility with old Tomboy and probably Tomdroid, so it will have to be optional. Will have to invent a means to save those images and, of course, work with the recover and archive models. Hmm....
* ~~A proper installer for Windows.~~ After v0.21 a single installer that works for both Win32 and Win64, tested on only Win10 64bit and Vista 32bit
*  Stop house keeping from moving viewport.
* Multilevel Bullets.
* Restoring cursor position on note load.
* ~~Startup option to show SearchWinow.~~
* Add menus to search window ?   Is this an alternative to splash screen  for RedHat users who have not installed Top Icons ?
* Network Sync
* ~~Table of Contents (copy Tomboy plugin I use a LOT)~~
* ~~Tools to manage (re-use or delete) deleted files that end up in Backup/.~~
* ~~Allow user to prevent splash screen showing at startup.~~ Can force it to show with -g.  Setting option.
* ~~A mobile device solution, sync to Tomdroid.~~ Linux only, connect over ssh.
* ~~A viable backup solution.~~
* Links to other notes should be case insensitive. At present, the search is case insensitive, but the user's text is changed to whatever the other note's text actually is.
* ~~Must make Bullets work better ! proper indent.~~
* ~~Sort out keyboard shortcuts and maybe even document ?~~  See help notes.
* ~~Can we make instructions on how (eg) Fedora users can install something to make the SystemTray Icon work as it should ?  eg https://github.com/phocean/TopIcons-plus or https://extensions.gnome.org/extension/615/appindicator-suppor~~t/



### Long term 'maybe' stuff
* Move notes into database (ie sqlite for small users, something bigger for BIG users). 
* Better export abilities - at present plain text, markdown and RTF. What about html, PDF etc ? Man Page
* Import ability. Import a directory of Tomboy notes. Import other formats.
* Revise controls, at present modeled on Tomboy, we can improve.
* Install models - Flatpack, Snap etc ?.











