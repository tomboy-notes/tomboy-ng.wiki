# tomboy-ng notes v0.28, April 2020

<sub>Don't edit this file, its generated from Releases.note in doc dir, converted to md and processed by releasepage tool.</sub>

Downloads and information for specific platforms further down the page.

Note : Unfortunatly, I let a bug through in the release of v0.28. About 6 hours ago ....   Please, do not use it if you have it, please download v0.28a.

## Release Notes
This release is really a bug fix one, mainly to address a problem that may affect users of the about to be released Ubuntu 20.04.  For the first time, its built using FPC320, still technically in beta but, I believe quite mature and providing a a couple of worthwhile stability improvements, particularly to Qt5 users. 

* Opening a Help Note no longer blocks other notes being opened. And the PageUp and PageDown keys now work with Help Notes as you would expect. 
* Select your own note colour scheme. This applies only to the notes themselves, not to the other screens. 
* Bug Fixes, eg better handling of bad date records, restore proper colour when clearing highlight, don't save a new, empty note. Non English help notes on Windows in 'correct' location. Winows users no longer need PowerShell to download non English help notes (tested on Vista to Win10).
 
## Installation

tomboy-ng is available for Linux, Mac and Windows.

### Windows
Tested on 32bit Windows Vista and 64bit Windows 10.  Windows users should download the Windows Installer, https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-setup-0.28a.exe, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognised app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes.

### MacOSX
Tested on a Mac Sierra Powerbook. Use [the 64bit (Cocoa) DMG file](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng64_0.28a.dmg).Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. 

Note 1 : Because I don't pay a fee to Apple, first time users will need to control click (that is, hold the Control Key down and click) the tomboy-ng icon in Applications and select "Open". 

Note 2 :  I can still build the 32 bit Carbon based binary but don't ship it anymore, it won't work with any recent MacOS and has issues showing the System Tray Icon.  If you need it, please let me know.

## Linux
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 to cater for, its not easy ! The Qt5 version requires Qt5.12 or later and 64bit. The GTK version, GTK2. Here is some advice but you may well have a good reason to do otherwise with, for example, the GTK2 and Qt5 decision.

### Ubuntu
Generally, all work fine but earlier distributions should use GTK2 and recent ones the Qt5 based version. 
* 16.04 Use GTK2 version[32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb). Will not work with QT5.
* 18.04 Ubuntu Mate, 18.04 Gnome - please use the GTK2 version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb). Will only work with QT5 version if you replace libqt5pas1 with a 'special' one. 
* 19.10 Ubuntu Gnome, Plasma, Cinnamon and XFCe works best with the Qt5 version [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64Qt.deb) but as there is no 32bit version available, [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) will work but Ubuntu apparently forgot to include a necessary part of their GTK2 package. So, if you use the GTK2 version with U19.10, you must also install appmenu-gtk2-module "sudo apt install appmenu-gtk2-module [enter]".
* 19.10 Budgie fails to show Qt5 System Tray Icon (??) so use the GTK version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb). As mentioned above, you will need to manually install appmenu-gtk2-module to prevent a slow start problem.
* 20.04 tested on a beta release and noted an apparently harmless warning from the QT version [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64Qt.deb), while its probably going to go away with the formal release of U20.04, I suggest  the GTK version is a safer choice. [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb) 

Click on the appropriate link and you can allow the "Software Installer" application to run the install except on U16.04. For U16.04 (and others, your choice) download the file and use GDebi (on U16.04 you must use gdebi) or  the following apt command (note the './' in front of the filename, you must be in the directory where the downloaded file is and explicitly state the location of the file, else apt will look in its own repositories). Adjust the deb name for your specific downloaded file -


```
sudo apt install ./tomboy-ng_0.27-0_amd64.deb [enter]

```


### Linux Mint
 I have only tested against 19.2 Cinnamon. This, and 19.3 Cinnamon are based on Ubuntu 18.04, so use the GTK versions only,  [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb) .  
Click on the appropriate link from your browser and allow the suggested installer, GDebi, to run the install for you. Linux Mint does report any install errors that happen during this process (unlike some distros!) so its a good approach. 

