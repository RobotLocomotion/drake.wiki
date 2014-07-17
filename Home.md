<table border="0"> <tr><td height=200><img src="https://raw.github.com/wiki/RobotLocomotion/drake/images/logo.png" height=190> </td><td valign=top> <h1>Drake</b></h1> <b> <i>A planning, control, and analysis toolbox for nonlinear dynamical systems </i></b> </td></tr></table>

Drake ("dragon" in Middle English) is a toolbox maintained by the <a href="http://groups.csail.mit.edu/locomotion/">Robot Locomotion Group</a> at the MIT Computer Science and Artificial Intelligence Lab (CSAIL). It is a collection of tools for analyzing the dynamics of our robots and building control systems for them in MATLAB.  It deals with general nonlinear systems (including hybrid systems), but also contains specialized tools for multi-link rigid-body dynamics with contact.   You might want to use Drake in your own research in order to, for example:
<ul>
  <li> Analyze the stability of your systems - e.g., by automatically computing Lyapunov functions for global or regional (region of attraction analysis) using Sums-of-Squares optimization,
  <li> Design nonlinear feedback controllers for complicated (nonlinear, underactuated) dynamical systems,
  <li> Perform trajectory and feedback-motion planning for complicated (nonlinear, underactuated) dynamical systems, or
  <li> Compute invariant "funnels" along trajectories (derived from your own motion planning software) for robust motion planning.  
  <li> Explore your own algorithms using Drake's implementations of model robot systems from legged locomotion, aerial vehicles, and underactuated robotics.
  <li> Contribute your algorithms to a public open-source codebase to make them easily accessible by others.
</ul>
Drake also contains supporting methods for visualization, identification, estimation, and even hardware interfaces; making it our complete robotics software package.  It has been used by the Robot Locomotion Group and our collaborators, and provides the complete planning and control backend for [MIT's entry into the DARPA Robotics Challenge](http://drc.mit.edu).  Now we are attempting to open up the code to the broader community.  

Drake is implemented using a hierarchy of MATLAB classes which are designed to expose and exploit available structure in input-output dynamical systems.  While some algorithms are available for general nonlinear systems, specialized algorithms are available for polynomial dynamical systems, linear dynamical systems, etc.; many of those algorithms operate <em>symbolically</em> on the governing equations.  The toolbox does a lot of work behind the scenes to make sure that, for instance, feedback or cascade combinations of polynomial systems remain polynomial.  The toolbox also provides a parser that reads Universal Robot Description Format (URDF) files which makes it easy to define and start working with rigid-body dynamical systems.  Drake uses the Simulink solvers for simulation of dynamical systems, and connects with a number of external tools to facilitate design and analysis.  

We hope you find this tool useful.   Please engage us <a href="https://github.com/RobotLocomotion/drake/issues">via the issues tool</a> with comments, questions, success stories, and frustrations.  And please contribute your best bug fixes, features, and examples!

<strong>Citing Drake:</strong>

If you would like to cite Drake in your academic publications, we suggest the following BibTeX citation:
```
@misc{drake,
 author = "Russ Tedrake",
 title = "Drake: A planning, control, and analysis toolbox for nonlinear dynamical systems",
 year = 2014,
 url = "http://drake.mit.edu"
}
```

<strong>Requirements:</strong>
<ul>
  <li> MATLAB version 7.6 or above 
  <li> Simulink 
</ul>

<strong>Next steps:</strong>
<ul>
<li>Visit the [[Installation and QuickStart]]  page to get started. 
<li>Visit the [[FAQ]] for answers to common questions.
<li>Visit the [[Documentation]] page for the more complete documentation.
</ul>
