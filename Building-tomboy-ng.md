# Building tomboy-ng

This page is about building tomboy-ng from source and contributing to its development. **Important** - You do not need to do any of this to just use tomboy-ng, a key feature is its absolute minimal requirements at install time.

Tomboy-ng is built on Linux, Windows or Mac using (see instructions below for installing) -
* Free Pascal Compiler - https://freepascal.org/ - version 3.0.4 or later.
* Lazarus - https://www.Lazarus-IDE.org/ - version 1.8.4 or perhaps later. Version 2 is in prerelease mode, it does not need the patch in tomboy-ng patches directory but 1.8.4 does if using a gnome 3 based linux distribution.
* KControls - https://bitbucket.org/tomkrysl/kcontrols - apply the patch in tomboy-ng's patches directory. Failure to apply will mess with copying and pasting formated text.

### Pascal ?
Pascal as a computer language is quite old, in the early days of the PC it went toe to toe with C and lost. But it still has quite a following and current estimates place it in the top twenty languages (source ?). Today, Object Pascal is a very functional object orientated language that drives Delphi and its cross platform open source rival, Lazarus.

Pascal is still widely used as a teaching language, its strong typing promotes good programming habits and allows the compiler to pick up many common errors. Lazarus provides an easy to use **cross platform IDE** where a programmer can drag components onto a form and then attach code to the component's events. Its very quick and easy.


**Build tomboy-ng using the IDE**
You are strongly encouraged to try building tomboy-ng for yourself. Linux users may be able to get appropriate packages through their distribution, just install Lazarus 1.8.4 or later. Other users will need to install manually from  https://sourceforge.net/projects/Lazarus/files/ choose your OS and then Lazarus 1.8.4, you will see debs, rpms, dmg files and windows kits for the compiler (FPC) and  the FPC-src, and finally the IDE, Lazarus. To learn more see Free Pascal and Lazarus websites. Both have very active forums and extensive wiki's.

Note on the **Mac**, installing FPC, FPC-src and Lazarus is a bit more involved, see Installing Lazarus on MacOS X unless you have done this before.

Next, get KControls.  https://bitbucket.org/tomkrysl/kcontrols download the zip file, unzip somewhere suitable and install in Lazarus. From within Lazarus, click _Package->OpenPackageFile(.lpk)_ and find the lpk file in your KControls download. Then click _Use->Install_ and allow Lazarus to rebuild itself. Don't worry, its pretty good at it. After it restarts, you should now have a KControls tab on the Lazarus Component Toolbar. 

### Build tomboy-ng source files
You will find the source for tomboy-ng at the Github repo https://github.com/tomboy-notes/tomboy-ng . Its probably easiest to down load a zip file, extract it to a suitable directory and work with that.

Note that there is some scripts that build tomboy-ng binaries for distribution (in [source]/tomboy-ng/package). They require a somewhat more complicated install of Lazarus on Linux with the necessary windows and Linux 32bit and 64 bit libraries and compilers. Not recommended for first timers! A much better approach is to work inside the Lazarus IDE, choose Lazarus Project->OpenProject and find the project file in the tomboy-ng source.

Find the "change Build Mode" icon, near top left, set it to Release and click the nearby green triangular 'run' icon, it will build (hopefully) and run. If it looks good, you can find the tomboy-ng binary in your [source]/tomboy-ng/tomboy-ng directory and use it as you wish. If you want to play, change mode to debugger and you can step through the code, maybe fix something, tell me about it !


## Build from the Command Line
These instructions are to install Lazarus, KControls and use them to build tomboy-ng from the command line on a Linux system (untested on Mac). This model avoids starting the Lazarus IDE and is perhaps suited to scripting with a bit of extra work. A number of assumptions are made here -

* That fpc 3.0.4 is already installed. Most distros do ship 3.0.4 at the moment, so using the distro's packaging tools makes that part easy and reliable.
* That subversion (and the svn command) is installed. Not needed if you have some other way to install Lazarus.
* We'll use Lazarus _fixes_2_0 branch_, a good choice in December 2018, you judge. You could substitute another suitable version of Lazarus or use your distro default one. Probably should be 1.8.4 or later.
* The version of kcontrols used is 326a6a8bd80d, later may, or may not be better. It comes from Bitbucket and Bitbucket does not seem seem to enable downloading a zip file without knowing the "326a6a8bd80d" bit so it does look a little messy.
* The intention of these instructions is to demonstrate the general idea rather than specifically how to do it. 



```
mkdir mk_tb-ng
cd mk_tb-ng
svn checkout https://svn.freepascal.org/svn/lazarus/branches/fixes_2_0
wget https://bitbucket.org/tomkrysl/kcontrols/get/326a6a8bd80d.zip
unzip 326a6a8bd80d.zip
wget https://github.com/tomboy-notes/tomboy-ng/archive/master.zip
unzip master.zip
cd fixes_2_0; make; cd ..
fixes_2_0/lazbuild --verbose --add-package="tomkrysl-kcontrols-326a6a8bd80d/packages/kcontrols/kcontrolslaz.lpk"
fixes_2_0/lazbuild --verbose --build-mode=Release  tomboy-ng-master/tomboy-ng/Tomboy_NG.lpi
ls -la tomboy-ng-master/tomboy-ng/tomboy-ng
```

Note that using the versions of Lazarus and kcontrols mentioned above avoids any need to apply the patches provided in the tomboy-ng's patches directory. 
