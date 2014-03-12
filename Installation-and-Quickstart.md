<h3>Installing MATLAB</h3>

<p>Drake is a MATLAB-based toolbox.  It requires:
<ul>
<li>MATLAB R2008a (v7.6) or later, R2012a or later recommended
<li>Simulink
</ul>
A number of other toolboxes are used by Drake packages.  You can check your current MATLAB installation using MATLAB's <code>ver</code> command.  You can check the list of packages used by Drake in the <a href="https://github.com/RobotLocomotion/drake/blob/master/README">README</a>. 

<h3>Choose an installation method</h3>

You can choose to install a pre-compiled version of Drake, or to build it from source.  The pre-compiled version is much easier to install, but the source version is easier to update and will make it easier for you to contribute your fixes/improvements.  The source installation instructions are platform dependent, and rely on you having a package manager to help install the prerequisites.

<ul>
<li> [Binary installation (in alpha; currently only for Windows 64-bit)](FromBinary)
<li> [Source installation (mac, linux, windows)](FromSource)
</ul>



<h3>Before you begin</h3>

Drake is currently only supported on Mac and Linux; restoring Windows support will simply require cleaning up the make scripts.  For Mac, the instructions assume that you have X11/XQuartz installed, and everything will be easier if you are already using either Homebrew or MacPorts (if you're trying to decide, we recommend Homebrew).

<h3>Installing prerequisites from a package manager</h3>

<p>We have automated the acquisition of prerequisites from the most common package managers: Homebrew and MacPorts (for Mac) and Apt-get (for Ubuntu).  To install them automatically, <code>cd</code> into your pod or pods collection and run <em>one of</em> the following:

<ul>
<li><em>Homebrew</em>: <code>brew update; make install_prereqs_homebrew</code> then add <code>export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/X11/lib/pkgconfig</code> to your <code>.bashrc</code>
<li><em>MacPorts</em>: <code>sudo port selfupdate; sudo make install_prereqs_macports</code>
<li><em>Ubuntu</em>: <code>sudo apt-get update; sudo make install_prereqs_ubuntu</code>
</ul>

</p>

<h3>Installing MATLAB</h3>

<p>Each pod that requires MATLAB (including the main Drake pod) has a README in the top level directory which lists the required MATLAB version and toolboxes.  You can check your current MATLAB installation using MATLAB's <code>ver</code> command.  

<p>Make sure that the matlab executable is in your path.  (e.g., typing <code>matlab</code> at the command line should start an instance of MATLAB).  For example, on Mac you might consider <code>sudo ln -s /Applications/MATLAB_2014a.app/bin/matlab /usr/bin</code>.

<h3>Build the collection</h3>

<code>cd</code> into your collection and run
<ul>
<code> make </code>
</ul>
Note that, following the pods guidelines, make will automatically perform a local installation which should be sufficient for your uses.  

<h3>Optional: edit your config files</h3>

<p>Add build/config/setup_all.sh to your bashrc.  Add build/matlab to your matlab startup path.  Or use the addpath_pods script.</p>

<h3>Test your installation</h3>

<p>In the drake directory (not the distro directory, but the drake subdirectory), start a matlab session and run <code>addpath_drake</code>.  Then <code>cd</code> into the examples directories and try some things out.  Here are a few fun ones to get you started:
<ul>
  <li> <code>runLQR</code> in the <code>examples/CartPole</code> directory</li>
  <li> <code>runLQR</code> in the <code>examples/Quadrotor2D</code> directory</li>
  <li> <code>RimlessWheelPlant.run()</code> in the <code>examples/RimlessWheel</code> directory</li>
  <li> <code>StateMachineControl.run()</code> in the <code>examples/PlanarMonopodHopper</code> directory</li>
</ul>

For an exhaustive test (which can take more than an hour to run if you have all of the backend solvers enabled), consider running the following from the system terminal (not the matlab terminal) command line:
<ul>
<code>make test</code>
</ul>
Note that this is slow -- it starts a fresh instance of matlab for every individual test -- but it is the most robust way to test for issues that can potentially crash matlab.  Currently, the make test script is setup to send a summary of the success / failures to our continuous integration server after it finishes all of the jobs.  This was our internal setup, and has been left there for now so that we can help you debug your installations.

<p>
<p>

If you have problems, please check the [[FAQ]].  If the solution is not there, or if you discover something missing from our installation instructions or lists of prerequisites, then please [file an issue](https://github.com/RobotLocomotion/drake/issues/new) and label it as <em>installation</em>.
