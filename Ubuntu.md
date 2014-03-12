### Installing prerequisites

We have provided some scripts to simplify the installation of prerequisites.  Simply run the following

```
cd drake-distro
sudo apt-get update
sudo make install_prereqs_ubuntu
```

You will see some warnings for packages that are already installed, and because not all PODs attempt to install prerequisites.  This is expected (and should get cleaned up eventually).

