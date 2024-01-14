tomboy-ng v0.37 Release Page
===========

**Feeling brave ?  Try https://github.com/tomboy-notes/tomboy-ng/releases/tag/v0.38a Test Release**

<sub>Don't edit this file, its generated from Releases.note in doc dir, converted to md and processed by releasepage tool.</sub>



**WARNING:** if you used File Sync, previous to v0.34 and have not upgraded since, you must go into Settings->Sync>FileSync and tick the Enable box. Its a new setting and I cannot tell if you have it unticked because its new or because you want it unticked !



Downloads and information for specific platforms further down the page.



**Index**
========
* [Release Notes](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Release-Notes)

* [Windows Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Windows)

* [MacOS Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#MacOS)

* [Linux Downloads](https://github.com/tomboy-notes/tomboy-ng/wiki/Download_Release#Linux)



**Release Notes**
========


* Qt5 and Qt6 now use native dialogs. But must use new libqt5pas or libqt6pas libraries.

* Auto Sync now runs in background thread.

* User Selectable Auto Sync Timing.

* New Note Directory Selector.

* Can copy a note in plain text.

* Extra Build modes, Qt5_32bit, Qt6 rpm, Mac Universal, x86_64 & arm64 (ie Apple Silicon)

* Bug Fixes : Spelling error in Bullet Menu; Undo bug; drop Shift-Enter key press; revised name for 32bit RPMs



**Qt5 and Qt6 users MUST install a new libqt5pas1 or libqt6pas6 libraries, your distro version is almost certainly not suitable any more. Get the new libraries from the links below and install them before or at the same time as you install tomboy-ng**



https://github.com/davidbannon/libqt5pas/releases

https://github.com/davidbannon/libqt6pas/releases



**Installation**
========


tomboy-ng is available for Linux, Mac and Windows. For Debian derivatives (Ubuntu, Mint, Nean etc), tomboy-ng is available from the normal repositories (note, v0.35 and later will be Qt5 based). However, usually newer releases are available here.  Others, please see your operating system below -



**Windows**
--------
Tested on 32bit Windows Vista and 64bit Windows 11.  Windows users should download the Windows Installer, https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-setup-0.37.exe, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognised app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes. Depending on your build of Win11, you may need to go through a process of clicking the More Info link and Run Anyway, possibly through several stages.



**MacOS**
--------
Tested on a Mac Sierra Powerbook. Use (https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng64_0.37.dmg). Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. Because I don't pay a fee to Apple, first time users will need to control click (that is, hold the Control Key down and click) the tomboy-ng icon in Applications and select "Open".



I am shipping the 64bit version now as a "Universal Package", will install on both Intel based and ARM64 based systems.



**Linux**
========
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 v. Qt6 to cater for, its not easy ! The Qt5 version requires Qt5.12 (preferably Qt5.15) or later and 64bit. The GTK version, GTK2, pre installed on most Distros at present.



If you use a **dark theme** with the QT5 version you should also read the man page (man tomboy-ng <enter>) or  [Dark Theme](https://github.com/tomboy-notes/tomboy-ng/wiki/Bugs-and-Known-Issues#QT5-versions-and-Dark-Theme).



As a general rule, the gtk2 version is your best bet on older operating systems, newer ones, especially Gnome based, should use the Qt5 or Qt6 ones. The Qt5 and especially the Qt6 will require a few more libraries at install time but they are mostly libraries other apps will want anyway.



**Linux Qt5 and Qt6 Libraries**
--------
New in 0.37, is the need to install a new, non-standard, libqt5pas or libqt6pas library. If using the Qt5 or Qt6 tomboy-ng of 0.37 or later, you MUST install special libraries until the distros catch up. They are at



https://github.com/davidbannon/libqt5pas/releases 64bit Intel or AMD users want  libqt5pas-2.15-3.x86_64.rpm or  libqt5pas1_2.15-1_amd64.deb

https://github.com/davidbannon/libqt6pas/releases 64bit Intel or AMD users want libqt6pas6-6.2.7-2.x86_64.rpm or libqt6pas6_6.2.7-1_amd64.deb









**PPA using distros, Ubuntu, Linux Mint etc**
--------
Ubuntu and derivative users (of 64bit U18.04 and U20.04 to U22.04) can use a PPA to install and update this and subsequent releases of tomboy-ng.  Please see https://launchpad.net/~d-bannon/+archive/ubuntu/ppa-tomboy-ng for details. Avaible a few days after release here. New in version 0.37, the PPA will not be updating the Qt5 versions until the distros have caught up with the new LibQt5Pas library. So, it will be gtk2 only and that works badley with Gnome. Sorry, not anything I can do other than suggest a manual install.



For distributions that use .deb packages (but cannot use the PPA), do yourself a favour, install Gdebi before you start. But it will require a lot of gtk2 libraries you might otherwise not need.



**Ubuntu**
--------
Ubuntu 22.04 has tomboy-ng v0.34 available in its repository but v0.37 is new and shiny. I hope 0.37 will be in Ubuntu 24.04



Firstly, consider using the PPA (above). Otherwise, generally, all versions work fine but earlier distributions should use GTK2 and recent ones may use Qt5 based version.

   * 16.04 and 18.04 (while out of date, we still test with tomboy-ng) Use GTK2 version[32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64.deb). Will not work with QT5.

   * 20.04  the GTK2 [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64.deb) version which needs only a couple of extra things and is probably a better choice than the Qt5  [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64Q5t.deb) version which needs the Qt5 libraries

   * 22.04 and beyond, I suggest the the Qt5 [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64Q5t.deb) version or Qt6 [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64Qt6.deb) version. The GTK2 [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_amd64.deb) version is probably OK too as long as you are not using Gnome.

   * If using Qt5 or Qt6, see the "Linux Qt5 and Qt6 Libraries" section above.



On Ubuntu, you can install the appropriate package in one of several way  -



   * **Recommended, install gdebi first**.  Its available from your normal repos and is easy and reliable. Then download the appropriate tomboy-ng package, your browser will direct it to Gdebi. Strongly recommended for U16.04.

   * Depending on your version, you may be able to download and get directed to another tool to install, perhaps Software Installer, it probably will not work.

   * Thirdly, will work on all except U16.04, click on the appropriate link, download and save the file. Use  the following apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). Adjust the deb name for your specific downloaded file -



Like this -

    sudo apt install ./tomboy-ng_0.37-0_amd64.deb [enter]


**Linux Mint**
--------
Pretty much the same as Ubuntu



**Fedora**
--------
Tested on Fedora 36, 37, 38, 39. Generally, earlier Fedora the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.i686.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.x86_64.rpm) version is recommended. Newer versions should use Qt5 [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ngQt5-0.37-1.x86_64.rpm) version or Qt6 [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ngQt6-0.37-1.x86_64.rpm) version. If using Qt5 or Qt6, see the "Linux Qt5 and Qt6 Libraries" section above.



To install, please click on appropriate link, download and save, then use the yum or dnf command, eg -



    sudo yum localinstall ./tomboy-ng-0.37-0.x86_64.rpm [enter]


**Fedora's default install is based on Gnome** and  recent Gnome versions block the System Tray icon. Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux .  Other flavours of Fedora (eg  **Plasma, Cinnamon, XFce**) all seem happy to display the System Tray Icon.





**Debian**
--------
An older version of tomboy-ng, v0.32 is available in the Debian **Bullseye** repository.However, due to changes to Bullseye after it was added to Debian, that version will have problems if you use a Gnome Desktop. Please see https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux . For other Desktops, you can install as you would for other repository applications but the version here is "bigger and better" than 0.32.



**Bookworm** has 0.36b and most desktops just work. However, Gnome-Shell may need an extension added, see  https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux . In all cases, if using Qt5 or Qt6, see the "Linux Qt5 and Qt6 Libraries" section above.



Trixie (Testing) will probably have 0.37 available not too long after the 0.37 release.



If you wish to sync to a SMB: network share, and the File Dialog does not show your network shares, you probably will need to install gvfs and gvfs-fuse (but bookworm seems to have them preinstalled, good). Tell tomboy-ng that the share (when open) is in something like /run/user/1000/gvfs/smb-share\:server\=greybox\,share\=store2 (where greybox is the server and store2 the share). Easy to find in the GUI file browser.



I recommend downloading the file and using the apt command (note the full path to the filename, you must explicitly state the location of the file, else apt will look in its own repositories).



    sudo apt install ~/Downdloads/tomboy-ng_0.36c-0_amd64.deb [enter]    -- note the Qt5 version has a slightly different name.




**Arch and Manjaro**
--------
And other Linux Distributions that use the Arch, Pacman package system. This is new and therefore relatively untested but does look OK. I have made only a [GTK 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1-x86_64.pkg.tar.zst) version at this stage, could make other combinations if needed. Click the link, choose download and install with this command from ~/Downloads -



sudo pacman -U ./tomboy-ng-0.36c-1-x86_64.pkg.tar.zst





**OpenSuse**
--------
Generally use the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ngQt5-0.37-1.x86_64.rpm) version or  [Qt6 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ngQt6-0.37-1.x86_64.rpm) and look at https://github.com/tomboy-notes/tomboy-ng/wiki/System-Tray-on-Linux if you are using Gnome . Other Desktops should be OK with [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.i686.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.x86_64.rpm). Almost all the necessary libraries seem to be pre installed in either case. If using Qt5 or Qt6, see the "Linux Qt5 and Qt6 Libraries" section above.



