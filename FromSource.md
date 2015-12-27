### Setting up the MATLAB Compiler

You will need a [C/C++ compiler that is compatible with your MATLAB version](http://www.mathworks.com/support/compilers/).  Run <code>mex -setup</code> at the MATLAB command line to set this up.  We typically use gcc on linux, clang on mac, or Visual Studio 2015 on Windows.

Make sure that the MATLAB executable is in your path.  (e.g., typing <code>matlab</code> at the system command line should start an instance of MATLAB).  For example, on Mac you might consider <code>sudo ln -s /Applications/MATLAB_R2014a.app/bin/matlab /usr/bin/matlab</code>, or you can actually add the MATLAB/bin directory to your system path.  On windows, you should <a href="http://www.java.com/en/download/help/path.xml">edit your path environment variable</a> to include e.g. <code>C:\Program Files\MATLAB\R2014a\bin</code>.

### Getting Drake

Drake is compliant with the <a href="http://sourceforge.net/p/pods/home/Home/">PODs</a> software development guidelines.  For convenience, we have created pods or wrapper pods for most of the prerequisites, externals, and solvers that you might want to use with Drake.  Some of these will require you to have access to the software licenses.  

Note: If you are Windows, you will want to make sure that <code>git</code> is set to [handle cross-platform linefeed issues](https://git-scm.com/book/tr/v2/Customizing-Git-Git-Configuration#idp31554304).  These options appear to be enabled by default in the cygwin installation of <code>git</code>, but must be set manually on the native windows version.

```
git clone https://github.com/RobotLocomotion/drake.git drake-distro
```

Note: the build process may encounter problems if you have unusual characters like parentheses in the absolute path to the drake-distro directory (see [#394](https://github.com/RobotLocomotion/drake/issues/394)).

### If you want to use the private externals

Drake includes support for some externals which we are not able to redistribute directly 
(SNOPT, SEDUMI, BERTINI, ...).  In order to have drake locally install these for you, you must have access to the corresponding private github repositories, and must set your machine up with SSH keys.  

Follow the instructions here:
https://help.github.com/articles/generating-ssh-keys/

This capability is primarily meant for members of our team and close collaborators with whom we share licenses.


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
Following the pods guidelines, make will automatically perform a local installation.  Just `make` is sufficient, and will prevent problems later.  Feel free to use `make -j` if your platform supports it.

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
cd drake-distro/drake
make test
```
Note that this is slow -- it starts a fresh instance of MATLAB for every individual test -- but it is the most robust way to test for issues that can potentially crash MATLAB.  Currently, the make test script is setup to send a summary of the success / failures to our continuous integration server after it finishes all of the jobs.  This was our internal setup, and has been left there for now so that we can help you debug your installations.

If you have problems, please check the [[FAQ]].  If the solution is not there, or if you discover something missing from our installation instructions or lists of prerequisites, then please [file an issue](https://github.com/RobotLocomotion/drake/issues/new) and label it as <em>installation</em>.

### Stay up to date

To work on the bleeding edge, do
```
cd drake-distro
git checkout master
git pull
make
```
This is especially useful if you are ready to contribute your work back to the main repository with a [pull request](https://help.github.com/articles/using-pull-requests/).

### For developers

We'd love to get your contributions to the project.  The standard github workflow is to fork the drake repository into your own github account, push your changes into a branch on that account, then (when your code is definitely ready) open a pull request via the github website.  Your code will undergo a code review and will run the unit and regression tests on a number of build servers.  You can run those tests locally by running `make test` from the command line -- note that there are a lot of computationally demanding tests and this could run for a few hours depending on your machine.  

Here are some tips for using our favorite IDEs for development with Drake
- [CLion](https://github.com/tkoolen/drake/wiki/CLion-setup-(experimental))
- [Eclipse](https://github.com/tkoolen/drake/wiki/Eclipse-setup-(experimental))
