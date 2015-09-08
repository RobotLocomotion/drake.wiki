### Installing MATLAB

Drake is a primarily a MATLAB-based toolbox (though we are porting more and more to stand-alone C++).  To use the MATLAB interface, it requires:
* MATLAB R2012a or later 

Many of the features also use:
* Simulink
* Simulink 3D Animation Toolbox
* Control Systems Toolbox
* Curve Fitting Toolbox
* Optimization Toolbox (as a fallback alternative to commercial solvers)

A number of other toolboxes are used by some Drake algorithms/examples.  You can check your current MATLAB installation using MATLAB's <code>ver</code> command.  You can check the list of packages used by _any_ example in Drake in the <a href="https://github.com/RobotLocomotion/drake/blob/master/drake/README">README</a>. 

### Choose an installation method

You can choose to install a pre-compiled version of Drake, or to build it from source.  The pre-compiled version is much easier to install, but the source version is easier to update and will make it easier for you to contribute your fixes/improvements.  

* [Binary installation (mac, linux, windows)](FromBinary) - note: does not support bullet collision detection integration yet
* [Source installation (mac, linux, windows)](FromSource)


