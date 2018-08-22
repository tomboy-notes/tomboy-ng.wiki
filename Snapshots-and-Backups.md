# Snapshots and Backups - a policy paper

This page is intended to discuss snapshot and backup models to be build into tomboy-ng. 'Backup' in this case is not to be confused with Tomboy's trick of copying a file, about to be deleted or overwritten, into a directory called backup. tomboy-ng already has a means of deleting, examining or restoring files in the backup directory. To distinguish we will use the term Snapshot and remember the process is about backing up.

**I propose -**
* At regular intervals, copies are made, 'zipped' up and stored "somewhere". Perhaps a combination of Daily, Weekly Monthly. Each zip file will be named for the date it was taken and a user configurable max number of each type of zip is enforced by deleting the earliest every time a new one is made.
* When the user determines they have an issue, they will be offered first an option to zip up existing notes directory and tuck it aside. Then run a tool that checks the XML of each note, removing any flawed note it finds. Then they can choose a revision and do 
    * Restore that revision replacing all existing notes.
    * Restore all notes that exist in the revision but not in the notes directory.
    * Selectively restore one or more notes from the revision to the notes directory.