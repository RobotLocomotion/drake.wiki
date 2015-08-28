We have provided some scripts to simplify the installation of prerequisites.  However, we do assume that you have already installed 
* XQuartz / X11
* XCode and the command line tools (`xcode-select --install`)

Now you can install the prerequistes 
```
brew update
make options # use the gui to choose which externals you want, then run generate before exiting
make download-all 
./install_prerequisites.sh homebrew
```

Finally, add the line

```
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/X11/lib/pkgconfig
```

to your <code>.bash_profile</code> or <code>.bashrc</code>.


When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.