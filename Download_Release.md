# tomboy-ng v0.32 Release Page

<sub>Don't edit this file, its generated from Releases.note in doc dir, converted to md and processed by releasepage tool.</sub>

Downloads and information for specific platforms further down the page.

**Note :** the main release directory, https://github.com/tomboy-notes/tomboy-ng/releases/tag/v0.32 currently holds some pre release candidates with a version number of 0.32i - only superficially tested !

## Release Notes
* In-Note Searching : When jumping into a note from a search, the note's own Find engine is primed, you can find the next matching item (in this note) with Alt-F, Shift-Alt-F will search backwards. 
* Ctrl-F no longer activates a standalone Find dialogue, instead, a small Find panel appears at the bottom of the note. Toggle that panel with Ctrl-F. After a Find, even if the Find panel is closed, you can still use Ctrl-Enter and Alt-Enter to find other instances of the last used Find term.
* You can now set Search Window to auto update if notes change.
* Don't allow special char in export file name. Some characters that are quite legal in a note title cause lots of problems in a file name, now changed to an underscore.
* Linux only, test if SysTray available at start, warn if (possibly) not. Better finding of SysTray on some systems, eg Ubuntu Gnome on Wayland.
* Linux only, new and much better Tomdroid Sync model. It now relies on a USB cable connection, no authentication required. It does, however, require a strict workflow, please read the included Tomdroid note. The old ssh based sync is still there but I expect to remove it in a near future release.
* A couple of small bugs fixed.


## Installation

tomboy-ng is available for Linux, Mac and Windows. For Debian Bullseye and Ubuntu 21.04 (Hirsute)  and derivatives, tomboy-ng is available from the normal repositories. However, sometimes newer releases are available here.  Others, please see your operating system below -

### Windows
Tested on 32bit Windows Vista and 64bit Windows 10.  Windows users should download the Windows Installer, https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-setup-0.32b.exe, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognised app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes. Depending on your build of Win10, you may need to go through a process of clicking the More Info link and Run Anyway, possibly through several stages. 

### MacOSX
Tested on a Mac Sierra Powerbook. Use [the 64bit (Cocoa) DMG file](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng64_0.32b.dmg).Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. Because I don't pay a fee to Apple, first time users will need to control click (that is, hold the Control Key down and click) the tomboy-ng icon in Applications and select "Open". 

I am only shipping the 64bit Cocoa version now.

## Linux
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 to cater for, its not easy ! The Qt5 version requires Qt5.12 or later and 64bit. The GTK version, GTK2. Here is some advice but you may well have a good reason to do otherwise with, for example, the GTK2 and Qt5 decision. Due to some inconsistencies in Desktops, sometimes tomboy-ng does not detect if you are using a dark theme, if so affected, consider switching from GTK2 to Qt5 or visa versa.

### PPA using distros, Ubuntu, Linux Mint etc
New in v0.30, Ubuntu and derivative users (of 64bit U18.04 and U20.04) can use a PPA to install this and subsequent releases of tomboy-ng.  Please see https://launchpad.net/~d-bannon/+archive/ubuntu/ppa-tomboy-ng for details but the process is -
* sudo add-apt-repository ppa:d-bannon/ppa-tomboy-ng [enter]
* sudo apt-get update  [enter]
* sudo apt install tomboy-ng  [enter]
After that, your OS will update tomboy-ng on each release without you doing anything.

For distributions that use .deb packages (but cannot use the PPA), do yourself a favour, install Gdebi before you start. You will not regret it.

### Ubuntu
  
Firstly, consider using the PPA (above). Otherwise, generally, all versions work fine but earlier distributions should use GTK2 and recent ones may use Qt5 based version. 
* 16.04 Use GTK2 version[32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb). Will not work with QT5.
* 18.04 Ubuntu Mate, 18.04 Gnome - please use the GTK2 version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb).  Difficult to make work with Qt5.
* 20.04 Your choice between  [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64Qt.deb)  which needs the Qt5 libraries or the [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb) which needs only a couple of extra things. 

On Ubuntu, you can install the appropriate package in one of several way (and I am sorry this keeps changing) -

* **Recommended, install gdebi first**.  Its available from your normal repos and is easy and reliable. Then download the appropriate tomboy-ng package, your browser will direct it to Gdebi. Strongly recommended for U16.04.
* Depending on your version, you may be able to download and get directed to another tool to install, perhaps Software Installer. Good luck. 
* Thirdly, will work on all except U16.04, click on the appropriate link, download and save the file. Use  the following apt command (note the './' in front of the filename, you must be in the directory where the downloaded file is and explicitly state the location of the file, else apt will look in its own repositories). Adjust the deb name for your specific downloaded file -


```
sudo apt install ~/Downloads/tomboy-ng_0.32b-0_amd64.deb [enter]

```


### Linux Mint
Firstly, consider using the PPA (above).  Otherwise note I have only tested against 19.2 Cinnamon. This, and 19.3 Cinnamon are based on Ubuntu 18.04, so use the GTK versions only,  [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb) .  
Click on the appropriate link from your browser and allow the suggested installer, GDebi, to run the install for you. Linux Mint does report any install errors that happen during this process (unlike some distros!) so its a good approach. 


