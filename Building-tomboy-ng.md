Building-tomboy-ng
===========



<sub>Don't edit this wiki page, its generated from a note in tomboy-ng's doc dir.</sub>



This page is about building tomboy-ng from source and contributing to its development. **Important** - **You do not need to do any of this** to just use tomboy-ng, a key feature is its absolute minimal requirements at install time.



Tomboy-ng is built on Linux, Windows or Mac using  -

   * Free Pascal Compiler - https://freepascal.org/ - version 3.2.2 or later.

   * Lazarus - https://www.lazarus-ide.org/ - version 4.8 (main or trunk for GTK3 in September 2026)  (earlier versions may have some specific bugs, can be patched but .... Lazarus Fixes or trunk don't need patches either.)

   * kcontrols, note that Lazarus offers a version of KControls in Online Package Manager but that is lacking some feature that TK added for us. So, use the main from https://github.com/kryslt/KControls. We only need kmemo but it comes as a single, large package.



**Pascal ?**
--------
Pascal as a computer language is quite old, in the early days of the PC it went toe to toe with C and lost. But it still has quite a following and current estimates place it in the top twenty languages. Today, Object Pascal is a very functional object orientated language that drives Delphi and its cross platform open source rival, Lazarus.



Pascal is still widely used as a teaching language, its strong typing promotes good programming habits and allows the compiler to pick up many common errors. Lazarus provides the easy to use **cross platform IDE** where a programmer can drag components onto a form and then attach code to the component's events. Its very quick and easy.





**Build tomboy-ng using the IDE**
========
You are strongly encouraged to try building tomboy-ng for yourself. While Linux users may be able to get appropriate packages through their distribution, all users are advised to use current versions. Please see https://wiki.freepascal.org/Installing\_Lazarus



Start Lazarus up, it runs through a check list of the things it needs, start the IDE. Lazarus opens a default, minimal project. Click Package->OnLinePackageManager, select kcontrols and Install ("from repositary"). Lazarus will want to rebuild itself and restart, say yes, please do!



You can now load the tomboy-ng project.  Close any existing project, click open project and browse for the tomboy-ng project file, it has an extension of .lpi . Once loaded, set the build mode (third button from the left, lower row), its likely the default will not suit your OS, hardware or available compiler.



Its also possible, and sometimes a good idea to build Lazarus from source. See the Lazarus wiki for more information.



**Building Deb SRC Packages**
--------


Linux Deb Packages come in two varieties, Binary only and Source.  A Source package is a bundle that can be used to build a binary package, possibly on other systems.  A Source package is required by Ubuntu in its PPA model or to submit to the Debian repositories.



The tomboy-ng 'kit' includes tools to make a debian source package, and the same tools may be useful for someone who just needs to build a Linux binary.



tomboy-ng will build using FPC3.2.2 (3.2.4rc2 advised) and Lazarus 4.0 (4.8 advised). See the prepare.md file in the tomboy-ng kit for details.



**Building Releases**
--------
This section intended for production releases, not DIY. The author has a Linux VB that has FPC 3.2.4 cross compilers to build x86, x86\_64,ARM (32 and 64bit) Linux and Windows binaries. In the 'package' directory, there is a script that does so. That  script makes a 32bit and 64bit deb files and a directory containing windows binaries along with necessary files to make a Windows installer.



 Setting up such a cross compiler box is not simple but the tools I use are at https://github.com/davidbannon/FPC\_Laz\_Install.



Take the **Windows** Win\_Pre{$ver} directory to a windows machine that has the Installer Maker (ISS) and double click the .iss file to make the Windows installers.



The **Mac** kits are made on a Sierra Mac, again using a script. Requires similar setup to above. My Mac is Intel based but has a arm64 FPC compiler so we make a multiplatform installer.



**Packman** kits built on my 21.2-X VM, using the script in scripts dir.






