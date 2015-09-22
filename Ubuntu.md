You can install the prerequisites 
```
sudo apt-get update
sudo apt-get install cmake
cd drake-distro
make options # use the gui to choose which externals you want, then press c to configure, then g to generate makefiles and exit
make download-all 
sudo ./install_prerequisites.sh ubuntu
```

When you're done with these platform-specific steps, return to [Source Installation](FromSource) to complete and test your installation.
