This is a draft that is coming online.  See [[https://github.com/RobotLocomotion/drake/issues/42]].
I have currently only tested it with the `minimal` and `lcm` distributions.

Note: These instructions assume that you have followed the instructions [here](FromSource) to setup MATLAB, call `mex -setup` to set up a compatible compiler (I used the Windows SDK), to add MATLAB to your system path, and to clone drake.

### Installing prerequisites

- Install [Java's JDK](http://www.oracle.com/technetwork/java/javase/downloads/) and add the executable directory, e.g. `C:\Program Files\Java\jdk1.7.0_51\bin` to your [system path](http://www.java.com/en/download/help/path.xml). 
- Install [CMake](http://www.cmake.org/cmake/resources/software.html). Note: [we recommend that you do not install the cygwin version of cmake](https://www.mail-archive.com/cmake@cmake.org/msg14286.html) if you are using the Windows SDK or Microsoft Visual Studio as your compiler.  Say yes when the CMake installer offers to add itself to your system path.

We have attempted to automate the installation of the remaining prerequisites for you, using the cygwin installer.  To use this, simply:
- download the [Cygwin installation executable](http://www.cygwin.com/install.html), and save it to a file named cygwin-setup.exe somewhere in your path (for instance `C:\cygwin64\usr\local\bin`)
- startup a new cygwin shell with administrator privileges (using a right-click on windows 8).  
- run `cygwin-setup -q -P make` to install gnu make
- do `cd drake-distro`, then run `make install_prereqs_cygwin` to install pod-specific dependencies using the cygwin installer.

### Setting up your shell environment

- Here we assume that you are starting your cygwin shells by calling, e.g. `c:\cygwin64\cygwin.bat` (not by starting mintty.exe directly).  You may have a desktop icon for `mintty.exe`, which you should redirect back to `cygwin.bat`. 
- Manually edit your cygwin.bat (`c:\cygwin64\cygwin.bat` on win64) to mimic the following:

```
@echo off

C:
chdir C:\cygwin64\bin
call "C:\Users\Russ Tedrake\AppData\Roaming\MathWorks\MATLAB\R2013b\mexopts.bat" > NUL:

start mintty.exe c:\cygwin64\bin\bash --login -i
```
Note: You can find the path to your `mexopts.bat` file by running `mex.bat -v` at the cygwin command line.

TODO: MATLAB changed their mex interface considerably with R2014a.  It appears there is no longer a mexopts.bat.  Will have to update these instructions for these newer versions.

--------

### Building LCM (not required for drake-distro "minimal")

The LCM build still requires one step of manual intervention.  First, do
```
cd drake-distro/lcm
make
```
This will (likely) fail at the lcm-java saying that it can't find the executable.  Manually edit the file `drake-distro/lcm/lcm-1.0.0/lcm-java/Makefile`.  Find the definitions for the variables JAR and JAVAC, and put quotes around the string (e.g. `JAR = "/c/cygdrive/Program Files/jdk1.8.0/bin/jar"`).  Then `make clean` and `make`.

---------

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.