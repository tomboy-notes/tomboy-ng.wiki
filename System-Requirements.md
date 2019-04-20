# tomboy-ng System Requirements

tomboy-ng is tested on the following platforms at each release. If your experiences differ, please let us know ! The normal way to use  tomboy-ng  is the System Tray Icon, its how you interact with tomboy-ng running in the background. Those platforms that have problems, do so with the System Tray Icon !

### Linux
**Ubuntu** - generally, all flavours and all releases should work fine. Tested against 16.04 Ubuntu, 16.04 Ubuntu Mate, 18.04 Ubuntu, 18.04 Ubuntu Mate, 18.04 XUbuntu, 19.04 Ubuntu and 19.04 Ubuntu Mate. Just download the appropriate DEB file and install using gdebi (not, I emphasis, the Software Centre, install gdebi if you don't already have it!)

**Mageia** - Mate, XFCE work fine. Mageia with Enlightenment apparently has an issue with showing the correct icon on System Tray.  KDE - Plasma requires a right click on the System Tray Icon.

**Debian** with XFCE is fine. V9.8 with Gnome requires an extra library and the Icon appears in a somewhat strange place. See "Difficult Systems" below.

**Fedora** (28, 29) can be used with tomboy-ng but not easily. See "Difficult Systems" below.

### Windows.
As of v0.22 of tomboy-ng, there is one installer that installs either the 64 or 32bit version. It has been tested on a 32bit Vista and a 64bit Windows 10 Pro and should work on anything between. Note the green tomboy-ng System Tray Icon is sometimes hidden along with some others (to avoid clutter ?). Click the ^ icon to see them all.

### Mac
tomboy-ng is only tested on a Sierra Mac and is available in both a 32bit and 64bit install. At the time of writing, the 64bit version does not print and is a little slower than the 32bit one. In a future release of the Mac OS, Apple won't support 32bit but right now, its fine. As the tomboy-ng author has not paid a fee to Apple, you need  hold down the Ctrl button and click the tomboy-ng icon in Applications the first time you start it. After that, the normal double click is fine.

### Other Operating Systems
tomboy-ng is built using FPC, Lazarus and KControls. As all three are know to work well on a number of other platforms, its  likely tomboy-ng could be made to as well. Please express your interest. Possible targets might include Rasperian, FreeBSD, Sparc .....

## Difficult Systems
As mentioned above, some Linux systems have issues with Tomboy user's preferred way to interact with their app. Some recent Gnome based systems in particular. There are some ways around this problem.

**Debian** (9.8 Gnome) - requires an extra library be installed, its not specified as a dependency in the installers because  not all systems that use .DEBs require it and most that do already have it.


```
apt install libappindicator3<enter>

```


The icon will now appear but only when you hover the mouse pointer down near the lower left edge of the screen. (Sorry, please don't blame me !)

**Fedora (28 and 29)** - a somewhat harder problem. You really have three possible approaches -
* When Fedora first started to frown on System Tray Icons, several people produced Gnome Extensions with names like "TopIcons" to solve the problem. But with Fedora 29 even that is not enough. Your tomboy-ng menu will appear but not where you expect it to, most disconcerting ! To get things to behave as you have every right to expect, you need to disable Wayland shifting back to X11. See below for details of how to do both of these steps. Tests indicate they do no harm. 
* An alternative approach is abandon the System Tray altogether and just leave either the tomboy-ng mini splash screen or the search form visible, both have copies of the tomboy-ng menu. I suggest that you start tomboy-ng with the -g option to prevent accidental closing of the splash screen if you go this way.
* Thirdly, install Ubuntu :-)
**Hint :** When experimenting with tomboy-ng on a system like Fedora, start tomboy-ng from the command line so you can Ctrl-C it if you  find yourself unable to interact.

### The Top Icon Gnome Extension.

To install a Gnome Extension, first you must must add a Extension to your browser, I use Firefox, I know this also works with Chrome and I expect other major browsers. It all appears a bit clumsy but does work. You don't need an account.

* Determine your version of Gnome, you will need it later. From a terminal, type `cat /usr/share/gnome/gnome-version.xml` You need the value of "platform" - ie "3" and "minor" - ie "30". In my case, its version 3.30
* Browse to `https://extensions.gnome.org/` Note the purple/mauve box near the top, it tells you to "Click here to install browser extension", do so and Allow it to install. Restart your browser.
* Now browse again to https://extensions.gnome.org/ and search for Tray Icons. In my case, its first on the list. Click its link and then click the On/Off switch, upper right, to On.

Some people report that they then need to restart but for me, restarting tomboy-ng after installing worked fine.

### Disable Wayland

Wayland is, effectively, a new replacement for X11. If you disable Wayland your system falls back to X11 and it all works as expected. To disable Wayland, edit (as root) the /etc/gdm/custom.conf file, remove the '#' in front of the line that says "#WaylandEnable=false", reboot. Maybe this is only necessary until either Wayland or the (various) TopIcon people sort themselves out ?

Note, for a usable System Tray Icon, Fedora needs both the TopIcon Extension AND the disable Wayland hack !





