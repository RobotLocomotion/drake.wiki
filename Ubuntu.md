You can install the prerequisites 
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-curses-gui
sudo apt-get install build-essential
cd drake-distro
make options # use the gui to choose which externals you want, then press c to configure, then g to generate makefiles and exit
make download-all 
sudo ./install_prereqs.sh ubuntu
```

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.