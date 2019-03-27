# Tomboy-ng and Gnome3

**This page applies to Linux only and only to Linux 'flavours' based on Gnome 3.** 

With recent Gnome 3, some systems have been unable to display  the System Tray icons that are an essential part of tomboy-ng and many other applications. Its not clear why this is the case but many attempts have been made to restore this functionality. This is the approach I recommend.

**Debian,** **Ubuntu** and **Mageia** systems using **Mate,  XFCE, KDE** (or **Plasma**) work fine out of the box.  Gnome based **Ubuntu 16.04, 18.04 and Mageia 6** are also OK.   If you use any of these, stop reading now!

(Mageia6 Plasma needs you to click the System Tray Icon with the right mouse button)

**Debian 9.8 Gnome** have libappindicator3 available to install. As root, type 

```
apt install libappindicator3<enter>  

```

Now, you can see a system tray by moving the mouse cursor over near lower left edge of screen. (What were they thinking ?).   If you hate that model as much as I do, try installing the Tray Icon extension mentioned below. You will be offered the versions to suit only Gnome 3.28 and 3.30. But I found the 3.28 versions worked fine with Debian 9.8 and its Gnome 3.22 in my tests. Please report your experiences.

**Fedora29** uses Gnome 3.30 and that definitely requires one of the Top Icons Gnome Extension. However, when clicked, the menu pops up in the wrong place. Disabling Wayland seems to solve the problem, see below.

### The Top Icon Gnome Extension.
To install a Gnome Extension, first you must must add a Extension to your browser, I use Firefox, I know this also works with Chrome and I expect other major browsers. It appears a bit clumsy but works. You don't need an account.

* 1. Determine your version of Gnome, you will need it later. From a terminal, type cat /usr/share/gnome/gnome-version.xml  You need the value of "platform" - ie "3" and "minor" - ie "30". In my case, its version 3.30
* 2. Browse to https://extensions.gnome.org/  Note the purple/mauve box near the top, it tells you to "Click here to install browser extension", do so and Allow it to install. Restart your browser.
* 3. Now browse again to  https://extensions.gnome.org/  and search for Tray Icons.  In my case, its first on the list. Click its link and then click the On/Off switch, upper right, to On.

Some people report that they then need to restart but for me, restarting tomboy-ng after installing  worked fine.

### Disable Wayland
Wayland is, effectivly, a new replacement for X11.  If you disable Wayland your system falls back to X11 and it all works as expected. To disable Wayland, edit (as root) the `/etc/gdm/custom.conf file`, remove the '#' in frount of the line that says "`#WaylandEnable=false`", reboot.   Maybe this is only necessary until either Wayland or the (various) TopIcon people sort themselves out ?








