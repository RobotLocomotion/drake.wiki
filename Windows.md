Note: These instructions assume that you have followed the instructions [here](FromSource) to setup MATLAB, call `mex -setup` to set up a compatible compiler (I used the free [Microsoft Visual Studio Community](http://visualstudio.com), just [make sure you install the VC++ component](https://msdn.microsoft.com/en-us/library/60k1461a.aspx) ), to add MATLAB to your system path, and to clone drake.

### Installing prerequisites

- Install [Java's JDK](http://www.oracle.com/technetwork/java/javase/downloads/) and add the executable directory, e.g. `C:\Program Files\Java\jdk1.7.0_51\bin` to your [system path](http://www.java.com/en/download/help/path.xml). 
- Install [CMake](http://www.cmake.org/cmake/resources/software.html) (binary version). Say yes when the CMake installer offers to add itself to your system path.
- Install GNU Win32 Apps (all have easy installers): [make](http://gnuwin32.sourceforge.net/packages/make.htm), [wget](http://gnuwin32.sourceforge.net/packages/wget.htm), [bzip2](http://gnuwin32.sourceforge.net/packages/bzip2.htm), [sed](http://gnuwin32.sourceforge.net/packages/sed.htm), [grep](http://gnuwin32.sourceforge.net/packages/grep.htm), [tar](http://gnuwin32.sourceforge.net/packages/libarchive.htm), [unzip](http://gnuwin32.sourceforge.net/packages/unzip.htm).  Be sure to add them to your system path -- for me they all installed into `C:\Program Files (x86)\GnuWin32\bin`) 
- Install [pkg-config-lite](http://sourceforge.net/projects/pkgconfiglite/files/) or another pkg-config win32 implementation of your choosing.  Be sure to add `[...]\pkg-config-lite-0.28-1\bin` to your path.
- Drake will locally build and install the remaining prerequisites.  Open up a shell (the mingw bash shell installed with git is a favorite) and run
```
cd drake-distro
make options    # select the externals you'd like (note some require licenses)
```
Make sure you let cmake (c)onfigure and (g)enerate before you exit the options gui.


### Setting up your shell environment

Note: If you are on a 64-bit machine (and you want to link w/ 64-bit), you should also set the environment variable
```
SET CMAKE_FLAGS='-G "Visual Studio 12 2013 Win64"'
```
with your compiler inserted as appropriate, to tell `cmake` to use the 64-bit generator.  You might be forced to do this (or not) if your matlab libraries are 64-bit or 32-bit.  Note that you might have to restart the shell for your changes to environment variables to take effect.

---------

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.

NOTE: If your make appears to get stuck half-way through, it's likely the `git` is asking you for a password for a password-protected component.  This will not happen if you select only public, non-password externals or have your git credentials cached.  We're looking for the best solution here.

