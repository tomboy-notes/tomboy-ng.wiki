# Release page

**tomboy-ng notes v0.26, Jan 2020**

<sub>Dont edit this file, its generated from Releases.note in doc dir, converted to md and processed by releasepage tool.</sub>

Downloads and information for specific platforms further down the page.

## Release Notes
A couple of fixes and some new keyboard shortcuts including -
*  New and much better icons.
* Fix to notes forgetting notebook.
* Windows - force a window to open in visible screen
* Change to search model, now use "Inverted commas" to search for exact text. You can combine terms to search for particular combinations or search for just one combination.
* Time Date stamp, Ctrl-D
* Shift-Arrow to extend select char to left or right
* Ctrl-Shift-Arrow to extend select word to left or right
 
Due to the forgetting notebook bug, users are urged to update.

## Installation
Please see the Installation Notes relating to Linux, Windows and the Mac at https://github.com/tomboy-notes/tomboy-ng/wiki/System-Requirements

tomboy-ng is available for Linux, Mac and Windows.

### Windows
Tested on 32bit Windows 7 and 64bit Windows 10.  Windows users should download the Windows Installer, **the .exe file**, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognised app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes.

**Download this**  https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-setup-0.26e.exe

Note the above file is version 0.26e - the 'e' being yet another post release release. It contains code to better detect and report on a bug that prevents Windows tomboy-ng from saving on some systems.  If you see an error message, please report it.

**MacOSX**
Tested on a Mac Sierra Powerbook. Use the 64bit (Cocoa) file unless you are running relatively old (and slow) hardware. The 32bit Carbon based one will not work on the newest MasOS but is somewhat faster. Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. First time users will need to control click the tomboy-ng icon in Applications and select "Open". Have had a report of difficulties with that first start, even with the Control Click, please report !

**Download this**  [the 64bit DMG file](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng64_0.26.dmg)  or this one if you have slow hardware and an older OS - [32bit Carbon DMG](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng32_0.26.dmg)

## Linux
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 to cater for, its not easy ! Here is some advice but you may well have a good reason to do otherwise with, for example, the GTK2 and Qt5 decision.

### Ubuntu
Generally, all work fine but earlier distributions should use GTK2 and recent the Qt5 based version. 
* 16.04 Use GTK2 version but the deb install depends on something that was not thought of back then, so until we have a better solution, try and struggle through with the tgz file [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng32-0.26.tgz) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26.tgz) 
* 18.04 Ubuntu Mate, 18.04 Gnome - please use the GTK2 version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb) 
* 19.10 Ubuntu Gnome, Plasma, Cinnamon and XFCe works best with the Qt5 version [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64Qt.deb) but as there is no 32bit version available, [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) will be fine.
* 19.10 Budgie appears to have a problem with the Qt5 variety, no idea why so use the default GTK version if you use Budgie [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb). 

I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). On U16.04 however you should use gdebi rather than apt to install.


```
sudo apt install ./tomboy-ng_0.26-0_amd64.deb [enter]

```



### Linux Mint

Much of the Ubuntu notes above apply to Linux Mint, I have only tested against 19.2 Cinnamon. Your feedback is welcome.

Again, please download the appropriate file and install using the apt command, as above.

### Debian
For old stable and distros based on it (e.g, MX Linux 18.x), you will need to use the [tgz 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng32-0.26.tgz) or [tgz 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26.tgz) because the deb packages depend on something that did not exist back then. 

**Debian Gnome** - Recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a slightly different way. The first time you start tomboy-ng, click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 but its not worth the effort. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb) will work fine 

**Debian XFCE** - may also fail to show the System Tray Icon, at this stage, my best advice is create a desktop launcher and use it to activate tomboy-ng as mentioned above. You may use either the [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64Qt.deb) or [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb).

**Debian Plasma** - works fine. Being Qt based, the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64Qt.deb) makes sense.

I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). On U16.04 however you should use gdebi rather than apt to install.


```
sudo apt install ./tomboy-ng_0.26-0_amd64.deb [enter]    -- note Qt5 version has a slightly different name.

```


### Fedora
**Fedora's default install is based on Gnome** and  recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 but its not worth the effort. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.amd64.rpm) will work fine 

Other flavours of Fedora (eg  Plasma, Cinnamon, XFce) all seem happy to display the System Tray Icon, I suggest using the Qt5 variety as its a smaller install  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ngQt-0.26-2.amd64.rpm) , if you need 32bit try the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) 

To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes of config.


```
sudo rpm -e tomboy-ng [enter]
sudo rpm -i ./tomboy-ng-0.25-2.amd64.rpm [enter]       -- note Qt5 version has a slightly different file name

```


### OpenSuse
 
* **Leap** is best used with the default  [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.amd64.rpm) version, its QT5 libraries apparently have issues. 
* **Tumbleweed** on the other hand is probably better using the  [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ngQt-0.26-2.amd64.rpm)  version. If you need 32bit, then the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) will work fine but may require a larger download at install time.

To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes of config. 


```
sudo rpm -e tomboy-ng [enter]
sudo rpm -i ./tomboy-ng-0.25-2.amd64.rpm [enter]       -- note Qt5 version has a slightly different file name

```




### Mageia 
* **Mate, XFCE and KDE (ie Plasma)** work fine. I suggest using the Qt5 variety as its a smaller install.   [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ngQt-0.26-2.amd64.rpm) , if you need 32bit try the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) 
* **Mageia with Enlightenment** works better with [Qt5 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ngQt-0.26-2.amd64.rpm) and requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it. Sadly, Enlightenment in the GTK variety still has a problem, instead of tomboy-ng's icon, you see a white triangular warning icon. But it works.
* **Mageia Gnome,** some recent Gnome versions block the System Tray icon so you need to use tomboy-ng in a  slightly different way. After starting tomboy-ng (the first time), click "Activities", top left and look for the yellow tomboy-ng icon on your dock. Right click it and choose add to favourites. You can now 'Hide' the tomboy-ng splash screen and activate tomboy-ng at any time directly from the dock.  To really close tomboy-ng, click the tomboy-ng icon in the dock, tomboy-ng's search box opens, click 'Menu' and 'close'.  If you prefer, you can install the Gnome extension TopIcons and libappindicator3 but its not worth the effort. Do not use the Qt5 version as its incompatible with Wayland but the [GTK2 32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.i386.rpm) or [GTK2 64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26-2.amd64.rpm) will work fine 

To install, please download and save the file, then use the rpm command, note that rpm seems to require you to uninstall a previous version, doing so will not remove notes of config.
 

```
su -c "rpm -e tomboy-ng"
su -c "rpm -Uv tomboy-ng_0.25-2.amd64.rpm"

```



