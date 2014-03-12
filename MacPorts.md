We have provided some scripts to simplify the installation of prerequisites.  However, we do assume that you have already installed 
* XQuartz / X11
* XCode and the command line tools

Then run the following

```
cd drake-distro
sudo port selfupdate
sudo make install_prereqs_macports
```

You will see some warnings for packages that are already installed, and because not all PODs attempt to install prerequisites.  This is expected (and should get cleaned up eventually).


When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.