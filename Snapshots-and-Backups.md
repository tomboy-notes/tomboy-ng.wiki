# Snapshots and Backups - a policy paper

This page is intended to discuss snapshot and backup models to be build into tomboy-ng. 'Backup' in this case is not to be confused with Tomboy's trick of copying a file, about to be deleted or overwritten, into a directory called backup. tomboy-ng already has a means of deleting, examining or restoring files in the backup directory. To distinguish we will use the term Snapshot and remember the process is about backing up.

**I propose -**
* At regular intervals, snapshots of the note files are taken, 'zipped' up and stored "somewhere". Perhaps a combination of Daily, Weekly Monthly. Each zip file will be named for the date it was taken and a user configurable max number of each type is enforced by deleting the earliest every time a new one is made.
* While default location will be a subdirectory of the notes, the user will be encouraged to locate the snapshot directory on another drive or have processes in place to backup the snapshot directory. So, there will be a process to initialize the snapshot directory, perhaps stamping it with a shared GUID so a snapshot process can be sure its writing to the right place (ie detect if a disk is not mounted or network unavailable). Provision of a "do it now" option for people who wish to backup to a USBKey.
* When the user determines they have an issue, they will be offered first an option to zip up existing notes directory and tuck it aside. Then run a tool that checks the XML of each note, removing any flawed note it finds. They can then choose a snapshot revision and do -
    * restore that revision replacing all existing notes or
    * restore all notes that exist in the revision but not in the notes directory or
    * selectively restore one or more notes from the revision to the notes directory.

* I suspect the snapshot needs to include both the config file and the sync local manifest if it exists. Implications .....
