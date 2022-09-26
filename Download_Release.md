<underline>tomboy-ng v0.34 Release Page</underline>
===========



<sub>Don't edit this file, its generated from Releases.note in doc dir, converted to md and processed by releasepage tool.</sub>



**WARNING:** if you use already File Sync, in v0.34, you must go into Settings->Sync>FileSync and tick the Enable box. Its a new setting and I cannot tell if you have it unticked because its new or because you want it unticked !



Downloads and information for specific platforms further down the page.

**Note** The [0.34 download](https://github.com/tomboy-notes/tomboy-ng/releases/tag/v0.34) directory also contains some 0.34d possible release candidates for the brave.

**Index**
========
* [Release Notes](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Release-Notes)

* [Windows Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Windows)

* [MacOS Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#MacOS)

* [Linux Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Linux)
    * [PPA](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#ppa-using-distros-ubuntu-linux-mint-etc) - [Ubuntu](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#ubuntu) - [Linux Mint](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#linux-mint) - [Fedora](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#fedora) - [Debian](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#debian) - [Arch or Manjaro](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#arch-or-manjaro) - [Open SUSE](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#opensuse) - [Mageia](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#mageia) - [Raspberry Pi](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#raspberry-pi)



**Release Notes**
========
* Multilevel bullets

* Github Sync - its now possible to sync your notes with the online Github. This provides two related capabilities -

* Firstly, Github Sync is another general purpose sync target. One thats available whenever you have network access. While it works much like file sync, its a touch more complicated, requiring a github account and access token. But not hard !

* Secondly, Github Sync offers you a means to access your notes online from any device with a browser. Read and even write if you like using Github's markdown editor.

* Github Sync does require some setup and has some security and privacy implications, be sure to read  [Github Sync Docs](https://github.com/tomboy-notes/tomboy-ng/wiki/Github-Sync)

* Better Notebook tools - a right click on the Notebook listbox, left hand side of the Search Window, has a menu that allows management of Notebooks, create a new one, manage the notes in each notebook, delete a notebook.

* Configurable date stamp - you can now select the format that a date stamp uses, Settings, Notes tab.

* **Bug Fixes** - Better System Tray Icon for some Gnome based linux distributions, minor spelling bug, more robust markdown export, centre a new note.





**Installation**
========


tomboy-ng is available for Linux, Mac and Windows. For Debian Bullseye and Ubuntu 21.04 (Hirsute)  and derivatives, tomboy-ng is available from the normal repositories. However, sometimes newer releases are available here.  Others, please see your operating system below -



**Windows**
--------
Tested on 32bit Windows Vista and 64bit Windows 10.  Windows users should download the Windows Installer, https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-setup-0.34.exe, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognised app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes. Depending on your build of Win10, you may need to go through a process of clicking the More Info link and Run Anyway, possibly through several stages.



**MacOS**
--------
Tested on a Mac Sierra Powerbook. Use (https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng64_0.34.dmg). Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. Because I don't pay a fee to Apple, first time users will need to control click (that is, hold the Control Key down and click) the tomboy-ng icon in Applications and select "Open".



I am only shipping the 64bit Cocoa version now.  I believe I can easily produce an Apple silicon version but as I don't have that hardware, don't offer it now. If you would like to test an Apple Silicon version, please get in touch.



**Linux**
========
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 to cater for, its not easy ! The Qt5 version requires Qt5.12 or later and 64bit. The GTK version, GTK2.



**PPA using distros, Ubuntu, Linux Mint etc**
--------
New in v0.30, Ubuntu and derivative users (of 64bit U18.04 and U20.04 to U21.04) can use a PPA to install and update this and subsequent releases of tomboy-ng.  Please see https://launchpad.net/~d-bannon/+archive/ubuntu/ppa-tomboy-ng for details.



For distributions that use .deb packages (but cannot use the PPA), do yourself a favour, install Gdebi before you start. You will not regret it.



**Ubuntu**
--------
Firstly, consider using the PPA (above). Otherwise, generally, all versions work fine but earlier distributions should use GTK2 and recent ones may use Qt5 based version.

* 16.04 Use GTK2 version[32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64.deb). Will not work with QT5.

* 18.04 Ubuntu Mate, 18.04 Gnome - please use the GTK2 version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64.deb).  Difficult to make work with Qt5.

* 20.04 Your choice between  [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64Qt.deb)  which needs the Qt5 libraries or the [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64.deb) which needs only a couple of extra things.

* 21.04 As above but the QT5 version has a problem with [Dark Theme](https://github.com/tomboy-notes/tomboy-ng/wiki/Bugs-and-Known-Issues#QT5-versions-and-Dark-Theme)



On Ubuntu, you can install the appropriate package in one of several way  -



* **Recommended, install gdebi first**.  Its available from your normal repos and is easy and reliable. Then download the appropriate tomboy-ng package, your browser will direct it to Gdebi. Strongly recommended for U16.04.

* Depending on your version, you may be able to download and get directed to another tool to install, perhaps Software Installer. Good luck.

* Thirdly, will work on all except U16.04, click on the appropriate link, download and save the file. Use  the following apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). Adjust the deb name for your specific downloaded file -



Like this -

    sudo apt install ./tomboy-ng_0.34-0_amd64.deb [enter]


**Linux Mint**
--------
Firstly, consider using the PPA (above).  Otherwise note I have only tested against 19.2 Cinnamon. This, and 19.3 Cinnamon are based on Ubuntu 18.04, so use the GTK versions only,  [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64.deb) .

Click on the appropriate link from your browser and allow the suggested installer, GDebi, to run the install for you. Linux Mint does report any install errors that happen during this process (unlike some distros!) so its a good approach.





**Fedora**
--------
Tested on Fedora 33 and 34. Generally, on Fedora the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86_64.rpm) version is recommended. To install, please click on appropriate link, download and save, then use the yum command, eg -



    sudo yum localinstall ./tomboy-ng-0.33-2.x86_64.rpm [enter]


**Fedora's default install is based on Gnome** and  recent Gnome versions block the System Tray icon. Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux .  Other flavours of Fedora (eg  **Plasma, Cinnamon, XFce**) all seem happy to display the System Tray Icon.



 The [QT5 version](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ngQt-0.34-2.x86_64.rpm) has a problem with [Dark Theme](https://github.com/tomboy-notes/tomboy-ng/wiki/Bugs-and-Known-Issues#QT5-versions-and-Dark-Theme) and generates some harmless warnings messages.





**Debian**
--------
An older version of tomboy-ng, v0.32 is available in the Debian **Bullseye** repository. However, due to changes to Bullseye after it was added to Debian, that version will have problems if you use a Gnome Desktop. Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux . For other Desktops, you can install as you would for other repository applications but the version here is "bigger and better" than 0.32.



This release version will be available in Testing (bookworm) shortly after release.



For earlier versions of Debian and distros based on them, (e.g, MX Linux 18.x), you will need to use the [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64.deb) GTK2 version. Stretch does not have the Qt5 Pascal libraries in its repository.  By time you get to Debian 10.4, Qt is, perhaps, a better bet if you are using 64bit. [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_amd64Qt.deb).



If you wish to sync to a SMB: network share, you probably will need to install gvfs and gvfs-fuse. Tell tomboy-ng that the share (when open) is in something like /run/user/1000/gvfs/smb-share\:server\=greybox\,share\=store2 (where greybox is the server and store2 the share). Easy to find in the GUI file browser.



QT5 version has a known problem with [Dark Theme](https://github.com/tomboy-notes/tomboy-ng/wiki/Bugs-and-Known-Issues#QT5-versions-and-Dark-Theme)



I recommend downloading the file and using the apt command (note the full path to the filename, you must explicitly state the location of the file, else apt will look in its own repositories).



    sudo apt install ~/Downdloads/tomboy-ng_0.33-0_amd64.deb [enter]    -- note Qt5 version has a slightly different name.


**Devian**
--------
**Devaun XFCe** - Tested against version 3.0.0.  Much like Debian above.


**Arch or Manjaro**
---------
And other Linux Distributions that use the Arch, Pacman package system. This is new and therefore relatively untested but does look OK. I have made only a [GTK 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-1-x86_64.pkg.tar.zst) version at this stage, could make other combinations if needed. Click the link, choose download and install with this command from ~/Downloads -

    sudo pacman -U ./tomboy-ng-0.34-1-x86_64.pkg.tar.zst

**OpenSuse**
--------
If you are using the Gnome Desktop, then use the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ngQt-0.34-2.x86_64.rpm) version and look at https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux . Other Desktops should be OK with [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86_64.rpm). Almost all the necessary libraries seem to be pre installed in either case.



Suse is quite pushy about signing rpm packages, more work for me and it means you need to import the **PGP signature** I have used. So, please download [tomboy-ng-GPG-KEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY) (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -



    sudo rpm --import tomboy-ng-GPG-KEY [enter]


Next, to install tomboy-ng, please click on appropriate link, and allow the suggested application (Software Install) to handle the install.  If you receive an error message, its almost certainly because you have not yet installed the signature file mentioned above. You may prefer to download and use the zypper command -



    sudo zypper install ~/Downdloads/tomboy-ngQt_0.33-0_amd64.deb [enter]


**Mageia**
--------
Mageia warns you if you try to install a package who's signature it does not recognise. You can tell it not to worry and install anyway or, to put its mind at rest, download [tomboy-ng-GPGKEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY)  (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -



    sudo rpm --import tomboy-ng-GPG-KEY [enter]


Then, you can just click on the appropriate tomboy rpm link  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng-0.34-2.x86_64.rpm) and allow Software Installer to install it for you but I found it occasionally generated an error that you don't get to see ! Try it by all means but if you don't find your tomboy-ng installed or upgraded, then revert to old fashioned way, download the file, save it, and use a command a bit like this -



    sudo -c "yum localinstall ./tomboy-ng-0.33-2.x86_64.rpm" [enter]


* **Mate, XFCE, KDE (ie Plasma) and Cinnamon** work fine.

* **Mageia with Enlightenment** requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it. Sadly, Enlightenment in the GTK variety still has a problem, instead of tomboy-ng's icon, you see a white triangular warning icon. But it works.

* **Mageia Gnome,** its likely that the comments relating to Fedora Gnome above apply but have not been tested.



To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes or config.  Using the **Qt version on Mageia** is possible if you replace its very dated version of lib64qt6pas1 with the appropriate one from https://github.com/davidbannon/libqt5pas/releases.



**Raspberry PI**
--------
Users of the official Raspberry Pi OS (previously know as Raspbian) can now download a deb and install it using the apt commands mentioned above.  Note its 32bit, even if your Raspberry Pi is 64bit the OS is 32bit at present. I have not tested against things like Ubuntu's 64bit OS or the testing Raspberry Pi OS.   Download [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.34/tomboy-ng_0.34-0_armhf.deb)










