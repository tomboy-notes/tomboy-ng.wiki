
<sub>Don't edit this wiki page, its generated from a note in tomboy-ng's doc dir.</sub>

This page is about building tomboy-ng from source and contributing to its development. **Important** - **You do not need to do any of this** to just use tomboy-ng, a key feature is its absolute minimal requirements at install time.

Tomboy-ng is built on Linux, Windows or Mac using (see instructions below for installing) -
* Free Pascal Compiler - https://freepascal.org/ - version 3.0.4 or later.
* Lazarus - https://www.lazarus-ide.org/ - version 2.0.0  (or 1.8.4 is really not recommended, it will require some patches).
* kcontrols - https://bitbucket.org/tomkrysl/kcontrols - apply the patch in tomboy-ng's patches directory. Failure to apply will mess with copying and pasting formatted text.
* At present, Linux users should apply the patch, use_AppInd_3, from patches dir to fix an upstream issue where LCL prefers to use libappindicator1 over libappindicator3 is both are available. This affect newer OSs that have been upgraded. Using Lazarus Fixes_2 removes this need.

### Pascal ?
Pascal as a computer language is quite old, in the early days of the PC it went toe to toe with C and lost. But it still has quite a following and current estimates place it in the top twenty languages (source ?). Today, Object Pascal is a very functional object orientated language that drives Delphi and its cross platform open source rival, Lazarus.

Pascal is still widely used as a teaching language, its strong typing promotes good programming habits and allows the compiler to pick up many common errors. Lazarus provides an easy to use **cross platform IDE** where a programmer can drag components onto a form and then attach code to the component's events. Its very quick and easy.


## Build tomboy-ng using the IDE
You are strongly encouraged to try building tomboy-ng for yourself. While Linux users may be able to get appropriate packages through their distribution, all users are advised to use Lazarus 2.0.4 or later (users of earlier releases need to look in patched directory). Downloading packages from https://sourceforge.net/projects/Lazarus/files/ , choose your OS and then Lazarus 2.0, you will see debs, rpms, dmg files and windows kits for the compiler (FPC) and  the FPC-src, and finally the IDE, Lazarus. To learn more see Free Pascal and Lazarus websites. Both have very active forums and extensive wiki's.

Start Lazarus up, see that it runs through a check list of the things it needs, start the IDE. Lazarus opens a default, minimal project. Click Package->OnLinePackageManager, select kcontrols and Install ("from repositary").

Lazarus will want to rebuild itself and restart, say yes, please do!  You can now load the tomboy-ng project.  Close any existing project, click open project and browse for the tomboy-ng project file, it has an extension of .lpi

Its also possible, and sometimes a good idea to build Lazarus from source. See the Lazarus wiki for more information.

### Building Releases
This section intended for production releases, not DIY. The author has a Linux box that has FPC 3.0.4 setup to build 32 and 64bit Linux and Windows binaries. In the 'package' directory, there is a script that does so. That some script makes a 32bit and 64bit deb files and a directory containing windows binaries along with necessary files to make a Windows installer. Another script, that must be run as root (??) will make RPMs (using the debs as input) that are suitable for RedHat systems.

Take the Windows Win_Pre{$ver} directory to a windows machine that has the Installer Maker (ISS) and double click the .iss file to make the Windows installers.

The Mac kits are made on a Sierra Mac, again using a script.

 
