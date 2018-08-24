This page is about defining a Tomboy compatible file sync API. The intention is to provide an interface between (eg) client GUIs offering note editing abilities and tools that will deliver net sync over the network. Such an interface may or may not connect to a sync engine such as Rainy. This interface could be a library or command line type call.

**Certain capabilities and responsibilities exist on either side of the interface, one one side -**

GUI, communicating with user; writing to local manifest, config files; Initiating a Sync;

**On the other -**
Decision making about upload, download, do nothing, or declare a clash; authentication; Initializing a remote sync repo, checking a remote sync repo before a sync begins.

### Network Layer 
Here is a start, a (very) draft of what the network layer must do. Its based on what file sync does and could match up to TSync Object in tomboy-ng.  But no attempt to putting a security layer in place so maybe its won't work .....

| Call | Params | Returns | Function | 
|----- |----- |------ |----- |
|Initialize Repo | GUID ? | OK or Error Message | Sets up relationship between this client and the remote repo, maybe exchange GUID. Maybe has to deal with "create new repo" or "join existing one" situation. Has to report back what ? |
|Check Repo | | OK or Error Message | Checks Repo is as expected, suitable permission etc. What to do if Remote server is un-contactable ? Do we need locking ?|
|Sync Note | Note ID, Active Config Dir | One of Uploaded, Downloaded, NoAction, Clash | See drawing. Determines what to do and does it. If its Clash, Pull the remote version of the note down and plonk it in /tmp ? |
|Check Remote | Active Config Dir | ? | Again, see drawing. Iterates over all remote notes (using remote manifest ?) looking for notes not in local directory. When it finds one, is it in local deleted list ? No = download. Yes = remove it from remote and don't list it in remote manifest. |   