### Fedora

Tested on Fedora 33. Generally, on Fedora the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86_64.rpm) version is recommended. To install, please click on appropriate link, download and save, then use the yum command, eg -


```
sudo yum localinstall ~/Downloads/tomboy-ng-0.32b-2.x86_64.rpm [enter]   

```


If you prefer to use the Qt5 version, then you need to launch tomboy-ng using the Wayland xwayland backend. Use a command like this to start tomboy-ng -


```
QT_QPA_PLATFORM=xcb  tomboy-ng <enter>

```



**Fedora's default install is based on Gnome** and  recent Gnome versions block the System Tray icon. You have a number of choices, easiest is to install gnome-shell-extension-appindicator -
```
$>  sudo dnf install gnome-shell-extension-appindicator [enter]
```
And then log out and back in again, and then enable that extension using the gnome-extensions command.

Otherwise, you can use tint2 dock panel ( _**sudo yum install tint2**_ <enter>) or you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose **add to favourites**. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  Many users hide the small splash screen at tomboy-ng start, if you set it like this, Fedora Gnome will appear to do nothing as you start it (because you cannot see the System Tray Icon) so, perhaps, its a good idea to setup tomboy-ng to show the Search Screen at startup.

I suggest approaches based around Gnome extensions and libappindicator3 are really just too hard. But you could consider disabling wayland and using xorg instead, that may allow you to use the Qt5 version too.

Other flavours of Fedora (eg ** Plasma, Cinnamon, XFce**) all seem happy to display the System Tray Icon.

### Debian
tomboy-ng Qt5, v0.31a is available in the Debian Bullseye repository. Install as you would for other repository applications.

For earlier versions and distros based on them, (e.g, MX Linux 18.x), you will need to use the [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb) GTK2 version. Stretch does not have the Qt5 Pascal libraries in its repository.  By time you get to Debian 10.4, Qt is, perhaps, a better bet if you are using 64bit. [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64Qt.deb).  If you wish to sync to a SMB: network share, you probably will need to install gvfs and gvfs-fuse. Tell tomboy-ng that the share (when open) is in something like /run/user/1000/gvfs/smb-share\:server\=greybox\,share\=store2 (where greybox is the server and store2 the share).

Note that Bullseye, at least at time of writing, does not seem to set its Qt5 Dark Theme colours. So, install qt5ct and set what colours you like. You will need to set an environment variable that tells Qt apps (including qt5ct itself) that you are using qt5ct colours like this -



```
QT_QPA_PLATFORMTHEME=qt5ct

```


**Debian XFCe** - the default desktop for Debian.  Works fine with either GTK2 or Qt but the GTK2 version issues some irrelevant messages so use the  [64bit QT](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32-0_amd64Qt.deb) if you can.

**Debian Gnome** - Recent Gnome versions block the System Tray icon, please see the Fedora Gnome section above for how to deal with this problem. The [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_i386.deb) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64.deb) will work fine otherwise.

**Debian Plasma** - works fine. Being Qt based, the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_amd64Qt.deb) makes sense.

I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). 


```
sudo apt install ./tomboy-ng_0.33b-0_amd64.deb [enter]    -- note Qt5 version has a slightly different name.

```


### Devian
**Devaun XFCe** - Tested against version 3.0.0.  Much like Debian above.
 
### OpenSuse
* It appears there is little difference between the  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86_64.rpm) and the [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ngQt-0.32b-2.x86_64.rpm) version, if its a new system, maybe the smaller dependencies download for QT is worthwhile.  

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


Then, you can just click on the appropriate tomboy rpm link  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86_64.rpm) and allow Software Installer to install it for you but I found it occasionally generated an error that you don't get to see ! Try it by all means but if you don't find your tomboy-ng installed or upgraded, then revert to old fashioned way, download the file, save it, and use a command a bit like this -


```
sudo -c "yum localinstall ./tomboy-ng-0.27-2.x86_64.rpm" [enter]

```


* **Mate, XFCE, KDE (ie Plasma)** **and Cinnamon** work fine. 
* **Mageia with Enlightenment** requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it. Sadly, Enlightenment in the GTK variety still has a problem, instead of tomboy-ng's icon, you see a white triangular warning icon. But it works.
* **Mageia Gnome,** some recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 and get a real System Tray Icon. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng-0.32b-2.x86_64.rpm) will work fine 

To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes or config.  Using the **Qt version on Mageia** is possible if you replace its very dated version of lib64qt6pas1 with the appropriate one from https://github.com/davidbannon/libqt5pas/releases. 
 
### Raspberry PI
This is new in v0.30. Users of the official Raspberry Pi OS (previously know as Raspbian) can now download a deb and install it using the apt commands mentioned above.  Not its 32bit, even if your Raspberry Pi is a 64bit one the OS is 32bit at present. I have not tested against things like Ubuntu's 64bit OS or the testing Raspberry Pi OS.   Download [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.32/tomboy-ng_0.32b-0_arm.deb)




