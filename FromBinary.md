Note: This is brand new and relatively untested.  Please report any issues you have.

Download the appropriate binary release for your platform
[[https://github.com/RobotLocomotion/drake-distro/releases]]

Extract the zip file into a folder of your choice (mine is called "drake-distro").  Start MATLAB, then at the MATLAB prompt do
```
cd(fullfile('drake-distro','drake'))
addpath_drake
```
Then <code>cd</code> into the examples directories and try some things out.  Here are a few fun ones to get you started:
* <code>runLQR</code> in the <code>examples/CartPole</code> directory
* <code>runLQR</code> in the <code>examples/Quadrotor2D</code> directory
* <code>RimlessWheelPlant.run()</code> in the <code>examples/RimlessWheel</code> directory
* <code>StateMachineControl.run()</code> in the <code>examples/PlanarMonopodHopper</code> directory

