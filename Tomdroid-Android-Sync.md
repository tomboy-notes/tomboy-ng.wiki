<underline>Tomdroid-Android-Sync</underline>
===========



<highlight>**WARNING - I am not aware of anyone using Tomdroid Sync, as I am not particularly proud of it, its clunky to use and perhaps the online note access provided by GitHub Sync makes it unnecessary. So, unless I receive an indication its needed by someone, Tomdroid Sync will be removed in future versions of tomboy-ng.**</highlight>



Welcome to tomboy-ng's take on Tomdroid. Please be aware that its an experimental feature in tomboy-ng and its heavily dependent on what Tomdroid itself does. However, the author has been routinely using this model for a couple of weeks now on several different Android devices and so far it seems functional. He would greatly like to hear your experiences.



**Background**
--------
As a standalone app, `Tomdroid` works well enough but when synced to your notes  on a PC or Laptop, it really shines.  Tomdroid was built back in the Tomboy family's glory days. It worked fine doing a network sync with the Ubuntu One cloud service (although that may have been before we used that term). However, that service was withdrawn and Tomdroid  network users needed to provide their own Sync facilities. That means either running a Rainy server at home or setting up a grauphel  system. Neither is a trivial exercise.



However, tomboy-ng  does not do network sync. Tomboy-ng does do a file based sync where a shared file service is visible to all parties.  Its quick and relatively simple but Tomdroid cannot be part of such a system.



**This Solution**
--------
tomboy-ng, as of release V0.32 can do a *one to one* file sync between Tomdroid and a Linux Box using a USB Cable. The Linux box may, or may not be part of a File Sync group. You can establish as many of these one to one connections as you have Tomdroid capable devices.





**Whats needed**
--------
* A Linux pc, laptop or what ever running tomboy-ng.

* One or more Android devices (phone, tablets etc) with Tomdroid installed, probably from the PlayStore.

* A normal USB cable to connect them together.





**First Time SetUp**
--------
Assuming you already have notes in your tomboy-ng and a fresh install of Tomdroid, you should -



