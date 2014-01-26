<h3>Before you begin</h3>

Drake is currently only supported on Mac and Linux; restoring Windows support will simply require cleaning up the make scripts.  For Mac, the instructions assume that you have X11/XQuartz installed, and everything will be easier if you are already using either Homebrew or MacPorts (if you're trying to decide, we recommend Homebrew).

<h3>Getting Drake</h3>

Drake is compliant with the <a href="http://sourceforge.net/p/pods/home/Home/">PODs</a> software development guidelines.  For convenience, we have created pods or wrapper pods for most of the prerequisites, externals, and solvers that you might want to use with Drake.  Some of these will require you to have access to the software licenses.  

<ul>
<code>git clone https://github.com/RobotLocomotion/drake-distro.git --recursive -b [distro]</code>
</ul>
where <code>[distro]</code> is one of 
<ul>
  <li><code>minimal</code> - include drake and spotless (all open-source)
  <li><code>lcm</code> - drake, spotless, and lcm (all open-source)
  <li><code>rigidbody</code> - drake, spotless, lcm, libbot, bullet, avl, and xfoil (all open-source)
  <li><code>master</code> - all of the pods used in drake.  (intended for members of the Robot Locomotion Group only - requires access to our shared licenses).
</ul>

<h3>Installing prerequisites from a package manager</h3>

<p>We have automated the acquisition of prerequisites from the most common package managers: Homebrew and MacPorts (for Mac) and Apt-get (for Ubuntu).  To install them automatically, <code>cd</code> into your pod or pods collection and run <em>one of</em> the following:

<ul>
<li><em>Homebrew</em>: <code>brew update; make install_prereqs_homebrew</code>
<li><em>MacPorts</em>: <code>sudo port selfupdate; sudo make install_prereqs_macports</code>
<li><em>Ubuntu</em>: <code>sudo apt-get update; sudo make install_prereqs_ubuntu</code>
</ul>

</p>

<h3>Installing MATLAB</h3>

<p>Each pod that requires MATLAB (including the main Drake pod) has a README in the top level directory which lists the required MATLAB version and toolboxes.  You can check your current MATLAB installation using MATLAB's <code>ver</code> command (note: we could automate this as "make check_matlab" or do it the matlab way with a Contents.m or something).  If you need to install MATLAB, MIT students should install all available toolboxes using the <a href="http://ist.mit.edu/matlab/all/student">MIT student matlab license</a>, which provides a standalone license (you don't need to be connected to any license server).  If you are not a student, then you should install the <a href="http://tig.csail.mit.edu/wiki/TIG/HowDoIInstallMatlab">CSAIL version</a> (which does require the network license).</p>

<h3>Other steps (Mac OS X)</h3>

<p> Add the following lines to your <code>.bashrc</code> file:
<ul>
export PKG_CONFIG_PATH=/usr/X11/lib/pkgconfig    
</ul>

<h3>Build the collection</h3>

<code>cd</code> into your collection and run
<ul>
<code> make </code>
</ul>
Note that, following the pods guidelines, make will automatically perform a local installation which should be sufficient for your uses.  

<h3>Optional: edit your config files</h3>

<p>Add build/config/setup_all.sh to your bashrc.  Add build/matlab to your matlab startup path.  Or use the addpath_pods script.</p>

<h3>Test your installation</h3>

<ul>
<code>make test</code>
</ul>

<p>
<p>

If you have problems, or discover something missing from our installation instructions or lists of prerequisites, then please log a bug in <a href="http://groups.csail.mit.edu/locomotion/bugs/enter_bug.cgi?product=Drake">bugzilla</a> and choose <em>Installation and Distribution</em> from the list of components.
