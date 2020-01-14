# tomboy-ng System Requirements

<sub>This is a tomboy-ng doc for the Github Wiki. Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>

tomboy-ng is tested on **Linux, Mac and Windows**  platforms at each release. If your experiences differ, please let us know ! 

### Linux
 Should work on all Linux systems but Linux systems  vary.  And we now have tomboy-ng for Linux built with two different widget sets, GTK2 or Qt5.  Generally, always better to download the appropriate file and install using the text based command, rpm or apt. RPM based systems, should be installed with the rpm command, not yum or dnf. Deb systems should use apt (or gdebi), but not apt-get. Many systems want you to use their GUI installer, typically called "Software", we have had issues with these apps not resolving dependencies.  

Please read further down for notes relating to your specific Linux distribution/desktop.


**The Gnome 3 Workaround**
Only applicable to some specific distrobutions. As of V0.25 the Gnome 3 based systems can now work without installing any extra software but you work in a slightly different way.  Instead of the System Tray Icon (that Gnome 3 hates) you add tomboy-ng to your 'favourites' so an icon remains on the dock.  Clicking that icon will either start tomboy-ng or, if its running but hiding, will popup its Search Form. To add the icon to your dock, start tomboy-ng, then, if necessary, display the dock, right click the green tomboy-ng icon and choose "add to favourites".

Use the GTK2 version of tomboy-ng because wayland (Gnome's default desktop manager) does not get along with Qt5 apps.

Note - I no longer recommend you install (eg) TopIcons and LibAppIndicator3 on awkward Gnome systems, instead, V0.25 of tomboy-ng can use an icon on your dock, see below. This is a big step forward !


**Fedora**
Fedora using the default Gnome 3 desktop requires the Gnome 3 workaround mentioned above, use the GTK variety of tomboy-ng. Other flavours of Fedora all seem happy to display the System Tray Icon, I suggest using the Qt5 variety as its a smaller install. Tested against Plasma, Cinnamon, XFce.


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

**Mageia** - Mate, XFCE and KDE (ie Plasma) work fine. Mageia Gnome needs Gnome 3 Workaround as mentioned above.  Mageia with Enlightenment works better with Qt5 (requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it.)  Sadly, Enlightenment  in the GTK variety still has a problem, instead of tomboy-ng's icon, you see a white triangular warning icon. But it works. 
 

```
su -c "rpm -e tomboy-ng"
su -c "rpm -Uv tomboy-ng_0.25-2.amd64.rpm"

```


**openSuse**
Leap is best used with the default GTK version, its QT5 libraries apparently have issues. Tumbleweed on the other hand is probably better using the QT5 version. 

**Linux non package install**
MXLinux may fit into this category.
Linux users who cannot use either the rpm or deb packages can use just a .tgz file. They contain just the binary and a few ancillary files.  You can (and must) put the binary (tomboy-ng) somewhere suitable where you can find it to start manually. There is a very early developmental and limited script that will do a basic install but it may not work for your system. It does **not** need root access. If you need help setting up icons and desktop files, please ask on github or the tomboy-ng mailing list.

### Windows.
As of v0.22 of tomboy-ng, there is one installer that installs either the 64 or 32bit version. It has been tested on a 32bit Vista and a 64bit Windows 10 Pro and should work on anything between. Note the green tomboy-ng System Tray Icon is sometimes hidden along with some others (to avoid clutter ?). Click the ^ icon to see them all.

In v0.24 and later, to download Help Notes in another language, you need Powershell, that means Windows 8 or 10.

### Mac
tomboy-ng is only tested on a Sierra Mac and is available in both a 32bit and 64bit install. At the time of writing, the 64bit version is a little slower than the 32bit one. As the tomboy-ng author has not paid a fee to Apple, you need  hold down the Ctrl button and click the tomboy-ng icon in Applications the first time you start it. After that, the normal double click is fine.

In v0.24 and later, to download Help Notes in another language, you need to install (using, eg, brew) wget.

### Spelling
Spelling was a new feature in v0.14. A major design goal of tomboy-ng is to keep things small so the spelling capabilities are, as much as possible provided by libraries and dictionaries already likely to be on your computer. But you might need to help tomboy-ng a little in finding them. "Out of the box" spelling is not configured and won't work. You need to go the the config page, select the "spell" tab and, firstly, see if tomboy can find what it needs. If so, save and all is good. If not, you need to be come involved ! Keep reading....

On all three platforms, you will require both the hunspell library and suitable dictionary files to use this feature. For Linux I have assumed you already have both, properly installed and ready to share. If not, please use you system's package manager, search for hunspell.

Mac users will also probably have the library installed (if not, use Homebrew to install 'hunspell') but might need to find the dictionaries already installed for other applications. Or download new ones from a source like http://wordlist.aspell.net/ . Put downloaded libraries in ~/Library/Spelling/ or /Library/Spelling/

Windows, sigh. Windows does not share well so I have provided a bundled hunspell library for the more popular 64bit downloads. Again, you probably already have dictionaries available bundled with another application, if not, they can be obtained freely online. Window's users, if you download a library and/or dictionaries, put them in the same directory as the tomboy-ng executable, tomboy-ng will look there first. 

### Other Operating Systems
tomboy-ng is built using FPC, Lazarus and KControls. As all three are known to work well on a number of other platforms, its  likely tomboy-ng could be made to as well. Please express your interest. Possible targets might include Rasperian, FreeBSD, Sparc .....