Fire up Tomdroid on the device. Touch the Menu (top right), select Settings and find the Synchronization block. Check that Service is set to SD Card (note you don't need an external SDCard, Android directs that to some internal space) and that Location on SD Card is set to /storage/emulated/0/tomdroid/.  Close the Settings screen and touch the Sync symbol on the menu bar. Assuming you have no Tomdroid notes at this stage, it will be quite quick.



**IMPORTANT** - close Tomdroid down now. Android uses a lot of disk caching and we must be sure that it has actually hit the 'disk'. It is vital that you close Tomdroid, not just background it. Sync will occasionally fail otherwise.



Now, use the cable to connect the PC to a Android Device. The device will ask you to allow access from the PC to its files.



On your Linux box, go to tomboy-ng's Settings, *Basic Tab*, and tick *Show* <underline>*Tomdroid Sync*</underline>. Note it is experimental. Now,  you should either run a normal (that is, not Tomdroid) sync or take a snapshot, or, better still, both ! Snapshots are easy, Settings, Recover Tab, click *Take a Manual Snapshot*. Too Easy !



The Main Menu will now have a "Tomdroid" entry. Click it !



The next screen will try and find your Android Device, in particular the directory containing the <underline>Tomdroid Sync</underline> Files. If all is well, it will suggest you click "Join", do so. It will take a minute or two, maybe much longer,  to transfer copies of your PC notes to the Device. When that is finished, use the PC's File Manger to close the connection to the Device. Unplug the USB cable.



Restart Tomdroid, touch the Sync symbol and all your notes should start appearing in Tomdroid.



**Routine Sync**
--------
Important that this process be followed at each sync.

* From within Tomdroid, touch the sync button, then close Tomdroid. Really close it !

* Connect the Device to the PC with a USB cable.

* From within tomboy-ng, click <underline>Tomdroid Sync</underline>, it should identify your device as previously synced and suggest you hit the Sync button.

* Close the connection, unplug the USB cable, restart Tomdroid and touch the Sync symbol to complete the sync.



If you also sync your tomboy-ng to other laptops or computers, it makes sense to do so before you do a Routine Tomdroid sync and then, again, immediately after.



**General Advice**
--------
Tomdroid options and their effects.
--------
* ***Clear Notes - Clear all notes from local database.***  If you use this option and then touch (Tomdroid's) sync, you'll get a fresh set of notes based on whats currently in the sync dir.

* ***Delete Remote Notes - Delete all notes from remote service.*** <highlight>Careful with this one !</highlight> If you do this and then run a sync from tomboy-ng, all previously synced notes will be deleted (but, backed up first) from your tomboy-ng install.  Almost certainly not what you want, so, please be careful. If you find your self in this position, run a Join rather than a Sync, a Join does not delete files so is always safe. Remember that tomboy-ng has some tools to help recover from misuse of above tools.

* If you have had notes in your Tomdroid but wish to clear them all out before a sync, so your Tomdroid contains only the notes from your tomboy-ng collection, then do use both of the above, then touch Tomdroid's sync button. Then (after firmly closing Tomdroid, as usual) run a tomboy-ng Tomdroid <highlight>Join</highlight> creating a new sync connection.





Other Matters.
--------
* **Joining v Syncing** - These processes are similar except that we cannot use a local manifest during a Join. The local manifest contains data about deleted notes so running a Join instead of a Sync will  resurrect notes deleted at one end or the other.

* **Multiple Profiles** - While you can have as many profiles as you like, you can only use one per device. Remove old, unused profiles as tomboy-ng has to record any note deletions in all present profiles and a huge number may slow things down.

* **Notebooks** - Tomdroid does not understand notebooks. But a note edited in Tomdroid and synced back to tomboy-ng remembers what notebooks it was a member of.

* **Tomdroid bugs and feature requests** - No one is maintaining Tomdroid right now. All the source is there, want to try your hand ?

* **Debugging** - if you have a problem, first thing you should do is close tomboy-ng and restart it from command line, it may report some errors to console. Tick the 'Debug' box in the Tomdroid Sync Window before syncing.



***You can probably stop reading now.***



**How it all works.**
--------
The sync model here is another manifestation of the file sync used by tomboy-ng.



Firstly, when making an initial connection to Tomdroid, tomboy-ng stamps a unique ID on the device and keeps a copy in its config file. It also uses that ID as part of a local manifest file. If the IDs don't match, a normal sync cannot proceed.



tomboy-ng (here and elsewhere) uses the last-change-date in every note to determine if two notes are in fact identical and don't need any syncing. I don't believe Tomboy does this and that explains why when re-joining a sync we sometimes ended up with a number of (invalid) clashes and   duplicate notes. tomboy-ng should never exhibit this behavior.



As well as keeping track of revision numbers and last sync dates, the local manifest is important when a note from either end is deleted. It has two sections, the first, note-revisions, lists all notes that this client has seen in the sync repository. So, if the repository no longer has that note, we know its been deleted elsewhere and should be deleted locally.  The second section, notes-deletions, lists every note, previously synced, deleted from this client. At sync time, such notes should be deleted from remote repo (and no longer listed in local manifest).



Note that (I believe) tomboy-ng behaves differently from the original Tomboy in that Tomboy relied on  comparing sync revision numbers whereas tomboy-ng also considers the last-change-date.



**Joining (or, more correctly Creating a Tomdroid Connection)**



First, we stamp a unique ID in sshdroid's home directory. Next, we record any notes in the remote directory (that is in the device) and then compare that list with the local notes. By definition, there is no local manifest in play so deletes don't happen. For each note we firstly check if there is a corresponding  one at the other end. If their last-change-dates match, they are the same notes, do nothing.  If they have different last-change-dates, then its a clash, we'll ask user to decide later. if a notes exists at one end or the other but not both, its either an upload or a download.



**Routine Sync**

First, we check the unique ID, if they don't match, do not proceed, suggest user either find correct profile or Join again.

Next, we read the local manifest and then do pretty much as above but use the local manifest data to determine what needs to be deleted.



In both cases, once we have a full view of  what needs to happen, we do it. Firstly DownLoads, DoDeletes, Uploads, DeleteLocal, WriteLocalManifest.



The Tomdroid interface is still quite fragile and not good at telling us where it hurts. V0.27 is a touch better.




