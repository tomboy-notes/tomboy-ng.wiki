Still trying to reverse the Tomboy Sync Model

Found a [presentation](https://www.slideshare.net/mohangk/tomboy-web-sync-explained), slide 22 that appeared to indicate that the Tomboy Sync worked in a different order than I thought. And different from how tomboy-ng's file sync is implemented. This might be a much better way of doing Network Sync and help us understand how the Servers like Rainy might behave. So, filling in the gaps, this looks pretty good. The slide says, and I quote, the sync is like subversion and -

* There is a running version number for the notes on the server
* Local copy of notes are like working directory
* When sync starts Tomboy requests changes since the latest version in its local repo
* Download changes - apply against local copy (svn up)
* Upload local changes (svn commit).

So, I postulate that the client asks the server for a list of notes, new since the client's last sync (which the client nominates). The client knows the date of its last sync and its last revision number. The list comes back with (at least) the note ID and the revision number applying to that note. This process then happens -

![Flow Chart](https://github.com/tomboy-notes/tomboy-ng/blob/master/doc/sync-v2.png)

Once completed, the client needs to only upload the notes that are not mentioned in its existing local manifest. Then update its local manifest.

### The server.
The server needs to (apart from initialization and authorization stuff) -
* Provide a list of notes changed since a nominated revision number.
* Deliver a requested note.
* Accept a list of uploaded notes.This will increment revision number.
* Accept advise that a note (or list of notes) has been deleted locally. This will increment revision number.

I do not know if it makes sense to combine all activities that inc rev no or better to let lots of number happen.

### The Client
Writes a new local manifest unless **nothing** happens. By nothing I mean none of -
* New file down loaded (add that file to list).
* Advised server of a delete (can then empty delete section).
* New file uploaded (add that file to main list).
A synced client also needs to maintain the local manifest during day to day operations, if a (synced) note is deleted, it must be added to the Deleted section.

### The Manifests
* Firstly, the two manifests are quite different, even using different syntax for similar data.
* Both store a Server ID, and a revision number. The Local Manifest also has a date of last revision. Obviously the Client Local Manifest can have a revision number equal to or less than the Server. The ID is to ensure you are talking to the right server.
* The Local Manifest, stored next to the config file, records the ID of locally existing previously synced notes and (in a separate block) the ID of previously synced notes that have now been locally deleted. Its updated at each sync and whenever a previously synced note is deleted in the client. The list of deleted notes is flushed after each sync. The synced note entries also includes the latest revision number (but I am unsure why).
* The Server or Remote manifest lists all the notes it has in it's 'database'. Along with the most recent revision number. Here the revision number is important, in file sync at least (where revision number corresponds to a directory), it tells us where to look for a file. 

**Warning - totally ignoring initialization, authorization, locking and race conditions.**