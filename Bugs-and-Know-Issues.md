# tomboy-ng ToDo List

Bugs and Know Issues.

This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.

## Bugs and Feature Requests

The correct place to discuss issues relating to tomboy-ng is the existing Tomboy mailings list. See  http://lists.beatniksoftware.com/listinfo.cgi/tomboy-list-beatniksoftware.com

Formal bug reports and feature requests should be via Github https://github.com/tomboy-notes/tomboy-ng/issues

## Tested Platforms

tomboy-ng is currently tested on a number of platforms -

* Centos 6.1 32bit; Ubuntu Mate 16.04; XUbuntu 18.04; Ubuntu 17.10; Ubuntu 18.04; SUSE Leap 15; Arch Linux, Manjaro 17.1.11 Deepin desktop. Fedora 28 )but see Known Issues)
* Windows 10 64 bit (but a 32bit binary is available and believed to behave identically to the 64bit one)
* Mac Sierra (64bit system but running a 32bit tomboy-ng, yes, Apple complains but it works fine for now). I have reports (that I cannot confirm) that icons may not display as well as expected at some (high ?) screen resolutions. We're working on it.

Reports of your experiences are very welcome ! 

## Known Issues

### All Platforms
We don't do multilevel bullets.
Tabs do not work like real tabs should.

### Linux
'Pure' Gnome 3 systems (such as Fedora 28) have had their System Tray disabled (ask the Gnome developers, not me!).  That means you don't see the small green tomboy-ng icon in your System Tray. So, to interact with tomboy-ng you must leave the small splash screen visible. Perhaps start tomboy-ng with the -g option so you don't accidentally dismiss the splash screen. One possible solution is to install TopIcons.

### Windows
The author no longer has a 32bit windows test platform but indications are it will work as expected.

### Mac
The 64bit version is still less than perfect. In particular, printing does not work.  The 32bit versions works fine on all current Mac OSs but next release of MacOS will be 64bit only.



## Here is a todo list (updated 2019/2/14)

Recent fixes show as strikeout.

* A dark theme ?
* Embed images in a note. Technically something we can now do, indeed, some users have noted they can paste an image in there now but it does not last over a save / reload cycle. Images will break compatibility with old Tomboy and probably Tomdroid, so it will have to be optional. Will have to invent a means to save those images and, of course, work with the recover and archive models. Hmm....
* A proper installer for Windows.
*  Stop house keeping from moving viewport.
* Multilevel Bullets.
* Do we have an issue with Icons on Mac ?  Apparently at screen resolutions I don't (an maybe cannot ?) use ?
* Restoring cursor position on note load.
* Network Sync
* ~~Table of Contents (copy Tomboy plugin I use a LOT)~~
* ~~Tools to manage (re-use or delete) deleted files that end up in Backup/.~~
* ~~Allow user to prevent splash screen showing at startup. Can force it to show with -g~~
* ~~A mobile device solution, sync to Tomdroid.~~
* ~~A viable backup solution.~~
* ~~Links to other notes should be case insensitive.~~
* ~~Must make Bullets work better ! proper indent.~~
* ~~Sort out keyboard shortcuts and maybe even document~~ ?
* Can we make instructions on how (eg) Fedora users can install something to make the SystemTray Icon work as it should ?  eg 
https://github.com/phocean/TopIcons-plus or 
https://extensions.gnome.org/extension/615/appindicator-support/



### Long term 'maybe' stuff
* Move notes into database (ie sqlite for small users, something bigger for BIG users). 
* Better export abilities - at present plain text and RTF. What about html, PDF etc ? Man Page
* Import ability. Import a directory of Tomboy notes. Import other formats.
* Revise controls, at present modeled on Tomboy, we can improve.
* Install models - Flatpack, Snap etc ?  ~~RPM~~, a proper Windows installer.