Suse is quite pushy about signing rpm packages, more work for me and it means you need to import the **PGP signature** I have used. So, please download [tomboy-ng-GPG-KEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY) (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -



    sudo rpm --import tomboy-ng-GPG-KEY [enter]


Next, to install tomboy-ng, please click on appropriate link, and if it suggests YaST2: Ruby, allow it to install, it works well.  If you receive an error message, its almost certainly because you have not yet installed the signature file mentioned above. You may prefer to download and use the zypper command -



    sudo zypper install ~/Downloads/tomboy-ngQt-0.36a-1-x86_64.rpm [enter]


**Mageia**
--------
Mageia warns you if you try to install a package who's signature it does not recognise. You can tell it not to worry and install anyway or, to put its mind at rest, download [tomboy-ng-GPGKEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY)  (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -



    sudo rpm --import tomboy-ng-GPG-KEY [enter]


Then, you can just click on the appropriate tomboy rpm link  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.i686.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng-0.37-1.x86_64.rpm) and allow Software Installer to install it for you but I found it occasionally generated an error that you don't get to see ! Try it by all means but if you don't find your tomboy-ng installed or upgraded, then revert to old fashioned way, download the file, save it, and use a command a bit like this -



    sudo -c "yum localinstall ./tomboy-ng-0.37-1.x86_64.rpm" [enter]


   * **Mate, XFCE, KDE (ie Plasma) and Cinnamon** work fine.

   * **Mageia with Enlightenment**  is probably better with the gtk2 or Qt5 version, the Qt6 one has System Tray Issues.

   * **Mageia Gnome,** its likely that the comments relating to Fedora Gnome above apply but have not been tested.



To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes or config.  Using the **Qt5 version on Mageia** is possible if you replace its very dated version of lib64qt6pas1 with the appropriate one from https://github.com/davidbannon/libqt5pas/releases.



**Raspberry PI**
--------
Users of the official Raspberry Pi OS (previously know as Raspbian) can now download a deb and install it using the apt commands mentioned above.



If your Operating System is 32bit download [Qt5 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_armhf.deb)

If your Operating System is a 64bit download [gtk2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.37/tomboy-ng_0.37-0_arm64.deb)



I have not made Raspberry Pi rpms, seems few users.


















