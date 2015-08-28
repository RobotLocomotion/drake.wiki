Note: These instructions assume that you have followed the instructions [here](FromSource) to setup MATLAB, call `mex -setup` to set up a compatible compiler (I used the free [Microsoft Visual Studio Community](http://visualstudio.com), just [make sure you install the VC++ component](https://msdn.microsoft.com/en-us/library/60k1461a.aspx) ), to add MATLAB to your system path, and to clone drake.

### Installing prerequisites

- Install [Java's JDK](http://www.oracle.com/technetwork/java/javase/downloads/) and add the executable directory, e.g. `C:\Program Files\Java\jdk1.7.0_51\bin` to your [system path](http://www.java.com/en/download/help/path.xml). 
- Install [CMake](http://www.cmake.org/cmake/resources/software.html) (binary version). Note: [we recommend that you do not install the cygwin version of cmake](https://www.mail-archive.com/cmake@cmake.org/msg14286.html) if you are using the Windows SDK or Microsoft Visual Studio as your compiler.  Say yes when the CMake installer offers to add itself to your system path.
- Now run
```
cd drake-distro
make options # use the gui to choose which externals you want, then run generate before exiting
make download-all 
```

We have attempted to automate the installation of the remaining prerequisites for you, using the cygwin installer.  To use this, simply:
- download the [Cygwin installation executable](http://www.cygwin.com/install.html), and save it to a file named cygwin-setup.exe somewhere in your path (for instance `C:\cygwin64\usr\local\bin`)
- startup a new cygwin shell with administrator privileges (using a right-click on windows 8).  Then run
```
cd drake-distro
./install_prereqs.sh cygwin
```
to install pod-specific dependencies using the cygwin installer.

### Setting up your shell environment

- Edit (or create) a `~/.bashrc` file and add the following lines to the bottom:

```
if [ "$SSH_TTY" ]; then
  export PROCESSOR_ARCHITECTURE="AMD64"
fi

eval `~/drake-distro/drake/util/mex_cygwin_env.pl` 
```
Note: You should update the PROCESS_ARCHITECTURE for your system (you can find it by running `cmd.exe` and typing `echo %PROCESSOR_ARCHITECTURE%`).  This is a standard environment variable that is not passed through to SSH by default.

Note: If you are on a 64-bit machine (and you want to link w/ 64-bit), you should also add
```
export CMAKE_FLAGS='-G "Visual Studio 14 2015 Win64"'
```
with your compiler inserted as appropriate, to your `.bashrc` to tell `cmake` to use the 64-bit generator.  You might be forced to do this (or not) if your matlab libraries are 64-bit or 32-bit. 


---------

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.



--------

### Other handy notes: 

#### To compile Fortran pods (e.g. avl, xfoil, ...)
- I believe you need Visual Studio (not just Visual C++).  I installed Visual Studio 10 (full version, which requires the license, but Express will *probably* work)
- Installed Intel Parallel Studio XE Cluster (for ifort compiler, requires a license). 
- Note: would have loved to use gfortran, but my understanding is that it is fundamentally not compatible with the rest of the visual studio building tools.
- now that I have so many compilers installed on my machine, I had to add `export CMAKE_FLAGS='-G "Visual Studio 10 Win64"'` to my `~/.bashrc` to make sure it was running the correct generator.

#### To disable the debug question everytime matlab crashes running unit tests
From a DOS prompt
```
reg add "HKCU\Software\Microsoft\Windows\Windows Error Reporting\ExcludedApplications" /v "MATLAB.exe" /t REG_SZ /d 1 /f
reg add "HKCU\Software\Microsoft\Windows\Windows Error Reporting" /v "DontShowUI" /t REG_DWORD /d 1 /f
```



