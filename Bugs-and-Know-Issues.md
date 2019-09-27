# tomboy-ng ToDo List

<sub>This is the tomboy-ng Known Issues and To-Do list for Github Wiki.  Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>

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

* ~~Dark Theme works on Linux and, as much as is currently possible, on Windows.~~
* Embed images in a note. Technically something we can now do, indeed, some users have noted they can paste an image in there now but it does not last over a save / reload cycle. Images will break compatibility with old Tomboy and probably Tomdroid, so it will have to be optional. Will have to invent a means to save those images and, of course, work with the recover and archive models. Hmm....
*  Stop house keeping from moving viewport.
* Multilevel Bullets.
* Restoring cursor position on note load.
* Add ~~menus to search window~~ ?   Is this an alternative to splash screen  for RedHat users who have not installed Top Icons  and the approriate appindicator library ?
* Network Sync
* Links to other notes should be case insensitive. At present, the search is case insensitive, but the user's text is changed to whatever the other note's text actually is.
* ~~Sort out keyboard shortcuts and maybe even document ?~~  See help notes.
* When user chooses to download the help notes in their own language (if available) its dependant on some OS issues. Won't work on Windows 7 and won't work on a Mac that does not have wget installed.


### Long term 'maybe' stuff
* Move notes into database (ie sqlite for small users, something bigger for BIG users). 
* Better export abilities - at present plain text, markdown and RTF. What about html, PDF etc ? Man Page
* Import ability. Import a directory of Tomboy notes. Import other formats.
* Revise controls, at present modeled on Tomboy, we can improve.
* Install models - Flatpack, Snap etc ?.











