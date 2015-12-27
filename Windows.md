Note: These instructions assume that you have followed the instructions [here](FromSource) to setup MATLAB, call `mex -setup` to set up a compatible compiler ( [Microsoft Visual Studio 2015 Community](http://visualstudio.com) on windows, and [make sure you install the VC++ component](https://msdn.microsoft.com/en-us/library/60k1461a.aspx) ), to add MATLAB to your system path, and to clone drake.

### Installing prerequisites

- Install [Java's JDK](http://www.oracle.com/technetwork/java/javase/downloads/) and add the executable directory, e.g. `C:\Program Files\Java\jdk1.7.0_51\bin` to your [system path](http://www.java.com/en/download/help/path.xml). 
- Install [CMake](http://www.cmake.org/cmake/resources/software.html) (binary version). Say yes when the CMake installer offers to add itself to your system path.
- Install GNU Win32 Apps (all have easy installers): [make](http://gnuwin32.sourceforge.net/packages/make.htm).  Be sure to add them to your system path -- for me they all installed into `C:\Program Files (x86)\GnuWin32\bin`) 
- Install [pkg-config-lite](http://sourceforge.net/projects/pkgconfiglite/files/) or another pkg-config win32 implementation of your choosing.  Be sure to add `[...]\pkg-config-lite-0.28-1\bin` to your path.
- If you have installed the 64-bit version of MATLAB then you must tell CMAKE to build drake as a 64-bit library.  Create a new system environment variable `CMAKE_FLAGS` and set it to, e.g. `-G "Visual Studio 14 2015 Win64"`.  
- Drake will locally build and install the remaining prerequisites.  Open up a shell (the standard `cmd` shell will definitely work) and run
```
cd drake-distro
make options    # select the externals you'd like (note some require licenses)
```
Make sure you let cmake (c)onfigure and (g)enerate before you exit the options gui.

---------

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.

NOTE: If your make appears to get stuck half-way through, it's likely the `git` is asking you for a password for a password-protected component.  This will not happen if you select only public, non-password externals or have your git credentials cached.  We're looking for the best solution here.

----------

To use bullet on windows, you need to install [patch](http://gnuwin32.sourceforge.net/packages/patch.htm).  If you're on Windows 7, you'll also need to follow the instructions here to run patch.exe:  http://math.nist.gov/oommf/software-patchsets/patch_on_Windows7.html

The following additional GnuWin32 tools are very useful.  (they used to be required, but now are not):
[wget](http://gnuwin32.sourceforge.net/packages/wget.htm), [bzip2](http://gnuwin32.sourceforge.net/packages/bzip2.htm), [sed](http://gnuwin32.sourceforge.net/packages/sed.htm), [grep](http://gnuwin32.sourceforge.net/packages/grep.htm), [tar](http://gnuwin32.sourceforge.net/packages/libarchive.htm), and [unzip](http://gnuwin32.sourceforge.net/packages/unzip.htm)



