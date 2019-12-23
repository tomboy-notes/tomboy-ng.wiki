# tomboy-ng System Requirements

<sub>This is a tomboy-ng doc for the Github Wiki. Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>

tomboy-ng is tested on **Linux, Mac and Windows**  platforms at each release. If your experiences differ, please let us know ! 

### Linux
 Should work on all Linux systems but Linux systems  vary.  And we now have tomboy-ng for Linux built with two different widget sets, GTK2 or Qt5.  Generally, always better to download the appropriate file and install using the text based command, rpm or apt. RPM based systems, should be installed with the rpm command, not yum or dnf. Many systems want you to use their GUI installer, typically called "Software", we have had issues with these apps not resolving dependencies. 


**The Gnome 3 Workaround**
As of V0.25 the Gnome 3 based systems can now work without installing any extra software but you work in a slightly different way.  Instead of the System Tray Icon (that Gnome 3 hates) you add tomboy-ng to your 'favorites' so an icon remains on the dock.  Clicking that icon will either start tomboy-ng or, if its running but hiding, will popup its Search Form. To add the icon to your dock, start tomboy-ng, then, if necessary, display the dock, right click the green tomboy-ng icon and choose "add to favorites".

Use the GTK2 version of tomboy-ng because wayland (Gnome's default desktop manager) does not get along with Qt5 apps.

Note - I no longer recommend you install (eg) TopIcons and LibAppIndicator3 on awkward Gnome systems, instead, V0.25 of tomboy-ng can use an icon on your dock, see below. This is a big step forward !


**Fedora**
Fedora using the default Gnome 3 desktop requires the Gnome 3 workaround mentioned above, the the GTK variety. Other flavours of Fedora all seem happy to display the System Tray Icon, I suggest using the Qt5 variety as its a smaller install. Tested against Plasma, Cinnamon, XFce.


```
sudo rpm -e tomboy-ng [enter]
sudo rpm -i ./tomboy-ng-0.25-2.amd64.rpm [enter]       -- note Qt5 version has a slightly different file name

```


**Ubuntu** - generally, all  work fine. Tested against 16.04 Ubuntu Gnome, 16.04 Ubuntu Mate, 18.04 Ubuntu Mate, 18.04 XUbuntu, 19.10 Ubuntu Gnome, Plasma,  Cinnamon and XFCe.  Budgie appears to have a problem with the Qt5 variety, no idea why so use the default GTK one if you use Budgie.  Otherwise, new installs on (eg) Ubuntu 19.10 save some useful diskspace by using the Qt5 variety. If you use 18.04, then stick with the GTK2 variety, its Qt5 is too old.

Again, I recommend downloading the file and using the apt command (note the './' in front of the filename, you must explicitly state the location of the file, else apt will look in its own repositories).


```
sudo apt install ./tomboy-ng-0.25-2.amd64Qt.rpm [enter]

```


**Debian** with XFCE is fine. The Gnome desktop,  see the Gnome 3 workaround above and use the GTK variety. Note that 9.8 and 9.9 show the tomboy-ng icon on a silly sliding tray lower left.

**Linux Mint** 19.2 Cinnamon.

**Mageia** - Mate, XFCE and KDE (ie Plasma) work fine. Mageia Gnome needs Gnome 3 Workaround as mentioned above.  Mageia with Enlightenment works better with Qt5 (requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it.)  Sadly, Enlightenment  in the GTK variety still has a problem, instead of tomboy-ng's painfully cheery bright green icon, you see a white triangular warning icon. But it works. 
 

```
su -c "rpm -e tomboy-ng"
su -c "rpm -Uv tomboy-ng_0.25-2.amd64.rpm"

```


### Windows.
As of v0.22 of tomboy-ng, there is one installer that installs either the 64 or 32bit version. It has been tested on a 32bit Vista and a 64bit Windows 10 Pro and should work on anything between. Note the green tomboy-ng System Tray Icon is sometimes hidden along with some others (to avoid clutter ?). Click the ^ icon to see them all.

In v0.24 and later, to download Help Notes in another language, you need Powershell, that means Windows 8 or 10.

### Mac
tomboy-ng is only tested on a Sierra Mac and is available in both a 32bit and 64bit install. At the time of writing, the 64bit version is a little slower than the 32bit one. As the tomboy-ng author has not paid a fee to Apple, you need  hold down the Ctrl button and click the tomboy-ng icon in Applications the first time you start it. After that, the normal double click is fine.

In v0.24 and later, to download Help Notes in another language, you need to install (using, eg, brew) wget.


### Other Operating Systems
tomboy-ng is built using FPC, Lazarus and KControls. As all three are known to work well on a number of other platforms, its  likely tomboy-ng could be made to as well. Please express your interest. Possible targets might include Rasperian, FreeBSD, Sparc .....

