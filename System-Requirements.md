# tomboy-ng System Requirements

<sub>This is a tomboy-ng doc for the Github Wiki. Its generated from a note in the tomboy-ng doc dir, don't edit the wiki directly.</sub>

tomboy-ng is tested on **Linux, Mac and Windows**  platforms at each release. If your experiences differ, please let us know ! 

### Linux
 Should work on all Linux systems but some systems using Gnome as the desktop require additional steps to see the System Tray Icon. As a general rule, I suggest you download the appropriate file to a local disk, and then either double click it or tackle it at the command line. Downloading directly into a applications like "Software Installer" is risky as you don't see any error or warning messages, it may fail silently.

**Ubuntu** - generally, all  work fine. Tested against 16.04 Ubuntu Gnome, 16.04 Ubuntu Mate, 18.04 Ubuntu, 18.04 Ubuntu Mate, 18.04 XUbuntu, 19.04 Ubuntu Gnome and 19.04 Ubuntu Mate. Just download the appropriate DEB file and install using gdebi (not, I emphasis, the Software Centre, you should install gdebi if you don't already have it!)

**Debian** with XFCE is fine. v9.8, 9.9 and v10.1 with Gnome see Linux Gnome Systems below. Note 9.8 and 9.9 show the tomboy-ng icon on a silly sliding tray lower left.

**Linux Mint** 19.2 Cinnamon.

RPM based systems, should be installed with the rpm command, not yum or dnf. Depending on your system -

```
su -c "rpm -Uv tomboy-ng_0.24-2.amd64.rpm"

```

or

```
sudo rpm -Uv tomboy-ng_0.24-2.amd64.rpm

```


**Mageia** - Mate, XFCE and KDE work fine. Mageia Gnome has problems displaying the System Tray Icon, see Linux Gnome Systems below. Mageia with Enlightenment works but requires you to activate the System Tray, Settings->Modules and then scroll down until you find "System Tray" and enable it. Now, you need to assign the System Tray to a Shelf, open the appropriate Shelf, click Add, find the System Tray and choose it. Sadly, Enlightenment still has a problem, instead of tomboy-ng's painfully cheery bright green icon, you see a white triangular warning icon. But it works.  

**Fedora** (28, 29, 30) works fine with Plasma, XFce, LXQt but the default Gnome has the "Gnome Issue", see Linux Gnome Systems below.

**OpenSUSE** (Leap, 15) again, great with all desktops except Gnome,  see Linux Gnome Systems below.

### Windows.
As of v0.22 of tomboy-ng, there is one installer that installs either the 64 or 32bit version. It has been tested on a 32bit Vista and a 64bit Windows 10 Pro and should work on anything between. Note the green tomboy-ng System Tray Icon is sometimes hidden along with some others (to avoid clutter ?). Click the ^ icon to see them all.

In v0.24, to download Help Notes in another language, you need Powershell, that means Windows 8 or 10.

### Mac
tomboy-ng is only tested on a Sierra Mac and is available in both a 32bit and 64bit install. At the time of writing, the 64bit version is a little slower than the 32bit one. As the tomboy-ng author has not paid a fee to Apple, you need  hold down the Ctrl button and click the tomboy-ng icon in Applications the first time you start it. After that, the normal double click is fine.

In v0.24, to download Help Notes in another language, you need to install (using, eg, brew) wget.


### Other Operating Systems
tomboy-ng is built using FPC, Lazarus and KControls. As all three are known to work well on a number of other platforms, its  likely tomboy-ng could be made to as well. Please express your interest. Possible targets might include Rasperian, FreeBSD, Sparc .....

## Linux Gnome Systems

**Hint :** When experimenting with tomboy-ng on a system with this problem, tomboy-ng from the command line so you can Ctrl-C it if you  find yourself unable to interact.

As mentioned above, some Gnome based Linux systems have issues with Tomboy user's preferred way to interact with their app.  There are some ways around this problem. Maybe you can cope without the System Tray, leave the little splash screen there and try to ignore it when you are not using it. OK ?  No, I did not think so, lets fix it !

Early Debian needed just LibAppIndicator3 installed but all the rest need both LibAppIndicator3 and TopIconsPlus (or similar). Neither are hard but its tedious.

**LibAppIndicator3** can be installed using your distros normal package manager. Sadly, distro maintainers use different names for this library, here are the ones I know about -
* libappindicator3 - Slackware, NetBSD)
* libappindicator3-1 - openSUSE and Debian [-based]
* libappindicator-gtk3 - Arch, ALT, CentOS and Fedora, RedHat
* libappindicator3_1 - all Mandrake/Mandriva derivatives -- Mageia,  OpenMandriva, PCLinuxOS, Rosa


**The TopIcon Gnome Extension.** To install any Gnome Extension, first you must must add a Extension to your browser, I use Firefox, I believe this also works with Chrome and I expect other major browsers. It all appears a bit clumsy but does work. You don't need an account on the Gnome Extensions page.

* Browse to `https://extensions.gnome.org/` Note the purple/mauve box near the top, it tells you to "Click here to install browser extension", do so and Allow it to install. Restart your browser.
* Now browse again to https://extensions.gnome.org/ and search for TrayIcons-plus. In my case, its first on the list. Click its link and then click the On/Off switch, upper right, to On.

Some people report that they then need to restart but for me, restarting tomboy-ng after installing worked fine.

**If you don't want to install the browser extension** there is an alternative, possibly easier approach -
As root -

```
dnf install make libappindicator-gtk3 gnome-tweak-tool <enter>

```

// note : on openSUSE, its libappindicator3-1

As yourself -

```
git clone https://github.com/phocean/TopIcons-plus.git <enter>
cd TopIcons-plus <enter>
make install<enter>

```


Logout and back in again.

```
gnome-tweaks <enter>

```

click Extensions, turn TopIcons-plus ON
click close

