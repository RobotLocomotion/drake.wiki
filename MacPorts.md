We have provided some scripts to simplify the installation of prerequisites.  However, we do assume that you have already installed 
* XQuartz / X11
* XCode and the command line tools (`xcode-select --install`)

The installation instructions will have you calling macports to install prerequisites.  Take a minute to run:
```
sudo port selfupdate
```

Finally, add the line
```
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/X11/lib/pkgconfig
```
to your `.bash_profile` or `.bashrc`.

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.