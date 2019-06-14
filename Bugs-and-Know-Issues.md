# tomboy-ng ToDo List


This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.

## Bugs and Feature Requests

The correct place to discuss issues relating to tomboy-ng is the existing Tomboy mailings list. See  http://lists.beatniksoftware.com/listinfo.cgi/tomboy-list-beatniksoftware.com

Formal bug reports and feature requests should be via Github https://github.com/tomboy-notes/tomboy-ng/issues

## Tested Platforms

tomboy-ng is currently tested on a number of platforms , see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Requirements

Reports of your experiences are very welcome ! 

## Known Issues

### All Platforms
We don't do multilevel bullets.
Tabs do not work like real tabs should.

## Here is a todo list (updated 2019/02/19)

Recent fixes show as strikeout.

* ~~A dark theme ?~~  after v0.22 Now working but ugly (but I reckon dark themes are always ugly)  on Linux but not windows.
* Embed images in a note. Technically something we can now do, indeed, some users have noted they can paste an image in there now but it does not last over a save / reload cycle. Images will break compatibility with old Tomboy and probably Tomdroid, so it will have to be optional. Will have to invent a means to save those images and, of course, work with the recover and archive models. Hmm....
* ~~A proper installer for Windows.~~ ~~After v0.21 a single installer that works for both Win32 and Win64, tested on only Win10 64bit and Vista 32bit~~
*  Stop house keeping from moving viewport.
* Multilevel Bullets.
* Restoring cursor position on note load.
* ~~Startup option to show SearchWinow.~~
* Add ~~menus to search window~~ ?   Is this an alternative to splash screen  for RedHat users who have not installed Top Icons  and the approriate appindicator library ?
* Network Sync
* ~~Table of Contents~~ (copy Tomboy plugin I use a LOT)
* ~~Tools to manage (re-use or delete) deleted files that end up in Backup~~/.
* ~~Allow user to prevent splash screen showing at startup.~~ Can force it to show with -g.  Setting option.
* ~~A mobile device solution, sync to Tomdroid.~~ Linux only, connect over ssh.
* ~~A viable backup solution.~~
* Links to other notes should be case insensitive. At present, the search is case insensitive, but the user's text is changed to whatever the other note's text actually is.
* ~~Must make Bullets work better ! proper indent.~~
* Sort out keyboard shortcuts and maybe even document ?  See help notes.
* ~~Can we make instructions on how (eg) Fedora users can install something to make the SystemTray Icon work as it should ?  eg https://github.com/phocean/TopIcons-plus or https://extensions.gnome.org/extension/615/appindicator-suppor~~t/



### Long term 'maybe' stuff
* Move notes into database (ie sqlite for small users, something bigger for BIG users). 
* Better export abilities - at present plain text, markdown and RTF. What about html, PDF etc ? Man Page
* Import ability. Import a directory of Tomboy notes. Import other formats.
* Revise controls, at present modeled on Tomboy, we can improve.
* Install models - Flatpack, Snap etc ?.











