We have provided some scripts to simplify the installation of prerequisites.  However, we do assume that you have already installed 
* XQuartz / X11
* XCode and the command line tools (`xcode-select --install`)

Then run the following

```
cd drake-distro
brew update
./install_prereqs.sh homebrew
```

You will see some warnings for packages that are already installed, and because not all PODs attempt to install prerequisites.  This is expected (and should get cleaned up eventually).

Finally, add the line

```
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/X11/lib/pkgconfig
```

to your <code>.bash_profile</code> or <code>.bashrc</code>.


When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.