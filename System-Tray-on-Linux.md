The normal way that  a user interacts with tomboy-ng is via a small yellow icon that appears on the System Tray, sometimes called the notification area. However, not all Linux Desktop Environments are able to display System Tray Icons, and some that can may not do so by default. 

![TrayIcon](https://github.com/tomboy-notes/tomboy-ng/blob/master/doc/gallery/TrayIcon.png)


If you can see a **small, yellow icon**, possibly upper right of your screen, you don't have a problem, well done in choosing a user focused Desktop. If you cannot see it, you are probably using a Desktop that may not display the System Tray, possibly a Gnome Desktop.  Firstly, see if your particular Desktop just needs to configured to display a SysTray, failing that,  read on. 


Here I mention Fedora and Debian, same comments apply to derivative distributions. Ubuntu is not a problem.



Firstly, both Fedora Gnome and Debian Gnome **can** display the SysTray Icon, they just need the Gnome plugin, gnome-shell-extension-appindicator, installed and enabled and in the case of GTK2 version, the appropriate libappindicator library (either libappindicator3-1 or libayatana-appindicator3-1 will work but versions of tomboy-ng earlier than 0.32g won't know to look for the libayatana one).

Occasionally, we see desktops other than Gnome have SysTray problems, almost always resolved by adding in something typically called "Notification Area" to one of your panels.


**Debian**
--------
Debian Bullseye is currently in testing and will shortly become the release version. Bullseye with **Gnome** has a  problem, firstly, you need to manually install gnome-shell-extension-appindicator, log out and back in again.   When you next startup tomboy-ng, it will ask if you want the plugin enabled, answer yes.  Note, you can enable and disable the plugin with the gnome-extensions command.



Secondly, GTK2 versions of tomboy-ng earlier than 0.32g cannot find a necessary library, sadly, early in 2021 Debian replaced libappindicator3-1 with libayatana-appindicator3-1. So please consider upgrading tomboy-ng. https://github.com/tomboy-notes/tomboy-ng



Debian Bullseye with other desktops (Mate, XFCe etc) all work well but you might need to add a plugin to the Desktop panel such as "Notification Area", right click the panel and choose "Add to Panel". Most distributions install that plugin by default but recent Bullseye release candidates seem to miss it.

 

**Fedora Gnome**
--------
Install gnome-shell-extension-appindicator (that will also install libappindicator-gtk3), log out and back in, start tomboy-ng and answer 'yes' when asked about enabling the plugin. 


**OpenSuse**
--------
TBD

