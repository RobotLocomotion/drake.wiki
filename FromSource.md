### Setting up the MATLAB Compiler

You will need a [C/C++ compiler that is compatible with your MATLAB version](http://www.mathworks.com/support/compilers/).  Run <code>mex -setup</code> at the MATLAB command line to set this up.  We typically use gcc on linux, clang on mac, or the Windows SDK on Windows.

Make sure that the MATLAB executable is in your path.  (e.g., typing <code>matlab</code> at the system command line should start an instance of MATLAB).  For example, on Mac you might consider <code>sudo ln -s /Applications/MATLAB_R2014a.app/bin/matlab /usr/bin/matlab</code>, or you can actually add the MATLAB/bin directory to your system path.  On windows, you should <a href="http://www.java.com/en/download/help/path.xml">edit your path environment variable</a> to include e.g. <code>C:\Program Files\MATLAB\R2014a\bin</code>.

### Getting Drake

Drake is compliant with the <a href="http://sourceforge.net/p/pods/home/Home/">PODs</a> software development guidelines.  For convenience, we have created pods or wrapper pods for most of the prerequisites, externals, and solvers that you might want to use with Drake.  Some of these will require you to have access to the software licenses.  

Note: If you are Windows, you will want to make sure that <code>git</code> is set to [handle cross-platform linefeed issues](https://git-scm.com/book/tr/v2/Customizing-Git-Git-Configuration#idp31554304).  These options appear to be enabled by default in the cygwin installation of <code>git</code>, but must be set manually on the native windows version.

```
git clone https://github.com/RobotLocomotion/drake-distro.git --recursive -b [distro]
```
where <code>[distro]</code> is one of 
* <code>minimal</code> - include drake and spotless (all open-source)
* <code>rigidbody</code> - drake, spotless, lcm, libbot, bullet, avl, and xfoil (all open-source)
* <code>master</code> - all of the pods used in drake.  (intended for members of the Robot Locomotion Group only - requires access to our shared licenses.  You must be added to the permissions in github in order to get all of the pods.).

Note: the build process may encounter problems if you have unusual characters like parentheses in the absolute path to the drake-distro directory (see [#394](https://github.com/RobotLocomotion/drake/issues/394)).

### Mandatory platform specific instructions

Before running build, you will need to follow the instructions for your host system:

* [Mac (using homebrew -- recommended for mac)](Homebrew)
* [Mac (using macports)](MacPorts)
* [Ubuntu (using apt-get)](Ubuntu)
* [Windows](Windows)
* [Windows (using cygwin)](Cygwin) 

(Note: there has been reported success building on Redhat using the Ubuntu installation instructions, and changing `apt-get` to `yum` inside the `install_prereqs.sh`, but we haven't tested that ourselves).

### Build the collection

```
cd drake-distro
make
```
**NOTE: DO NOT USE `sudo make`** here.
Following the pods guidelines, make will automatically perform a local installation.  Just `make` is sufficient, and will prevent problems later.

### Optional: edit your config files

You may want to add <code>drake-distro/build/matlab</code> to your MATLAB startup path.  Alternatively you can call the <code>addpath_pods</code> script (in the <code>drake-distro</code> root folder) from your <code>startup.m</code> (this will check the current directory and parent directories for a <code>build/matlab</code> directory to add to your path, which is more robust if you have multiple copies of drake on your machine).

Some of the packaged solvers require environment variables to be set in your shell (depending on which distribution you have installed).  If, after building, you see the file <code>drake-distro/build/config/pods_setup_all.sh</code>, then you can consider calling it in your <code>.bashrc</code>.  

### Test your installation

Start MATLAB, then at the MATLAB prompt do
```
cd drake-distro/drake
addpath_drake
```
Then <code>cd</code> into the examples directories and try some things out.  Here are a few fun ones to get you started:
* <code>runLQR</code> in the <code>examples/CartPole</code> directory
* <code>runLQR</code> in the <code>examples/Quadrotor2D</code> directory
* <code>RimlessWheelPlant.run()</code> in the <code>examples/RimlessWheel</code> directory
* <code>StateMachineControl.run()</code> in the <code>examples/PlanarMonopodHopper</code> directory

For an exhaustive test (which can take more than an hour to run if you have all of the backend solvers enabled), consider running the following from the system terminal (not the MATLAB terminal) command line:
```
make test
```
Note that this is slow -- it starts a fresh instance of MATLAB for every individual test -- but it is the most robust way to test for issues that can potentially crash MATLAB.  Currently, the make test script is setup to send a summary of the success / failures to our continuous integration server after it finishes all of the jobs.  This was our internal setup, and has been left there for now so that we can help you debug your installations.

If you have problems, please check the [[FAQ]].  If the solution is not there, or if you discover something missing from our installation instructions or lists of prerequisites, then please [file an issue](https://github.com/RobotLocomotion/drake/issues/new) and label it as <em>installation</em>.

### Stay up to date

The drake distributions (rigidbody, etc) contain a peg revision of drake as a git submodule; this revision is intended to be stable but lags behind the master branch of drake by a few weeks.  If you would like to obtain the bleeding-edge version of drake, `cd` into the drake subdirectory and do `git pull origin master --recurse-submodules; git submodule update --recursive`.  This is especially useful if you are ready to contribute your work back to the main repository with a [pull request](https://help.github.com/articles/using-pull-requests/).