# Release page - tomboy-ng notes.

This is an experimental releases page, please take no notice of it. The tomboy-ng releases are at https://github.com/tomboy-notes/tomboy-ng/releases/latest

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
Tested on 32bit Windows 7 and 64bit Windows 10.  Windows users should download the Windows Installer, **the .exe file**, it works for both 32 and 64bit installs.  Windows Defender will (quite rightly) tell you it stopped an unrecognized app, warning its risky. Click "More Info" and you will see a "Run Anyway". Now you will be asked if you want to allow an unknown publisher (me!) to change your device. If you do, click yes.

**Download this**  https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-setup-0.26.exe

**MacOSX**
Tested on a Mac Sierra Powerbook. Use the 64bit (Cocoa) file unless you are running relatively old (and slow) hardware. The 32bit Carbon based one will not work on the newest MasOS but is somewhat faster. Install by double clicking the .dmg file and drag the tomboy-ng icon into the nearby Applications Folder. First time users will need to control click the tomboy-ng icon in Applications and select "Open". Have had a report of difficulties with that first start, even with the Control Click, please report !

**Download this**  https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng64_0.26.dmg
or this one if you have slow hardware and an older OS - https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng32_0.26.dmg

## Linux
Linux users need to be a bit careful about which version they download. With quite a range of Distributions,  Desktops, 32bit and 64bit and GTK2 v. Qt5 to cater for, its not easy !
Here I try to advise you which to use but you may well have a good reason to do otherwise with, for example, the GTK2 and Qt5 decision.

### Ubuntu
generally, all work fine but earlier distributions should use GTK2 and recent the Qt5 based version. 
* 16.04 Use GTK2 version but the deb install depends on something that was not thought of back then, so try and struggle through with the use the tgz file for now [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng32-0.26.tgz) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng-0.26.tgz) We may have a better solution soon.
* 18.04 Ubuntu Mate, 18.04 Gnome - please use the GTK2 version [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb), 
* 19.10 Ubuntu Gnome, Plasma, Cinnamon and XFCe works best with the Qt5 version [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64Qt.deb) but there is no 32bit version available.
* 19.10 Budgie appears to have a problem with the Qt5 variety, no idea why so use the default GTK version if you use Budgie [32bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_i386.deb) or [64bit](https://github.com/tomboy-notes/tomboy-ng/releases/download/v0.26/tomboy-ng_0.26-0_amd64.deb). 

I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories). On U16.04 however you should use gdebi rather than apt to install.


```
sudo apt install ./tomboy-ng_0.26-0_amd64.deb [enter]

```


### Fedora

stuff....

### OpenSuse
 
stuff ....

### Mageia 

more stuff ...

### Linux Mint

....