### Debian
For old stable and distros based on it (e.g, MX Linux 18.x), you will need to use the [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb) GTK2 version. Stretch does not have the Qt5 Pascal libraries in its repository.  Buster, Debian 10 also appears happier with the GTK versions. 

**Debian Gnome** - Recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a slightly different way. After starting tomboy-ng the first time, click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose "add to favourites". You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 and get a real System Tray Icon. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb) will work fine 

**Debian XFCE** - may also fail to show the System Tray Icon, at this stage, my best advice is create a desktop launcher and use it to activate tomboy-ng as mentioned above. You may use either the [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64Qt.deb) or [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_i386.deb) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64.deb).

**Debian Plasma** - works fine. Being Qt based, the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng_0.28a-0_amd64Qt.deb) makes sense.

I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). On U16.04 however you should use gdebi rather than apt to install.


```
sudo apt install ./tomboy-ng_0.26-0_amd64.deb [enter]    -- note Qt5 version has a slightly different name.

```


### Fedora

Generally,  on Fedora the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86_64.rpm) version is recommended. To install, please click on appropriate link and allow the suggested application "Software Install", to handle the install. Or, if you prefer, download and save the file, then use the yum command, eg -


```
sudo yum localinstall ./tomboy-ng-0.27-2.x86_64.rpm [enter]   

```


note the Qt5 version has a slightly different file name

**Fedora's default install is based on Gnome** and  recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 and get a real System Tray Icon. 

Other flavours of Fedora (eg ** Plasma, Cinnamon, XFce**) all seem happy to display the System Tray Icon.

Fedora seems to now try and run Qt5 apps under Xorg even when Wayland is the default display manager (that's nice), however my tests indicate it does generate some apparently harmless warnings.So try the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ngQt-0.28a-2.x86_64.rpm) version if you like, it will be a smaller dependencies download on a new install.

 
### OpenSuse
* It appears there is little difference between the  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86_64.rpm) and the [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ngQt-0.28a-2.x86_64.rpm) version, if its a new system, maybe the smaller dependencies download for QT is worthwhile.  

Suse is quite pushy about signing rpm packages, more work for me and it means you need to import the **PGP signature** I have used. So, please download [tomboy-ng-GPG-KEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY) (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -


```
sudo rpm --import tomboy-ng-GPG-KEY [enter]

```


Next, to install tomboy-ng, please click on appropriate link, and allow the suggested application (Software Install) to handle the install.  If you receive an error message, its almost certainly because you have not yet installed the signature file mentioned above. You may prefer to use the rpm command but remember it does not resolve dependencies, manually installing at least libgtk-2.0 and, perhaps wmctrl may help you there.

### Mageia 
Mageia warns you if you try to install a package who's signature it does not recognise. You can tell it not to worry and install anyway or, to put its mind at rest, download [tomboy-ng-GPGKEY](https://raw.githubusercontent.com/tomboy-notes/tomboy-ng/master/package/tomboy-ng-GPG-KEY)  (you may need to right click and choose "Save Link as") and run this command in the directory you downloaded to, note this is only necessary once -


```
sudo rpm --import tomboy-ng-GPG-KEY [enter]

```


Then, you can just click on the appropriate tomboy rpm link  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86_64.rpm) and allow Software Installer to install it for you but I found it occasionally generated an error that you don't get to see ! Try it by all means but if you don't find your tomboy-ng installed or upgraded, then revert to old fashioned way, download the file, save it, and use a command a bit like this -


```
sudo -c "yum localinstall ./tomboy-ng-0.27-2.x86_64.rpm" [enter]

```


* **Mate, XFCE, KDE (ie Plasma)** **and Cinnamon** work fine. 
* **Mageia with Enlightenment** requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it. Sadly, Enlightenment in the GTK variety still has a problem, instead of tomboy-ng's icon, you see a white triangular warning icon. But it works.
* **Mageia Gnome,** some recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 and get a real System Tray Icon. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.28a/tomboy-ng-0.28a-2.x86_64.rpm) will work fine 

To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes or config.  Using the **Qt version on Mageia** is possible if you replace its very dated version of lib64qt6pas1 with the appropriate one from https://github.com/davidbannon/libqt5pas/releases. 
 



