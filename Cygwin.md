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

- Edit (or create) a `~/.bashrc` file and add the following lines to the bottom:

```
if [ "$SSH_TTY" ]; then
  export PROCESSOR_ARCHITECTURE="AMD64"
fi

eval `~/drake-distro/drake/util/mex_cygwin_env.pl` 
```
Note: You should update the PROCESS_ARCHITECTURE for your system (you can find it by running `cmd.exe` and typing `echo %PROCESSOR_ARCHITECTURE%`).  This is a standard environment variable that is not passed through to SSH by default.

--------

### Building LCM (not required for drake-distro "minimal")

- NOT ACTUALLY REQUIRED: Install [Visual Studio Express](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs) - Windows Desktop edition (or can I get away with Windows edition?). 
- Install [MSBuild](http://www.microsoft.com/en-us/download/details.aspx?id=40760).

The LCM build still requires one step of manual intervention.  First, do
```
cd drake-distro/lcm
make
```
This will (likely) fail at the lcm-java saying that it can't find the executable.  Manually edit the file `drake-distro/lcm/lcm-1.0.0/lcm-java/Makefile`.  Find the definitions for the variables JAR and JAVAC, and put quotes around the string (e.g. `JAR = "/c/cygdrive/Program Files/jdk1.8.0/bin/jar"`).  Then `make clean` and `make`.

---------

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.