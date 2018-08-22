This page is about defining a Tomboy compatible file sync API. The intention is to provide an interface between (eg) client GUIs offering note editing abilities and tools that will deliver net sync over the network. Such an interface may or may not connect to a sync engine such as Rainy. This interface could be a library or command line type call.

**Certain capabilities and responsibilities exist on either side of the interface, one one side -**

GUI, communicating with user; writing to local manifest, config files; Initiating a Sync;

**On the other -**
Decision making about upload, download, do nothing, or declare a clash; authentication; Initializing a remote sync repo, checking a remote sync repo before a sync begins.

